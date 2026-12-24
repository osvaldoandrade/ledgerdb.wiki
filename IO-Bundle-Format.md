# IO Bundle Format

For cold transport, LedgerDB packages a git bundle of the repository together with the repository files git does not version (`db.yaml`, `collections/`, `migrations/`), an optional snapshot of the SQLite sidecar, and a JSON manifest that records the SHA-256 of every archived file, all wrapped in a gzipped tar archive. The result is a single file an operator can move with `scp`, attach to a ticket, push to object storage, or burn to optical media. On the receiving side, `ledgerdb restore` verifies the archive, fetches every ref into a fresh bare repo, and runs the integrity verifier before declaring success. This page documents the archive layout, the metadata schema, the commands that write and read it (`backup`, `backup verify`, `restore`), and `truncate`, which follows the same safety-net approach.

The bundle wire format itself is the standard git bundle format (`*.bundle`), produced by `git bundle create --all` and consumed by `git bundle verify` and `git fetch`. LedgerDB does not extend or alter it; the wrapper packages the bundle with the files a usable restore needs and with metadata that lets the restore step validate every byte without trusting the bundle file in isolation.

The implementation surface:

- `internal/infra/gitrepo/bundle.go` — the `Bundle` and `RestoreBundle` methods on `gitrepo.Store`.
- `internal/app/dr/backup.go` — `BackupService.Backup` and the tar packaging.
- `internal/app/dr/restore.go` — `RestoreService.Restore`, `RestoreService.VerifyBackup` and the tar extraction.
- `internal/app/dr/archive.go` — the list of repository files archived and the rules for entry names.
- `internal/app/dr/types.go` — the manifest schema, constants, and error types.
- `internal/infra/sqliteindex/snapshot.go` — the `VACUUM INTO` snapshot of the sidecar.
- `internal/infra/gitrepo/truncate.go` — the history-truncate operation that also leans on git refs for safety.
- `internal/cli/cmd_backup.go`, `cmd_restore.go`, `cmd_truncate.go` — the CLI bindings.

## Archive layout

A LedgerDB backup is a gzipped tar. The current layout is format v2 (`BackupFormatVersion = 2`, `internal/app/dr/types.go:10-20`), written since 0.3.0. Its entries come in this order:

```
ledgerdb-backup-<utc>.tar.gz
├── repo.bundle               (git bundle: every ref, every reachable object)
├── repo/db.yaml              (LedgerDB manifest from the source repo)
├── repo/collections/...      (per collection: schema.json, indexes.json, policy.json)
├── repo/migrations/...       (migration files)
├── sidecar/<file name>       (optional, with --include-sidecar: VACUUM INTO snapshot of the SQLite sidecar)
└── backup.json               (manifest: format version, versions, sizes and SHA-256 of every other entry)
```

Entries under `repo/` exist only for the files the source repository has. Every entry is a regular file; there are no directory or link entries.

The `backup.json` entry is written last (`writeArchive`, `backup.go:284-319`), so the file list it carries describes exactly the bytes that were archived and no source file has to be read twice. A reader that only wants the manifest still has to stream through the archive to reach it.

Format v1, written by 0.2.x and still restorable, had `backup.json` first, then `repo.bundle`, a top-level `db.yaml` and the optional `sidecar/` entry, and recorded a hash for the bundle only. It did not carry `collections/` or `migrations/`.

The default filename pattern is `ledgerdb-backup-<utc>.tar.gz` where `<utc>` is `20060102T150405Z` formatted (`defaultBackupName`, `backup.go:142-144`). The operator can override the output path via `--output` (`-o`); both relative and absolute paths are supported and are resolved with `filepath.Abs` so the recorded `output_path` in the result is unambiguous.

## The manifest

`BackupManifest` and `BackupFile` (`internal/app/dr/types.go:89-107`):

```go
type BackupManifest struct {
    FormatVersion   int       `json:"format_version"`
    CreatedAt       time.Time `json:"created_at"`
    SourceRepoPath  string    `json:"source_repo_path"`
    BundleHash      string    `json:"bundle_hash"`
    BundleSize      int64     `json:"bundle_size"`
    LedgerDBVersion string    `json:"ledgerdb_version"`
    IncludesSidecar bool      `json:"includes_sidecar"`
    // Files lists every archive entry except backup.json (v2 and later).
    Files []BackupFile `json:"files,omitempty"`
}

type BackupFile struct {
    Name   string `json:"name"`
    Size   int64  `json:"size"`
    SHA256 string `json:"sha256"`
}
```

