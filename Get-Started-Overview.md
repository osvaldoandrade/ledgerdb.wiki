# Get Started: Overview

This section is for readers who have never run LedgerDB before. The goal is concrete: by the end you have a bare repo on disk, a collection schema applied, a document written and read back, and a reasonable idea of which of the four supported runtime topologies — local single-repo, single-repo with SQLite sidecar, two-node sync over a git remote, or containerized — you actually want to keep. The pages that follow are written to be read in order on a first pass and as standalone references afterward.

LedgerDB is a CLI with a Go SDK and a TypeScript SDK; there is no network server, no daemon you have to run, no embedded gRPC, no raft. (`ledgerdb serve --stdio` keeps one process resident for an application, but it speaks JSON Lines over stdin and stdout, not over a port.) The persistence engine is a bare git repository. Every write is a TxV3 protobuf blob (`internal/infra/txv3/`) committed to `refs/heads/main`. Replication is delegated to git's own fetch and push against any remote you point the repo at, with `ledgerdb sync` integrating local and remote commits. Querying past a key-value `get` happens by syncing a SQLite sidecar (`internal/infra/sqliteindex/`) and running SQL against it. The shape of the system does not change between topologies; what changes is how many copies of the bare repo exist and where the SQLite file lives.

## Who this section is for

If you are evaluating LedgerDB, the right entry point is [Run Locally](Get-Started-Run-Locally). You install once, you initialize a bare repo, you apply a collection, you write a document, you read it back, and you see the on-disk layout. The detour through the sidecar, multi-node sync, and Docker is unnecessary for evaluation — the local CLI is the same code path every other topology uses. There is no separate server binary to run.

If you are integrating LedgerDB into a Go service, read [Run Locally](Get-Started-Run-Locally) for the install and quickstart, then jump to [Run With Sidecar Index](Get-Started-Run-With-Sidecar-Index). The Go SDK lives at `pkg/ledgerdbsdk/`. It opens the bare repo directly through the same `internal/infra/gitrepo.Store` the CLI uses; there is no IPC or RPC. The SDK can also manage the SQLite sidecar — open the index, start a background watcher, run SQL queries — so a single process drives both the ledger and the query path.

If you need to share a database between two or more machines, read [Run Distributed](Get-Started-Run-Distributed). Synchronization runs against a shared git remote: `ledgerdb sync` fetches, replays local-only commits on top of the remote when both sides moved, and pushes, and every write does the same around its commit unless you turn auto-sync off with `--sync=false`. A fetch never overwrites unpublished local commits. The model is optimistic: when the same document changed on both sides, the sync stops with `ErrSyncConflict` (`internal/domain/errors.go`) and exit code 4, keeps the local commits under `refs/ledgerdb/conflicts/<timestamp>`, and the operator decides how to reconcile (`--on-conflict theirs` or `ours`). There is no consensus protocol; the system is AP across nodes, and CP only at the single-writer level.

If you are running LedgerDB as a long-lived process in a container — typically the `ledgerdb index watch` loop next to an application — read [Run In Docker](Get-Started-Run-In-Docker). The container does not host a server; it runs a one-shot or long-poll CLI against a mounted bare repo. The Dockerfile pattern in that page is canonical because the repo does not ship a published image.

## What you will know after reading this section

Four concrete things, and they map onto the four runtime pages.

You will be able to install LedgerDB. Three install paths exist. The first is `curl -fsSL .../install.sh | sh`, which fetches the repo at the configured ref and runs `go build ./cmd/ledgerdb` into the first writable directory on `$PATH`. The full rule set is in `install.sh`. The second is `npm install -g @osvaldoandrade/ledgerdb`, which downloads the prebuilt CLI binary of the matching GitHub Release as a `postinstall` step and checks it against the release's `SHA256SUMS.txt`. The third — `go install github.com/osvaldoandrade/ledgerdb/cmd/ledgerdb@latest` — works for developers who already have a Go toolchain. The install script and `go install` both need Go 1.26 or newer. The binary itself is built from `cmd/ledgerdb/main.go` and calls into `pkg/ledgerdb.Execute()`.

