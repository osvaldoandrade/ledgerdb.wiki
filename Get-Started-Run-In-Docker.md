# Get Started: Run In Docker

LedgerDB is a CLI, not a server. There is no HTTP listener to expose (apart from the opt-in metrics endpoint of `index watch`), no gRPC stream to dial, no daemon to manage. "Running LedgerDB in Docker" therefore means one of two things: a short-lived container that runs a single CLI command against a mounted bare repo, or a long-lived container that runs `ledgerdb index watch` next to an application as a sidecar process. This page walks through both shapes.

The repository does not publish an image today. The Dockerfile below is the canonical pattern; copy it into your project, adjust the base if you need glibc tooling, and build. Once an official image lands the page will pin to that tag.

## 1. What you are containerizing

The whole runtime is a single static binary built from `cmd/ledgerdb/main.go`. The `install.sh` script builds it as `CGO_ENABLED=0 go build -trimpath -ldflags "-s -w -X ..." ./cmd/ledgerdb`, where the `-X` flags stamp the version, commit and build date. That produces a fully self-contained binary that runs on any modern Linux without libc dependencies. That makes a `distroless/static` base image an exact fit — no shell, no package manager, no init system, no surprises.

The container needs three things to be useful:

1. The CLI binary on its `PATH`.
2. A volume mount for the bare repo (`./ledgerdb.git`).
3. A volume mount for the SQLite sidecar (`./index.db`) if you are running `index watch`.

That is the entire interface. Everything else is the same flags and same environment variables documented in [Run Locally](Get-Started-Run-Locally), [Run With Sidecar Index](Get-Started-Run-With-Sidecar-Index), and [Run Distributed](Get-Started-Run-Distributed).

## 2. A minimal Dockerfile

```dockerfile
# syntax=docker/dockerfile:1.7
FROM golang:1.27-alpine AS build
RUN apk add --no-cache git
WORKDIR /src
ARG LEDGERDB_REF=main
RUN git clone --depth 1 --branch ${LEDGERDB_REF} \
      https://github.com/osvaldoandrade/ledgerdb.git . && \
    CGO_ENABLED=0 go build -trimpath -ldflags "-s -w" -o /out/ledgerdb ./cmd/ledgerdb

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/ledgerdb /usr/local/bin/ledgerdb
USER nonroot:nonroot
ENTRYPOINT ["/usr/local/bin/ledgerdb"]
```

Build it:

```bash
docker build -t ledgerdb:local .
```

The image is roughly 25 MB, nearly all of it the stripped binary (21–22 MiB for linux/amd64). The build stage uses the compiler flags of `install.sh` (`CGO_ENABLED=0 go build -trimpath -ldflags "-s -w"`) without its `-X` version stamping, so `ledgerdb version` reports what the Go toolchain recorded from the git checkout: the tag or a pseudo-version, and the commit. Add the `-X` flags from `install.sh` if you want the stamped form. The build needs Go 1.26 or newer, the `go` line of `go.mod`; release binaries are built with Go 1.27.5, hence the `golang:1.27` image. The official `golang` images set `GOTOOLCHAIN=local`, so an older image fails instead of downloading a newer toolchain. The runtime stage is `distroless/static` with the `nonroot` user (UID 65532); the binary needs no shell. Because the container runs as UID 65532, every directory it writes to — the repo for writes and fetches, the sidecar directory for `index watch` — must be writable by that user: `chown` it, or start the container with `--user "$(id -u):$(id -g)"` to run as the owner of the files.

If your remote uses SSH and you rely on the system-git fallback (`pushWithSystemGit` and `fetchWithSystemGit` in `internal/infra/gitrepo/push.go`, and `cloneWithSystemGit` in `internal/infra/gitrepo/clone.go`, which run a fetch, push or clone once more with `git` when the in-process client cannot authenticate or agree on SSH algorithms), swap the runtime base to one that ships `git` and `ssh` (`alpine`, `debian:stable-slim`). The same goes for `--sign`, which creates commits with `git commit-tree -S`. The `distroless/static` base does not have `git`, and both will fail.

## 3. One-shot CLI in a container

