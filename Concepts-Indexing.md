# Indexing

A LedgerDB repository on its own can answer "give me document X by ID" cheaply. It cannot answer "give me all documents where `org_id = 42` and `status = active`" without scanning every document in the collection. The SQLite sidecar exists to close that gap. It is an external file maintained by `ledgerdb index sync` (one-shot), `ledgerdb index watch` (continuous), `ledgerdb serve --stdio --index-db <path>` (write-through: the sidecar is synced after every request that moves `main`) or the Go SDK (`SyncIndex`, `StartIndexWatch`). It mirrors the current document state of each collection into a SQL table, declares the indexes the collection's `indexes.json` requested, and lets ad-hoc queries run against ordinary SQL.

The sidecar is not the source of truth. The git repository is. The SQLite is a derived projection, rebuildable from scratch at any time. This page explains how the projection is built, what shape it takes on disk, what the two sync modes (state and history) do differently, and how the watch loop interacts with declared indexes, the audit log, and the optional Prometheus endpoint.

## What this page covers

The SQLite sidecar (`internal/infra/sqliteindex/store.go`), the sync service (`internal/app/index/service.go`), the `watch` command and its loop (`internal/app/index/watch.go`) including the observer hooks for metrics and audit, and the declared-index pipeline that turns `indexes.json` entries into `CREATE INDEX` statements and unique-key violation records. It does not cover the on-disk layout of the source data — that is [Storage Layout](Concepts-Storage-Layout) — nor the transaction format that is being decoded — that is [Transactions and TxV3](Concepts-Transactions-And-TxV3).

## What it does not cover

The SQL query surface itself — column names, the `ledgerdb query` CLI command, and the SDK's Go-side query helpers — belongs to the SDK and CLI reference. This page is the conceptual map from "the ledger" to "a queryable database".

## The SQLite schema

When a sidecar is opened, `initSchema` (`internal/infra/sqliteindex/store.go:241-250`) reads the schema version recorded in `ledger_index_meta`; when it is missing or older, `migrateSchema` (`store.go:272-352`) creates the bootstrap tables in one transaction:

```sql
CREATE TABLE IF NOT EXISTS ledger_index_state (
    id              INTEGER PRIMARY KEY CHECK (id = 1),
    last_commit     TEXT NOT NULL DEFAULT '',
    last_state_tree TEXT NOT NULL DEFAULT ''
);

CREATE TABLE IF NOT EXISTS collection_registry (
    collection TEXT PRIMARY KEY,
    table_name TEXT NOT NULL UNIQUE
);

CREATE TABLE IF NOT EXISTS ledger_index_meta (
    key   TEXT PRIMARY KEY,
    value TEXT NOT NULL
) WITHOUT ROWID;

CREATE TABLE IF NOT EXISTS ledger_index_violations (
    collection   TEXT NOT NULL,
    index_name   TEXT NOT NULL,
    key_json     TEXT NOT NULL,
    doc_ids_json TEXT NOT NULL,
    detected_at  INTEGER NOT NULL,
    PRIMARY KEY (collection, index_name, key_json)
) WITHOUT ROWID;
```

`ledger_index_meta` records `schema_version` (currently 2). A binary that finds a newer version refuses to open the sidecar (`ErrSchemaTooNew`) instead of misreading it. `ledger_index_violations` is described under "Declared indexes" below.

`ledger_index_state` is a single-row table tracking the last commit hash and last state-tree hash the indexer applied. The sync service reads it (`Store.GetState` at `store.go:147-158`) to know where to resume from, and writes it back in the same SQLite transaction as the changes it records (`SetState` at `store.go:873-883`): with every commit batch in history mode, and with the last batch of a state-mode sync. The state-tree hash is used by the state-mode sync to detect a no-op pull (`StateTxsSince` at `internal/infra/gitrepo/index_source.go:114-116`).

`collection_registry` maps a logical collection name to its physical SQL table name. The table name is `collection_<name>` (`TableNameForCollection` at `store.go:928-930`). When a transaction for a new collection arrives, the indexer calls `EnsureCollection` (`store.go:774-795`), which creates the per-collection table on demand:

