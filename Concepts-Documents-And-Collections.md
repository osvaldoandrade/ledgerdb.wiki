# Documents and Collections

A LedgerDB repository organises data into collections. A collection has a name, a JSON Schema, an optional set of declared secondary indexes, and a set of documents identified by application-chosen string IDs. None of these concepts produce a new abstraction at the storage layer — they are conventions enforced by the application services in `internal/app/collection/` and `internal/app/doc/`, then projected onto the file tree under `documents/` and `state/`. The collection itself is, on disk, up to three files under `collections/<name>/`: `schema.json`, and optionally `indexes.json` and `policy.json`. Documents are blobs under deeper paths. There is no "collection table" because there is no database engine to hold it.

## What this page covers

This page walks the data model from the outside in: what a collection looks like, what `collection apply` does, what `doc put` does, and how the schema and index declarations feed the downstream pipelines. It does not cover the wire format of a transaction — that is [Transactions and TxV3](Concepts-Transactions-And-TxV3) — nor the directory layout — that is [Storage Layout](Concepts-Storage-Layout) — nor the SQLite materialisation — that is [Indexing](Concepts-Indexing).

## Collections

A collection is created or updated by `ledgerdb collection apply <name> --schema <path> [--indexes <list>] [--enforce-schema[=true|false]]`. The CLI parses the flags and calls `collection.Service.Apply` (`internal/app/collection/service.go:29-75`). The service trims the collection name and validates it against `domain.IsValidCollectionName` (`internal/domain/names.go:20-33`): a name is stored as one path component under `documents/` and `state/`, so it must be a single portable component. `""`, `.` and `..` are rejected, as are names containing `/`, `\`, NUL or any other control character, whitespace other than a plain inner space (Unicode look-alike spaces included), leading or trailing spaces, and names longer than 128 bytes. The service then reads the schema file via the `SchemaSource`, runs it through the configured `SchemaValidator` (`internal/infra/schema/validator.go` compiles it with LedgerDB's copy of `santhosh-tekuri/jsonschema` v5.3.1, kept in `internal/thirdparty/jsonschema`, to catch malformed schemas), normalises the index specs, then writes the files to disk under `collections/<name>/`:

```
collections/
  <name>/
    schema.json    # the raw JSON Schema bytes
    indexes.json   # optional; declared index specs
    policy.json    # optional; {"enforce_schema": true|false}, written by --enforce-schema
```

These files are not under `documents/` or `state/`. They live directly under the repo root as ordinary working-tree files (the bare repo uses an absent worktree, but the manifest, schema, index and policy files are written as flat-file content alongside the `objects/` and `refs/` directories — see `internal/infra/gitrepo/collection.go`). The current implementation writes them outside the git object database, which means schema changes are not themselves recorded as commits, and neither a clone nor `ledgerdb sync` carries them; `ledgerdb backup` archives them. This is a deliberate simplification; schema evolution is operator-driven and tracked out of band.

The schema is a standard JSON Schema document. Validating writes against it is opt-in per collection. By default nothing on the write path validates documents: the schema is recorded for clients and downstream consumers to interpret, a malformed document can be written if the producer is not careful, and the schema can be amended without forcing a re-validation of historical data. `ledgerdb collection apply <name> --schema <path> --enforce-schema` turns enforcement on: it stores `"enforce_schema": true` in `collections/<name>/policy.json` (`domain.CollectionPolicy`, `internal/domain/collection_policy.go`). From then on, a put, patch or revert whose resulting document does not validate fails with a validation error (exit code 2) and writes nothing. Numbers are validated from their exact text, without float rounding. Accepted transactions record which schema accepted them in `schema_version` (see [Transactions and TxV3](Concepts-Transactions-And-TxV3)). Deletes are not validated, and documents written before enforcement was turned on are not re-checked. Re-applying a schema without the flag keeps the current policy, and `--enforce-schema=false` turns it off. Because `policy.json` lives outside git like the schema, a clone does not enforce anything until the collection is applied there too.

The index specs in `indexes.json` are a list of `domain.IndexSpec` (`internal/domain/index.go`):

```go
type IndexSpec struct {
    Name   string   `json:"name"`
    Fields []string `json:"fields"`
    Unique bool     `json:"unique,omitempty"`
}
```

Single-column indexes can be declared as bare JSON strings (`"email"`); composite or unique indexes need the object form (`{"name": "user_email", "fields": ["org_id", "email"], "unique": true}`). `collection.DecodeIndexesJSON` and `ParseIndexSpecs` (`internal/app/collection/indexes.go`) handle both. The specs are normalised — fields are trimmed, default names are derived from the field list, duplicates by name are dropped, the list is sorted — by `NormalizeIndexSpecs` so the on-disk file is canonical. These specs are consumed by the SQLite indexer (`EnsureIndexes` and `buildIndexStatement` in `internal/infra/sqliteindex/store.go`), which materialises them as `CREATE INDEX` statements with `json_extract(payload, '$.field')` expressions. A `unique` spec becomes a plain index too: uniqueness is not enforced at write time, and duplicate keys are recorded in the sidecar's `ledger_index_violations` table instead of blocking the sync. See [Indexing](Concepts-Indexing) for the full pipeline.

## Documents

A document is identified by `(collection, doc_id)`. The doc ID is a string chosen by the application — there is no server-generated key. The pairing is hashed via `domain.HDSHash` (`internal/domain/hds.go:15-19`):

```go
func HDSHash(collection, key string) string {
    payload := collection + "/" + key
    sum := sha256.Sum256([]byte(payload))
    return hex.EncodeToString(sum[:])
}
```

The hex digest becomes the document's identity on disk. The actual stream path depends on the repository's stream layout (declared in the manifest at init time and stored under `db.yaml`):

- **flat**: `documents/<collection>/DOC_<hash>/`
- **sharded** (the default): `documents/<collection>/<hash[0:2]>/<hash[2:4]>/DOC_<hash>/`

The path is computed by `domain.StreamPath` (`internal/domain/hds.go:23-32`); the corresponding state-tree path is computed by `domain.StatePath`. Tree paths always use `/`, on every operating system. Both paths exist inside the same commit; reads can either walk the history or hit the state copy directly. [Storage Layout](Concepts-Storage-Layout) covers the layout decision and its consequences.

Under each `DOC_<hash>/` directory live two entries, a file and a directory:

```
DOC_<hash>/
  HEAD            # one-line text: "tx/<timestamp>_<op>.txpb"
  tx/             # directory of tx blobs
    <ts>_put.txpb
    <ts>_patch.txpb
    ...