Mount the bare repo and run any subcommand. This is the shape for batch jobs, CI tasks, and ad-hoc operations.

```bash
docker run --rm \
  -v "$PWD/ledgerdb.git:/data/ledgerdb.git" \
  ledgerdb:local \
  --repo /data/ledgerdb.git status
```

`--repo /data/ledgerdb.git` matches the mount path; everything else is identical to `ledgerdb status` on the host. The container exits after the command completes.

For writes, mount the same volume read-write and let the CLI do its work:

```bash
docker run --rm \
  -v "$PWD/ledgerdb.git:/data/ledgerdb.git" \
  ledgerdb:local \
  --repo /data/ledgerdb.git \
  --sync=false \
  doc put tasks task_0001 \
  --payload '{"title":"Ship v1","status":"todo"}'
```

`--sync=false` is the safe default in a one-shot container that does not have a remote configured. With a remote, set `LEDGERDB_GIT_TOKEN` (and `LEDGERDB_GIT_USERNAME` if needed) via `-e` so the in-process pusher can authenticate (`internal/infra/gitrepo/auth.go`).

## 4. Sidecar pattern: `index watch` next to an application

The long-lived shape is `ledgerdb index watch` running in its own container, sharing a volume with the bare repo (read) and the sidecar SQLite file (write). The application reads SQLite directly through a separate volume mount.

```mermaid
flowchart LR
  App[Application container] -- "read-only" --> Idx[(index.db<br/>SQLite sidecar)]
  Watch[ledgerdb index watch container] -- "write" --> Idx
  Watch -- "read" --> Repo[(ledgerdb.git<br/>bare repo)]
  Watch -- "git fetch" --> Remote[(remote origin)]
  Remote -- "git push from writers" --> Remote
```

Two mounted volumes:

- `./ledgerdb.git` mounted at `/data/ledgerdb.git` in the watch container.
- `./sidecar`, the directory that holds `index.db`, mounted read-write at `/data/sidecar` (or wherever the sidecar lives) in both containers.

The watch container needs write access to the SQLite file and read access to the bare repo — or write access, when the repo has a remote: with `--fetch` (the default) each iteration fetches origin's `main` into `refs/remotes/origin/main` and fast-forwards local `main` when no local commit would be lost. The application only reads the sidecar, but do not mount it `:ro`: open the database read-only instead, for example with the SQLite URI `file:/data/sidecar/index.db?mode=ro`. The sidecar runs in WAL mode, and SQLite opens a WAL database without write access only while its `-wal` and `-shm` files exist; the last connection to close deletes them, so behind a read-only mount the application could not open the file before the first sync, nor after the watcher restarts while the application holds no connection. For the same reason both containers must run on one host: WAL readers and writers share memory through the `-shm` file, which does not work across a network filesystem. If the application uses the Go SDK with `AutoWatch = true` it will try to manage the watch loop itself — turn that off for the sidecar pattern (`cfg.AutoWatch = false`) so only one process drives the SQLite writes. `ledgerdbsdk.Open` also writes to the sidecar when it opens it, to initialize the schema; to keep the application strictly read-only, create the client with `ledgerdbsdk.New`, which does not open the sidecar, and query the file through your own read-only connection.

### Run the watch container

```bash
docker run -d --name ledgerdb-watch \
  --restart unless-stopped \
  -v "$PWD/ledgerdb.git:/data/ledgerdb.git" \
  -v "$PWD/sidecar:/data/sidecar" \
  -p 127.0.0.1:9090:9090 \
  ledgerdb:local \
  --repo /data/ledgerdb.git \
  index watch \
  --db /data/sidecar/index.db \
  --mode state \
  --interval 1s \
  --jitter 500ms \
  --fast \
  --only-changes \
  --metrics-addr 0.0.0.0:9090 \
  --metrics-allow-public \
  --audit-log /data/sidecar/audit.jsonl
```

A few details worth calling out:

- `--metrics-addr 0.0.0.0:9090` plus `--metrics-allow-public` is required to bind the metrics endpoint to a non-loopback interface inside the container. The default refuses non-loopback binds (`ErrPublicBindRefused` in `internal/app/index/metrics.go`). The `-p 127.0.0.1:9090:9090` on the host limits the exposed port to the loopback interface again — the container is open, the host is not.
- `--audit-log /data/sidecar/audit.jsonl` writes the JSON Lines audit log to the same shared volume so a log shipper can tail it from outside the container.
- `--restart unless-stopped` is the right policy for a sidecar that should come back after a container restart. The watch loop is idempotent; a restart resumes from the sidecar's last-applied commit. A failing sync does not end the process: the loop retries with exponential backoff capped at one minute. Add `--exit-after-errors N` if you would rather let Docker's restart policy take over after N consecutive failures. `docker stop` sends SIGTERM, which ends the watcher cleanly with exit code 0.
- `--mode state` and `--only-changes` keep the loop quiet and cheap; see [Run With Sidecar Index](Get-Started-Run-With-Sidecar-Index) for the mode trade-offs.

### Run the application container

```bash
docker run -d --name app \
  --restart unless-stopped \
  -v "$PWD/sidecar:/data/sidecar" \
  myorg/my-app:latest
```

The application opens `/data/sidecar/index.db` read-only (`?mode=ro`) and runs SQL queries against it. SQLite WAL mode allows concurrent readers with one writer, so the watch container's writes do not block the application's reads.

## 5. docker-compose for the sidecar pattern

The same shape as a compose file. The repo does not ship a published compose template; the one below is a canonical example for a single-host deployment.

```yaml
# docker-compose.yml
services:
  ledgerdb-watch:
    image: ledgerdb:local
    restart: unless-stopped
    command:
      - --repo
      - /data/ledgerdb.git
      - index
      - watch
      - --db
      - /data/sidecar/index.db
      - --mode
      - state
      - --interval
      - 1s
      - --jitter
      - 500ms
      - --fast
      - --only-changes
      - --metrics-addr
      - 0.0.0.0:9090
      - --metrics-allow-public
      - --audit-log
      - /data/sidecar/audit.jsonl
    volumes:
      - ./ledgerdb.git:/data/ledgerdb.git
      - ./sidecar:/data/sidecar
    ports:
      - "127.0.0.1:9090:9090"

  app:
    image: myorg/my-app:latest
    restart: unless-stopped
    depends_on:
      - ledgerdb-watch
    volumes:
      - ./sidecar:/data/sidecar
```

`docker compose up -d` brings both containers up. The watch container starts first because of `depends_on`; the application opens the SQLite file once it appears. The first sync from a fresh sidecar runs in seconds for a small repo and can take minutes for a large one — until it has created the file and the collection tables, the application's queries fail (`no such table` once the file exists), so it should retry. After that, WAL mode keeps the sync's writes from blocking its reads.

## 6. Persistent volume layout

For a real deployment the recommended layout under one host directory is:

```
/var/lib/ledgerdb/
  ledgerdb.git/         # the bare repo
    HEAD
    config
    db.yaml             # manifest (not versioned by git)
    collections/        # schema.json, indexes.json (not versioned by git)
    objects/
    refs/
    logs/
    ledgerdb.lock
  sidecar/
    index.db            # SQLite sidecar
    index.db-wal
    index.db-shm
    audit.jsonl
```

Two mounts cover everything: `/var/lib/ledgerdb/ledgerdb.git:/data/ledgerdb.git` and `/var/lib/ledgerdb/sidecar:/data/sidecar`. Bind mounts on a host filesystem give you direct inspection from outside the container; named Docker volumes work too if you do not need to peek.

A snapshot/backup strategy that captures both directories captures everything. The bare repo holds the durable database, including `db.yaml` and `collections/`, which a git clone or push does not carry; the sidecar is a derived view that any node can rebuild from the bare repo with one `ledgerdb index sync`. For a consistent copy taken while writers run, `ledgerdb backup -o <file>` writes an archive with a git bundle, `db.yaml`, `collections/` and `migrations/` (add `--include-sidecar --sidecar-path <path>` for a snapshot of the sidecar), and `ledgerdb backup verify <file>` restores it into a temporary directory and checks it.

## 7. Exporting metrics to Prometheus

