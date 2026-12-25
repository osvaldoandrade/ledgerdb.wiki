# Integrity and Verification

A LedgerDB repository is tamper-evident because every transaction's hash is a function of its bytes, every transaction's `parent_hash` field points at the SHA-256 of the predecessor's bytes, and every transaction is stored in git's content-addressed object database. Changing a single byte of a historical transaction would change its hash, which would invalidate every descendant in the per-document chain and (separately) invalidate the git object's address. The system catches both classes of damage with the `ledgerdb integrity verify` command, backed by the verification service at `internal/app/integrity/verify_service.go`.

This page explains what `integrity verify` does, what `--deep` adds, how `--incremental` limits a run to what changed, how the verifier walks each stream's chain between head and genesis, and how the optional commit signing makes commits non-repudiable. It does not cover the on-wire transaction format — that is [Transactions and TxV3](Concepts-Transactions-And-TxV3) — nor the chain semantics — that is [Versioning and Causality](Concepts-Versioning-And-Causality).

## What this page does not cover

Operational guidance on when to schedule verification, how to surface its output to a monitoring system, or how to integrate signing keys with corporate PKI. Those belong to the operator surface. This page is the conceptual model of what the verifier checks and why those checks are sufficient.

## The verification surface

The CLI command (`internal/cli/cmd_integrity.go:28-109`) is:

```
ledgerdb integrity verify [--deep] [--incremental | --since <commit>] [--workers N] [--fail-on-issues]
```

It enumerates every document stream on `main` (with `--incremental` or `--since`, every stream changed since a commit) and reports any issue it finds, with each issue labelled by one of ten codes (`internal/app/integrity/verify_service.go:18-28`, plus `state_mismatch` in `state_check.go:19`):

- `head_read` — the `HEAD` file is unreadable, or points at a tx file that does not exist
- `head_missing` — the stream directory exists but has no `HEAD`
- `tx_read` — the stream's tx files cannot be read
- `tx_missing` — the tx directory holds no tx file
- `tx_decode` — a tx file is not valid TxV3 protobuf
- `tx_invalid` — a tx decoded successfully but failed `domain.Transaction.Validate`
- `chain_invalid` — the parent-hash chain is broken (cycle, duplicate hash, missing predecessor)
- `orphan_tx` — there are tx files that the chain does not reference
- `rehydrate_failed` — `--deep` mode could not replay the chain into a valid document
- `state_mismatch` — `--deep` mode found a `state/` entry that does not hold the document rebuilt from the stream, or could not read it

The CLI emits the issues either as human-readable lines or as JSON when `--json` is set: `streams`, `valid` and `issues` (one entry per issue, with `stream_path`, `code` and `message`; omitted when there are none), plus `mode`, `base_commit`, `commit`, `verified_ref` and `ref_updated` for incremental and `--since` runs. By default the command exits 0 and reports issues only in its output. With `--fail-on-issues` it exits 4 (`kind: "conflict"`) when any issue is found, so schedulers and alerting can act on the exit code. Combining `--incremental` with `--since`, or naming a `--since` commit that cannot be resolved, is a validation error (exit 2). Operators wire it into their backup and replication workflows as the canary signal — a single run that returns clean over the full repo means everything is hash-consistent, no commit has been edited in place, no blob is missing, no chain has been broken.

`--incremental` verifies only the streams that changed since the last successful incremental run. The run compares the `documents/` subtree of `main` (and, with `--deep`, the `state/` subtree) with the commit recorded in `refs/ledgerdb/verified` (`refs/ledgerdb/verified-deep` for deep runs) and skips every subtree whose hash did not change, so its cost is proportional to what changed. The comparison is by tree content, not history, so it also works in amend mode. When no issue is found, the ref advances to the verified commit. The first run, or a run whose recorded commit no longer exists, verifies everything. Shallow and deep runs keep separate refs, so a shallow run never lets a later deep run skip streams that were never rebuilt. `--since <commit>` verifies the streams changed since that commit and records nothing.

## The verification walk

The git store resolves `main` once and reads every stream in a single pass over that snapshot (`ScanStreams` at `internal/infra/gitrepo/stream_list.go:110-169`), handing each stream to a pool of workers that run `verifyStream` (`verify_service.go:248-283`). The walk is:

