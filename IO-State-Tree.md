# IO State Tree

The `state/` tree is the parallel-universe version of `documents/` that holds exactly one entry per document: its latest state, a snapshot or a tombstone. It exists for one reason — indexers need a cheap way to ask "what changed since the last time I synced?" — and it answers that question with a single tree diff between two `state/` roots, rather than a walk of every commit in between. This page documents the layout, the diff protocol the indexer uses, and the storage tradeoff that paying for the mirror buys.

The two roots are declared as `DocumentsRoot = "documents"` and `StateRoot = "state"` at `internal/domain/hds.go:9-13`. Both are populated by the same `Store.PutTx` call (`writeTxBlobs`, `internal/infra/gitrepo/tx_store.go:224-265`), in the same git commit, so they are always in sync: every commit that changes a document updates both trees consistently. The one write that touches only `documents/` is `maintenance snapshot`, which appends a snapshot transaction to a long stream without changing the document, so its `state/` entry stays valid.

## Layout

Under `state/` the path scheme is identical to `documents/`: the `StatePath` helper (`internal/domain/hds.go:38-48`) constructs `state/<collection>/<hh>/<hh>/DOC_<sha256>/` for sharded layouts and `state/<collection>/DOC_<sha256>/` for flat. Inside each stream directory there are two entries:

```
state/<collection>/<hh>/<hh>/DOC_<sha256>/
├── HEAD                  → "tx/current.txpb\n"
└── tx/
    └── current.txpb      (TxV3 blob of the latest snapshot or tombstone)
```

The filename `current.txpb` is the constant `domain.TxCompactFile` at `internal/domain/storage.go:7`. It never changes — every write to a stream overwrites the same path inside `state/`. The blob itself is new at every write, even when the document's content does not change, because it is a transaction with its own `tx_id` and timestamp. What git shares is everything a write does not touch: the `state/` entries of all other documents are reused by hash, so a commit adds only the trees on the path to the document it changed.

The blob format inside `state/` is the same TxV3 wire shape documented on [IO-TxV3-Format](IO-TxV3-Format). For `PUT` operations, the `state/` entry is the stream transaction itself: the same bytes, `parent_hash` included, stored as one git blob that both paths point to. For `PATCH`, the writer materialises the patched document and writes a `MERGE` transaction that carries it as a snapshot, with the same `tx_id` and timestamp as the patch and an empty `parent_hash` (`buildStateTx`, `internal/app/doc/patch_service.go:202-220`); the indexer (`applyTx`, `internal/app/index/service.go:417-443`) applies it as a snapshot. For `DELETE`, the `state/` entry is the stream's tombstone itself, a `DELETE` TxV3 with no payload, and the indexer marks the row as `deleted=1` in the sidecar.

The `state/` mirror is optional per write. `PutTx`'s `StatePath` and `StateTxBytes` fields (`doc.TxWrite` in `internal/app/doc/types.go`, consumed by `writeTxBlobs`) are populated only when the caller wants the mirror updated. `doc put`, `doc patch`, `doc delete` and `doc revert` always populate them; `maintenance snapshot` does not, for the reason above. The optional shape also lets LedgerDB open repositories written before the mirror was introduced.

## What the mirror buys: cheap diff

A naive indexer walks every commit since its last position and re-applies every transaction. The cost is linear in the commit count, which on a busy repository is the same as linear in the write count. For a database that has accumulated millions of transactions, a fresh indexer that just wants "every document as of right now" pays for re-reading every historical commit.

The state tree turns that walk into a tree diff. The indexer remembers the SHA-1 of the `state/` subtree it last saw. To catch up, it walks the current commit's `state/` subtree against the old one, skipping every subtree whose hash did not change, and reads only the tx files that are new or different (`changedTxWalker`, `internal/infra/gitrepo/state_walk.go`). The cost is linear in the number of documents that have changed since the last sync, regardless of how many writes produced those changes.

The implementation is `Store.StateTxsSince` at `internal/infra/gitrepo/index_source.go:101-136`. The flow:

1. Resolve `refs/heads/main` to a commit and load that commit's `state/` subtree (`planStateDiff`). The head commit and both trees are pinned by hash for the whole sync.
2. Pick the base: the recorded `LastStateTree` if that tree object still exists, otherwise the `state/` subtree under the recorded `LastCommit` (`indexedStateTree`, `index_source.go:189-224`). If the base already equals the head's `state/` subtree, there is nothing new.
3. Walk the head subtree against the base and visit each changed file whose path matches `isTxPath`.
4. Read the visited blobs in batches of at most `--batch-docs` documents (default 2,000) or 32 MiB, whichever comes first (`readStateBatch`). The repository handle is released while a batch is applied, and the next batch resumes the walk right after the last path read, which is exact because the trees are pinned.

