# Conflict Resolution

LedgerDB has one concurrency primitive between writers at the storage layer: compare-and-swap on the git reference `refs/heads/main`. Every document write — put, patch, delete, revert, `maintenance snapshot` — funnels through the same CAS loop in `Store.PutTx` (`internal/infra/gitrepo/tx_store.go:125-219`), and `ledgerdb sync` moves `main` with the same compare-and-swap. (`truncate` never moves `main`, it only creates two new branches; `collection apply` and `migrate apply` write files beside the git data and create no commit.) There is no row-level lock, no document-level lock, no per-collection lock. Writers do hold the repository lock `ledgerdb.lock` shared, but that lock only keeps maintenance, which takes it exclusively, out of their way. Writers in one process are serialized by the process's repository handle; writers in different processes race. Two writes that target the same document race against each other; two writes that target different documents in the same repository also race against each other, because they update the same ref. The CAS loop handles both. This page explains how.

## What this page covers

The mechanics of optimistic concurrency on the ref, what the retry loop does, what the exhaustion path looks like, why patches do not auto-merge, how the JSON Patch path (`internal/infra/jsonpatch/patcher.go`) interacts with the CAS guard, which conflicts are worth retrying, and which conflict handling is planned rather than built. It does not cover the per-document parent-hash chain — that is [Versioning and Causality](Concepts-Versioning-And-Causality) — nor the details of replication-time conflicts between divergent clones — that is [Replication](Concepts-Replication), summarized here under "Interaction with auto-sync".

## The two layers of conflict check

There are two checks on the write path and they fire at different scales.

The **outer check** is the CAS on `refs/heads/main`. LedgerDB moves the ref with git's lock-file protocol (`updateRefCAS` and `beginRefUpdate` in `internal/infra/gitrepo/refupdate.go`): create `refs/heads/main.lock` exclusively, read the current value (loose ref, then `packed-refs`), compare it with the commit the write was built on, write the new value into the lock, publish the write's objects, rename the lock over the ref and append a reflog entry. A mismatch, or a lock held by another writer, returns an error wrapping go-git's `storage.ErrReferenceHasChanged`; a lock left behind by a crashed writer is reclaimed once it is 30 seconds old. If two writers each compose a new commit with the same base ref and try to update, the first wins and the second sees `storage.ErrReferenceHasChanged`. The PutTx loop catches that, sleeps a jittered backoff (`sleepWithBackoff` at `tx_store.go:449-460`), reloads the base, and retries. The retry budget is `casMaxRetries = 5` (`tx_store.go:31`). Five attempts with full-jitter sleeps between them — up to 25 ms, 50 ms, 100 ms and 200 ms — add at most 375 ms of sleeping before the loop gives up and returns `ErrHeadChanged`, with the ref error kept in the chain. The test-only `casRetryHook` (`tx_store.go:50`) is the observability seam that the concurrency tests use to verify how many retries actually fired.

The **inner check** is the per-stream head verification, `checkStreamHead` at `tx_store.go:330-347`:

```go
func (s *Store) checkStreamHead(write doc.TxWrite, currentHead string) error {
    if s.historyMode() != domain.HistoryModeAmend && currentHead != write.Tx.ParentHash {
        return domain.ErrHeadChanged
    }
    switch write.ExpectedStreamHead {
    case "":
        return nil
    case doc.ExpectNoStream:
        if currentHead != "" { return domain.ErrHeadChanged }
    default:
        if currentHead != write.ExpectedStreamHead { return domain.ErrHeadChanged }
    }
    return nil
}
```

After each base-ref reload, the loop reads the head of *this specific document's stream* and compares it to the parent hash the caller computed back in the put/patch/delete service, and to the head the caller read (`ExpectedStreamHead`; amend mode stores no parent hash, so this second comparison is what protects it). If they no longer match — meaning another write to this document landed after the caller read its head — the inner check rejects the write immediately. This is the lock-step guard that prevents two patches against the same document from silently overwriting each other.