The metrics endpoint speaks Prometheus text format on `/metrics`. The published collectors are listed in [Run With Sidecar Index](Get-Started-Run-With-Sidecar-Index): `ledgerdb_tx_applied_total`, `ledgerdb_sync_errors_total`, `ledgerdb_replication_lag_seconds`, `ledgerdb_index_last_success_timestamp_seconds`, `ledgerdb_index_unique_violations`, `ledgerdb_index_sync_duration_seconds`, and `ledgerdb_cas_retries_observed_total` (deprecated, always 0). Point a Prometheus scrape at the container:

```yaml
# prometheus.yml fragment
scrape_configs:
  - job_name: ledgerdb-watch
    static_configs:
      - targets: ["host.docker.internal:9090"]
```

Or, if Prometheus runs in the same compose project, expose the port on the compose network and target the service name:

```yaml
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
    ports:
      - "9091:9090"
```

with `targets: ["ledgerdb-watch:9090"]` in the scrape config. The metrics server is a stock `net/http` server (`Metrics.Server` in `internal/app/index/metrics.go`) with no auth; restrict access at the network layer.

## 8. What this topology does not give you

A container running `index watch` is a single-node deployment with a sidecar. It is not high availability. If the host dies, the container stops; bring the host back, restart the container, the watch resumes from the bare repo's current head with one fast sync iteration.

There is no leader election, no replication of the SQLite sidecar, no shared-nothing scaling story inside the container. Replication of the underlying ledger happens via `git push` from whichever process is writing — that is `runWithAutoSync` in the CLI on writer nodes, an explicit `ledgerdb sync`, or the SDK's auto-sync path inside the application. Read [Run Distributed](Get-Started-Run-Distributed) for the multi-node story; the watch container fits naturally into the picture as a per-node sidecar.

TLS termination, request authentication for the metrics endpoint, and log shipping are out of scope for the CLI. Front the metrics port with a reverse proxy (nginx, Caddy, Envoy) if you need any of those. Stream `audit.jsonl` with a sidecar tail-based shipper (Vector, Promtail, Filebeat) if you want it in your log aggregator.

## 9. Operational notes

The watch container's memory footprint is small — a few tens of megabytes for a typical workload. Most of the cost is JSON parsing and SQLite I/O; CPU scales with the number of TxV3s applied per iteration. A `--mode state --only-changes` loop on an idle repo is essentially free.

If the fetch fails (network down, auth misconfigured) the watch loop reports the error on stderr and continues — it retries with exponential backoff that starts at `--interval` and is capped at one minute. Failures show up as increments to `ledgerdb_sync_errors_total`, labelled with the low-cardinality reason from `classifyErr` in `internal/app/index/service.go`; a failed fetch has no bucket of its own and counts as `reason="other"`. `ledgerdb_replication_lag_seconds` keeps growing until a sync succeeds again, which makes it the metric to alert on.

The watch loop is single-writer to the sidecar. Do not run two watch containers against the same SQLite file; they will fight for the write lock and corrupt nothing but waste work and confuse the metrics. Multiple readers against the same sidecar are fine and intended.

A version bump of the CLI image is `docker pull` (or `docker build` for the local image), `docker compose up -d` to restart the watch container, and a few-second hiccup while the new container opens the bare repo and the sidecar. The application keeps its read-only handle on the sidecar open across the restart; SQLite copes with the writer disappearing and reappearing.

## 10. Where to go next

If you are still deciding which topology to commit to, the conceptual overview in [Get Started: Overview](Get-Started-Overview) compares all four shapes side by side.

If you need multiple hosts writing to the same database, [Run Distributed](Get-Started-Run-Distributed) is the page. The watch container described here fits naturally into that picture as a per-node sidecar; nothing changes about the container, only the bare repo it points at.

For the sidecar's mode and flag matrix in detail, [Run With Sidecar Index](Get-Started-Run-With-Sidecar-Index) is the reference. The Docker command above is exactly that workflow with paths normalized for a container layout.

## See also

- [Get Started: Overview](Get-Started-Overview)
- [Run Locally](Get-Started-Run-Locally)
- [Run With Sidecar Index](Get-Started-Run-With-Sidecar-Index)
- [Run Distributed](Get-Started-Run-Distributed)