You will know what the on-disk layout is. `ledgerdb init` creates a bare git repository (`HEAD`, `objects/`, `refs/`, `config`) plus a `db.yaml` manifest next to them describing the database name, the stream layout (`flat` or `sharded`), and the history mode (`append` or `amend`). The manifest is written by `InitService.Init` (`internal/app/repo/init_service.go`) and read back before nearly every command by the root command's `PersistentPreRunE` (`internal/cli/root.go`). Git does not version `db.yaml`: a clone without it detects the layout and history mode from the documents, and `ledgerdb clone` writes one. The committed tree on `refs/heads/main` carries one stream directory per document under `documents/<collection>/` (named `DOC_<sha256>`, below two hex-prefix levels in the sharded layout), with an append-only stream of TxV3 blobs in `tx/<unix-nanos>_<op>.txpb`, and the materialized state of each document at the matching path under `state/<collection>/`. The schema and index spec are plain files next to `db.yaml`, `collections/<name>/schema.json` and `collections/<name>/indexes.json`, outside git history.

You will know what writes a write. The minimum surface is `ledgerdb doc put <collection> <doc_id> --payload '{...}'`. Internally the put service (`PutService` in `internal/app/doc/service.go`) canonicalizes the JSON, encodes a TxV3, hashes it, stores it as a git blob, updates the state tree, and CASes `refs/heads/main` forward. Patches (`ledgerdb doc patch`) and deletes (`ledgerdb doc delete`) follow the same pipeline with different `Op` codes. Every write returns a `commit`, a `tx_hash`, and a `tx_id`; those three identifiers are the entire causal record of the change.

You will know how to read. The fast path is `ledgerdb doc get <collection> <doc_id>`, which reads the materialized state directly from the git tree without replaying history. The audit path is `ledgerdb doc log <collection> <doc_id>`, which walks the document's tx stream and returns one entry per change. The query path is the SQLite sidecar: `ledgerdb index sync --db ./index.db` materializes one table per collection (`collection_<name>`); the Go SDK's `Client.Query(ctx, sql, args...)` or any SQLite client runs SQL against it, and `ledgerdb query explain "<sql>"` shows SQLite's plan for a query.

## How the pages connect

The four runtime pages are independently readable. Each starts from scratch and assumes nothing about the previous one. They share a common Quickstart workload: a `tasks` collection with a small JSON schema, a `task_0001` document, a couple of patches, and a read back. The point is to make the same exercise observable across topologies, so you can see exactly which behaviors change when persistence moves from a local directory to a mounted volume to a remote-shared bare repo, and which behaviors do not change at all.

When you have done the local run, the sidecar run will feel like the same exercise plus a SQLite file. When you have done the sidecar run, the distributed run will feel like the same exercise plus a second bare repo over the network. When you have done the distributed run, the Docker run will feel like one of the previous shapes wrapped in a container. That is intentional. The CLI, the on-disk layout, the TxV3 encoder, and the git store are identical across topologies. The only thing that changes is what surrounds the bare repo.

The reading order is also the complexity order. [Run Locally](Get-Started-Run-Locally) introduces install, init, collection apply, put/get/patch/delete, the doc log, and the Go SDK in that sequence. [Run With Sidecar Index](Get-Started-Run-With-Sidecar-Index) reintroduces the same workload and adds `ledgerdb index sync` and `ledgerdb index watch`, the `state` vs `history` modes, the polling knobs, the opt-in Prometheus exporter, and the JSON Lines audit log. [Run Distributed](Get-Started-Run-Distributed) adds a second node, the git remote, auto-sync around writes, `ledgerdb sync`, the CAS-on-`refs/heads/main` write path, and the conflict-resolution model. [Run In Docker](Get-Started-Run-In-Docker) wraps the watch loop in a container with a mounted volume.

## A word on conventions

The wiki cites source as `path/to/file.go`, usually with the function, type or constant it points at; where a page gives a line number (`file.go:line`), it refers to the release the page describes and drifts as the code changes. Every assertion about a default value, a flag, an environment variable, or a CLI subcommand is traceable to the command's file in `internal/cli/` (`cmd_<area>.go`, with the global flags in `root.go`), the relevant `internal/app/<area>/` service, or `install.sh`, and `ledgerdb <command> --help` prints the flags and defaults of the binary you have. If you see a flag quoted without a citation, treat it as a typo and open an issue.