```sql
CREATE TABLE IF NOT EXISTS "collection_users" (
    doc_id         TEXT PRIMARY KEY,
    payload        BLOB,
    tx_hash        TEXT NOT NULL,
    tx_id          TEXT NOT NULL,
    op             TEXT NOT NULL,
    schema_version TEXT,
    updated_at     INTEGER NOT NULL,
    deleted        INTEGER NOT NULL CHECK (deleted IN (0, 1))
);
```

Each row in the collection table is one document's current state. The `payload` column holds the canonical JSON bytes; SQLite's JSON1 extension can index into them via `json_extract(payload, '$.field')`. `doc_id` is the primary key, so upserts (`UpsertDoc` at `store.go:831-871`) use SQLite's `ON CONFLICT(doc_id) DO UPDATE SET ...` pattern to replace in place. Deletes set `deleted = 1` rather than removing the row, preserving the tombstone for consumers that want to see tombstones. Nothing filters tombstones for you: the SDK's `Query` runs your SQL as written and `GetIndexed` returns the row with `Deleted` set, so a query for live documents adds `deleted = 0`.

## Declared indexes

The `EnsureIndexes` method (`store.go:500-521`) is what turns `collections/<name>/indexes.json` into actual SQL indexes. The `IndexSpecReader` (`ReadCollectionIndexes` at `internal/infra/gitrepo/collection.go:55-68`) loads the JSON from the repository directory, the index service calls `EnsureIndexes` per collection at sync time (`collectionIndexes` at `internal/app/index/service.go:523-545`), and the SQLite store builds one statement per spec (`buildIndexStatement` at `store.go:544-557`):

```go
return fmt.Sprintf("CREATE INDEX %s ON %s (%s)",
    QuoteIdent(indexNameForCollection(tableName, spec.Name)),
    QuoteIdent(tableName),
    strings.Join(exprs, ", "),
), nil
```

For a single-field spec `{"name": "email", "fields": ["email"]}` against the users collection, the result is:

```sql
CREATE INDEX "idx_collection_users_email"
ON "collection_users" (json_extract(payload, '$.email'));
```

A composite unique spec `{"name": "org_email", "fields": ["org_id", "email"], "unique": true}` also becomes a plain index; the `unique` flag never reaches SQLite:

```sql
CREATE INDEX "idx_collection_users_org_email"
ON "collection_users" (json_extract(payload, '$.org_id'), json_extract(payload, '$.email'));
```

The store compares the `CREATE` statement SQLite keeps for an existing index with the one it would run, and drops and recreates an index whose definition changed (`ensureIndex` at `store.go:527-542`), so editing the fields in `indexes.json` takes effect at the next sync. `indexes.json` lives in the repository directory beside the git data, not in git history, so a replica only builds the indexes of collections applied on it.

The composite and unique forms were added in commit `cdc4a85` (`feat(collection): support composite indexes with unique modifier`). Unique specs do not block the indexer. Before 0.3.0 they became `UNIQUE` indexes, and one duplicate made every sync fail until the data was fixed in the ledger; opening such a sidecar recreates those indexes as plain ones. Duplicates are recorded instead, one row per colliding key in `ledger_index_violations`: `index_name` is the spec name, `key_json` the JSON array of the key's values, `doc_ids_json` the sorted JSON array of the colliding documents, and `detected_at` the time, in Unix nanoseconds, when the key was first seen colliding. Keys follow SQL `UNIQUE` semantics: deleted rows and keys with a missing (NULL) component never collide. Each sync re-scans the unique keys of every collection it touches once, keeps the table exact for the documents each SQLite transaction writes, and removes entries whose collision is resolved. The sync result reports the count as `unique_violations` (`index sync --json`), and `index watch --metrics-addr` exports it as `ledgerdb_index_unique_violations`. Uniqueness is not enforced at write time: the ledger accepts the duplicate, and fixing it is a write like any other.

