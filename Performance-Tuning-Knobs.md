# Performance: Tuning Knobs

This page is the catalog of every knob that has been observed to move LedgerDB's performance. For each: what it changes mechanically, what it costs, a reasonable starting value, and the file or CLI flag that sets it. The knobs split into four families: collection topology (layout, history mode), write-path behavior (resident process, durability, sync, sign, CAS retries), `index watch` behavior (interval, jitter, batches, fast, mode), and maintenance and schema (snapshot policy, index declarations).

The reference for repository settings is `internal/domain/config.go` and `internal/domain/manifest.go`; the reference for CLI defaults is `internal/cli/root.go`, `internal/cli/cmd_index.go` and each command's `--help`; the reference for CAS internals is `internal/infra/gitrepo/tx_store.go`. Line numbers cited below are stable enough to use as anchors but will drift as the code evolves.

## What this page covers

- Every operationally-visible performance knob in v0.3.1.
- The mechanical effect, the cost, and the recommended starting value for each.
- A short tuning order for fresh deployments.

## What this page does not cover

- Knobs that exist in code as compile-time constants but are not yet flag-surfaced (e.g., `casMaxRetries`). They are listed with the caveat that changing them requires a rebuild.
- Application-layer knobs (e.g., how many concurrent writers the calling application runs). Those live one level above LedgerDB.
- Knobs that only move correctness, not performance (e.g., `--sign-key`).

## Collection topology

### `--layout flat | sharded`

The Git tree shape for every collection's documents. Set once per repository at `ledgerdb init --layout flat|sharded` (default `sharded`) and recorded in the manifest, `db.yaml` (`internal/domain/manifest.go:11`); every collection of the repository uses it. The default lives at `internal/domain/config.go:15` (`DefaultStreamLayout = StreamLayoutSharded`).

Mechanically:

- **`flat`** stores each document's stream at `documents/<collection>/DOC_<hash>/` and its current state at `state/<collection>/DOC_<hash>/`, where `<hash>` is the SHA-256 of `<collection>/<doc-id>`. Every commit that touches the collection rewrites both collection trees, whose size scales linearly with document count.
- **`sharded`** adds two directory levels, `<aa>/<bb>/`, taken from the first two byte pairs of the same hash: `documents/<collection>/<aa>/<bb>/DOC_<hash>/`, and likewise under `state/`. Each rewritten tree is small (bounded by the fan-out per level), so per-commit tree cost stays roughly constant as the collection grows.

Cost: sharded layouts pay slightly more per write at low cardinality (13 trees to rewrite per put instead of 9) and amortize better at high cardinality (each tree stays small). Flat layouts win at small scale and degrade at large scale.

Recommended starting value: `sharded` for any repository with a collection expected to grow past 10,000 documents, `flat` only when every collection holds low-cardinality reference data. The 10k figure is empirical guidance, not a hard cutoff; what grows with collection cardinality is tree size. Each directory in Git is a tree object whose serialised size scales linearly with the number of entries (95 bytes per `DOC_<hash>` entry), and a flat collection with 50k documents materialises two tree objects of about 4.5 MiB each, one under `documents/` and one under `state/`, on every commit touching the collection even if only one document changed; sharded layouts cap each of the two prefix levels at 256 entries.

Migration: switching layouts is a one-shot rewrite. Plan it as a maintenance window — there is no online conversion: take a `ledgerdb backup`, create a new repository with `ledgerdb init --layout <other>`, and write every document into it again. `ledgerdb repair manifest --layout` only records a layout in `db.yaml`; it converts nothing.

### `--history-mode append | amend`

Whether each write extends the commit chain or replaces the head. Set once per repository at `ledgerdb init --history-mode append|amend` and recorded in the manifest, `db.yaml` (`internal/domain/manifest.go:12`). Defaults to `append` at `internal/domain/config.go:46`.

Mechanically:

- **`append`** creates a new commit with the prior head as its parent. The full lineage is preserved.
- **`amend`** replaces the head with a commit that has no parent, and each document stream keeps a single transaction (`tx/current.txpb`), so only the current state is reachable from `refs/heads/main`. Older commits become unreachable and are pruned by `maintenance run` (or `maintenance gc`) once they are past the two-week grace period.

