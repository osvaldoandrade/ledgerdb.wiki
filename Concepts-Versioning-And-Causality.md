# Versioning and Causality

Every document in LedgerDB carries its own version history as a hash-linked chain of TxV3 blobs. The chain head is named by a one-line `HEAD` file under the document's stream directory; each transaction's `parent_hash` field names its predecessor. This is the smaller of two graphs the system maintains: each per-document chain is single-parent and grows by one link per write, while the git commit graph that ties documents together can in principle hold branches and merges (the LedgerDB CLI does not currently produce them in steady-state, but a manually-merged remote can introduce them). The two graphs together are the system's notion of causality.

This page explains the per-document version model, how the chain is built and consulted, what happens when two writers concurrently target the same document, and where the design draws the line between causality (which writes preceded which) and wall-clock time (which writes happened first by the clock). It does not cover the CAS retry mechanism that resolves the simplest race — that is [Conflict Resolution](Concepts-Conflict-Resolution) — nor the on-wire transaction format — that is [Transactions and TxV3](Concepts-Transactions-And-TxV3).

## The per-document chain

A document with `(collection=users, doc_id=alice)` lives at the path computed by `domain.StreamPath`. Under that directory sits `HEAD` plus `tx/`. The chain at any moment is:

```
HEAD -> tx/<latest>.txpb (txN)
        txN.parent_hash = sha256(txN-1 encoded bytes)
        tx/<prev>.txpb (txN-1)
        txN-1.parent_hash = sha256(txN-2 encoded bytes)
        ...
        tx/<first>.txpb (tx0)
        tx0.parent_hash = ""  (genesis)
```

The data structure is a singly-linked list pointing backwards in time, with the head named by a separate file. The list is materialised twice — once in the filenames under `tx/`, ordered approximately by wall-clock time via the `<unix_ns>_<op>` naming convention (`txFileName` at `internal/infra/gitrepo/tx_store.go:640-653`), and once in the parent-hash chain reachable from `HEAD`. The two orderings can disagree under clock skew or unusual race interleavings; the chain is authoritative.

The chain logic lives in its own package, `internal/app/chain`, shared by the read path, maintenance, integrity verification and disaster recovery. The full walker is `chain.Index.Chain` (`internal/app/chain/index.go:73-90`), over an index of every tx file of the stream keyed by content hash:

```go
func (x *Index) Chain(head string) ([]Entry, error) {
    var out []Entry
    visited := make(map[string]struct{}, len(x.byHash))
    for current := head; current != ""; {
        if _, seen := visited[current]; seen {
            return nil, cycleErr(current)
        }
        visited[current] = struct{}{}

        entry, ok := x.byHash[current]
        if !ok {
            return nil, missingErr(current)
        }
        out = append(out, entry)
        current = entry.Tx.ParentHash
    }
    return out, nil
}
```

`VerifyService` uses it for integrity checks. The other services that need the chain — `GetService` for the fallback rebuild path when the state tree is missing, `LogService` for `doc log`, `RevertService` and `SnapshotService` — first walk the stream lazily (`chain.Follow`, directly or through `chain.Load`): newest file name first, accepting a blob only when its content hash is the link the chain needs next, and stopping as soon as they have what they need, the newest self-contained transaction for a rebuild or one page for `doc log`. When such a walk cannot link the chain, they fall back to the full index. The walker is forgiving in one direction (missing or duplicate transactions are surfaced as errors, not silently skipped) and strict in the other (cycles are detected before they would hang).

## How a write extends the chain

The chain grows by one link per accepted transaction. The mechanism is:

1. The write service (`PutService`, `PatchService`, `DeleteService`) reads the current head hash for this stream.
2. The new transaction is constructed with `ParentHash = headHash` (in `append` mode; see [History Modes](Concepts-History-Modes) for `amend`).
3. The transaction is encoded and hashed. The hash becomes the new head.
4. `Store.PutTx` enters the CAS loop. Each attempt verifies that the on-tree head still equals the expected `ParentHash` and the head the service read (`checkStreamHead` at `internal/infra/gitrepo/tx_store.go:330-347`), then composes the new tree, commits it, and moves `refs/heads/main` with a compare-and-swap under git's lock-file protocol.
5. If the CAS fails because the ref moved, the loop reloads the base tree and re-checks. If the re-checked head no longer matches `ParentHash` — meaning some other writer landed a transaction on this exact stream in the gap — the inner check fires and `domain.ErrHeadChanged` is returned at once, without further attempts. If main keeps moving for other documents, the write gives up after five attempts with the same error. The CLI exits 4 (`conflict`, `retryable: true`) in both cases.