Indexes are materialised lazily — `EnsureIndexes` runs once per collection per sync invocation, when the indexer first sees a transaction for that collection (`collectionIndexes`, called from `SyncService.applyTxs` at `internal/app/index/service.go:396-415`). On a fresh database where the schema has never been applied, no indexes exist; the first sync that processes a tx for that collection creates them. On a sidecar that is being reset via `Store.Reset` (`store.go:178-230`), all collection tables are dropped, the registry and `ledger_index_violations` are cleared, and the next sync recreates both tables and indexes.

## State mode vs history mode

There are two ways the indexer can build the projection. The mode is controlled by `--mode` on the CLI (`internal/cli/cmd_index.go:52`) and defaults to `state` since the state tree was introduced. When `main`'s tree has no `state/` subtree at all (`ErrStateUnavailable`), state mode falls back to history mode before it applies anything.

**State mode** reads the materialised `state/` subtree directly. The source `Store.StateTxsSince` (`internal/infra/gitrepo/index_source.go:101-136`) pins the head commit and its state tree, and compares the state-tree hash to the last-recorded one. If they match, the indexer returns early — no transactions were applied. If they differ, it walks the two state trees (`changedTxWalker` in `internal/infra/gitrepo/state_walk.go`), skipping unchanged subtrees by hash, and emits one `CommitTx` per added or modified tx file. The walk is streamed in batches of at most `--batch-docs` documents (default 2,000) or 32 MiB of transaction bytes, each applied in its own SQLite transaction, so neither memory nor the size of a transaction grows with the size of the state. `ledger_index_state` only moves with the last batch: after a crash between batches, the next sync diffs again from the previous state and re-applies the (idempotent) upserts. A document delete writes a `DELETE` transaction to the document's `state/` entry, so the walk sees a modified entry and the indexer marks the row `deleted = 1`; entries that disappear from the state tree are not visited.

State mode is fast because it reads exactly the current state — no history replay, no patch application, no chain walking. A clone that re-indexes from scratch processes one tx per document, not one per historical revision.

**History mode** reads the commit graph. `Store.ListCommitHashes` (`internal/infra/gitrepo/index_source.go:31-82`) returns every commit since the last-applied one. For each commit, `Store.CommitTxs` (`internal/infra/gitrepo/index_source.go:84-86`, calling `commitTxsForRoot` with the documents root) diffs the commit's tree against its parent and returns the added or modified tx files under `documents/`. The indexer decodes each, sorts by `(timestamp, tx_id)` (`SyncService.decodeTxs` at `internal/app/index/service.go:373-394`), and applies them, `--batch-commits` commits per SQLite transaction.

History mode is necessary when you want every transaction to flow through the observer pipeline — for audit logging, for downstream replay, for migrations that operate at the transaction level. The performance cost is roughly N times state mode when N is the average history length per document.

Both modes share the same `applyTxs` loop (`internal/app/index/service.go:396-415`) and the same `UpsertDoc` write path. The difference is purely in what transactions get fed in. State mode produces a sparser stream (only the latest state per changed doc since last sync); history mode produces every transaction since last sync.

## The watch loop

`ledgerdb index watch` (`internal/cli/cmd_index.go:154-301`) is a foreground process that loops: sync, sleep, sync, sleep, until it is stopped. The loop is `WatchLoop.Run` (`internal/app/index/watch.go:56-99`):

```go
for {
    result, err := w.Sync(ctx)
    if ctx.Err() != nil { return nil } // SIGINT/SIGTERM: clean exit
    if err != nil {
        if w.Once { return err }
        consecutive++
        if w.ExitAfterErrors > 0 && consecutive >= w.ExitAfterErrors {
            return fmt.Errorf("%w after %d consecutive errors: %w", ErrWatchGaveUp, consecutive, err)
        }
        delay := w.backoff(consecutive) + w.jitter()
        w.OnError(WatchFailure{Err: err, ConsecutiveErrors: consecutive, RetryIn: delay})
        if !w.wait(ctx, delay) { return nil }
        continue
    }
    consecutive = 0
    if err := w.OnResult(result); err != nil { return err }
    if w.Once { return nil }
    if !w.wait(ctx, w.Interval+w.jitter()) { return nil }
}
```