Cost: amend mode saves storage growth (bounded by the current document set), `git log` walking time (constant rather than linear), and integrity-verify time (`ledgerdb integrity verify` checks the transaction hash chain of every document stream: in append mode that is every transaction ever written, proportional to the number of commits; in amend mode one transaction per document). The per-write hot-path cost is comparable to append. The audit trail is destroyed in amend mode — any regulated or compliance-bound workload must stay in append.

Recommended starting value: `append`. Flip to `amend` only for repositories that hold cache-like or scratchpad data, where retention is explicitly undesirable. Compliance-bound workloads must stay in append.

A second effect: in amend mode, the sidecar sync always resets and rebuilds the index when the commit it last indexed no longer exists (`ErrCommitNotFound`; see `internal/app/index/service.go:220` and `:308`, and the CLI wiring at `internal/cli/cmd_index.go:68-70`). In append mode a vanished checkpoint means the history was rewritten, so the sync fails with `commit_not_found` (exit code 4) unless the operator passes `--auto-rebuild`.

## Write-path behavior

### Resident process: the Go SDK and `serve --stdio`

Whether the application keeps LedgerDB in a long-lived process or starts one CLI process per call. A one-shot call pays for starting a process and opening the repository every time; a resident process pays once and keeps the repository handle, the open pack files and decoded objects between operations. Go services keep one `ledgerdbsdk.Client` for their lifetime; other languages run `ledgerdb serve --stdio`, which reads one JSON request per line (`{"id", "args"}`) and answers with what a CLI process run with the same arguments would print. The TypeScript SDK uses `serve` automatically.

Mechanically: `serve` runs requests sequentially, in-process. `--index-db <path>` keeps the SQLite sidecar at `main` after every write (an in-process `index sync --mode state --fetch=false --fast`). `--auto-maintenance` (default `true`) runs an incremental `maintenance run` between requests once no request has arrived for `--maintenance-idle` (default `30s`) and at least `--maintenance-loose-threshold` objects (default `5000`) were written since the last maintenance.

Cost: the v0.3.0 `CHANGELOG.md` entry measured a `doc get` through `serve` at 0.3 ms (p50) on the one-year scale workload, against about 10 ms for a one-shot CLI call.

Recommended starting value: keep the application resident wherever it calls LedgerDB more than occasionally; add `--index-db` when it also reads the sidecar.

### `--durability full | ordered | relaxed` (or `LEDGERDB_DURABILITY`)

How a write reaches stable storage. Persistent root-command flag, default `full` for the CLI and `serve`. Declared at `internal/cli/root.go:77`; default sourced from `LEDGERDB_DURABILITY` (`internal/cli/root.go:39`). The Go SDK defaults to `ordered` (`ledgerdbsdk.DefaultDurability`); set `Config.Durability` to `ledgerdbsdk.DurabilityFull` where every acknowledged write must survive a power loss. Any other value is a validation error (exit code 2).

Mechanically: every level moves the ref with git's lock-file protocol, so the ref update is always atomic. `full` writes out the write's pack and the new ref value, orders them with one write barrier before the ref moves, and flushes the device once (`F_FULLFSYNC` on macOS) before acknowledging: 4 writeouts, one barrier and one device flush per write. `ordered` keeps the writeouts and the barrier and skips the device flush: a crash never corrupts the repository, but the last writes before a power loss may be lost. `relaxed` keeps only the atomic ref update and leaves new objects in the OS cache.

Cost: the device flush is what surviving a power loss costs, 5-9 ms per write on Apple SSDs according to the v0.3.0 `CHANGELOG.md` entry, which measured a put in a long-lived Go process at 3.5 ms with `ordered` and 12.5 ms with `full` (macOS, one-month repository).

Recommended starting value: `full` wherever an acknowledged write must survive a power loss; `ordered` for services that can lose their last writes in a power loss but must never corrupt the repository; `relaxed` only for bulk imports that can be replayed.

### `--sync` (or `LEDGERDB_AUTO_SYNC`)

Whether each write auto-fetches before and auto-syncs after. Persistent root-command flag, default `true`. Declared at `internal/cli/root.go:76`; default sourced from `LEDGERDB_AUTO_SYNC` (`internal/cli/root.go:38`).