The combination is what makes the system safe under concurrent writes. The outer check catches the broad case (any concurrent writer to any document); the inner check catches the narrow case where the broad check would have passed (the ref moved because of an unrelated write) but applying the current write would still violate the per-document chain invariant.

## When the loop retries successfully

The common case is the broad one. Two writers in different processes, A and B, target different documents in the same repository. A's CAS lands first. B's CAS sees a moved ref, retries, reloads the base tree, finds that B's stream's head has not actually changed (the head check passes — A modified a different document), composes a new commit on top of A's, and the CAS succeeds. From B's caller's perspective, the operation completed normally, possibly after some milliseconds of jitter. The application sees no retry. The blobs are written once, before the first attempt (`writeTxBlobs` at `tx_store.go:224-265`), because they do not depend on the base commit; each attempt only rebuilds the trees and the commit, and an attempt that loses the CAS drops what it staged.

The narrow case is when A and B target the same document. A wins the ref CAS; B retries, reloads the base tree, finds that the head of *this* stream is now A's transaction (which differs from the parent hash B encoded into its own transaction), and the inner check fires `ErrHeadChanged`. The inner check is not retried — another attempt would read the same head — so B's caller sees the error at once. The CLI reports it with exit code 4, `kind: "conflict"` and `retryable: true`: running the same command again reads the new head and builds a new transaction on it. Whether that is what the application wants is its decision: re-issue with a freshly loaded head, give up, or surface the conflict to a human. There is no built-in auto-merge.

## Exponential backoff with full jitter

The sleep between retries uses the AWS-pattern full-jitter formula at `tx_store.go:462-468`:

```go
func jitteredBackoff(attempt int) time.Duration {
    maxDelay := int64(casBackoffBase) << attempt
    if maxDelay <= 0 {
        return casBackoffBase
    }
    return time.Duration(rand.Int64N(maxDelay))
}
```

The delay is `rand[0, base << attempt)` — i.e. uniformly distributed between zero and the exponentially growing cap. The all-zero-delay possibility is intentional; it lets a writer that lost the first race get back in immediately if the load is light, while staying out of phase with other retriers when contention is high. The cap doubles with each retry: 25 ms, 50 ms, 100 ms, 200 ms. The fifth attempt is the last one and is not followed by a sleep. This is small enough that an interactive CLI feels responsive on a successful retry, large enough that genuine contention does not produce a tight retry spin.

The 5-attempt budget is a balance. More retries would tolerate higher contention at the cost of higher worst-case latency. Fewer would surface conflicts faster but force the application to handle the retry path more often. The number is tunable in code (`casMaxRetries` and `casBackoffBase` at `tx_store.go:31-32`), not via configuration; the benchmarks in `internal/infra/gitrepo/tx_store_bench_test.go` and the concurrency tests in `tx_store_concurrency_test.go` exercise it, and `TestCASWaitIsBounded` in the benchmark file fails when the five attempts or the 375 ms bound change.

## Divergence is explicit

The system's design choice is that divergence between intended writes is visible to the application, not silently reconciled. When B's patch fails because A's write reshaped the document, B's caller is the right place to decide what should happen. Three patterns recur in practice.

The first is **read-modify-write retry**. The application catches `ErrHeadChanged`, re-issues the read (via `doc get` or the SDK equivalent), recomputes the desired patch against the new state, and re-issues the write. If the field B wanted to change is independent of what A changed, the second attempt usually succeeds. At the repository level, auto-sync does something similar for whole commits: it fetches before the write and, after it, replays the write onto anything pushed meanwhile, as long as no document changed on both sides (see "Interaction with auto-sync" below).

