# History Modes

A LedgerDB repository operates in one of two history modes, declared at init time and stored in the manifest. The mode is a per-repository constant — it is not switchable per collection or per write — and it changes how the put, patch, and delete services interact with the history tree under `documents/`. The two modes are `append` and `amend`, defined as constants in `internal/domain/config.go:41-46`:

```go
const (
    HistoryModeAppend HistoryMode = "append"
    HistoryModeAmend  HistoryMode = "amend"
)
const DefaultHistoryMode = HistoryModeAppend
```

`append` is the default and is what makes LedgerDB look like a ledger. Every transaction adds a new file under `tx/`, the parent-hash chain grows by one link, and the full history is recoverable forever. `amend` is the lean alternative: every transaction collapses the prior history for that document, so the chain stays at length one and the working tree holds only `tx/current.txpb` per document.

## What this page covers

This page explains the two modes, the user-visible differences in behaviour, and the implementation points that enforce them. It does not cover the on-wire transaction format ([Transactions and TxV3](Concepts-Transactions-And-TxV3)) or the state-tree mechanism that `doc get` uses regardless of mode ([Storage Layout](Concepts-Storage-Layout)).

## How `append` works

In `append` mode every write is a new tx file with a deterministic name derived from the timestamp and op: `txFileName` (`internal/infra/gitrepo/tx_store.go:640-653`) returns `<unix_ns>_<op>.txpb`. The store writes the file under `documents/.../tx/` and updates the `HEAD` pointer to its relative path. The new tx carries `parent_hash` set to the SHA-256 of the previous head tx's stored bytes, which the put/patch/delete services read from the stream head. The chain therefore grows by one link per write.

The stream-head check in `Store.checkStreamHead` (`internal/infra/gitrepo/tx_store.go:330-347`) is the load-bearing code:

```go
func (s *Store) checkStreamHead(write doc.TxWrite, currentHead string) error {
    if s.historyMode() != domain.HistoryModeAmend && currentHead != write.Tx.ParentHash {
        return domain.ErrHeadChanged
    }
    switch write.ExpectedStreamHead {
    case "":
        return nil
    case doc.ExpectNoStream:
        if currentHead != "" {
            return domain.ErrHeadChanged
        }
    default:
        if currentHead != write.ExpectedStreamHead {
            return domain.ErrHeadChanged
        }
    }
    return nil
}
```

In `append` mode the write is rejected if the document's head has moved between the service's read and the store's `PutTx`. The check runs on every attempt of the CAS loop (`putTxLocked`), against the tree of the `refs/heads/main` the attempt builds on. When main moved because another document was written, the attempt loses the ref compare-and-swap and is retried, up to five attempts in all. When this document's head moved, the write fails at once with `ErrHeadChanged`: the transaction was built on a head that is no longer current, and LedgerDB does not rebase it. The CLI reports both as exit code 4 (`kind: conflict`, `retryable: true`); running the command again reads the new head. [Conflict Resolution](Concepts-Conflict-Resolution) covers how to handle it.

The tx file naming is monotonic by timestamp, so a `ls` of the `tx/` directory is approximately ordered by write time. The actual order in the chain is not given by filename — it is given by `parent_hash`. The integrity verifier (`VerifyService.verifyStream`, `internal/app/integrity/verify_service.go:248-283`) walks via `parent_hash`, not by filename, so a clock skew that produced an out-of-order filename does not affect chain correctness. Readers that walk the directory newest name first, such as `doc log` and the history fallback of `doc get`, also link each file by its content hash, so a parent that sorts out of place is still found, and they fall back to reading the whole stream if the walk cannot link the chain.

The cost of `append` is storage. Every patch is preserved forever. A document that sees a thousand small patches accumulates a thousand tx files plus the state-tree snapshot. Git's packfile compression helps — a small patch is genuinely small — but the tree still has a thousand files in one directory. The [Storage Layout](Concepts-Storage-Layout) page covers the directory sharding that limits per-directory bloat across documents, but the per-document tx directory still grows linearly with patch count. The `ledgerdb maintenance snapshot` command (`internal/app/maintenance/snapshot_service.go`) bounds the cost of reading such a stream, not its size: on demand, it appends a `MERGE` transaction carrying the full document to every stream whose replay would exceed `--threshold` transactions (default 50), so a read that rebuilds from history starts there, and every earlier file stays. Nothing removes old transactions from the tree today; [History Compaction](ADR-History-Compaction) is the proposed design for that.

## How `amend` works

In `amend` mode every transaction overwrites the prior tx file. The store sets the tx file name to a fixed constant — `domain.TxCompactFile` is `"current.txpb"` (`internal/domain/storage.go:7`). The put/patch/delete services still read the current head hash (`PutService.Put` at `internal/app/doc/service.go:67-77`; `DeleteService.Delete` and `PatchService.Patch` do the same) but leave `parent_hash` empty. They hand the head they read to the store as `ExpectedStreamHead`, and `checkStreamHead` refuses the write with `ErrHeadChanged` if the stream moved in between. Of two concurrent writes to one document, one lands and the other fails with a retryable conflict (exit code 4) instead of silently replacing the first.

The `parent_hash` field in amend-mode transactions is always empty. The chain length is always one. There is no history to walk, no prior state to recover. `git log main` shows only the newest commit, because each commit has no parent (see below); the reflog of `refs/heads/main` still records one entry per write until maintenance expires it. The tree at any point in time holds only the latest version of every document.

Inside the store, the amend path takes an additional shortcut in `Store.writeTxCommit` (`internal/infra/gitrepo/tx_store.go:521-545`):