Mechanically: with `--sync=true`, every write command (`doc put`, `patch`, `delete`, `revert`, `collection apply`, `migrate apply`, `maintenance snapshot`) first runs a safe fetch (it updates `refs/remotes/origin/main` and fast-forwards local `main` only when no local commit can be lost), and after the write runs the `ledgerdb sync` integration: a push or, when origin moved in the meantime, a replay of the local commits on top of origin's main and a push. A conflict exits with code 4 and keeps the write, preserved under `refs/ledgerdb/conflicts/<timestamp>`. A repository without an origin skips both steps. With `--sync=false`, writes are local-only — the operator runs `ledgerdb sync` when ready.

Cost: each round-trip is single-digit to tens of milliseconds against a local-network remote, hundreds of milliseconds across the public internet. Disabling collapses the write hot path to the local Git work measured by `bench/writes_test.go`.

Recommended starting value: `true` for interactive workstations and most production replicas. `false` for batch ingestion pipelines that write many documents per second and sync periodically (every N writes or every N seconds). The pattern is application-aware.

### `--sign` / `--sign-key` (or `LEDGERDB_GIT_SIGN` / `LEDGERDB_GIT_SIGN_KEY`)

Whether to sign each commit, and with which key. Persistent root-command flags. Declared at `internal/cli/root.go:74-75`; defaults sourced from `LEDGERDB_GIT_SIGN` (false) and `LEDGERDB_GIT_SIGN_KEY` (`internal/cli/root.go:36-37`). Providing a `--sign-key` implicitly enables signing (`internal/cli/root.go:50-52`).

Mechanically: each commit is created by `git commit-tree -S`, one process per attempt, which goes through the configured Git signing backend (SSH, GPG, or HSM-backed) before the CAS attempt on `refs/heads/main`. A lost compare-and-swap signs again on the next attempt, and a `ledgerdb sync` that replays local commits on top of a moved origin signs every replayed commit again.

Cost, as published in the tuning guide that shipped with v0.2.5 ("measured on a 2024-class laptop"). No benchmark in the repository reproduces these figures; treat them as orders of magnitude and measure your own signer:

| Mode             | Per-commit overhead | Notes                                 |
|------------------|---------------------|---------------------------------------|
| No signing       | ~0 ms               | CI scratch, ephemeral envs            |
| SSH signing      | 30 – 60 ms          | `gpg.format = ssh`, hardware-backed   |
| GPG signing      | 50 – 100 ms         | `gpg.format = openpgp`                |
| YubiKey / HSM    | 100 – 400 ms        | Network round-trip to the device      |

Signing serializes through the signing device, so concurrent writers contend on the signer too. A 100ms signing budget caps single-writer throughput at roughly 10 commits/sec before any I/O. HSM-backed keys serialise through the device; use a dedicated signing identity per writer or fall back to SSH signing with a process-local key for high-throughput paths. Fetch and push do not check signatures, and LedgerDB does not either; checking them is up to whoever audits the history (`git verify-commit`, `git log --show-signature`).

Recommended starting value: SSH signing (`git config gpg.format ssh`) for production. Disable signing only for ephemeral/test repositories. Mixing signed and unsigned commits on the same ref defeats the audit guarantee. Cache the GPG agent: the same guide reports that a cold `gpg-agent` start adds ~200 ms to the first commit in a session.

### CAS retry budget (compile-time)

`internal/infra/gitrepo/tx_store.go:31-32`:

```go
casMaxRetries  = 5
casBackoffBase = 25 * time.Millisecond
```

Mechanically: every write ends with a compare-and-swap on `refs/heads/main`. Only separate processes race there: the writes of one process are serialized on its repository handle first. On conflict, the loop sleeps a jittered exponential backoff (`jitteredBackoff` at `tx_store.go:462-468`, a random delay below 25 ms × 2^k before retry k) and retries; `casMaxRetries` is the number of attempts. After the fifth lost attempt, the loser surfaces `domain.ErrHeadChanged` to the caller, which the CLI reports as exit code 4 with `retryable: true`. A write that waits more than 30 s for maintenance, which holds the repository lock exclusively, fails the same way with "repository is busy".

