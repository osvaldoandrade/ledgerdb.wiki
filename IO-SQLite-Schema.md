# IO SQLite Schema

The SQLite sidecar is the only piece of LedgerDB persistence that is derived rather than recorded. It is a single SQLite file — typically `<repo>/index.db`, with the `-wal` and `-shm` companions SQLite keeps beside it while a connection is open — that holds a materialised projection of the `state/` tree into rows that a query engine can scan. Everything in it is derivable from the git repository, so it is treated as a cache: if it gets corrupted or schema-drifts, the operator deletes it and rebuilds it with `ledgerdb index sync --db <path>`. This page documents the tables the sidecar emits, the DDL strings that produce them, and how secondary indexes and `EXPLAIN QUERY PLAN` interact.

The implementation is `internal/infra/sqliteindex/store.go`, with `snapshot.go` beside it for the consistent copy that backups take. It depends only on `modernc.org/sqlite` (a pure-Go SQLite that avoids cgo) and the application-level interfaces declared in `internal/app/index/ports.go`. Maintenance and `doctor` open the file through `internal/infra/sqlitemaint`, which never creates or migrates a sidecar. The sidecar never opens more than one connection (`SetMaxOpenConns(1)`, `store.go:81`) because SQLite's write serialisation is a single writer regardless, and pinning to one connection makes the pragma state and the table cache predictable.

## What the sidecar is for

The sidecar is read-mostly. Writes happen only during `ledgerdb index sync` and `ledgerdb index watch` (and their Go SDK equivalents, and `serve --index-db` after each write), which decode the TxV3 blobs from the `state/` tree (or the `documents/` tree in history mode) and upsert them into the per-collection tables. Reads happen from the application code that runs SQL queries against the file directly. LedgerDB adds no query language on top of the sidecar: clients issue SQL, either with their own SQLite driver or through the Go SDK's `Query`, which runs the SQL on the same file.

This is deliberate. The sidecar's job is to make the indexed view of `state/` accessible to anything that can speak SQL — Python notebooks, BI tools, Go services with `database/sql`, JavaScript with `better-sqlite3`. The git repository is the source of truth; the sidecar is the queryable lens.

## The bookkeeping tables

Four tables exist regardless of how many collections are in the database. Opening the sidecar runs `Store.initSchema` (`internal/infra/sqliteindex/store.go:241-250`), which only reads when the recorded schema version is current; otherwise `migrateSchema` (`store.go:272-352`) creates the missing tables in one transaction and records the version. The layout described here is schema version 2, written since 0.3.0.

### `ledger_index_state`

```sql
CREATE TABLE IF NOT EXISTS ledger_index_state (
    id              INTEGER PRIMARY KEY CHECK (id = 1),
    last_commit     TEXT NOT NULL DEFAULT '',
    last_state_tree TEXT NOT NULL DEFAULT ''
);
```

The `CHECK (id = 1)` makes this a singleton table. There is always exactly one row. `last_commit` is the SHA-1 of the most recent commit the indexer applied, and `last_state_tree` is the SHA-1 of the `state/` subtree that produced it (a state-mode sync records it; a history-mode sync leaves it empty). The indexer reads this row on every sync (`Store.GetState` at `store.go:147-158`) to decide where to resume from, and writes it in the same SQLite transaction as the changes it covers (`storeTx.SetState` at `store.go:873-883`): after every `--batch-commits` commits in history mode, and with the last batch of a state-mode sync. A sync interrupted between batches therefore leaves the previous position in place, and the next sync starts from it again.

The `last_state_tree` column was added after the initial schema. `ensureStateColumns` (`store.go:381-416`) handles the migration: it inspects `PRAGMA table_info(ledger_index_state)`, sees the column is missing, and runs `ALTER TABLE ... ADD COLUMN`. It runs inside the schema migration, so every sidecar has the column before anything reads it. The other migration the sidecar has needed is the move to schema version 2 (see `ledger_index_meta` below).

### `collection_registry`

```sql
CREATE TABLE IF NOT EXISTS collection_registry (
    collection TEXT PRIMARY KEY,
    table_name TEXT NOT NULL UNIQUE
);
```