The chain is therefore append-only with respect to a single primary writer. Two writers racing on the same document either serialise (the second one read the head after the first one landed, and chains on it) or the loser observes `ErrHeadChanged` and must decide whether to re-issue. The decision is the application's; LedgerDB does not auto-rebase a patch.

## The wider commit graph

Each per-document chain is one slice of a larger graph: the git commit graph on `refs/heads/main`. A single commit may touch many documents in principle, but a commit written by `doc put`, `patch`, `delete` or `revert` touches exactly one document, its history-tree files plus its state-tree files, and `maintenance snapshot` also writes one commit per document. The commit graph carries no per-document semantics — it is the bookkeeping that makes the ref CAS atomic across documents — but it does carry the wider notion of "what state was the whole repository in at this commit?".

In steady state the commit graph is linear: each commit's parent is the previous commit. `writeUnsignedCommit` (`tx_store.go:547-571`) sets `commit.ParentHashes = []plumbing.Hash{baseRef.Hash()}` so this is the default. The exception is `amend` mode, which explicitly clears the parent (`writeTxCommit`, `tx_store.go:521-525`), producing a sequence of orphan commits. The other exception is replication: a `git pull` followed by a manual `git merge` against a divergent remote could create a merge commit, which the index service explicitly rejects with `ErrMergeCommitUnsupported` (`internal/infra/gitrepo/index_source.go:311-313`). `ledgerdb sync` never creates one: it fast-forwards, or replays the local commits on top of origin's main, reusing their transaction bytes, and it refuses to replay a local history that contains merge commits. The system's expected discipline is that one repository has one primary writer at a time and that replicas integrate with `ledgerdb sync` (a rebase, never a merge) — see [Replication](Concepts-Replication).

## Causal vs wall-clock time

Two timestamps live on every transaction:

- `tx.Timestamp` is `time.Now().UnixNano()` at the moment the write service constructs the transaction. It is wall-clock, system-local, and unreliable across machines.
- The filename `<unix_ns>_<op>.txpb` derives from the same value. It governs filesystem ordering and nothing else.

Neither timestamp is used for causal ordering. The causal order is the parent-hash chain. A transaction with timestamp T+100ms whose parent hash is the genesis is older — in causal terms — than a transaction with timestamp T whose parent hash is the second tx of the same stream. Two places show the difference.

First, the history-mode indexer applies commits in the order they landed on `refs/heads/main`, oldest first, and sorts only the transactions inside one commit by `(timestamp, tx_id)` (`decodeTxs`, `internal/app/index/service.go:373-394`). A commit written by LedgerDB carries at most one transaction per document, so clock skew between writers does not reorder a document's history in the sidecar; the timestamps only order transactions of different documents that share a commit, such as the root commit of an amend-mode repository. The state-mode indexer (`syncState`, `internal/app/index/service.go:296-332`) does not replay transactions at all: it reads the materialised state tree directly, where each document has only one current snapshot.

Second, the `doc log` output orders entries by chain walk (head-first), which is the causal order. The timestamp is reported as a field but does not drive the ordering. A consumer that joins `doc log` output with externally captured timestamps should be aware that the two may disagree on order under skew.

## A diverge/merge example

The commonest race in a multi-writer setup is two writers reading the same head and trying to append independently:

```mermaid
flowchart LR
    classDef tx fill:#eef,stroke:#449
    classDef bad fill:#fee,stroke:#944

    Genesis[tx0: PUT name=Alice]:::tx
    Tx1[tx1: PATCH age=30]:::tx
    Tx2A[tx2a: PATCH age=31]:::tx
    Tx2B[tx2b: PATCH city=NY]:::bad

    Genesis -->|parent_hash| Tx1
    Tx1 -->|parent_hash| Tx2A
    Tx1 -.->|parent_hash| Tx2B

    HEAD[HEAD] --> Tx2A
```

Writer A loads head = `tx1` and submits `tx2a` with `parent_hash = sha256(tx1)`. Writer B loads head = `tx1` at the same moment and submits `tx2b` with the same parent hash. Both CAS attempts target `refs/heads/main`; whichever lands first wins. Suppose A wins. B's retry reloads the base tree, sees that the stream head is now `tx2a`, computes that `tx2a != tx1 == B.ParentHash`, and returns `ErrHeadChanged` to the calling application (exit code 4, `retryable: true`, from the CLI; `ledgerdbsdk.ErrHeadChanged` from the Go SDK).