Cost: a write sleeps before each retry and not after the last attempt, so the worst-case cumulative wait at the default settings is just under 25 + 50 + 100 + 200 = 375 ms; the average is roughly half of that. Raising the retry count to 10 with the same base adds five sleeps of up to 400 ms, 800 ms, 1.6 s, 3.2 s and 6.4 s, for a worst-case wait of about 12.8 seconds.

Recommended starting value: leave the defaults until writes keep failing with exit code 4 and `retryable: true`. (`index watch` exports a `ledgerdb_cas_retries_observed_total` counter, see [Observability Metrics](Observability-Metrics), but writers do not report to the watcher and nothing increments it in v0.3.1, so it stays at zero.) At that point, three mitigations beat raising the retry count:

- **Keep large collections sharded** (see `--layout` above). The compare-and-swap is on the whole ref, whatever paths a write touches, but every attempt rebuilds its trees on top of the new `main`; small trees keep each attempt short, and with it the window in which another process can win.
- **Send writes through one writer process** (a Go SDK client or `serve --stdio`): its writes are serialized on the repository handle and never retry the compare-and-swap. Each write is still its own commit; LedgerDB has no multi-document commit.
- **Route writes for the same document ID to a single writer instance** to serialize at the application layer rather than the storage layer.

A retry count of `10` with base delay `25 ms` caps total wait at about 12.8 s and absorbs realistic ingestion bursts; lower it (e.g. to `2`) when contention indicates a real correctness problem and the caller wants fast failure to dedupe at the application layer. Changing the constants requires a rebuild. The recommendation is not to.

## `index watch` behavior

The flags on `ledgerdb index watch` are declared in `internal/cli/cmd_index.go`: the ones it shares with `index sync` (`--db`, `--fetch`, `--batch-commits`, `--batch-docs`, `--fast`, `--mode`, `--auto-rebuild`) at lines 45-53, the watch-only ones at lines 270-279.

### `--interval` (default `5s`)

Polling interval between sync passes. Mechanically: after each sync pass, the watcher sleeps `--interval` (plus optional `--jitter`) before the next pass. A shorter interval means lower replication lag and more CPU; a longer interval means higher lag and less CPU. After a failed pass the watcher keeps running and retries with exponential backoff, starting at `--interval` and capped at one minute.

Cost: at `--interval 5s` the watcher does one pass per 5 seconds regardless of whether the upstream has new commits. Each pass costs at least one fetch if `--fetch=true` (the default), which is bounded by the remote's latency and the size of the delta. Without new commits the rest of a state-mode pass is cheap: it reads the head commit and finds the state tree unchanged.

Recommended starting values:

- Interactive / dev: 250ms - 1s. Keeps the UI responsive.
- Production replica: 1 - 5s. Trades a few seconds of replication lag for materially lower CPU and fewer fetches on quiet repos.
- High-fanout fleet: 5 - 30s with `--jitter` set to at least 25% of the interval. Prevents synchronised polling spikes on the upstream when a commit lands.

### `--jitter` (default `0`)

Random offset added to each interval. Mechanically: each pass sleeps `interval + uniform(0, jitter)`. Spreads polling across the fleet so multiple watchers do not synchronize their fetches and create periodic spikes on the upstream.

Recommended starting value: at least 10% of `--interval` when running more than two watchers against a shared upstream. Zero is fine for a single watcher.

### `--batch-commits` (default `1`)

Commits per SQLite transaction during a history-mode sync; state mode, the default, ignores it and batches by `--batch-docs`. Mechanically: the watcher coalesces up to `--batch-commits` consecutive commits into one SQLite transaction, then commits. Larger batches amortize the per-transaction SQLite fsync across more applied records; smaller batches make crash recovery cheaper (only one batch of work is at risk).

Recommended starting values, in history mode:

- Steady-state replicas with tight replication-lag SLOs: `1` (the default). Every commit is durable in the sidecar before the next one is read.
- Busy replicas where occasional re-replay on crash is acceptable: `64` - `256`.
- Cold-start catch-up: `1024+`. Drop back once caught up.

### `--batch-docs` (default `2000`)

Documents per SQLite transaction during a state-mode sync (`internal/cli/cmd_index.go:49`; the default is `DefaultStateBatchSize` in `internal/app/index/types.go:42`). Mechanically: the state diff is applied in batches that close at `--batch-docs` documents or at 32 MiB of transaction bytes, whichever comes first, one SQLite transaction each, so neither memory nor the size of a transaction grows with the size of the state. The recorded sync position moves only with the last batch; after a crash between batches, the next sync re-diffs from the previous position and re-applies the (idempotent) upserts.