```go
parentRef := baseRef
if s.historyMode() == domain.HistoryModeAmend {
    parentRef = nil
}
```

The new commit is written with **no parent**, even though the previous commit still exists on disk. This means there is no parent chain across writes: the previous commits stay reachable only through the reflog, and git's garbage collection prunes them once maintenance has expired those reflog entries. The behaviour is intentional — amend mode is for users who want a working document store with a single most-recent revision per record, not a history-bearing audit trail. The git layer still gives you bit-for-bit reproducibility of any committed state, but it does not retain prior states.

The patch path in amend mode also rewrites the patch as a snapshot. `PatchService.Patch` at `internal/app/doc/patch_service.go:118-129` distinguishes the two modes:

```go
if s.historyMode == domain.HistoryModeAmend {
    snapshot, err := s.canonicalizer.Canonicalize(ctx, updatedDoc)
    if err != nil { return PutResult{}, err }
    tx.Op = domain.TxOpMerge
    tx.Snapshot = snapshot
} else {
    tx.Op = domain.TxOpPatch
    tx.Patch = canonicalPatch
    tx.ParentHash = headHash
}
```

In amend mode the patch is computed (the new document body is materialised) but only the resulting snapshot is persisted as a `MERGE` op. The patch instruction itself is discarded. This is consistent with the rest of amend mode — there is no surviving history that a downstream consumer could replay the patch against, so storing the patch would be storing garbage.

## Choosing a mode

The trade is audit fidelity versus storage cost and operational simplicity.

`append` is the right choice when the repository's value is the audit trail. Use cases: regulated event sourcing, configuration change logs, agreement records that must remain provably unmodified, scientific datasets with full provenance. In these the size growth is the point — every prior version stays addressable by hash.

`amend` is the right choice when the repository's value is the current state with no need to recover earlier revisions. Use cases: small document databases that just happen to want git-native deployment, intermediate caches, ephemeral or rebuild-anytime data. The integrity verifier still runs and the `db.yaml` manifest still records the mode; what you lose is `doc log` (returns one entry), `doc revert` (no prior tx to revert to), and `ledgerdb integrity verify --deep` (deep-mode rehydration is trivially correct because every chain has one element). An amend-mode repository with a remote also gets a sync conflict on every update of a document that origin already holds; see the replication section below.

Switching modes after init is not supported by the CLI as a single command. The closest path is `ledgerdb backup` to keep the old repository, a fresh `ledgerdb init --history-mode <other>`, and writing the current state of every document into it. `ledgerdb truncate` does not help: it records a plan and removes no data. `ledgerdb repair manifest` does not switch either: it records the mode the documents already have, and forcing another value only makes `db.yaml` contradict the tree. There is no in-place migration because changing the mode changes the meaning of every tx file under `tx/`; the safer story is "fresh repo, replay your most recent state".

## The mode is repository-wide

Worth flagging explicitly because the surface looks per-call: every put/patch/delete service constructor takes a `historyMode` argument (visible in the CLI wireup in `internal/cli/cmd_doc.go`, for example `newDocPutCmd`), and so does the store (`gitrepo.StoreOptions.HistoryMode`), which uses it for the tx file name, the parent-hash check and the commit parent. The CLI plumbs it through from `RootOptions.HistoryMode`, which the persistent pre-run sets from the manifest (`internal/cli/root.go:57-66`). The SDK does the same: `New` in `pkg/ledgerdbsdk/client.go` resolves the mode from the manifest and rejects an explicit `Config.HistoryMode` that disagrees (`ErrManifestMismatch`). There is no per-call override; if you set the wrong mode at init, the way out is a full re-init.

## Mode interactions with replication

`db.yaml` is not versioned by git, so a clone does not receive the mode as a file. LedgerDB detects it from the documents instead: a sampled stream holding `tx/current.txpb` means amend, anything else append. `ledgerdb clone` writes the detected `db.yaml`, and a repository cloned another way is detected again on every command until it has one. If collections disagree, commands fail and ask for `ledgerdb repair manifest`.

In amend mode every write creates a root commit, which is never a fast-forward of what origin holds. `ledgerdb sync`, and the auto-sync around writes, therefore integrates each write by replaying it without a common ancestor, and treats every document in the local commit as changed. Documents that origin lacks are added, and identical ones are skipped. A document that origin holds with different content, which includes every update of an existing document, is a conflict: the command exits 4 and keeps the local commit under `refs/ledgerdb/conflicts/<timestamp>`. `ledgerdb sync --on-conflict ours` then publishes the local versions, and `theirs` keeps origin's; until one of them runs, every later auto-synced write still commits locally and then exits 4 on the same conflict.

The conflict message says why and points to append mode (`SyncConflictError.AmendMode` in `internal/domain/errors.go`), and `ledgerdb doctor`'s `remote` check warns about an amend-mode repository that has `refs/remotes/origin/main`, even when `main` is in step with it (`checkRemote` in `internal/app/doctor/service.go`). Use append mode for a repository that syncs.

Two repositories on different modes cannot share a remote sanely: their streams have different shapes, and format detection reports a tree whose collections disagree as ambiguous. The expected discipline is "one repository, one mode, one set of consumers". See [Replication](Concepts-Replication) for the protocol layer.

## See also

- [Transactions and TxV3](Concepts-Transactions-And-TxV3) for the on-wire format
- [Storage Layout](Concepts-Storage-Layout) for the on-disk effect of each mode
- [Conflict Resolution](Concepts-Conflict-Resolution) for how the head check interacts with CAS retries
- [Documents and Collections](Concepts-Documents-And-Collections) for the put/patch/delete service surface