- `format_version` (`BackupFormatVersion = 2`) — the tar layout version, bumped whenever the structure changes. Restore reads versions 1 and 2 and rejects anything else, a missing version included, so an older binary cannot misread a newer archive (`finish`, `restore.go:427-474`).
- `files` (v2) — every entry except `backup.json`, with its size and SHA-256, computed from the exact bytes written into the archive. Restore requires the archive to hold exactly these entries, with matching sizes and hashes.
- `bundle_hash` — SHA-256 hex of the bundle file. In v2 it repeats the hash of the `repo.bundle` entry in `files`; in v1 it is the only hash the archive records.
- `bundle_size` — the bundle's byte size. A v1 restore cross-checks it when it is set; a mismatch fails restore with `ErrInvalidBackup`.
- `created_at` — UTC timestamp the backup was produced. Informational; restore does not check it.
- `source_repo_path` — the absolute path of the source repository at backup time. Informational; restore does not require this match.
- `ledgerdb_version` — the version of the binary that wrote the archive (`buildinfo.ResolvedVersion`), so an operator inspecting an old archive can tell which release produced it.
- `includes_sidecar` — true when the archive embeds the sidecar.

The manifest is JSON-encoded with two-space indentation (`backup.go:302`) so an operator can `tar -xOzf ledgerdb-backup-<utc>.tar.gz backup.json | jq` to inspect a backup before restoring it. The shape is stable across minor versions; new fields are additive (`files` was added in v2).

## The backup flow

`BackupService.Backup` (`backup.go:69-128`) does the following in order:

1. Normalise the repo path (`paths.NormalizeRepoPath`).
2. With `--include-sidecar`, require `--sidecar-path`; the CLI only accepts the two flags together.
3. Resolve the output filename (default if empty, absolute otherwise).
4. Create a temporary staging directory; defer removal.
5. If the sidecar is included, snapshot it first, with `VACUUM INTO` (`sqliteindex.SnapshotTo`). Taking it before the bundle means that, as long as `main` has only moved forward since the sidecar's last sync, every commit the snapshot has indexed is also in the bundle.
6. Call `Bundler.Bundle(ctx, repoPath, stagingDir/repo.bundle)`. The bundler is `gitrepo.Store`, which shells out to `git bundle create <path> --all` (`bundle.go:19-36`). go-git does not expose `bundle create`, so the system `git` binary is required.
7. List `db.yaml` and every file under `collections/` and `migrations/` (`collectRepoFiles`, `backup.go:181-210`). Symlinks to regular files are archived by content; any other non-regular file fails the backup instead of being left out silently.
8. Stream everything into a gzip-compressed tar written to a temporary file next to the destination, hashing each entry as it is copied. A source file that shrinks or grows while it is archived fails the backup. `backup.json`, with every size and hash, goes last.
9. Close the tar writer and the gzip writer, checking their errors (they write the final blocks and the gzip footer), fsync the file, rename it over the output path and fsync the directory. A failed backup never leaves a partial archive at the output path and never replaces a previous backup stored there.
10. Return `BackupResult`: output path, bundle hash and size, timestamp, format version, number of hashed files, and LedgerDB version.

`ledgerdb backup verify <file>` checks an archive without keeping a copy: it verifies every recorded hash, restores into a temporary directory, runs a deep integrity verify there and removes the copy. It exits with code 2 when the archive is invalid and 4 when the restored repository fails verification.