Recommended starting value: the default, which keeps each transaction short for typical documents while the byte cap bounds memory when documents are large.

### `--fast` (default `false`)

Relax SQLite durability. Mechanically: opens the sidecar with `sqliteindex.OpenOptions{Fast: true}` (`internal/cli/cmd_index.go:78`), which sets `synchronous=NORMAL`, `temp_store=MEMORY` and a page cache of about 20 MB instead of `synchronous=FULL` (`internal/infra/sqliteindex/store.go:116-120`). Both settings keep SQLite in WAL mode, so the sidecar never corrupts and a process crash loses nothing committed. A power loss or OS crash can roll back the last committed transactions, together with the recorded sync position, and the next sync re-applies them.

Recommended starting value: `true` wherever losing the last syncs on a power loss is acceptable, which is most sidecars, since the next sync re-applies them; `serve --index-db` and the Go SDK's `DefaultConfig` use it. Keep `false` where readers must never see the sidecar step back after a power loss.

### `--mode state | history` (default `state`)

Source-of-truth strategy. Mechanically:

- **`state`** consults the materialized state tree at the head commit and applies the diff between the recorded state tree and the head's state tree. O(documents changed), never more than O(documents).
- **`history`** walks the commit chain since the last recorded commit and applies each transaction. O(commits since last apply).

The watcher falls back from `state` to `history` automatically when the head commit has no `state/` tree (`internal/app/index/service.go:92-102`).

Recommended starting value: `state`, for steady-state replicas and cold starts alike: a far-behind or new sidecar costs at most one upsert per current document in state mode, while history mode applies every transaction since the last sync. Use `history` when every transaction must be applied in order (the audit log then records each historical transaction, not only the net change).

### `--metrics-addr`, `--metrics-allow-public`, `--audit-log`, `--audit-flush-interval`

Observability flags rather than performance flags. Documented on the [Observability Metrics](Observability-Metrics) and [Observability Audit Log](Observability-Audit-Log) pages.

## Snapshot policy

`ledgerdb maintenance snapshot` appends a MERGE snapshot, the whole current document, to every document stream whose read would replay more than `--threshold` transactions (default `50`) after its newest snapshot. Each snapshot is an ordinary write: one transaction in one commit, chained to the previous head of the stream in append mode. Nothing is detached or deleted. `--dry-run` reports the candidates without writing, and `--max` caps how many snapshots one run creates (`0`, the default, means no cap).

Why snapshots matter: a read that rebuilds a document from its stream — a `doc get` or a patch when the document has no usable `state/` snapshot — starts at the newest snapshot and replays the patches after it, so its cost is proportional to the distance to that snapshot, not to the length of the history. The v0.3.0 `CHANGELOG.md` entry reports that such a fallback read, on a document with 1,000 patches and a snapshot, went from 47 ms to 1 ms once reads started at the newest snapshot. Ordinary reads do not depend on snapshots: every put and patch already writes the whole document to `state/`. Neither does the sidecar: a state-mode sync reads `state/`, and a history-mode sync applies commits, to which a snapshot only adds one.

A common policy:

- Run it on a schedule with the default `--threshold 50`, so that no fallback read replays more than about 50 transactions. A later run skips the streams it already snapshotted until enough new transactions accumulate, because it counts only the transactions after the newest snapshot.
- On a large repository, run `--dry-run` first to see how many snapshots a run would write, and use `--max` to spread them over several runs.
- Skip it in amend mode: there every stream holds a single self-contained transaction, so nothing ever crosses the threshold.

What snapshots cost: the run lists every document stream and loads the chain of each one since its newest snapshot, then makes one ordinary write per snapshot it creates (one commit and one pack each, at the configured durability). Those writes take the shared repository lock and the compare-and-swap like any other write, so they interleave with other writers instead of pausing them; readers are unaffected. A snapshot is refused for a stream whose head moved after it was read. With `--sync` on (the default) and an origin configured, the run also fetches once before it starts and syncs once after it ends.