```

`HEAD` points to the newest tx file by relative path. The newest tx file's parent-hash field points to the previous one, and so on back to the first put (which has `parent_hash == ""`). That chain is the document's history. The set of files under `tx/` is the same set as the chain when history mode is `append`; when mode is `amend`, the directory holds a single `current.txpb` file and the chain has length one. See [History Modes](Concepts-History-Modes).

## The write path: trace a `doc put`

When a user runs `ledgerdb doc put users alice --payload '{"name":"Alice"}'`, the chain is:

1. The CLI handler (`newDocPutCmd` in `internal/cli/cmd_doc.go`) reads the payload, constructs a `gitrepo.Store` with the configured history mode and durability, and builds a `doc.PutService` wired with: `canonicaljson.Canonicalizer`, `txv3.Encoder`, `hash.SHA256`, `platform.RealClock`, an `ident.ULIDGenerator`, the manifest's stream layout, and the manifest's history mode. It also attaches the schema validator (`schema.NewDocumentValidator`), which only acts on collections that enforce their schema.
2. `PutService.Put` (`internal/app/doc/service.go:44-138`) validates the collection name and doc ID, normalises the repo path, computes the stream path via `domain.StreamPath(layout, collection, docID)`, and loads the hash of the stream's current head. In `append` mode that hash becomes the parent hash; in both modes it is handed to the store as the head the write expects to replace.
3. The payload is canonicalised — `canonicaljson.Canonicalizer.Canonicalize` (`internal/infra/canonicaljson/canonicalizer.go`) uses `jsontext.Value.Canonicalize` to produce RFC 8785 member ordering and whitespace, except that numbers keep the exact text the client sent (an integer above 2^53 or `1.50` is stored as written). Two payloads that differ only in key order or whitespace therefore produce identical bytes; two that spell a number differently do not. [Transactions and TxV3](Concepts-Transactions-And-TxV3) explains why this matters. A payload that is not valid JSON (a syntax error, invalid UTF-8, a duplicate member name) stops the write here with `invalid JSON: …` (`doc.ErrInvalidJSON`, exit code 2). If the collection enforces its schema, the canonical document is validated here and the schema version is recorded.
4. A new ULID is generated for the `TxID`. The service builds a `domain.Transaction` (`internal/domain/tx.go:26-36`) with `Op = TxOpPut`, the canonical payload as `Snapshot`, the parent hash, and the schema version (empty unless the collection enforces its schema).
5. The encoder marshals the transaction to deterministic protobuf bytes via `proto.MarshalOptions{Deterministic: true}.Marshal(pb)` (`internal/infra/txv3/codec.go:22-33`). The hasher computes `txHash = sha256_hex(encoded)`.
6. The state entry is the stream transaction itself: the service passes the same encoded bytes for the `state/` path, `ParentHash` included, so git stores one blob for both paths and `doc get` later returns the same `tx_hash` the write returned.
7. The whole bundle is handed to `gitrepo.Store.PutTx` (`internal/infra/gitrepo/tx_store.go`). The store takes the repository lock `ledgerdb.lock` in shared mode, so maintenance cannot prune the objects of the write while it is in flight, and stages the tx blob, the `HEAD` blob (a single-line string) and the state `HEAD` blob in memory once (`writeTxBlobs`). It then enters the CAS loop: read the current `refs/heads/main` and its tree, check the stream head (`checkStreamHead`: in `append` mode it must equal the transaction's parent hash, and in both modes it must still be the head the service read), rewrite the touched trees once in both `documents/...` and `state/...` (`applyTreeEdits`), build the commit, and move `refs/heads/main` with git's lock-file protocol (`main.lock` created exclusively, compare, write the new value, rename, reflog entry). The staged objects are published as one pack just before the ref moves; with the default `--durability full`, the pack and the new ref value are on stable storage before the write is acknowledged. If main moved because another document was written, the attempt is retried, up to five attempts in all, with full-jitter exponential backoff (`casBackoffBase = 25ms`). If this document's head moved, the write fails at once with `domain.ErrHeadChanged`. The CLI reports both as exit code 4 (`conflict`, `retryable: true`). On success, the result returns the new commit hash, the tx hash, and the tx ID. [Conflict Resolution](Concepts-Conflict-Resolution) covers the CAS loop in detail.

The CLI prints these values. If `--sync` is on (the default; controlled by `LEDGERDB_AUTO_SYNC`), `runWithAutoSync` (`internal/cli/autosync.go`) wraps the write: a fetch first, which only updates `refs/remotes/origin/main` and fast-forwards `main` when that is safe, then the write, then a sync that pushes it, replaying it on top of anything pushed in the meantime. A sync conflict exits 4 and leaves the write committed locally, preserved under `refs/ledgerdb/conflicts/<timestamp>`.

The patch path (`internal/app/doc/patch_service.go`) follows the same skeleton but with two differences: it loads the current document either from the state tree (`LoadHeadTx` on the `state/` path) or by replaying the stream from its newest snapshot (`loadHeadChain` and `rehydrateHead` in `internal/app/doc/chain.go`, on top of the shared chain logic in `internal/app/chain`), applies the JSON Patch, and writes both a history tx (`Op = TxOpPatch` carrying the patch ops) and a state tx (`Op = TxOpMerge` carrying the resulting snapshot). In `amend` mode the history tx is that `MERGE` snapshot too. The split lets a `doc get` against the state tree return in one blob read while the history tree still holds the minimal-diff form. When the collection enforces its schema, the patched document is validated before anything is written. A patch that is not valid JSON fails with `invalid JSON: …`, and one that is malformed or does not apply (a missing path, a failed `test`) with `invalid patch: …` (`doc.ErrInvalidPatch`), both with exit code 2 and before anything is written. The delete path follows the same pattern with `Op = TxOpDelete` and no payload; like a put, it stores the tombstone once, as one blob at both paths.

## The manifest

A repository created by `ledgerdb init` has a `db.yaml` at its root with the manifest fields (`internal/domain/manifest.go`):

```go
type Manifest struct {
    Version           int
    Name              string
    CreatedAt         time.Time
    StreamLayout      StreamLayout    // "flat" or "sharded"
    HistoryMode       HistoryMode     // "append" or "amend"
    AppliedMigrations []string
}
```

On disk it is a short YAML file, one `key: value` per line:

```yaml
version: 2
name: mydb
stream_layout: sharded
history_mode: append
created_at: 2026-12-24T11:42:11.835707Z
```

`applied_migrations: 0001_users,0002_orders` is added once `ledgerdb migrate apply` has run.

It is written by `repo.InitService.Init` (`internal/app/repo/init_service.go`) when `ledgerdb init` runs, and is loaded on every command that opens a repository by the persistent pre-run in `internal/cli/root.go:49-67` (`init`, `clone`, `restore`, `version`, `doctor`, `repair` and `serve` skip it). The layout and history mode propagate from the manifest into every subsequent service constructor so that, for example, a put against a repository initialised with `--layout sharded` always uses the sharded path resolver. The SDK resolves the manifest the same way when a client is created (`New` in `pkg/ledgerdbsdk/client.go`) and rejects an explicit `Config.StreamLayout` or `Config.HistoryMode` that disagrees with it (`ErrManifestMismatch`).

`db.yaml` sits next to `objects/` and `refs/` and is not versioned by git, so every clone starts without it. When it is missing, LedgerDB detects the layout and history mode from the documents on `refs/heads/main` (or `refs/remotes/origin/main` before the first fast-forward) instead of assuming a default: a `DOC_*` directory directly under a collection means flat, two levels of two hex digits mean sharded, and `tx/current.txpb` inside a stream means amend (`DetectStreamFormat`, `internal/infra/gitrepo/format_detect.go`). If collections disagree, the command fails with a validation error that asks for `ledgerdb repair manifest --layout <flat|sharded> --history-mode <append|amend> --force`; a repository with no documents yet gets the defaults (sharded, append). `ledgerdb clone` writes the detected `db.yaml`. The [Storage Layout](Concepts-Storage-Layout) page covers what else lives outside the committed tree.

## See also

- [Storage Layout](Concepts-Storage-Layout) for the on-disk directory tree
- [Transactions and TxV3](Concepts-Transactions-And-TxV3) for the protobuf encoding
- [History Modes](Concepts-History-Modes) for append vs amend
- [Indexing](Concepts-Indexing) for what `indexes.json` becomes in SQLite
- [Architecture Overview](Concepts-Architecture-Overview) for the call stack from CLI to git