A failed sync does not stop the watcher. The error is written to stderr (also with `--quiet`, and as a JSON `index_sync_error` event with `--json`) and counted in the metrics, and the sync is retried with exponential backoff that starts at `--interval` and doubles up to one minute. `--exit-after-errors N` stops the watcher after N consecutive failures so a supervisor can restart it; the default, 0, retries forever. SIGINT and SIGTERM cancel the current sync, which finishes or rolls back its SQLite transaction, flush the audit log, and exit with code 0.

The default interval is 5 seconds. The `--jitter` flag spreads the wake-up time of multiple watchers so they do not all hit the same remote at the same wall-clock tick.

The `--fetch` flag (default true) makes each iteration's `Sync` call fetch `origin` before walking the new commits. The fetch updates `refs/remotes/origin/main` and fast-forwards local `main` only when local `main` has nothing unpublished (see [Replication](Concepts-Replication)); the sidecar always indexes local `main`. This is what makes the sidecar of a read replica follow a remote primary writer; without it, the watch only sees local commits.

The `--batch-commits` flag (default 1) groups multiple commits into one SQLite transaction in history mode. For high-volume history-mode replays, raising this to 10 or 100 reduces per-commit `BEGIN`/`COMMIT` overhead, at the cost of larger memory footprint and longer rollback windows on error. State mode batches by documents instead, with `--batch-docs` (default 2,000).

Every connection to the sidecar is opened with the same settings (`dataSourceName` at `store.go:103-131`): WAL journal mode, so readers keep reading while a sync writes and a sync can commit while readers hold a snapshot; a `busy_timeout` of 5 seconds, so a sync waits behind another writer or a checkpoint instead of failing with `SQLITE_BUSY`; transactions that take the write lock at `BEGIN`; a 64 MiB journal size limit; and `synchronous=FULL`. The `--fast` flag replaces `synchronous=FULL` with `synchronous=NORMAL` and adds `temp_store=MEMORY` and `cache_size=-20000` (about 20 MB of cache), which speeds up bulk indexing. In WAL mode `NORMAL` cannot corrupt the database, but a power loss may lose the last committed transactions; the next sync re-applies them from the repository. A `--db` path that contains `?` is rejected, because the driver would silently open a different file.

## Metrics and audit

The watch command has two opt-in observability surfaces, both wired through the `Observer` interface (`internal/app/index/ports.go:91-100`):

```go
type Observer interface {
    OnTxApplied(event TxEvent)
    OnSyncError(collection, reason string)
    OnSyncDuration(seconds float64)
    OnSyncSuccess(result SyncResult)
}
```

`OnTxApplied` fires only after the SQLite transaction that applied the transaction committed, so neither the metrics nor the audit log count rolled-back work.

`--metrics-addr host:port` enables a Prometheus `/metrics` endpoint (`auto` means `127.0.0.1:9090`; the default, empty, disables it). The implementation in `internal/app/index/metrics.go` builds a private `prometheus.Registry` — not the global default — so it does not collide with other Prometheus collectors that might be embedded in the same binary. The collectors exported are:

- `ledgerdb_tx_applied_total{collection}` — counter
- `ledgerdb_sync_errors_total{collection,reason}` — counter, with `reason` drawn from `classifyErr` (`internal/app/index/service.go:106-127`): `canceled`, `commit_not_found`, `fetch_unavailable`, `missing_document`, `patch_unsupported`, `state_unavailable`, `merge_unsupported`, `other` (sync-level errors carry `collection="_"`)
- `ledgerdb_replication_lag_seconds` — gauge computed at scrape time: seconds since the index last caught up with the head it observed (the end of the last successful sync, or process start before the first). It keeps growing while syncs fail.
- `ledgerdb_index_last_success_timestamp_seconds` — gauge, Unix time of the last successful sync (0 until the first)
- `ledgerdb_index_unique_violations` — gauge, the keys recorded in `ledger_index_violations` after the last successful sync
- `ledgerdb_index_sync_duration_seconds` — histogram with buckets from 5 ms to 600 s, observed when every Sync call returns, successful or not (`SyncService.Sync` at `internal/app/index/service.go:52-64`)
- `ledgerdb_cas_retries_observed_total` — counter, deprecated: always 0, and removed in v0.5.0 (`index watch` writes nothing, so it has no CAS retries to observe)

