# IO Git Object Layout

A LedgerDB repository is a bare git repository. Every document LedgerDB holds is reachable from one ref, `refs/heads/main`. Each accepted write produces one commit on that ref, and the commit's tree carries the entirety of the document state at that moment. This page describes how blobs, trees, and commits are organised inside that repository, what files appear at what paths, how a write stores its objects, and how the CAS update loop guarantees a linear history under concurrent writers.

The single Go type that owns this layout is `gitrepo.Store` (`internal/infra/gitrepo/store.go:15-27`). It composes operations from `go-git/v5`, LedgerDB's own pack writer and reader (`packwrite.go`, `internal/infra/packread`) and the system `git` binary; the rest of the codebase calls methods on `Store` and never touches git directly. The write path is `Store.PutTx` at `internal/infra/gitrepo/tx_store.go:125-133`, which does its work in `putTxLocked` (`tx_store.go:150-219`). The read paths are `Store.LoadHeadTx`, `Store.LoadStreamTxs`, `Store.WalkStreamTxs` (`tx_read.go:21-202`), and the indexer-facing `Store.ListCommitHashes`, `Store.CommitTxs` and `Store.StateTxsSince` (`index_source.go:31-136`).

## The two roots: `documents/` and `state/`

The tree of every commit on `refs/heads/main` has exactly two entries, `documents/` and `state/` (repositories written before the `state/` mirror existed have only the first), declared as the constants `DocumentsRoot` and `StateRoot` in `internal/domain/hds.go:9-13`. Consumers that read the tree directly may reject any other root, so metadata is never added as a new root, and the contract tests (`internal/cli/contract_test.go`) freeze this layout. Collection definitions are not in the tree: `gitrepo.Store.WriteSchema` (`internal/infra/gitrepo/collection.go:17-49`) writes `schema.json` and `indexes.json` to `<repo>/collections/<collection>/`, a plain directory beside `db.yaml`, and `collection apply --enforce-schema` adds `policy.json` there. Like `db.yaml`, those files are not versioned, so push and fetch never carry them; backups do (see [IO-Bundle-Format](IO-Bundle-Format)).

```
<repo>.git/
├── HEAD                          → ref: refs/heads/main
├── config                        (gc.auto=0, receive.autogc=false, core.logAllRefUpdates=true)
├── refs/heads/main               → <commit-sha1>
├── logs/refs/heads/main          (reflog: one line per move of main)
├── objects/pack/pack-<sha1>.pack (one pack per write; compaction merges them)
├── objects/pack/pack-<sha1>.idx
├── ledgerdb.lock                 (repository lock: writers shared, maintenance exclusive)
├── db.yaml                       (LedgerDB manifest, not in commits)
├── collections/
│   └── <collection>/             (schema.json, indexes.json, policy.json; not in commits)
└── migrations/                   (migration files, when used; not in commits)

# Tree of each commit:
├── documents/
│   └── <collection>/
│       └── <hh>/<hh>/DOC_<sha256>/   (sharded) or DOC_<sha256>/ (flat)
│           ├── HEAD                      (pointer file: relative path of head tx)
│           └── tx/
│               ├── 1717612345678901234_put.txpb
│               ├── 1717612399012345678_patch.txpb
│               └── ...
└── state/
    └── <collection>/
        └── <hh>/<hh>/DOC_<sha256>/
            ├── HEAD                      (pointer file: "tx/current.txpb\n")
            └── tx/
                └── current.txpb
```

The `documents/` tree is append-only per stream. Every write adds one new `<unixnano>_<op>.txpb` blob inside the stream's `tx/` directory and overwrites the `HEAD` pointer file to name the new blob (in the `amend` history mode the stream instead holds a single `tx/current.txpb` that each write replaces). The `state/` tree mirrors only the latest state per document, a snapshot or a tombstone: a single `current.txpb` blob and a `HEAD` pointer that always names it. Indexers can either walk `documents/` for the full history or diff `state/` between two commits for cheap snapshot replication; the latter is covered in [IO-State-Tree](IO-State-Tree).

## The per-document path

The path under `documents/<collection>/` is derived from a hash of the document key, not from the key itself. `domain.HDSHash` (`internal/domain/hds.go:15-19`) computes `sha256(collection + "/" + doc_id)` and returns it as a 64-character hex string. `domain.StreamPath` (`internal/domain/hds.go:23-32`) then uses that hash to construct one of two layouts:

- **Flat** (`StreamLayoutFlat`): `documents/<collection>/DOC_<hash>/`
- **Sharded** (`StreamLayoutSharded`, the default since manifest v2): `documents/<collection>/<hash[0:2]>/<hash[2:4]>/DOC_<hash>/`

The sharded layout exists because git trees become slow to load and to compact when one directory holds tens of thousands of entries. Two bytes of fanout produce 256 first-level shards and 65,536 second-level shards, which keeps any one tree well under a thousand entries until the database holds tens of millions of documents. The choice is recorded in the manifest (`db.yaml`, `internal/domain/manifest.go:7-14`) and is fixed for the lifetime of the repository — switching layouts would move every stream path, and no LedgerDB command does it. Because `db.yaml` is not versioned, a clone that lacks it detects the layout (and the history mode) from the tree: a `DOC_*` directory directly under a collection means flat, two levels of two hex characters mean sharded, and `tx/current.txpb` inside a stream means `amend`. When the documents are ambiguous, LedgerDB refuses to guess and asks for `ledgerdb repair manifest`; it never falls back to flat silently.

The `DOC_` prefix on the leaf directory is decorative: it makes `git ls-tree` output human-scannable and disambiguates document directories from the two-character shard directories at the same depth. The hash is hex-lowercase. The `domain.HDSPath` helper (`internal/domain/hds.go:34-36`) is the legacy flat-only variant retained for tests; production code calls `StreamPath` with the manifest's recorded layout. Tree paths always use `/`, on every platform.

## What a commit looks like

A LedgerDB commit is a normal git commit, but its message and authorship are fixed strings. `writeUnsignedCommit` at `internal/infra/gitrepo/tx_store.go:547-571` sets:

- `author` and `committer` to `ledgerdb <ledgerdb@local>` with the current UTC time.
- `message` to `ledgerdb tx <tx_id>`.
- `parent` to the previous `refs/heads/main` tip (or no parent for the first commit).
- `tree` to the modified tree the CAS loop just constructed.

There is one commit per accepted write under the default `append` history mode, and the parent chain is unbroken. Under the `amend` mode (`internal/domain/config.go:41-46`) the commit has no parent — every write replaces `refs/heads/main` with a new orphan commit, and the history it leaves unreferenced stays in the object store until maintenance prunes it (see below). Append is the default because it preserves the full audit trail; amend trades that for smaller disk footprint at sites that do not need it. A commit that `ledgerdb sync` replays on top of a remote tip keeps its author, its message and its tree edits; it gets a new parent and committer time, and a new signature when the original was signed (see [IO-Sync-Protocol](IO-Sync-Protocol)).

Signed commits are supported through the system `git` binary. With `--sign` (`Store.options.SignCommits`), `writeTxCommit` (`tx_store.go:521-545`) publishes the objects staged so far and runs `git commit-tree -S` (`-S<key>` with `--sign-key`; `commitTree` at `tx_store.go:583-633`) because `go-git` does not expose GPG signing, and the binary's signing path interacts with the operator's existing `~/.gitconfig` and GPG agent. The unsigned path needs no external program: the commit is encoded with `go-git` and stored with the rest of the write.

## The write path

`Store.PutTx` is the single function that adds a transaction to the repository. The flow (`putTxLocked`, `tx_store.go:150-219`):