Interaction with append mode: snapshots keep the audit guarantee. A snapshot's parent hash is the previous head of its stream, so the chain stays intact and verifiable, and every intermediate version stays reachable. Dropping old history is a separate design that is proposed but not implemented ([ADR: History Compaction](ADR-History-Compaction)); `maintenance snapshot` does not do it.

## Schema-level indexes

Declared with `ledgerdb collection apply <name> --indexes ...` (see `internal/domain/index.go`). Each declared index materializes in the SQLite sidecar as an expression index over `json_extract(payload, ...)`, via `EnsureIndexes` (`internal/app/index/ports.go:52`), the first time a sync touches the collection.

Mechanically: every applied PUT/PATCH for an indexed collection updates each declared index. More indexes means more SQLite work per applied transaction in the sync, and faster query-time access for queries that use the indexed fields. A `unique` spec is not enforced: the sync records duplicates in `ledger_index_violations`, refreshing them for the documents each SQLite transaction touches and rescanning the spec once per sync, which is extra apply-time work.

Cost: linear in the number of declared indexes per applied tx. A collection with five declared indexes pays five times the per-tx index-update cost of a collection with one index, in the sync. Query-side savings vary by query shape.

Recommended starting value: declare an index when the queries against the field are frequent enough that per-query savings exceed per-write cost. Composite indexes (multiple fields) and unique-modifier indexes are supported as of commit `cdc4a85` ("feat(collection): support composite indexes with unique modifier (#120)").

## A short tuning order

For an operator tuning a fresh deployment:

1. Pick `--layout` at `ledgerdb init`, once for the whole repository, based on the largest collection's expected cardinality. `sharded` (the default) is the safe choice for anything past 10k documents.
2. Pick `--history-mode` at `ledgerdb init` based on retention requirements. `append` for compliance, `amend` for caches.
3. Keep the application resident: a Go SDK client, or `serve --stdio` (with `--index-db` if it reads the sidecar).
4. Pick `--durability` for the writer: `full` where every acknowledged write must survive a power loss, `ordered` where losing the last writes is acceptable, `relaxed` for replayable bulk imports.
5. Pick `--sync` for the writer process based on ingestion shape. `true` for interactive, `false` for batched.
6. Configure signing (`--sign-key`) per the security posture. SSH for most production.
7. Leave CAS retry constants at defaults until writes keep failing with exit code 4 and `retryable: true`.
8. For each replica running `index watch`:
   - `--interval 1-5s` for production, `--jitter` 10-25% of interval if fleet > 2.
   - `--mode state` (the default) for steady state and cold starts alike, with the default `--batch-docs`.
   - `--fast` unless readers must never see the sidecar step back after a power loss.
   - In history mode only: `--batch-commits 1` for tight SLOs, higher for throughput.
9. Declare indexes per collection only for fields the application actually filters or aggregates on.
10. Run `maintenance run` daily (or let `serve` run it when idle) and watch `ledgerdb doctor`, whose `loose_objects` and `packs` checks warn at 5,000 loose objects and 64 packs; run `maintenance snapshot` where documents collect long patch chains (see the Snapshot policy section above, [Ops: Maintenance Runbook](Ops-Maintenance-Runbook) and [Alerts](Ops-Alerts)).

## See also

- [Performance Overview](Performance-Overview)
- [Performance Write Throughput](Performance-Write-Throughput)
- [Performance Read And Query](Performance-Read-And-Query)
- [Performance Bench Harness](Performance-Bench-Harness)
- [Observability Metrics](Observability-Metrics)
- [Observability Audit Log](Observability-Audit-Log)
- `internal/domain/config.go` — layout and history-mode constants.
- `internal/domain/manifest.go` — the per-repo manifest (`db.yaml`) that persists the layout and history mode.
- `internal/cli/root.go` — persistent flag and env-var wiring.
- `internal/cli/cmd_index.go` — `index sync` and `index watch` flag wiring (lines 45-53 and 270-279).
- `internal/infra/gitrepo/tx_store.go` — CAS retry constants (lines 31-32).
- `internal/infra/sqliteindex/store.go` — the SQLite settings behind `--fast`.
- [Ops: Maintenance Runbook](Ops-Maintenance-Runbook) — the maintenance schedule and the doctor thresholds.
- [Alerts](Ops-Alerts) — the Prometheus rules that fire on the metrics referenced throughout this page.