The sidecar embedding is conditional. When `--include-sidecar` and `--sidecar-path` are both set, the snapshot is archived as `sidecar/<basename>` (`sidecar/index.db` when the base name cannot be used as an entry name). The CLI defaults to **not** embedding the sidecar (`--include-sidecar` defaults to false, `cmd_backup.go:66`) because the sidecar is rebuildable from the bundle; see [Sidecar embedding](#sidecar-embedding) for what restore does with it.

The `git bundle create --all` command captures every ref the repository has — `refs/heads/main`, any `refs/remotes/*` that happen to be there, LedgerDB's bookkeeping refs under `refs/ledgerdb/` (sync conflicts, incremental verification), plus the truncate branches (`refs/heads/ledgerdb-backup-pretruncate-*` and `refs/heads/ledgerdb-truncated-*`). The bundle includes only objects reachable from those refs, so unreferenced objects (e.g. orphan commits left by `amend` mode that maintenance has not pruned yet) are not shipped. This is generally the desired behaviour — the receiver should not need objects that the source itself does not consider reachable.

## The restore flow

`RestoreService.Restore` (`restore.go:45-122`) reads format v1 and v2 archives. Nothing is written to the target before every hash the archive records has been checked:

1. Validate the input path; require it to be set.
2. Resolve the target path (default `restored-<utc>` in cwd).
3. Refuse a target that exists and is not an empty directory (`checkRestoreTarget`, `restore.go:183-202`).
4. Create a staging directory; defer removal.
5. Read the whole archive into the staging directory, hashing every entry as it is copied (`extractArchive`, `restore.go:246-291`):
   - Every entry must be a regular file with a safe, unique name: no absolute paths, `.` or `..` elements, backslashes or NUL.
   - `backup.json` is read into memory (at most 16 MiB) and `repo.bundle` is staged.
   - Under `repo/`, only `db.yaml`, `collections/...` and `migrations/...` are accepted. Anything else, such as `hooks/` or `config`, fails the restore: written into a git directory, it could run code or redirect remotes.
   - `sidecar/` entries are hashed and discarded.
   - The gzip stream is read to its end, which checks its CRC and length.
6. Validate the archive against `backup.json` (`finish`, `restore.go:427-474`). A v1 archive must match its `bundle_hash` (and `bundle_size` when set). A v2 archive must hold exactly the entries `files` lists, each with the recorded size and SHA-256. Any other `format_version` is rejected.
7. Call `BundleRestorer.RestoreBundle(ctx, bundlePath, absTarget)`. The restorer (`gitrepo.Store`) creates the bare repository through `Store.Init`, with the same configuration as `ledgerdb init` (`HEAD` pointing at `refs/heads/main`, `gc.auto=0`, `receive.autogc=false`, `core.logAllRefUpdates=true`), runs `git bundle verify <path>`, then `git fetch <path> 'refs/*:refs/*'`, then `git symbolic-ref HEAD refs/heads/main` (`bundle.go:45-71`).
8. Copy the staged repository files into the target (`installRepoFiles`, `restore.go:527-544`): `db.yaml`, `collections/` and `migrations/` from a v2 archive, the top-level `db.yaml` from a v1 archive.
9. Unless `--skip-verify`, run the integrity verifier with `Deep: true`. On any issue, return `ErrIntegrityFailed` (exit code 4).
10. If any step after the target check fails, remove everything the restore created at the target.
11. Return `RestoreResult`: target path, bundle hash, format version, number of verified files, restored files, whether the archive carried a sidecar, stream count, and integrity counters.

The two verification layers — hash checks before anything is written, integrity verifier after — exist for different reasons. The hash checks catch corruption of the archive in transit or at rest; they are not a signature, since whoever can rewrite the archive can rewrite `backup.json` too. The integrity verifier catches anything that survived the hash checks (a maliciously constructed bundle with a matching hash, a regression in `git bundle`, an unsupported object type). The two together mean an operator restoring from a long-lived archive has end-to-end confidence that the resulting repository is sound.

`--skip-verify` exists for the case where the operator is restoring repeatedly in a script and has already verified once. The result includes `"integrity_skipped": true` so consumers can tell.

## A diagram of backup and restore

```mermaid
flowchart LR
    subgraph Backup
      direction LR
      RA[Source repo]
      SC[sidecar VACUUM INTO, optional]
      GB[git bundle create --all]
      RF[db.yaml, collections/, migrations/]
      T[tar+gzip writer, SHA-256 per entry]
      M[backup.json, written last]
      OUT[ledgerdb-backup-*.tar.gz]
      RA --> SC --> T
      RA --> GB --> T
      RA --> RF --> T
      T --> M --> OUT
    end

    subgraph Restore
      direction LR
      IN[ledgerdb-backup-*.tar.gz]
      RX[tar+gzip reader, SHA-256 per entry]
      VM[validate format_version, entries, sizes, hashes]
      RB[git bundle verify + fetch into bare repo]
      RW[write db.yaml, collections/, migrations/]
      IV[integrity verify --deep]
      TGT[Restored repo]
      IN --> RX --> VM --> RB --> RW --> IV --> TGT
    end
```

The two halves are completely independent processes. The output of backup is durable; the input of restore is the same file unmodified.

## The truncate command

`Store.Truncate` (`internal/infra/gitrepo/truncate.go:30-102`) is the third operation that interacts with bundles indirectly — it does not produce a bundle, but it follows the same safety-net philosophy. Truncate plans the removal of history older than a threshold, keeping the latest snapshot per document, and records that plan. It does not rewrite history and removes no data.

The implementation is intentionally non-destructive:

1. Take the repository lock exclusively, waiting up to two minutes for in-flight writes.
2. Read `refs/heads/main`.
3. Create `refs/heads/ledgerdb-backup-pretruncate-<utc>` pointing at the current main tip, as a safety branch. The update is create-only, so a second truncate within the same second fails instead of moving the first run's branch.
4. Create `refs/heads/ledgerdb-truncated-<utc>` on a new commit whose parent is main and whose tree is main's tree, with the plan in its message ("ledgerdb truncate plan (no data removed)", the threshold, the streams affected, and the transactions kept and droppable). Without a `git` binary the branch simply points at main.
5. Leave `refs/heads/main` untouched.

Truncate therefore leaves every transaction where it was, and there is nothing to recover afterwards; deleting the two branches removes the record. Reclaiming space needs a real history compaction, which is a separate design ([ADR-History-Compaction](ADR-History-Compaction)).

The `TruncateService` at `internal/app/dr/truncate.go:75-106` enforces two preconditions before invoking the executor: `--before` must be set (`ErrTruncateThresholdRequired`), and either `--dry-run` or `--yes` must be set (`ErrTruncateConfirmation`); both fail with exit code 2. The dry-run path returns the plan — per stream, the transactions kept (`kept_tx`), the transactions a future compaction would drop (`dropped_tx`) and, when the first kept transaction is already a snapshot, its hash (`new_base_hash`) — without touching any refs. This is the path operators are expected to run first; the `--yes` path records the plan. `--collection` limits the plan to one collection.

The `--before` threshold accepts an integer Unix time whose unit (seconds, milliseconds, microseconds or nanoseconds) is inferred from its magnitude, an RFC 3339 timestamp, a `YYYY-MM-DD` date, or a ULID `tx_id`. The parser (`parseThreshold` and `unixToNanos`, `internal/app/dr/truncate.go:223-276`) tries them in that order. A ULID threshold compares lexicographically against `tx_id`, which works because ULIDs encode their timestamp in the prefix.

## Sidecar embedding

The optional `sidecar/` entry in the tarball is a `VACUUM INTO` snapshot of the SQLite sidecar (`sqliteindex.SnapshotTo`, `internal/infra/sqliteindex/snapshot.go`). It is read inside a single transaction, so it is consistent even while an indexer writes, and it includes the committed rows still in the WAL, which a plain file copy would miss. Its size and hash are in `backup.json`, so a damaged sidecar fails restore and `backup verify` like any other entry.

The default is to **not** embed the sidecar (`--include-sidecar` defaults to false; it must come with `--sidecar-path`). The reasoning is bandwidth and forward compatibility. Sidecars can be large (tens of GiB for collections with many secondary indexes), they are rebuildable, and a sidecar written by a newer binary cannot be opened by an older one (`ErrSchemaTooNew`, see [IO-SQLite-Schema](IO-SQLite-Schema)). Embedding is for sites with slow rebuild paths (large databases, weak machines) where the storage and bandwidth cost is acceptable.

Restore never installs the sidecar, even when the archive carries one. It reports `"sidecar_in_backup": true` and a note telling the operator to rebuild the index with `ledgerdb index sync --repo <target> --db <path>`. An operator who wants to skip that rebuild extracts the `sidecar/` entry from the archive by hand and passes it as `--db`: the snapshot was taken before the bundle, so the commit it last indexed is normally in the restored repository and the next `index sync` continues from it. When it is not (in `amend` mode, or after history was rewritten), that sync resets the index and rebuilds it, which `amend` mode always allows and `append` mode allows with `--auto-rebuild`. This deliberately minimal handling keeps the restore path focused on the canonical recovery — the bundle, the manifest, the integrity check.

## What this page does not cover

The CLI flags, the JSON output shape, and the spinner UI of `ledgerdb backup` / `restore` / `truncate` are part of the CLI reference at [CLI-Reference](SDK-CLI-Reference) and the operational guidance at [Operations-and-CLI-Strategy](SDK-CLI-Reference). The integrity verifier invoked at the end of restore is documented at [Integrity-and-Security-Strategy](Concepts-Integrity-And-Verification). The on-disk shape of what the bundle contains — refs, trees, blobs, the TxV3 protobuf inside each blob — is documented at [IO-Git-Object-Layout](IO-Git-Object-Layout) and [IO-TxV3-Format](IO-TxV3-Format).

## See also

- [IO-Overview](IO-Overview)
- [IO-Sync-Protocol](IO-Sync-Protocol)
- [IO-Git-Object-Layout](IO-Git-Object-Layout)
- [Operations-and-CLI-Strategy](SDK-CLI-Reference)