This is the map from logical collection name (the value of the TxV3 `collection` field) to the SQLite table name that holds its rows. The table name is derived as `"collection_" + collection` by `TableNameForCollection` (`store.go:928-930`); the indirection exists so that future renaming or sharding can change the table without rewriting every consumer. Consumers should still read the name from the registry rather than build it.

The collection is registered the first time the indexer sees a transaction touching it. `storeTx.EnsureCollection` (`store.go:774-795`) first consults its in-memory `tableCache`, then queries `collection_registry`, and only creates the table if neither finds it. This makes registration idempotent across restarts and across concurrent sync attempts (which are serialised by SQLite's single writer anyway).

### `ledger_index_meta`

```sql
CREATE TABLE IF NOT EXISTS ledger_index_meta (
    key   TEXT PRIMARY KEY,
    value TEXT NOT NULL
) WITHOUT ROWID;
```

A key/value table for the sidecar's own metadata. Its only key today is `schema_version`, whose value is `2` (`SchemaVersion`, `store.go:28`). A sidecar without the table is version 1, the implicit layout of releases before 0.3.0; opening it with a newer binary migrates it in place: the table and `ledger_index_violations` are created, and the UNIQUE indexes older releases created for `unique` index specs are recreated as plain indexes (`relaxLegacyUniqueIndexes`, `store.go:462-482`). A sidecar whose recorded version is newer than the binary's fails to open with `index database was created by a newer ledgerdb` (`ErrSchemaTooNew`): upgrade the binary, or delete the file and rebuild it. Checking the version only reads, so opening an up-to-date sidecar never takes the write lock.

### `ledger_index_violations`

```sql
CREATE TABLE IF NOT EXISTS ledger_index_violations (
    collection   TEXT NOT NULL,
    index_name   TEXT NOT NULL,
    key_json     TEXT NOT NULL,
    doc_ids_json TEXT NOT NULL,
    detected_at  INTEGER NOT NULL,
    PRIMARY KEY (collection, index_name, key_json)
) WITHOUT ROWID;
```

One row per duplicate key of a `unique` index spec (see [Secondary indexes](#secondary-indexes)). `key_json` is the JSON array of the key's components, rendered from the payload's own JSON text so numbers keep their precision; `doc_ids_json` is the sorted JSON array of the live documents that share the key; `detected_at` is the Unix time in nanoseconds when the key was first seen colliding. Keys follow SQL `UNIQUE` semantics: tombstoned rows and keys with a missing (NULL) component never collide, and components compare by SQL value, so `1` and `1.0` collide. A sync rescans every key of a collection the first time it touches that collection, then re-evaluates only the keys of the documents it writes, and deletes the rows of keys that no longer collide (`RefreshUniqueViolations`, `store.go:593-622`). The number of rows is reported as `unique_violations` by `index sync --json` (when it is not zero) and as the `ledgerdb_index_unique_violations` metric of `index watch`.

## The per-collection tables

For every collection the indexer has ever seen, one table exists with a fixed shape. `storeTx.createCollectionTable` at `store.go:907-924`:

```sql
CREATE TABLE IF NOT EXISTS "collection_<name>" (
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

The columns mirror the TxV3 fields plus the materialised payload:

- `doc_id` — the document key, primary key of the table.
- `payload` — the canonicalised JSON snapshot bytes (NULL for a tombstone); read it with `CAST(payload AS TEXT)`. Stored as BLOB rather than TEXT because the canonicaliser produces UTF-8 bytes and SQLite's TEXT affinity has its own collation rules that the indexer wants to bypass.
- `tx_hash` — the SHA-256 of the source TxV3 blob (see `internal/infra/hash/sha256.go`). This is how an integrity check can correlate a sidecar row back to the canonical wire bytes. In state mode the source blob is the `state/` entry: for a put or a delete it is the stream transaction itself, so the hash is the one `doc put` returned; for a patched document it is the materialised `state/` entry, whose hash differs from the patch transaction's.
- `tx_id` — the ULID from the source transaction.
- `op` — the string form of the op (`"put"`, `"patch"`, `"merge"`, `"delete"`), produced by `domain.TxOp.String()` at `internal/domain/tx.go:42-55`. A state-mode sync stores `merge` for a patched document, because its `state/` entry is a `MERGE` carrying the full snapshot; a history-mode sync stores `patch`.
- `schema_version` — the transaction's schema marker, carried verbatim: empty unless the collection enforces its schema, in which case it is the `sha256:<16 hex>` digest of the schema that accepted the write (see [IO-TxV3-Format](IO-TxV3-Format)).
- `updated_at` — the unix-nanos timestamp from the source transaction.
- `deleted` — `0` for live documents, `1` for tombstones. A tombstone is kept rather than deleted from the table so consumers can detect deletion explicitly.

The upsert is `INSERT ... ON CONFLICT(doc_id) DO UPDATE SET ...` (`store.go:831-871`). Because `doc_id` is the primary key, a re-replay of the same transaction is a no-op against this table — the row's `tx_hash` would just be set to the same value. This is what lets a state-mode sync that was interrupted between batches re-apply them safely; a history-mode sync never applies a commit twice, because its position advances in the same transaction as the commits it covers.

There is no foreign key from per-collection tables back to `collection_registry`, even though `foreign_keys` is enabled on every connection (`store.go:114`). The registry exists for naming, not for referential integrity. The tables exist independently and would still be queryable if the registry were dropped (though `Store.Reset` would lose its enumeration source — see below).

## Secondary indexes

Collections may declare secondary indexes in their `collections/<name>/indexes.json` file, which `ledgerdb collection apply --indexes` writes in the repository directory (beside `db.yaml`, outside the git history). The shape is documented in `internal/domain/index.go:7-11`:

```go
type IndexSpec struct {
    Name   string   `json:"name"`
    Fields []string `json:"fields"`
    Unique bool     `json:"unique,omitempty"`
}
```

When the indexer first observes a collection during a sync, it calls `s.collectionIndexes` (`internal/app/index/service.go:523-545`), which reads the index specs from that file via `gitrepo.Store.ReadCollectionIndexes` (`internal/infra/gitrepo/collection.go:55-68`) and forwards them to `storeTx.EnsureIndexes` (`store.go:500-521`). The DDL emitted per spec is built by `buildIndexStatement` at `store.go:544-557`:

```sql
CREATE INDEX "idx_<table>_<name>"
    ON "<table>" (json_extract(payload, '$.field1'), json_extract(payload, '$.field2'), ...);
```

`ensureIndex` (`store.go:527-542`) compares that statement with the one SQLite stored for the index in `sqlite_master`: an identical index is left alone, a different one (fields edited in `indexes.json`, or a UNIQUE index from an older release) is dropped and created again, and a missing one is created.

The `json_extract(payload, '$.field')` expression is the load-bearing part. The `payload` column is a JSON BLOB; the indexer does not normalise per-field columns out of it. Instead, every secondary index is an *expression index* over `json_extract` calls, which SQLite stores as a B-tree of the extracted scalar values. Composite indexes are just multi-column expression indexes — `CREATE INDEX ... ON table (json_extract(payload, '$.a'), json_extract(payload, '$.b'))`.

A `unique` spec does not create a `UNIQUE` index. It is materialised as a plain index like any other, and duplicate keys are recorded in `ledger_index_violations` instead of failing the sync, so one duplicate in the ledger never blocks indexing. Uniqueness is not enforced at write time either: `unique` is a report, not a constraint.

The naming convention `idx_<table>_<name>` keeps every index in a flat namespace within the database, avoids collisions across collections, and makes the names predictable for an operator inspecting the schema directly with `.schema` in the `sqlite3` shell.

The single-column legacy form is supported: an entry that is just a bare string in `indexes.json` is parsed by `collection.decodeIndexItem` (`internal/app/collection/indexes.go:46-67`) as a single-column index named after the field. The richer object form is preferred for new collections because it carries a stable name independent of the field path.

## What the indexer writes per op

The per-tx loop is `SyncService.applyTxs` and `applyTx` (`internal/app/index/service.go:396-443`):

- **PUT** — canonicalise `tx.Snapshot`, build a `DocRecord` with `Deleted=false`, upsert.
- **PATCH** — read the existing document, apply the JSON patch to its payload, canonicalise, upsert. If the document does not exist or is tombstoned, return `ErrMissingDocument`.
- **MERGE** — if `tx.Snapshot` is set, treat as PUT; otherwise treat as PATCH.
- **DELETE** — upsert with `Deleted=true`, `payload=nil`.

In state-mode sync, the indexer never sees `PATCH` ops on the `state/` blobs: a patched document's `state/` entry is a `MERGE` that carries the materialised snapshot, so it takes the snapshot branch of MERGE. The PATCH path, and MERGE without a snapshot, are only exercised in history-mode sync. A history-mode sync fails with `ErrMissingDocument` (exit code 4) when a patch arrives for a document the sidecar does not hold.

## Pragmas

Every connection gets the same pragmas, passed as `_pragma` parameters of the data source name so that they apply to any connection `database/sql` opens, not only the first (`dataSourceName`, `store.go:103-131`):

```sql
PRAGMA busy_timeout = 5000;            -- wait up to 5 s for another writer instead of failing with SQLITE_BUSY
PRAGMA journal_mode = WAL;             -- write-ahead log: readers and the writer do not block each other
PRAGMA journal_size_limit = 67108864;  -- truncate the WAL to 64 MiB after checkpoints
PRAGMA foreign_keys = ON;
PRAGMA synchronous = FULL;             -- the default; NORMAL with the Fast option
```

Transactions also begin with `BEGIN IMMEDIATE` (`_txlock=immediate`), which takes the write lock at the start of a transaction, where `busy_timeout` applies: a deferred transaction that reads and then writes would fail at once with `SQLITE_BUSY` in WAL mode when another writer committed in between. A `--db` path that contains `?` is rejected, because the driver would cut it there and open a different file (a `file:` URI is accepted).

The `Fast` open option (`index sync --fast`, `index watch --fast`, and the default of the Go SDK's index configuration) replaces `synchronous = FULL` with three pragmas:

```sql
PRAGMA synchronous = NORMAL;   -- no fsync at every commit; a power loss may lose the last transactions
PRAGMA temp_store = MEMORY;    -- temp B-trees in RAM
PRAGMA cache_size = -20000;    -- ~20 MiB page cache
```

Both modes use WAL, so neither can corrupt the database. `Fast` only trades the durability of the last transactions for speed; because `ledger_index_state` is written in those same transactions, the next sync simply applies them again. It suits `index watch` running as a long-lived process, where the larger cache amortises across many syncs.

`foreign_keys` is a no-op for the current schema (no foreign keys declared) but is set defensively in case future migrations introduce them.

Three other commands open the sidecar without creating or migrating it (`internal/infra/sqlitemaint`). `maintenance run --db <path>` runs `PRAGMA wal_checkpoint(TRUNCATE)` and `PRAGMA optimize`. `doctor --db <path>` reads `ledger_index_state.last_commit` on a query-only connection to report how far the sidecar lags `main`. `backup --include-sidecar --sidecar-path <path>` copies it with `VACUUM INTO` (`sqliteindex.SnapshotTo`, `snapshot.go`), which reads inside one transaction and so captures the committed rows still in the WAL that a plain file copy would miss.

## Reset

`Store.Reset` (`store.go:178-230`) is the operation that empties the sidecar without deleting the file. It iterates `collection_registry`, drops each per-collection table, clears the registry and `ledger_index_violations`, and resets both columns of the `ledger_index_state` row to empty strings. After Reset the sidecar is structurally a fresh database; the next sync will repopulate from `LastCommit=""` (a full state-tree scan in state mode, every commit in history mode).

Reset runs when the indexer's `LastCommit` references a commit that no longer exists in the git repository (the source returns `ErrCommitNotFound`) and the sync is allowed to reset: always in the `amend` history mode, where every write replaces `main` with a new root commit, and with `--auto-rebuild` in `append` mode, where a vanished commit means history was rewritten outside LedgerDB (`truncate` never rewrites it). `syncHistory` and `syncState` (`internal/app/index/service.go:211-254` and `299-332`) then reset and sync again from scratch. Without permission the sync fails with `ErrCommitNotFound`, exit code 4.

## `ledgerdb query explain`

The CLI command at `internal/cli/cmd_query_explain.go:26-108` is a thin wrapper around `EXPLAIN QUERY PLAN`. It opens the sidecar read-only (`file:<path>?mode=ro`, `<repo>/index.db` unless `--db` says otherwise), runs `EXPLAIN QUERY PLAN <user-sql>`, and prints the plan as an indented tree, or, with `--json`, as an array of `{"id", "parent", "detail"}` objects.

The reason this is the right primitive is that all the sidecar's query intelligence is just SQLite. There is no LedgerDB query planner; there is no override of how SQLite picks indexes. Whether a query uses an index, scans a table, or relies on an automatic covering index is entirely SQLite's decision, and `EXPLAIN QUERY PLAN` is the standard way to see what it picked. An operator who has declared a composite index on `(status, created_at)` and wants to confirm that a query `WHERE status='ACTIVE' AND created_at > ?` uses it just runs:

```
$ ledgerdb query explain "SELECT * FROM collection_users WHERE json_extract(payload,'$.status')='ACTIVE'"
QUERY PLAN
- SEARCH collection_users USING INDEX idx_collection_users_status (<expr>=?)
```

Because the indexes are expression indexes over `json_extract`, the query must use `json_extract` in the WHERE clause to hit them. A query that writes `WHERE payload->>'status' = 'ACTIVE'` will not use the expression index (the plan shows `SCAN collection_users`) because it is not the indexed expression. This is a SQLite limitation; the workaround is to write queries that mirror the indexed expression exactly.

## Reads from outside

The sidecar is a regular SQLite file. Any consumer can open it with any SQLite driver. The tables and columns external readers query — `ledger_index_state`, `collection_registry` and the per-collection tables with the columns listed above — are part of the storage contract and frozen by the contract tests (`internal/cli/contract_test.go`); new tables, such as `ledger_index_meta` and `ledger_index_violations` in 0.3.0, and new columns may be added at any time. Consumers should not write to the sidecar — concurrent writes from outside would race against `ledgerdb index sync` and `index watch` — and should open it read-only; multiple readers are fine, and read transactions tolerate concurrent writers under WAL mode.

The bytes of an empty sidecar are not part of the contract. They changed in 0.3.0 (WAL mode and the new tables) and change with every SQLite upgrade, because the file header records the version of the library that wrote it. A consumer that needs to know whether a sidecar is empty should check that it holds no documents rather than compare a hash or a size.

The sidecar file lives wherever the operator put it. `index sync` and `index watch` require `--db`; `query explain` defaults to `<repo>/index.db` (`resolveSidecarPath` at `internal/cli/cmd_query_explain.go:56-64`), as does the Go SDK's `DefaultConfig`. It is reasonable to keep the sidecar inside the repo directory for single-machine use and outside the repo for shared-storage deployments where the git repo is on a slow filesystem and the sidecar is on a faster one.

## What this page does not cover

The TxV3 protobuf format the indexer decodes from is on [IO-TxV3-Format](IO-TxV3-Format). The git tree the indexer reads from is on [IO-Git-Object-Layout](IO-Git-Object-Layout) and [IO-State-Tree](IO-State-Tree). The CLI for running indexing in a loop, the metrics, and the audit log are on [Operations-and-CLI-Strategy](SDK-CLI-Reference).

The application-level query patterns and the index-design guidance for collections — what to index, when to make an index `UNIQUE`, how to evolve the index set safely — are on [Querying-and-Indexing-Strategy](Concepts-Indexing).

## See also

- [IO-Overview](IO-Overview)
- [IO-State-Tree](IO-State-Tree)
- [IO-TxV3-Format](IO-TxV3-Format)
- [Querying-and-Indexing-Strategy](Concepts-Indexing)
