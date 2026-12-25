# Operations: Point-in-Time Recovery

> **Status:** Design proposal. Nothing on this page is implemented as of v0.3.2, and `ledgerdb --help` lists no `pitr` command; see the open questions at the end and Epic [#7](https://github.com/osvaldoandrade/ledgerdb/issues/7) for the implementation tracker.

LedgerDB today has no native point-in-time recovery. The supported restore path is a backup: `ledgerdb backup` writes a sealed archive (a git bundle of every ref plus `db.yaml`, `collections/` and `migrations/`, with the SHA-256 of every file), `ledgerdb backup verify` proves that it restores, and `ledgerdb restore` restores it into a new directory and runs `integrity verify --deep` on the result. That gives you the state at the moment the backup was taken, nothing else. There is no way to say "roll the live repo to the state it was in immediately after transaction `tx_id=…` was applied" or "give me the state as of `2026-05-12T14:30:00Z`."

This page documents the planned approach. The mechanism it leans on — replay of deterministic TxV3 blobs onto a snapshot — is already possible by hand today; what is missing is the CLI and the snapshot-tagging cron job. Since v0.3.0, `ledgerdb sync` contains a replayer that rewrites commits on top of another tip with their transaction blobs unchanged (`internal/infra/gitrepo/sync.go`).

## Definition

We define PITR as:

> Given a target `tx_id` *or* a wall-clock timestamp, produce a repo state equivalent to the moment **just after that transaction was applied** to the canonical `refs/heads/main` history.

Two LedgerDB properties make this tractable:

- Every transaction is a TxV3 blob with deterministic `TxID` and `Timestamp` fields (see [TxV3 Format](IO-TxV3-Format) and `internal/domain/tx.go`). Replay is reproducible.
- Every commit on `refs/heads/main` corresponds to exactly one transaction (the commit message is `ledgerdb tx <txID>`, written by `writeUnsignedCommit` in `internal/infra/gitrepo/tx_store.go`, or by `git commit-tree -S` when commits are signed). The Git DAG **is** the transaction log in `append` mode. In `amend` mode every commit has no parent, so only the latest one stays reachable.

## Why this is needed

- **Recover from a bad write.** A buggy migration applies 50k incorrect patches. Without PITR, restoring means re-loading yesterday's backup and manually re-applying everything else that happened since. With PITR, you rewind to the transaction immediately before the bad batch.
- **Investigate a historical state.** Audit, forensic, and compliance queries often need "what did the ledger look like at time T". Today this requires spinning up a fresh repo from a backup that happened to be near T.
- **Test/staging snapshots.** Recreating production state at a known transaction boundary is the standard way to reproduce a customer issue.

## Approaches considered

Three approaches were considered. They are not mutually exclusive — the recommendation combines two of them.

### A. Replay from backup

Keep a periodic full backup. On PITR request, restore the backup into a recovery repo and walk forward through `refs/heads/main` (in the live repo or a fresher backup), replaying TxV3 blobs into the recovery repo until reaching the target `tx_id` or timestamp.

- Non-destructive to the live repo — you build a separate recovery output.
- Replay is reproducible because TxV3 is deterministic.
- Works for "I want a snapshot at T to investigate" use cases where you do not want to disturb production.

Costs: bounded by backup retention (if your oldest backup is 30 days old and you need a state from 60 days ago, this fails) and linear in transactions since the backup.

### B. Rewind in place

Use Git directly: find the commit whose message is `ledgerdb tx <target_tx_id>`, `git update-ref refs/heads/main <commit-before-target>` to rewind the live repo (it is bare, so there is no working tree for `git reset --hard`).

- Cheap: O(1) regardless of history depth.
- Does not need a separate backup as a starting point.

Costs: destructive (drops every transaction after the target), and it breaks replication. A LedgerDB clone that already has the later commits sees the rewound `main` as an ancestor of its own, so its next `ledgerdb sync` pushes them back and undoes the rewind; auto-sync runs that sync around every write. Git mirrors that fetch with a forced refspec (`git clone --mirror`) follow the rewrite silently. Making the rewind stick means re-mirroring every replica (see the anti-patterns on [Replication and HA](Ops-Replication-HA) about `git push --force`).

### C. Snapshot branches / tags

Run a cron job that tags `refs/heads/main` daily:

```
pitr/2026-05-12   -> <commit hash of main at midnight UTC>
pitr/2026-05-11
pitr/2026-05-10
```

PITR by day is then `git branch recovery-2026-05-12 pitr/2026-05-12` (`ledgerdb init` and `ledgerdb clone` create bare repositories, so there is nothing to check out). Trivial to implement (one cron + `git tag`), O(1) lookup, tags reach git mirrors with `git fetch`, non-destructive. LedgerDB's own fetch, used by `ledgerdb sync` and auto-sync, fetches only `main` and no tags.

Costs: coarse granularity (a daily tag gives 24h of imprecision), and tags accumulate forever unless pruned.

## Recommendation: A + C combined

Neither approach alone is satisfactory. The combination is:

1. **Daily snapshot tags (Approach C)** as the coarse-grained checkpoint.
2. **Forward replay from the nearest snapshot (Approach A)** to reach the exact target `tx_id` or timestamp.

### Recovery flow

Given a target (either `tx_id=…` or `time=…`):

```
1. Find the most recent pitr/<date> tag at or before the target.
2. Create a recovery branch from that tag:
     git branch recovery-<id> pitr/<date>
3. Walk forward through refs/heads/main commits, in order, applying their
   TxV3 blobs to the recovery branch via the normal PutTx path
   (internal/infra/gitrepo/tx_store.go).
4. Stop at the target tx_id (exact match) or at the last tx whose
   Timestamp <= target_time.
5. Run `ledgerdb integrity verify --deep` on the recovery branch to
   confirm the hash chain is intact
   (internal/app/integrity/verify_service.go).
```

### Why this combination

- **Bounded replay cost.** Replay is bounded by the snapshot interval (24h of transactions max), not by the full history depth.
- **Non-destructive.** Production `refs/heads/main` is untouched. The recovery branch is a separate ref you can inspect, copy out, or promote.
- **Reproducible.** Deterministic TxV3 fields guarantee that replaying the same commits in order produces the same hashes — verified by the integrity service.
- **Works on every git mirror.** Tags reach mirrors with `git fetch`, so any mirror can serve the recovery without round-tripping to the primary. Clones that only run `ledgerdb sync` do not receive the tags.

### Configurable snapshot cadence

Daily is a default, not a constraint. Operators tune the tag frequency to their RPO target for granular recovery: high-volume / low-RPO deployments tag hourly (`pitr/2026-05-12T14`), audit / cold storage workloads tag weekly. The tradeoff is tag accumulation vs replay window.

## Wire-format implications

PITR depends critically on TxV3 being deterministic:

- `TxID` is canonical and stable per transaction.
- `Timestamp` is set at write time and carried in the blob.
- `ParentHash` chains each transaction to its predecessor on the same stream (`internal/domain/tx.go`).
- The integrity verifier already re-derives every hash from blob content alone and validates the chain (`IssueChain`, `IssueOrphanTx` in `internal/app/integrity/verify_service.go`).

Because of these properties:

- Replaying the same TxV3 blobs in commit order on top of the same snapshot **must** produce a bit-identical history. If it does not, that is a bug in the replay machinery, not an ambiguity in the wire format.
- No new wire-format fields are required for PITR. The existing TxV3 is sufficient.

This is an important property to preserve: any future TxV3 evolution that introduces non-determinism (random IDs, server-time-of-replay fields, etc.) **breaks PITR** and must be reviewed against this design.

## Open questions

These are open and should be resolved when the implementation epic is opened.

1. **Cost of replaying multi-million-tx histories.** Even bounded by a 24h snapshot interval, a high-throughput LedgerDB instance could have hundreds of thousands of transactions per day. Is sequential `PutTx`-style replay fast enough, or does the implementation need a bulk-import path that skips per-tx CAS retries? (`--durability relaxed`, meant for bulk imports, already skips the barrier and the device flush, but still moves the ref once per write.)
2. **Integration with history retention** (#81, deferred). Today `ledgerdb truncate` only records a plan and two branches; it removes no data, so every PITR target remains reachable. If history compaction ships ([ADR: History Compaction](ADR-History-Compaction)), a PITR target that falls *before* a compaction checkpoint must fail loudly (or fall back to a cold backup), and the two features must agree on a shared retention metadata field.
3. **CLI surface.** Proposed:
   ```
   ledgerdb pitr --to <tx_id>           # recover to exact tx
   ledgerdb pitr --to <RFC3339-time>    # recover to nearest tx <= time
   ledgerdb pitr --to <tx_id> --branch recovery-foo
   ledgerdb pitr --list-snapshots
   ```
   Open: should `--to` default to "recovery branch" or "in-place rewind"? Strong recommendation: branch by default; in-place must require an explicit `--destructive` flag.
4. **State-tree updates during replay.** The state entry (written by `writeTxBlobs` in `internal/infra/gitrepo/tx_store.go`) is updated alongside each transaction. Since v0.3.0 a put or a delete stores the stream transaction's own bytes as its state entry; a patch stores a `merge` snapshot built from the transaction (same `tx_id` and timestamp, no `parent_hash`). Replay must reproduce these state updates faithfully — confirm that re-running the same TxV3 against the recovery branch produces the same state blob hashes.
5. **Signed commits.** When `SignCommits` is enabled (the write path then signs with `git commit-tree -S`), replayed commits will have new signatures (different committer time / signer key). `ledgerdb sync` already works this way: it signs a replayed commit again when the original was signed or the sync runs with `--sign` (`writeSignedCommit`), so their signatures change and their transaction blobs do not. Is this acceptable for audit purposes, or does the recovery branch need to carry the *original* signed commits via `git cherry-pick`?
6. **Replication of recovery branches.** Should `pitr/*` tags and `recovery-*` branches propagate to mirrors automatically, or be namespaced so operators opt in?

## Out of scope

- **Implementation.** This page is a design statement. No code lands until the implementation epic resolves the open questions above.
- **Backup tooling.** PITR assumes backups exist; producing them is an ops concern handled by `ledgerdb backup` and `ledgerdb backup verify`, or by your standard Git mirror / object-storage pipeline. The sample workflow at `.github/workflows/backup.yml.example` shows the expected shape.
- **GC interactions.** git never prunes objects a `pitr/*` tag points to, and in `append` mode those commits stay reachable from `main` anyway. In `amend` mode a tag is the only lasting reference to an older commit: once the tag is deleted, maintenance eventually prunes that snapshot. Operational guidance for `gc` and tag retention must be written when PITR ships.

## See also

- [Replication and HA](Ops-Replication-HA) — the failover playbook that PITR complements.
- [Integrity and Verification](Concepts-Integrity-And-Verification) — the deep verifier that asserts replay produced a coherent chain.
- [TxV3 Format](IO-TxV3-Format) — the deterministic on-disk format PITR depends on.
- [History Modes](Concepts-History-Modes) — append vs amend; amend-mode repositories do not retain the history PITR rewinds through.
- `internal/infra/gitrepo/tx_store.go` — the write path that replay must mimic.
- `internal/app/integrity/verify_service.go` — the verifier that validates the replayed branch.