The second is **CRDT-style merging at the application layer**. If the document's schema supports it — counters, sets, last-writer-wins maps — the application can reissue the patch by computing it against the new state. The JSON Patch executor in `internal/infra/jsonpatch/patcher.go` is a thin wrapper around `evanphx/json-patch`; it has no merge semantics of its own. CRDT-inspired hooks would live above this layer, in application code that re-derives the patch from the new head rather than blindly retrying the original. Built-in CRDT modes are planned, not shipped: Epic [#88](https://github.com/osvaldoandrade/ledgerdb/issues/88) proposes per-collection modes (last-writer-wins, OR-set, counter), a `ledgerdb merge-log` transcript and a `ledgerdb conflicts` command. None of these exist in the current release; LedgerDB never merges concurrent changes to one document.

The third is **explicit conflict surfacing**. A workflow that requires a human decision — say, two operators editing the same configuration — should not retry; it should report "the document changed under you, here is the new state, here is what you tried to do, decide". The CLI reports `ErrHeadChanged` (`stream head changed`, exit code 4) for exactly this reason, and the application re-reads the document to show the new state.

## Why patches don't auto-rebase

A JSON Patch is a sequence of RFC 6902 operations: `add`, `remove`, `replace`, `move`, `copy`, `test`. Re-applying the original patch to a changed base is **not** semantically equivalent to applying it to the original base; it may succeed against a different document, fail with a path-not-found error, or worse, succeed with a different meaning (a `replace` on `/items/0` after another writer prepended an item now replaces the wrong element). There is no general algorithm to detect "patch is safe to retry"; the application knows what the patch was meant to do.

LedgerDB therefore returns `ErrHeadChanged` rather than retrying the patch internally. The patcher itself runs once per write against the current document state — `PatchService.loadCurrentDoc` (`internal/app/doc/patch_service.go:169-200`) loads the document, then the patcher applies, then the patch transaction is written to the stream and the patched document to `state/`. If the CAS loop retries, the patch is *not* re-applied; the encoded transaction bytes were finalised before the loop started. This means that a CAS retry on a patch only re-runs the tree-update part, not the patch computation, which is the right thing: re-applying the patch against a moved head would be the silent merge that the design forbids.

If the application wants to retry the patch against a new head, the right path is to catch `ErrHeadChanged` and re-call `Patch` (from the CLI, run `doc patch` again) — which will reload the head, re-apply the patch to the new base, re-encode, and re-enter the CAS loop.

`ledgerdb sync` follows the same rule across replicas: replay re-applies a local commit only to documents the remote did not touch, and reports every other document as a conflict instead of re-applying its patch.

## Interaction with auto-sync

The `--sync` flag (controlled by `LEDGERDB_AUTO_SYNC`, default true) wraps every write in a fetch before and a sync after (`runWithAutoSync` at `internal/cli/autosync.go:13-24`). The fetch fast-forwards local `main` to origin's main when that discards nothing, so the write is usually built on the latest remote head. It does not eliminate contention — a remote writer can land a commit between our fetch and our push — but it pulls the conflict surface forward in time.

The sync after the write (`Store.Sync` in `internal/infra/gitrepo/sync.go`) first tries a plain fast-forward push. When origin moved in between, it fetches again and replays the local commits on top of origin's main; each replayed commit keeps its transaction bytes, so hashes and per-document chains stay valid. This is safe to do automatically because replay only applies a local change to a document the remote did not touch since the histories diverged. A document changed on both sides is a conflict and is never merged: the command exits 4, local `main` keeps the write, the local tip is also saved under `refs/ledgerdb/conflicts/<timestamp>`, and `ledgerdb sync --on-conflict theirs|ours` resolves it. [Replication](Concepts-Replication) describes sync and both policies in full.

`ledgerdb push` does no integration: a push rejected because the remote is ahead returns `domain.ErrSyncConflict` (`Store.Push` at `internal/infra/gitrepo/push.go:46-52`), the wire-side equivalent of `ErrHeadChanged`, and the expected response is `ledgerdb sync`.

## The full conflict matrix