1. **Load the head**. The head hash is the SHA-256 of the tx blob the stream's `HEAD` file points at. If the read fails or `HEAD` is absent, emit `head_read` / `head_missing` and stop.
2. **Load all tx blobs**. Every `*.txpb` file under `tx/`. If there are none, emit `tx_missing` and stop.
3. **Build an index**. A `chain.Index` (`internal/app/chain/index.go`) decodes each blob, validates it via `domain.Transaction.Validate`, rehashes the bytes and keys the entry by the hash. Bail on the first decode or validate failure with `tx_decode` or `tx_invalid`. Bail on duplicate hashes with `chain_invalid` (`duplicate tx hash <hash>`) — two tx files with identical bytes, which the chain could not tell apart.
4. **Walk the chain from head**. `Index.Chain` follows `parent_hash` pointers backwards, tracking visited hashes. Cycle → `chain_invalid` ("cycle detected at <hash>"). Missing predecessor → `chain_invalid` ("missing tx <hash>"). Otherwise produce an ordered list of entries from head to genesis.
5. **Check for orphan transactions**. If the chain has fewer entries than the index (some blob exists in `tx/` but is not reachable from head via parent-hash), emit `orphan_tx` with a count. Orphans are not corruption in the chain sense — the document's current state is intact — but they do indicate something wrote a transaction that never became part of the linear history, which is a signal worth surfacing.
6. **If `--deep`, replay the chain and compare it with `state/`**. `verifyDeep` (`verify_service.go:287-309`) replays the whole chain oldest first (`chain.Replay` in `internal/app/chain/rehydrate.go`), so every patch must apply, even one that a later snapshot hides from readers. PUT seeds a snapshot. PATCH applies via the JSON Patch executor. DELETE clears the document. MERGE either replaces (snapshot variant) or applies a patch. Any error — a patch path failure, a patch or merge without a base document, a patch applied to a deleted document — yields `rehydrate_failed`. The rebuilt head is then compared with the stream's `state/` entry, and a difference yields `state_mismatch`. The comparison is semantic (key order, whitespace and number spelling such as `1.50` against `1.5` are ignored), because state snapshots are canonicalized while a rebuilt document is the raw output of JSON patches.

The shallow check is cheap: one blob read per tx, one SHA-256 per tx, plus the chain walk. The deep check is expensive in proportion to chain length and document size, because every patch must actually run through the patcher. On a repository with millions of small documents and short chains, shallow scales fine; deep scales linearly with total history.

## Why the rehydration check matters

A chain can be hash-consistent without being applicable. Concretely: a PATCH transaction's `patch` payload might reference a path that does not exist in the document the chain has produced so far. The encoding would still validate, the SHA-256 would still chain correctly, the parent-hash check would pass. Only when you actually try to apply the patch do you discover the inconsistency.

This is exactly the gap `--deep` covers. The rehydration is a faithful replay; if it fails, the chain may be byte-consistent but it is semantically broken. The likely causes are operator error (manually editing a tx file, then recomputing parent_hash by hand without re-running the actual patch logic — except that recomputing parent_hash without re-encoding is impossible, so this is mostly hypothetical) or a bug in an older LedgerDB release that produced a syntactically valid but semantically broken sequence.

The same holds for the `state/` entry that `doc get` and the sidecar's state mode read: it is written alongside the stream, and only `--deep` checks that it still holds the document the stream produces.

For production use, run the default (shallow) check frequently, with `--incremental` so each run covers only what changed, and `--deep` periodically. The shallow check is the fast canary; the deep check is the thorough audit.

## The verifier's tradeoffs

The verifier reads in one pass and verifies in parallel: git reads happen while the store holds the repository handle, and decoding, hashing and replay run on `--workers` goroutines (default: the number of CPUs). Issues are reported in stream path order whatever the scheduling. A full run still reads every stream and every tx, so for a repository with millions of documents it is slow but bounded; `--incremental` makes routine runs proportional to what changed. The workload is read-only (an incremental run only moves its own ref) and respects `ctx.Done()`, so a long-running verify can be cancelled cleanly.

The verifier reads from the bare repository's tree (the committed state at `refs/heads/main`), not from a checked-out worktree. `main` is resolved once at the start of the scan, and each tx file is read out of the git object database. This means the whole run sees one consistent snapshot — the one named by the ref when the run started — even if a concurrent writer is producing new commits underneath; those commits are covered by the next run.

The verifier does not re-verify git objects against their object IDs, and packed objects are not rehashed on read either: LedgerDB's pack reader, like git and go-git, trusts the pack index. Every inflated object is checked against its declared size and zlib checksum, so damaged bytes usually fail the read, and a damaged tx blob also breaks the chain, because its content hash no longer matches the parent link that points to it. A full object check is `git fsck`, run with the system git; `ledgerdb maintenance run --fsck` runs the faster `git fsck --connectivity-only`, which checks that every reachable object exists without reading blobs. The verifier's contribution is the parent-hash chain check and the optional rehydration, both of which git does not know about.

## Commit signing

Commit signing is opt-in via the `--sign` flag (or `LEDGERDB_GIT_SIGN=true`) and an optional `--sign-key` (or `LEDGERDB_GIT_SIGN_KEY`); a non-empty key turns signing on by itself. The CLI reads them in `internal/cli/root.go` (environment defaults at lines 36-37, flags at 74-75), and `newGitStore` (`internal/cli/gitstore.go`) passes them to the store as `StoreOptions{SignCommits, SignKey}`. When signing is enabled, `Store.writeTxCommit` (`internal/infra/gitrepo/tx_store.go:521-545`) shells out to the system `git commit-tree -S` (`commitTree` at `tx_store.go:583-633`) instead of calling `writeUnsignedCommit`, because go-git does not expose the GPG/SSH signing path internally. The write's objects are published first, since `git commit-tree` reads the tree from disk. `ledgerdb sync` creates new commits when it replays local work onto the remote. A replayed commit whose original was signed is signed again the same way, with `--sign-key` when given and otherwise git's default signing key, even when the sync runs without `--sign` (`commitReplayed` in `internal/infra/gitrepo/sync.go`). Replayed commits whose originals were unsigned, and the commits `--on-conflict ours` writes, are signed only when signing is enabled for the sync itself (`--sign` or `LEDGERDB_GIT_SIGN`). If signing fails, the sync fails before it moves `main` or pushes. Auto-sync runs with the flags of the write it follows.