Each batch is applied in its own SQLite transaction, and `ledger_index_state` advances only with the last one, so memory and transaction size stay bounded and an interrupted sync starts again from the previous position (see [IO-SQLite-Schema](IO-SQLite-Schema)).

The "fall back to `LastCommit`" branch handles an indexer upgraded from a version that did not track the state-tree hash, and a recorded tree object that has since been pruned. It pays one extra commit lookup but converges to the cheap path on subsequent syncs. When `LastCommit` no longer exists either, the source reports `ErrCommitNotFound`, and the sync resets the sidecar if it is allowed to (always in `amend` mode, with `--auto-rebuild` otherwise).

If the indexer has no recorded position at all (`LastCommit == "" && LastStateTree == ""`), the walk runs without a base and visits every tx file under the head's `state/` subtree. This is the cold-start cost, and it is still bounded by the number of live documents — not the total transaction count.

## How the indexer chooses between `state/` and `documents/`

The `SyncService` at `internal/app/index/service.go` supports two modes (`internal/app/index/types.go` defines `ModeHistory` and `ModeState`). The default of `index sync` and `index watch` (`--mode`) is `state`. The flow at `service.go:92-102`:

1. If the user asked for `state` mode, call `syncState` first.
2. If `syncState` returns `ErrStateUnavailable` (the repository was written before the mirror existed, or the head commit has no `state/` tree) before applying any batch, fall back to `syncHistory`. The state tree is resolved before the first batch, so one sync never mixes the two sources.

`syncState` (`service.go:299-332`) uses `Store.StateTxsSince` to fetch only the changed `state/` entries and applies them in batches, one SQLite transaction per batch. `syncHistory` (`service.go:211-254`) iterates the commit graph with `ListCommitHashes` + `CommitTxs` and applies every historical write, `--batch-commits` commits per SQLite transaction. Both paths produce the same final SQLite state for `PUT` and `DELETE` operations. They diverge on `PATCH`: the history path applies the patch by reading the current document state from the sidecar and applying the JSON patch, while the state path just upserts the materialised snapshot. The resulting payload is the same, but the row records the transaction it came from: `op` is `patch` and `tx_hash` the patch's hash in history mode, `op` is `merge` and `tx_hash` the hash of the `state/` entry in state mode. The history path also requires the sidecar to be in a consistent state with respect to the chain it is applying; the state path does not.

The cold-start cost difference is dramatic. On a repository with N documents that have collectively accumulated M writes (M >> N), the history path reads M tx blobs and applies M operations; the state path reads N blobs and applies N upserts. For an analytics workload that rebuilds its sidecar weekly, this is the difference between a sync that completes in minutes and one that takes hours.

## The diagram

```mermaid
flowchart LR
    subgraph Commit[refs/heads/main → commit C]
      T[tree T]
      T --> D[documents/]
      T --> S[state/]
      D --> D1["users/ab/cd/DOC_.../tx/<ts>_put.txpb"]
      D --> D2["users/ab/cd/DOC_.../tx/<ts>_patch.txpb"]
      D --> D3["users/ab/cd/DOC_.../HEAD"]
      S --> S1["users/ab/cd/DOC_.../tx/current.txpb"]
      S --> S2["users/ab/cd/DOC_.../HEAD"]
    end

    subgraph Indexer
      LC["recorded LastCommit + LastStateTree"]
      Q["walk changed entries (stateOld → stateNew)"]
      U["UpsertDoc per changed blob"]
      LC --> Q
      Q --> U
    end

    S -. "hash of state/ subtree" .-> LC
    S -. "blob reads" .-> Q
```

The dotted edges are read paths. The indexer reads the state subtree hash once to short-circuit when nothing has changed, then reads the changed blobs once to apply them. The `documents/` tree is not read at all in state mode — its contents are still there, durable, and reachable from `git log`, but they are not on the indexer's hot path.

## What is in the `state/` tree under each op

- **PUT.** The blob is the stream transaction itself (`op=PUT`, the canonicalised snapshot), stored once for both paths. The indexer upserts the snapshot into the sidecar. `doc revert` writes a PUT (or a DELETE, when the target is a tombstone), so it behaves the same way.
- **PATCH.** The writer applies the patch to the current document to produce a new snapshot, canonicalises it, wraps it in a TxV3 with `op=MERGE`, the same `tx_id` and timestamp, and no `parent_hash`, and writes that into `state/`. The original `op=PATCH` TxV3 is still written into `documents/` so the audit trail records that the change arrived as a patch. In the `amend` history mode the stream transaction is already that `MERGE` snapshot, and the `state/` entry is the same blob.
- **MERGE.** LedgerDB writes `MERGE` transactions only with a snapshot: the `state/` entry of a patch, an `amend`-mode patch, and `maintenance snapshot`, which writes into `documents/` only.
- **DELETE.** The blob is the stream's tombstone itself, `op=DELETE` with no payload, stored once for both paths. The indexer marks the sidecar row as `deleted=1` but retains the row so that schema-aware consumers can see the tombstone.

