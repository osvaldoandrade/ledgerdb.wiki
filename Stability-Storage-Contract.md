# Stability: Storage Contract

LedgerDB has consumers that read its storage directly instead of going through the CLI or the SDK. A desktop consumer, for example, computes stream paths itself, lists `state/` with `git ls-tree`, reads the SQLite sidecar with its own driver, and refuses repositories whose tree has unexpected roots. This page lists the storage and output surfaces those consumers depend on. They are frozen **now**, ahead of v1.0, in addition to the surfaces listed in [v1.0 Contract](Stability-V1).

The rule for every change is the same: **additive and opt-in**. New files, tables, columns, JSON fields and flags are allowed. Renaming, removing or changing the meaning of anything below requires a migration plan and an explicit release note, and existing repositories must keep working with the new binary.

## Git tree layout

| Surface | Contract |
| --- | --- |
| Tree roots | The tree of `refs/heads/main` contains only `documents` and `state`. Consumers reject other roots (at least one consumer's bootstrap reconciliation does). Metadata must not be added as a new root. |
| Stream hash | `HDSHash(collection, docID) = hex(sha256(collection + "/" + docID))`. |
| Stream paths | `documents/<collection>/DOC_<hash>` (flat) or `documents/<collection>/<hash[0:2]>/<hash[2:4]>/DOC_<hash>` (sharded); the same under `state/`. |
| Stream files | `HEAD` holds the path, relative to the stream, of the head transaction (`tx/<unixnano>_<op>.txpb` in append mode, `tx/current.txpb` in amend mode). `state/.../tx/current.txpb` always holds the latest state transaction (a snapshot or a tombstone). |
| Transactions | TxV3 protobuf bytes (see [v1.0 Contract](Stability-V1)); `parent_hash` is the SHA-256 of the parent transaction's stored bytes. Readers ignore `parent_hash` on state entries. Since v0.3.0 a put or delete stores the same bytes in the stream and in `state/`, so both paths point to one git blob. |
| Format detection | A repository without `db.yaml` is detected from the tree: a `DOC_*` directly under a collection means flat, two levels of two hex characters means sharded, and `tx/current.txpb` inside a stream means amend. Consumers may rely on this rule, and the binary applies it too, to every collection: when collections disagree it refuses to guess (exit 2) and asks for `ledgerdb repair manifest`. |

## Git object storage

Only the logical content above is contracted, not how git stores it. Since v0.3.0 a write stores the objects it creates in one pack (`objects/pack/pack-<sha1>.pack` and `.idx`, the standard version 2 formats; the index is byte-for-byte what `git index-pack` writes) instead of loose files, and compaction merges small packs. Any git implementation reads them. Consumers must not assume that recent objects are loose, and tools that decide when to gc by counting loose objects must count packs as well (`maintenance run --json` reports `pending_objects`).

Compaction runs while other processes read: it publishes the merged pack, then deletes the packs it replaced. On Windows, where a file another process holds open cannot be deleted, a replaced pack can stay behind. Before v0.3.2 that could leave the `.pack` file of a replaced pack without its `.idx`, or the reverse. Since v0.3.2 a pack whose `.pack` file cannot be deleted stays whole and a later compaction merges it again, so compaction leaves at most an `.idx` without its `.pack`. git and LedgerDB ignore a pack file without its index and an index without its pack file, and when an object is missing they list the pack directory again (LedgerDB, since v0.3.1, for as long as the set of packs keeps changing). A consumer that reads packs with its own code must do both. go-git v5 fails every packed read while a pack file without its index exists, so for its own go-git reads LedgerDB hides those files from go-git and reloads the pack indexes for as long as the set of packs keeps changing.

Since v0.3.2 `maintenance run` deletes a pack file without its index, or an index without its pack file, with the companion files of its pack, once it was last modified more than an hour ago (a younger one may belong to a pack that is still being written); a pack that has a `.keep` file is left alone. `maintenance run --json` reports the count in `orphan_packs_removed`.

## SQLite sidecar

The sidecar is a rebuildable projection, but this minimum is contracted because consumers query it directly:

- `ledger_index_state(id INTEGER PRIMARY KEY, last_commit TEXT, last_state_tree TEXT)`: one row with `id = 1`. `last_commit` equals the `refs/heads/main` commit the projection reflects.
- `collection_registry(collection TEXT PRIMARY KEY, table_name TEXT)`.
- Per-collection tables named by `collection_registry.table_name` with at least `doc_id`, `payload` (JSON; read with `CAST(payload AS TEXT)`), `tx_hash`, `tx_id`, `op`, `schema_version`, `updated_at` (Unix nanoseconds) and `deleted` (0/1).
- The file uses WAL journaling. Readers should open it read-only and tolerate `SQLITE_BUSY` during checkpoints.

Additional tables (`ledger_index_meta`, `ledger_index_violations`) and columns may appear at any time. The bytes of a freshly created empty sidecar are **not** contracted: they changed when WAL and `ledger_index_meta` became the default, and the file header records the version of the SQLite library that created it, so they change with every SQLite upgrade. Any consumer that fingerprints an empty sidecar must update that fingerprint when it upgrades LedgerDB; checking that the sidecar holds no documents is more robust.

## CLI JSON

The `--json` payloads and exit codes are contracted (see [v1.0 Contract](Stability-V1)). Consumers currently depend on:

- `doc get --json` → `{"doc", "tx_hash", "tx_id", "op"}`;
- `doc put|delete --json` → `{"commit", "tx_hash", "tx_id"}`;
- `status --json`;
- `index sync --json`;
- `inspect blob --json`;
- `integrity verify --json`.

Errors are written to stderr as JSON objects with `code` (the exit code), `kind`, `message` and, since v0.3.0, `retryable`; sync conflicts add `details` (`docs`, `conflicts_ref`, `local_head`, `remote_head`). Exit codes are `1` internal, `2` validation, `3` not found and `4` conflict. Use `retryable` to decide whether to retry; do not match on message text.

Invalid input exits `2` with kind `validation`. Since v0.3.2 that includes a payload or patch that is not JSON (the message starts with `invalid JSON: `), a JSON Patch that is malformed or does not apply (`invalid patch: `), and usage mistakes: an unknown command, subcommand or flag, a flag value that does not parse or has no value, the wrong number of arguments, an argument a command does not take, a missing required flag, and `doc put` or `doc patch` given neither its JSON (`--payload`, `--ops`) nor `--file`, or both. An empty argument is still accepted. Earlier releases exited `1` (`internal`) for these, except that a command that takes no arguments ran without the one it was given, and a command group given an unknown subcommand printed its help and exited `0`. With `--json`, an error raised before the flags are parsed, such as an unknown command, is printed as JSON as well.

`doctor` is the exception to these codes: it exits with the health it reports, `0` ok, `1` warn, `2` critical. Since v0.3.2 its `remote` check warns for a repository in the amend history mode that has `refs/remotes/origin/main`, because every update of a document the remote already has stops the sync (see [History Modes](Concepts-History-Modes)).

The contract tests in `internal/cli/contract_test.go` freeze these shapes, and those of `init`, `collection apply`, `clone` and `version`. A change that breaks them fails CI.

## Upgrading consumers

Consumers that pin the binary (for example by its release SHA-256) upgrade deliberately. Each release that touches a surface on this page lists it under **Storage contract** in its release notes (its section of `CHANGELOG.md`), with the consumer-side change needed, if any. A pinned hash can be checked against the release's `SHA256SUMS.txt` and, since v0.3.1, against its signed build provenance (`gh attestation verify <file> --repo osvaldoandrade/ledgerdb`; README, "Verifying a release").