Diagrams use Mermaid. Code snippets are runnable as written when copy-pasted into a Unix shell. Where a snippet uses a placeholder, the placeholder is enclosed in `<angle-brackets>` so it is obvious you need to substitute. The standard placeholders are `./ledgerdb.git` for the bare repo path and `./index.db` for the SQLite sidecar.

## What this section does not cover

Anything beyond "first document written and read end to end on each topology" is somewhere else. For the conceptual model — what a TxV3 actually is, what the Merkle DAG buys you, what canonical JSON is, why `state/` exists alongside the tx log — read [Architecture Overview](Concepts-Architecture-Overview). For the SQLite schema and the supported query shapes, see [SQLite Schema](IO-SQLite-Schema). For backup, restore, snapshot, `maintenance run`, gc and `doctor`, see [Maintenance Runbook](Ops-Maintenance-Runbook). For the integrity verifier and signing model, see [Integrity and Verification](Concepts-Integrity-And-Verification). None of those are this section's job.

If you finish this section and want a typed Go API rather than the CLI, the next click is the SDK reference inside the [Run With Sidecar Index](Get-Started-Run-With-Sidecar-Index) page; it walks the same `Open` / `Get` / `Put` / `Query` shape used by every Go integration. If you want offline-first or multi-machine setups, [Run Distributed](Get-Started-Run-Distributed) is the entry point.

## Prerequisites

The pages in this section assume some baseline. The exact baseline depends on which runtime page you intend to follow.

For [Run Locally](Get-Started-Run-Locally) you need a Unix-like environment (Linux, macOS, or Windows via Git Bash), `git` on `$PATH`, `jq` for parsing JSON output, and Go 1.26 or newer if you intend to build from source (release binaries are built with Go 1.27.5). The install script needs both `git` and `go`; it fetches the repo at `LEDGERDB_REF` (default `main`) and runs `go build ./cmd/ledgerdb`. The page does not assume any prior LedgerDB knowledge.

For [Run With Sidecar Index](Get-Started-Run-With-Sidecar-Index) you need everything above plus a writable directory for the SQLite file. The sidecar uses `modernc.org/sqlite`, which is pure-Go — no system SQLite required.

For [Run Distributed](Get-Started-Run-Distributed) you need a second machine (or two clones on one machine) and a git remote both can reach. A bare repo hosted on any git server works: GitHub, Gitea, a plain `ssh://` URL into a server with a bare repo, even a shared filesystem path. The `internal/infra/gitrepo/auth.go` module reads `LEDGERDB_GIT_TOKEN`, `GITHUB_TOKEN`, or `GH_TOKEN` for HTTPS auth; when an in-process fetch, push or clone fails to authenticate or to agree on SSH algorithms, LedgerDB retries it once with the system `git`, which uses your credential helpers and SSH setup.

For [Run In Docker](Get-Started-Run-In-Docker) you need a working Docker daemon. The repository does not publish an image today, so the page presents a small canonical Dockerfile that builds the CLI into a minimal base. The page assumes basic `docker run` familiarity.

## A common thread

Across all four runtime pages the same architectural truth holds: one CLI binary, one bare git repo on disk, optional SQLite for queries, optional git remote for replication. The shape of the system does not grow when you scale it; the shape of the surrounding orchestration does. There is no clustering layer to enable, no consensus quorum to size, no server fleet to manage. That is the design promise. By the end of this section you will have seen that promise hold under four different operational pressures and you will be ready to decide which topology to commit to.

## Where this leads

The cleanest path through LedgerDB for someone learning it for the first time is to install via `curl install.sh | sh`, run `ledgerdb --help` once to confirm the CLI is on `$PATH`, follow [Run Locally](Get-Started-Run-Locally) end to end, then read the architecture overview. At that point you have committed a transaction, you have read it back, and you have read why the system is shaped the way it is. Every other section becomes a reference you consult on demand.

## See also

- [Run Locally](Get-Started-Run-Locally)
- [Run With Sidecar Index](Get-Started-Run-With-Sidecar-Index)
- [Run Distributed](Get-Started-Run-Distributed)
- [Run In Docker](Get-Started-Run-In-Docker)