Because the `state/` blobs are themselves TxV3 messages, the indexer reuses the same decoder and the same validation. The `state/` entries do not form a chain of their own. A put or delete entry carries the stream's `parent_hash`, because it is the stream transaction; a patch entry has none. Readers ignore `parent_hash` on `state/` entries. To check that `state/` agrees with `documents/`, `integrity verify --deep` rebuilds each document from its stream and compares it with the `state/` entry (issue code `state_mismatch`).

## The storage tradeoff

The mirror adds a second view of the latest data to every commit's tree. For a database with 100k documents averaging 4 KiB each, the materialised tree under one commit holds at least ~400 MiB in `documents/` (all of history) and ~400 MiB in `state/`. Most of that is not stored twice. A put or a delete stores one blob that both paths point to, so the mirror costs only its trees and a constant pointer blob; only a patch adds a separate blob, the materialised snapshot. And `state/<doc>/tx/current.txpb` for a document that has not changed since the last commit is the same object as in the previous commit, so each commit stores only the `state/` trees on the path to the documents it changed.

The tradeoff against not having the mirror is one of read amplification versus write amplification. Without the mirror:

- Cold-start indexing reads every historical blob.
- Incremental indexing reads every blob touched since the last sync, which is the same as the new blob count if no compaction has happened.

With the mirror:

- Cold-start indexing reads one blob per live document.
- Incremental indexing reads one blob per document that changed since the last sync.

The mirror is cheaper for any workload where most documents are not updated between syncs. It is more expensive on disk and slightly more expensive on every write: six extra trees per write in the sharded layout (four in the flat one), the `state/` pointer blob, and for a patch the snapshot blob. LedgerDB chooses the mirror as the default because the read-side win dominates for typical operational workloads — most databases have far more reads than writes, and most syncs span periods where only a fraction of documents have changed.

## When `state/` is missing

Repositories created before the mirror was introduced do not have a `state/` tree. The indexer's state-mode path catches the `ErrStateUnavailable` error (returned by `planStateDiff`, `internal/infra/gitrepo/index_source.go:171-177`) and falls back to history mode. No command rebuilds `state/` for a whole repository: a document gets its `state/` entry the next time it is written (a put, patch, delete or revert), and read-only consumers that are happy with history-mode sync need nothing more.

The fallback is all or nothing: it happens only when the head commit has no `state/` tree at all. There is no per-stream fallback. In a repository that does have a `state/` tree, a document that has no entry in it — one last written by a release that predated the mirror — is not seen by a state-mode sync; such repositories should be indexed with `--mode history` until every document has been written again.

## What this page does not cover

The on-disk path scheme — sharded vs flat, the `DOC_` prefix, the `HEAD` pointer file — is documented in [IO-Git-Object-Layout](IO-Git-Object-Layout). The TxV3 wire shape of each blob inside `state/` is the same shape covered in [IO-TxV3-Format](IO-TxV3-Format). The SQLite sidecar that the indexer writes into is documented in [IO-SQLite-Schema](IO-SQLite-Schema).

The CLI command that drives indexing in a long-running loop (`ledgerdb index watch`), including the metrics and audit-log integrations, is covered in [Operations-and-CLI-Strategy](SDK-CLI-Reference). The Prometheus metrics emitted during sync — `ledgerdb_tx_applied_total`, `ledgerdb_sync_errors_total`, `ledgerdb_replication_lag_seconds`, `ledgerdb_index_sync_duration_seconds`, `ledgerdb_index_last_success_timestamp_seconds`, `ledgerdb_index_unique_violations` and `ledgerdb_cas_retries_observed_total` (deprecated: always 0, removed in v0.5.0; see [Deprecation Policy](Stability-Deprecation)) — are defined in `newMetrics` (`internal/app/index/metrics.go:57-111`).

## See also

- [IO-Overview](IO-Overview)
- [IO-Git-Object-Layout](IO-Git-Object-Layout)
- [IO-TxV3-Format](IO-TxV3-Format)
- [IO-SQLite-Schema](IO-SQLite-Schema)
- [Querying-and-Indexing-Strategy](Concepts-Indexing)