```mermaid
flowchart TB
    Start[Write attempt] --> ReadHead[Read stream head]
    ReadHead --> Build[Build tx with parent_hash = head]
    Build --> WriteBlobs[Stage blobs in the write's pack]
    WriteBlobs --> LoadBase[Load base ref + tree]
    LoadBase --> HeadCheck{currentHead == ParentHash<br/>and ExpectedStreamHead?}
    HeadCheck -- yes --> UpdateTree[Compose new tree]
    HeadCheck -- no --> SameDoc[Conflict on this document]
    UpdateTree --> Commit[Write commit object]
    Commit --> CAS[Lock refs/heads/main and compare]
    CAS -- ok --> Publish[Publish pack, move ref] --> Done[Return PutResult]
    CAS -- ErrReferenceHasChanged --> Budget{Attempts < 5?}
    Budget -- yes --> Sleep[Jittered backoff] --> LoadBase
    Budget -- no --> Fail[Return ErrHeadChanged]
    SameDoc --> Fail
```

There are exactly two terminal failure modes from the CAS loop: `ErrHeadChanged` from the inner same-document check, and `ErrHeadChanged` from exhausting the outer retry budget. Both surface the same error to the caller because both represent "the world moved under you in a way you must decide about", and the response is the same either way: re-read and decide. The exhausted budget keeps `storage.ErrReferenceHasChanged` in the error chain (its message reads `stream head changed: ...`), so a Go caller that cares can tell contention on `main` from a concurrent change to the document.

Every conflict exits with code 4 and `kind: "conflict"`. With `--json`, the error object on stderr also says whether running the same command again can succeed as is (`NormalizeError` in `internal/cli/errors.go`):

- `retryable: true` — `ErrHeadChanged` (either failure mode above); `ErrRepoBusy` ("repository is busy"), when the repository lock could not be taken in time (a writer waits 30 seconds for maintenance; `maintenance run` waits `--lock-timeout` for writers); and `ErrRemoteChanged`, when origin kept moving through every attempt of a sync.
- `retryable: false` — `ErrSyncConflict`: a rejected push, or a sync that found documents changed on both sides (reported with `details`). These need a sync or a conflict policy, not a blind retry.

## What is not provided

- **No row locks.** There is no way to acquire a lock on a document and hold other writers off. A long-running transformation that must be atomic against concurrent writes has to do it at the application layer (e.g. with an external lease service). `amend` mode is no way around the head check: it stores no parent hash, but every write still declares the head it read (`ExpectedStreamHead`) and fails with `ErrHeadChanged` when that head moved.
- **No transactional multi-document commits from the CLI.** A single `doc put` writes one document plus its state-tree mirror. There is no `doc put-many` that commits N documents in one tree update from the CLI surface today. `Store.PutTx` takes one document per call, and every path that writes documents uses it that way: `maintenance snapshot` writes one commit per stream it compacts.
- **No automatic merge of one document's divergent versions.** `ledgerdb sync` replays local commits onto the remote when they touch different documents, but a document changed on both sides needs `--on-conflict theirs` or `--on-conflict ours`. LedgerDB never creates a `git merge` commit, and the indexer rejects merge commits (`internal/infra/gitrepo/index_source.go:311-313`).
- **No built-in CRDT modes.** Per-collection merge semantics are planned under Epic [#88](https://github.com/osvaldoandrade/ledgerdb/issues/88) and are not part of the current release.

## See also

- [Versioning and Causality](Concepts-Versioning-And-Causality) for the parent-hash chain the inner check enforces
- [Transactions and TxV3](Concepts-Transactions-And-TxV3) for what gets encoded before the CAS loop runs
- [Replication](Concepts-Replication) for `ledgerdb sync`, `ErrSyncConflict` and the conflicts refs
- [Storage Layout](Concepts-Storage-Layout) for what tree updates look like under contention
- [Architecture Overview](Concepts-Architecture-Overview) for the broader call stack