In the diagram, the dotted line from `tx1` to `tx2b` is the parent-hash relationship that B believed in. The tree never accepted `tx2b`, so it has no on-disk presence: a write stages its blobs in memory and publishes them, as one pack, only once it holds the ref lock and its compare succeeded, so B's losing write leaves nothing in the object database. No `HEAD` file points at `tx2b` and no `tx/` directory references it. (A signed write publishes its objects before it takes the ref lock, so with `--sign` a losing write can leave unreachable objects behind, which garbage collection removes.)

The application that issued B's write now has a choice. It can re-issue with a fresh load of the head (`HEAD` is now `tx2a`, B re-loads, re-applies its patch to the new state, and submits `tx2c` whose parent is `tx2a`). It can give up. It can present the conflict to a human. LedgerDB does not auto-merge concurrent patches because there is no general policy for the merge — a patch that adds `city=NY` to a document that another writer just changed `age` on may or may not be safe to apply blindly. The application owns the policy. See [Conflict Resolution](Concepts-Conflict-Resolution) for the patterns.

A genuine diverging branch — one where both writes land and create a fork in the per-document chain — does not exist in normal operation. Two clones that wrote the same document while apart do not fork it when they integrate with `ledgerdb sync`: the sync stops on a conflict (exit code 4), preserves the local commits under `refs/ledgerdb/conflicts/<timestamp>`, and leaves the choice to `--on-conflict theirs` (keep origin's version) or `ours` (write the local version as a new transaction on top of origin's head, so the stream keeps one valid chain). The only way to produce a fork is to merge divergent ref histories with `git merge`. The merged tree then holds both transaction files under one `HEAD`; `ledgerdb integrity verify` reports the one that is off the head chain as `orphan_tx`, and the indexer outright refuses to process the merge commit. The design discourages this pattern.

## Reverting and the chain

The `ledgerdb doc revert` command (`internal/app/doc/revert_service.go`, wired in `newDocRevertCmd` in `internal/cli/cmd_doc.go`) does not delete or rewrite prior transactions. It writes a new transaction whose payload matches the state at a chosen ancestor, named by `--tx-id` or `--tx-hash`: a put of that document, or a delete when the chosen transaction is a tombstone. The new transaction's `parent_hash` is the current head — it does not point back to the chosen ancestor directly. The chain therefore grows by one link, the snapshot copy at the chosen state, and the document's logical state becomes equivalent to a past version without losing the intervening history. From an integrity-verifier perspective this is just another transaction; from a causal perspective the revert is itself a new event that the system can later log, audit, or further patch.

This is the same pattern git itself uses with `git revert` versus `git reset`. LedgerDB only supports the `revert` semantics; there is no `reset` that rewinds the chain in place. (The `ledgerdb truncate` operator command — `internal/app/dr/truncate.go` — does not rewind anything either. It records a truncation plan, removes no data, and leaves `main` untouched: with `--yes` it creates a safety branch at main's tip and a branch holding a commit that records the plan. Removing old history is the subject of [History Compaction](ADR-History-Compaction), a proposed design that is not implemented.)

## Schema versions on the chain

`schema_version` is a transaction field but the chain semantics ignore it. LedgerDB sets it only for collections that enforce their schema (`collection apply --enforce-schema`): it is `sha256:` plus the first 16 hex digits of the hash of the schema that accepted the write. The integrity verifier does not check that consecutive transactions share a schema, and the indexer copies the value into the SQLite `schema_version` column without interpreting it. Changing a collection's schema rewrites no transaction, whether it is done with `collection apply` or with `ledgerdb migrate apply` (`internal/app/migrate/service.go`), which applies numbered schema files from `migrations/` in order and records them in `db.yaml`; documents written earlier keep the version they were accepted under. Migrating documents to a new shape is the application's job, done with normal writes, and the causality story is unchanged — a migration transaction is a normal transaction whose payload happens to be the migrated form of an earlier one.

## See also

- [Transactions and TxV3](Concepts-Transactions-And-TxV3) for the encoded form whose hash this chain is built from
- [Conflict Resolution](Concepts-Conflict-Resolution) for the CAS loop and what to do on `ErrHeadChanged`
- [Storage Layout](Concepts-Storage-Layout) for where the chain lives on disk
- [Integrity and Verification](Concepts-Integrity-And-Verification) for the rehash-and-walk validator
- [History Modes](Concepts-History-Modes) for what `amend` does to the chain