The signed commit carries a detached signature in the commit object, validated by `git verify-commit` or any compatible tool. The verifier does not currently check signatures itself — `ledgerdb integrity verify` does not run `git verify-commit` — but the signature is preserved in the object database and propagates via `git push`/`fetch`. Verifying signatures is a separate operator workflow, typically a wrapper script that runs `git log --pretty=format:'%H %G?'` and filters for non-good results.

Signing gives non-repudiation: a signed commit is provably from the holder of the signing key. Combined with the hash chain, this means a downstream auditor can verify both that a sequence of transactions is hash-consistent and that each commit in the sequence was signed by a known operator. The combination is what makes LedgerDB suitable for regulated workloads — the chain prevents silent tampering, the signature prevents anonymous tampering.

The performance cost of signing is one fork-and-exec of `git commit-tree` per write (plus GPG/SSH agent round-trips). For interactive CLI use this is unmeasurable. For batch ingestion it adds milliseconds per commit. The choice to shell out rather than implement signing inline is a deliberate scope decision — duplicating GPG/SSH signing in Go is non-trivial and would have to track upstream protocol changes.

## What gets caught vs what does not

The verifier catches:

- Byte-level corruption of any tx blob (rehash check fails, chain walk fails)
- Manual deletion of a tx blob the chain references (`missing tx` error)
- A tx blob whose parent_hash points at a hash not present in the stream (`missing tx`)
- A chain that loops back on itself (`cycle detected`)
- A tx blob that decodes but violates the domain validation rules (e.g. wrong payload shape for the op)
- Under `--deep`, a chain that cannot be replayed coherently
- Under `--deep`, a `state/` entry that does not hold the document its stream produces (`state_mismatch`)

It does not catch:

- A commit whose signature has been stripped (signing verification is operator-side)
- A push to a divergent ref that landed via `--force` (the verifier verifies the current state; it cannot detect that the history was rewritten)
- A consumer that misinterprets a transaction (the verifier checks structure, not meaning)
- Bit-rot on the SQLite sidecar (the sidecar is not part of integrity; it can be rebuilt)
- Replay attacks where a transaction is re-encoded by an attacker who controls the writer (the chain only proves who knew the previous hash; if the attacker is the writer, they know all previous hashes)

The last point is worth flagging. Hash chains prove that history has not been altered after the fact; they do not prove that history was never under attacker control to begin with. Commit signing is the answer to that — a signed chain proves both integrity and origin.

## Periodic verification as policy

A LedgerDB-shaped deployment typically runs verification on three schedules:

1. **Pre-backup**: before `ledgerdb backup` runs, verify the source repo so the backup is not a snapshot of an already-corrupted state.
2. **Post-restore**: `ledgerdb restore` runs `integrity verify --deep` on the restored repository unless `--skip-verify` is given, and removes the target when the verify fails (exit code 4). `ledgerdb backup verify <file>` runs the same restore and check in a temporary directory, which proves a backup restorable without touching anything.
3. **Periodic full-deep**: scheduled nightly or weekly across the production cluster's primary repository. Catches gradual disk degradation, accidental tampering, and any class of bug that produces a hash-consistent but semantically broken chain.

The verify command's output is structured (JSON via `--json`) and small, so feeding it into a monitoring or alerting pipeline is a one-script job; with `--fail-on-issues`, the exit code alone (4) carries the signal. The expected steady state is zero issues across all streams; any issue at all is a "wake an operator" event.

`ledgerdb doctor` is the operational counterpart and does not walk chains. It inspects the repository without modifying it and reports one line per check — `main` readable and pointing to a commit, `db.yaml` consistent with the documents tree, loose objects, pack count, stale lock files, `gc.auto`, divergence from `refs/remotes/origin/main`, sidecar lag (with `--db`) and the outcome of the last `maintenance run` — and exits 0, 1 or 2 for ok, warn or critical. A complete health check runs both: `doctor` for the state of the store, `integrity verify` for the content of the chains.

## See also

- [Transactions and TxV3](Concepts-Transactions-And-TxV3) for what the SHA-256 chain is computed over
- [Versioning and Causality](Concepts-Versioning-And-Causality) for the parent-hash semantics the verifier walks
- [Storage Layout](Concepts-Storage-Layout) for where the verifier finds streams to walk
- [Replication](Concepts-Replication) for why backups should be preceded by a verify
- [Architecture Overview](Concepts-Architecture-Overview) for the verifier's place in the call stack