The endpoint refuses to bind to non-loopback addresses unless `--metrics-allow-public` is set (`assertLoopback` at `metrics.go:215-227`). The default posture matches the rest of LedgerDB: loopback-only by default.

`--audit-log <path>` enables a JSON Lines append-only file (or stdout when `path == "-"`). Implementation at `internal/app/index/audit.go`. Every applied transaction emits one record once its SQLite transaction commits:

```json
{"ts":"2026-06-10T12:34:56.789Z","tx_id":"01H...","collection":"users","doc_id":"alice","op":"patch","actor":"index-watch"}
```

The `actor` field is always `index-watch` — the audit log is tied to this command, not the originating writer (which the indexer cannot determine from the tx). A background goroutine flushes the buffered writer on a tick (default 1 second; configurable via `--audit-flush-interval`). The audit logger only fills in `OnTxApplied`; the other observer hooks are deliberate no-ops so the audit file remains a record of *what was applied*, not *how the sync went*.

When both `--metrics-addr` and `--audit-log` are set, the CLI combines them with `NewCombinedObserver` (`internal/app/index/audit.go:185-199`), which fans out callbacks to both. The combine is safe because all observers are required to be non-blocking — they run on the sync loop's goroutine, so a slow observer would delay the next sync.

## Sync, fetch, and reset

The error that signals "we lost track of where we are" is `ErrCommitNotFound`: the recorded `last_commit` no longer exists in the git log — typically because the history was rewritten (amend mode does that on every write; in append mode it takes a force-push or a manual rewrite). In state mode a vanished state-tree object is not an error by itself: the sync falls back to the state tree of the recorded commit and fails only when that commit is gone too. `ErrStateUnavailable` means something else — `main`'s tree has no `state/` subtree — and makes state mode fall back to history mode.

The `AllowReset` sync option (`SyncOptions` in `internal/app/index/types.go:119-127`) tells the sync service to handle `ErrCommitNotFound` by wiping the SQLite tables and re-indexing from scratch (`SyncService.syncHistory` at `internal/app/index/service.go:211-231`, `syncState` at `internal/app/index/service.go:299-316`). The CLI sets it automatically when the repository's history mode is `amend` (`internal/cli/cmd_index.go:71`), because amend repositories rewrite history routinely. Append repositories only see this after operator intervention, so there it takes `--auto-rebuild`; the default (no reset) is the safer choice — surface the error (exit code 4) and let the operator decide.

## What the sidecar is and is not

It is **a derived materialisation** of the latest committed state of every document, plus the declared indexes. It is a SQL queryable surface for analytics, joins, and ad-hoc reads. It is the natural place to hang full-text search, aggregations, or any computation that does not fit in the per-document model.

It is **not** the source of truth. Anything that depends on the sidecar's contents being authoritative is structurally wrong — the sidecar can be deleted, regenerated, or arbitrarily desynchronised, and the git repository is still the canonical record. `ledgerdb doctor --db <path>` reports how many commits the sidecar is behind `main`. It is also **not replicated by git**. Two replicas of the same LedgerDB repo each maintain their own sidecar; the sidecars converge by each running watch against the same upstream, not by syncing to each other.

## See also

- [Storage Layout](Concepts-Storage-Layout) for the source `state/` and `documents/` trees
- [Transactions and TxV3](Concepts-Transactions-And-TxV3) for the blob format being decoded
- [Documents and Collections](Concepts-Documents-And-Collections) for how `indexes.json` is declared
- [Replication](Concepts-Replication) for how the watch loop interacts with `git fetch`
- [Architecture Overview](Concepts-Architecture-Overview) for the sidecar's place in the full call stack