1. Take the repository lock, `ledgerdb.lock`, in shared mode. Maintenance (`maintenance run`, `maintenance gc`, `truncate`) holds it exclusively, so it never prunes the objects of a write that has not moved the ref yet; a write waits for it up to 30 seconds and then fails with "repository is busy" (exit code 4, retryable).
2. Acquire the process-wide repository handle and open an object batch that stages new objects in memory (`newObjectBatch`, `durability.go`).
3. Stage two blobs: the TxV3 bytes (`TxBytes`) and a one-line pointer to the new tx's relative path (`relTxPath+"\n"`).
4. When the write carries a `state/` entry, stage its blobs: the state bytes, which reuse the stream blob when they are identical (puts and deletes), and a pointer file naming `tx/current.txpb` (`writeTxBlobs`, `tx_store.go:224-265`).
5. Enter the CAS loop, capped at `casMaxRetries = 5` (`tx_store.go:31`):
   a. Read `refs/heads/main` from the loose ref or `packed-refs`, exactly as the compare-and-swap will (`loadWriteBase`). A zero-length ref, as a crash of an older release could leave, stops the write instead of starting a new root commit.
   b. Read the current stream `HEAD` pointer and hash the transaction it names. In `append` mode that hash must equal `write.Tx.ParentHash`, and in every mode it must equal `write.ExpectedStreamHead` when the caller set one; otherwise return `domain.ErrHeadChanged` immediately (no retry — the caller's view of the document is stale).
   c. Update the tree to point at the new blobs, writing each touched tree exactly once (`applyTreeEdits` in `tree_edit.go`): 13 trees for a write in the sharded layout.
   d. Build a commit pointing at the new tree with the old `refs/heads/main` as parent (none in `amend` mode).
   e. Take the ref lock: create `refs/heads/main.lock` exclusively, check that `main` still holds the commit the write was built on, and write the new value into the lock (`beginRefUpdate`, `refupdate.go`). If the ref moved or another writer holds the lock, drop the staged commit and trees, sleep a jittered backoff and retry.
   f. Publish the staged objects as one pack, `objects/pack/pack-<sha1>.pack` and its `.idx`.
   g. Append the reflog entry (`logs/refs/heads/main`) and rename the lock over the ref.
6. After the write is acknowledged and its locks are released, merge small packs if enough have accumulated (see below).

The ref lock is the atomic boundary. It is git's own lock-file protocol, so it interoperates with git processes that update refs the same way (receive-pack, fetch, pack-refs, gc), and a crash can never leave an empty or torn ref: the ref only moves if it currently equals the expected value, and only by a rename. Two concurrent `PutTx` calls on the same stream will both build commits, but only one wins the compare-and-swap; the other will loop, observe the updated head, fail the stream check on the second iteration, and return `ErrHeadChanged` to its caller. The retry budget exists for the rare case where two writes hit different streams in the same instant and the ref churn is purely incidental — five attempts with full-jitter backoff (`jitteredBackoff` at `tx_store.go:462-468`, 25 ms base) ride out that contention without livelocking. When all five lose, the error wraps the ref error as well, and the CLI reports it, like any `ErrHeadChanged`, with exit code 4 and `retryable: true`.

Durability is chosen per process with `--durability` (env `LEDGERDB_DURABILITY`), default `full` for the CLI and `serve`; the Go SDK defaults to `ordered` (`Config.Durability`). In `full`, the pack, its index and the new ref value written into the lock are written out and ordered by one write barrier before anything becomes visible, and one full device flush follows the rename of the ref, before the write is acknowledged; an acknowledged write survives a power loss. `ordered` keeps the barrier and skips the device flush: a crash never corrupts the repository, but the last writes before a power loss may be lost. `relaxed` keeps only the atomic, locked ref update, for bulk imports that can be replayed.

## A diagram of one write

```mermaid
flowchart TB
    subgraph Caller
      A["domain.Transaction<br/>(validated, encoded)"]
    end

    subgraph PutTx[Store.PutTx]
      L["LockRepoShared(ledgerdb.lock)"]
      B["stage blob: tx bytes"]
      C["stage blob: HEAD pointer line"]
      D["stage blobs: state/ entry and pointer<br/>(the tx blob itself for put and delete)"]
      E["loadWriteBase(refs/heads/main)"]
      F["check stream HEAD == parent_hash<br/>else ErrHeadChanged"]
      G["applyTreeEdits: place new blobs<br/>(documents/.../tx/<ts>_<op>.txpb<br/>+ documents/.../HEAD<br/>+ state/.../tx/current.txpb<br/>+ state/.../HEAD)"]
      H["writeTxCommit(treeHash, parent=oldRef)"]
      I["beginRefUpdate: create main.lock,<br/>compare with oldRef, write new value"]
      P["publish: one pack + idx"]
      R["commit: reflog, rename main.lock over main"]
    end

    subgraph Mem[Process memory]
      BATCH[(object batch)]
    end

    subgraph Repo[Bare repository]
      OBJ[(objects/pack/<br/>one pack per write)]
      REF[(refs/heads/main)]
    end

    A --> L --> B --> C --> D --> E --> F --> G --> H --> I --> P --> R
    B -.-> BATCH
    C -.-> BATCH
    D -.-> BATCH
    G -.-> BATCH
    H -.-> BATCH
    P -.-> OBJ
    R -- "atomic rename" --> REF
    I -- "ref moved or locked" --> E
```

The dotted edges land in the in-memory object batch, which reaches `objects/pack/` as one pack only once the ref lock is held and the compare has succeeded, so a lost compare-and-swap publishes nothing (with `--sign` the objects are published earlier, because `git commit-tree` reads the tree from disk). The solid edges are the in-process control flow. The "ref moved or locked" back-edge from the ref lock to `loadWriteBase` is the retry loop; on the fifth failure, `PutTx` returns `domain.ErrHeadChanged` and the caller's retry policy decides what to do.

## The `HEAD` pointer file

Every stream directory contains a small text file literally named `HEAD` (`domain.StreamHeadFile`, `internal/domain/storage.go:4`). Its contents are the relative path of the head transaction inside the stream — for example, `tx/1717612345678901234_put.txpb\n` (`tx/current.txpb\n` in `amend` mode). The trailing newline is significant; the reader trims whitespace but the writer always appends it.

The pointer file exists so that `LoadStreamHead` (`tx_store.go:56-110`) and `LoadHeadTx` (`tx_read.go:21-65`) can find the head transaction with one tree lookup followed by one blob read, regardless of how many transactions are on the stream. Without the pointer, reading the head would require either listing the `tx/` directory and sorting by filename (which is correct because the timestamp prefix sorts naturally, but adds a tree walk on the hot path) or maintaining a per-stream index outside the tree (which would split the source of truth). A pointer file inside the tree is the simplest scheme that keeps the entire stream state self-contained.

The same pointer scheme applies to the `state/` mirror. Because the state tree always holds exactly one tx per document (`current.txpb`), the pointer file is constant — but it is still written, so the read path is symmetric between `documents/` and `state/`.

## Refs

LedgerDB uses exactly one ref for its data: `refs/heads/main` (`mainRefName` at `internal/infra/gitrepo/tx_store.go:30`). There is no `master` (`init` points `HEAD` at `refs/heads/main`), no per-collection ref, no per-shard ref. The simplicity is deliberate: one ref means one ordering, one CAS contention point, one thing to push and one thing to fetch. Every move of `main` that LedgerDB makes goes through the lock-file compare-and-swap and gets a reflog entry under `logs/`; `init` and `clone` also set `core.logAllRefUpdates=true`, so moves made by git itself are logged too.

A few situations create additional refs:

- **Fetch and sync** write `refs/remotes/origin/main`, the only ref a fetch updates, and advance it after a successful push. `ledgerdb sync`, `doctor` (remote divergence) and `stats` (`Store.AheadBehind` at `internal/infra/gitrepo/stats.go:141-184`) read it, and format detection samples it when `main` does not exist yet.
- **Sync conflicts** save the local tip under `refs/ledgerdb/conflicts/<utc>` before any resolution, so local commits stay reachable whatever the outcome (see [IO-Sync-Protocol](IO-Sync-Protocol)).
- **Incremental integrity verification** (`integrity verify --incremental`) records the last commit it proved valid in `refs/ledgerdb/verified`, or `refs/ledgerdb/verified-deep` with `--deep`. Refs under `refs/ledgerdb/` never show up as branches and keep the commits they name reachable across gc.
- **Truncate** records a plan without rewriting history. It creates `refs/heads/ledgerdb-backup-pretruncate-<utc>` at main's tip and `refs/heads/ledgerdb-truncated-<utc>` on a commit whose parent is main and whose tree is main's tree, with the plan in its message, both written by `Store.Truncate` at `internal/infra/gitrepo/truncate.go:30-102`. `main` is never moved and no data is removed (see [IO-Bundle-Format](IO-Bundle-Format)).
- **Standard git operations** run by the system git binary, such as the fetch from a bundle during `restore`, may leave `ORIG_HEAD` and `FETCH_HEAD` files in the GIT_DIR. None of these are LedgerDB-specific.

## The cross-document, single-commit invariant

A single `PutTx` call always produces exactly one commit. That commit's tree may touch multiple paths — the doc's `tx/<ts>_<op>.txpb` blob, the doc's `HEAD` pointer, and optionally the matching `state/` entries — but the commit is a single atomic unit on `refs/heads/main`. There is no batched-write API that writes N transactions in one commit; concurrent `PutTx` calls produce N commits in some serial order, each with their own parent.

This matters for indexers. `CommitTxs` at `internal/infra/gitrepo/index_source.go:84-86` returns the transactions touched by exactly one commit, and the indexer applies them as a unit. Because each commit holds exactly one transaction, the history-mode batch size (`index sync --batch-commits`, default 1; `syncHistory` at `internal/app/index/service.go:211-254`) is a tunable for how many commits to wrap in one SQLite transaction, not how many transactions to apply at once.

## Garbage collection and packing

A write stores the objects it creates — 17 for a put in the sharded layout: the commit, 13 trees and 3 blobs — in one pack, `objects/pack/pack-<sha1>.pack` with its `.idx`, instead of as loose files (`packwrite.go`; see [ADR-Pack-Storage](ADR-Pack-Storage)). Both files are the standard version 2 formats, the index byte for byte what `git index-pack` writes for the same pack, so every git and go-git reader handles them. Objects are stored whole, without deltas, zlib-compressed at level 1, and are not looked up first: an object that already exists elsewhere is simply stored again, and maintenance drops the duplicate. Commits that `ledgerdb sync` replays are written as loose objects, and a fetch stores the pack git negotiated.

Packed objects are read by LedgerDB's own reader (`internal/infra/packread`), which binary searches the `.idx` files on disk and inflates only the requested object and its delta bases; loose objects, alternates and anything the reader does not handle go to go-git. Reads look in packs before loose objects, as git does.

Small packs are merged by compaction (`packcompact.go`): once there are 24 packs below 256 MiB, the smallest are merged so the rest form a geometric progression with factor 2, the policy of `git repack --geometric=2`. It copies compressed entries without recompressing them, checking each against the CRC32 its index records, adds the merged pack before deleting the ones it replaces, and holds the repository lock shared, so writers and readers keep running. A replaced pack whose pack file cannot be deleted (on Windows, while another process has it open) stays whole, and a later compaction merges it again. One-shot CLI processes compact inline, after the write is acknowledged; the Go SDK and `serve` compact on a background goroutine. Packs of 256 MiB and more are left to maintenance.

Delta compression and pruning are maintenance's job. `init` and `clone` set `gc.auto=0` and `receive.autogc=false`, so git never starts a gc on its own while writers run. `ledgerdb maintenance run` packs refs, expires reflogs, repacks (geometrically, or everything with `--full`), deletes pack files and indexes left without their counterpart once they are an hour old (`orphan_packs_removed` in its JSON; a pack with a `.keep` file is left alone), prunes unreachable objects older than two weeks, and optionally runs `git fsck` and checkpoints the sidecar, all under the exclusive repository lock. `ledgerdb maintenance gc` (`Store.RunGC` at `internal/infra/gitrepo/gc.go:26-71`) runs `git gc` under the same lock and keeps git's two-week prune expiry unless `--prune` is given. Sites that use the `amend` history mode accumulate orphaned commits, which maintenance prunes once they are older than the expiry; `maintenance gc --prune=now` reclaims them at once.

The operational signal for whether maintenance is overdue is the number of packs and `pending_objects`, the loose objects plus the objects outside the largest pack, which `maintenance run --json` reports; `doctor` warns at 64 packs and is critical at 256. `Store.CountObjects` at `internal/infra/gitrepo/stats.go:86-129` parses `git count-objects -v` and surfaces the loose-object count, pack count, and pack size to the `ledgerdb stats` command; a loose-object count alone no longer reflects how much is waiting.

## What this page does not cover

The TxV3 protobuf format inside each blob is documented in [IO-TxV3-Format](IO-TxV3-Format). The `state/` tree's role in cheap indexer replication is documented in [IO-State-Tree](IO-State-Tree). The transfer protocol that ships these objects between machines is documented in [IO-Sync-Protocol](IO-Sync-Protocol). The bundle format that wraps the entire object graph for offline transport is documented in [IO-Bundle-Format](IO-Bundle-Format).

The integrity verifier that walks the parent chain and re-checks every hash is on [Integrity-and-Security-Strategy](Concepts-Integrity-And-Verification). The maintenance commands and their flags are on [Operations-and-CLI-Strategy](SDK-CLI-Reference), and the routine on [Ops-Maintenance-Runbook](Ops-Maintenance-Runbook).

## See also

- [IO-Overview](IO-Overview)
- [IO-TxV3-Format](IO-TxV3-Format)
- [IO-State-Tree](IO-State-Tree)
- [Storage-Engine-and-Interface](Concepts-Storage-Layout)
