# Get Started: Run Locally

The fastest way to know whether LedgerDB does what you want is to run it on the machine you are reading this on. The goal of this page is the smallest possible loop: install, initialize a bare repo, apply a collection schema, write a document, read it back, patch it, list its history. Ten minutes if you already have Go on your `$PATH`; fifteen if you do not.

LedgerDB on a laptop is a single binary (`ledgerdb`) and a directory on disk (the bare repo). There is nothing else to provision. There is no server to start, no port to open, no database file to format. Every command takes a `--repo <path>` flag (default `.`) and operates on whatever bare git repository lives there. If you `rm -rf` the repo directory the database is gone; if you `cp -r` it somewhere else you have a full clone, including history.

## 1. Install

There are three ways to put `ledgerdb` on your `$PATH`. They all install the same binary; pick the one that fits your machine.

The first is the install script. It fetches the repo at `LEDGERDB_REF` (default `main`; a tag such as `v0.3.2` pins a release), auto-detects the CLI package under `./cmd/`, runs `CGO_ENABLED=0 go build -trimpath` with `-ldflags` that stamp the version, commit and build date into the binary, and installs the result to the first writable directory on `$PATH` (or `$HOME/.local/bin` as a fallback). The full rule set is in `install.sh`; the script needs both `git` and `go` available, and the build needs Go 1.26 or newer.

```bash
curl -fsSL https://raw.githubusercontent.com/osvaldoandrade/ledgerdb/main/install.sh | sh
```

The second is npm. The package `@osvaldoandrade/ledgerdb` is a thin wrapper that downloads the prebuilt CLI binary of the matching GitHub Release in its `postinstall` script and checks it against the release's `SHA256SUMS.txt`. The wrapper slots into a Node-centric toolchain; it runs the same CLI that the install script builds from source.

```bash
npm install -g @osvaldoandrade/ledgerdb
```

The third is `go install`, which builds the CLI from source against your local Go toolchain and writes the binary to `$(go env GOBIN)/ledgerdb` (or `$HOME/go/bin/ledgerdb` if `GOBIN` is unset). Like the install script, it needs Go 1.26 or newer, the `go` line of `go.mod`; release binaries are built with Go 1.27.5.

```bash
go install github.com/osvaldoandrade/ledgerdb/cmd/ledgerdb@latest
```

If you would rather download a binary yourself, each GitHub Release carries the prebuilt binaries with `SHA256SUMS.txt`, a CycloneDX SBOM per binary, and signed SLSA build provenance that `gh attestation verify <file> --repo osvaldoandrade/ledgerdb` checks. The README's "Verifying a release" section has the commands.

After any of the three, confirm the binary is on `$PATH`.

```bash
ledgerdb --version
ledgerdb --help
```

`--version` prints the version stamped into the binary (`ledgerdb version --json` adds the commit and the build date). The top-level help lists every subcommand the CLI exposes: `init`, `clone`, `status`, `push`, `sync`, `collection`, `schema`, `migrate`, `doc`, `index`, `inspect`, `maintenance`, `integrity`, `doctor`, `repair`, `stats`, `diff`, `backup`, `restore`, `truncate`, `query`, `repl`, `serve`, `version`, plus Cobra's own `completion` and `help`. Most are registered in `newRootCmd` (`internal/cli/root.go`); `sync`, `serve`, `doctor`, `repair` and `version` register themselves from their own files through `registerCommand` (`internal/cli/registry.go`).

## 2. Initialize a bare repo

`ledgerdb init` creates an empty bare git repository plus a `db.yaml` manifest describing the database. Two choices matter at init time: the stream layout and the history mode.

The stream layout controls how document directories are spread across the git tree. Both layouts name the directory of a document `DOC_<hash>`, where `<hash>` is the SHA-256 of `<collection>/<doc_id>`. `flat` (the legacy default) puts every document directly under `documents/<name>/`. `sharded` (the current default in `internal/domain/config.go:15`) adds two levels of two-hex-digit prefixes of that hash (`documents/<name>/ab/cd/DOC_<hash>/`) so that one collection with millions of documents does not live in one git tree with millions of entries, which every write to the collection would rewrite. Use `sharded` unless you have a strong reason; the performance difference is large and shows up early.

The history mode is the durability story for old transactions. `append` (the current default) keeps every TxV3 blob ever written to a stream — full audit history, full revertability. `amend` keeps only the latest transaction per document and rewrites the stream on each write — smaller repo, no history. `append` is the right default; `amend` is for caches and ephemeral state.

```bash
ledgerdb init \
  --repo ./ledgerdb.git \
  --name "tasks-demo" \
  --layout sharded \
  --history-mode append
```

`init` creates the repository that `--repo` names and takes no arguments: `ledgerdb init ./ledgerdb.git` fails with exit code 2 (`validation`) and creates nothing.

The repo directory now contains a bare git layout (`HEAD`, which points at `refs/heads/main`, `objects/`, `refs/`, `config`) and, next to it, a `db.yaml` with the name, manifest version, layout, history mode and creation time. `init` also sets `gc.auto=0` in `config`, so git never starts a gc on its own while LedgerDB writes. `db.yaml` is not versioned by git: a clone without it detects the layout and history mode from the documents, and `ledgerdb clone` writes one for you. Confirm with `ledgerdb status`:

```bash
ledgerdb --repo ./ledgerdb.git status
```

The status output prints the path, whether the repo is bare, the current `HEAD` (empty until the first commit), and the manifest fields. The implementation is at `internal/app/repo/status_service.go`.

If you intend to push this repo to a remote later, you can pass `--remote <url>` at init time and the URL is wired into `origin` immediately. The wiring code is `SetRemote` in `internal/infra/gitrepo/remote.go`. You can also wire it after the fact with `git -C ./ledgerdb.git remote add origin <url>`.

## 3. Apply a collection schema

A collection is a named JSON Schema plus an optional list of secondary indexes. The CLI takes the schema as a file and the indexes as a comma-separated list or a JSON array.

Write a small schema for the `tasks` collection:

```bash
mkdir -p schemas
cat > schemas/task.json <<'EOF'
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["title", "status"],
  "properties": {
    "title": { "type": "string" },
    "status": { "type": "string", "enum": ["todo", "doing", "done"] },
    "priority": { "type": "string", "enum": ["low", "medium", "high"] },
    "assignee": { "type": "string" }
  }
}
EOF
```

Apply it:

```bash
ledgerdb --repo ./ledgerdb.git collection apply tasks \
  --schema ./schemas/task.json \
  --indexes "status,assignee"
```

The command writes `collections/tasks/schema.json` and `collections/tasks/indexes.json` into the repository directory, next to `db.yaml`. They are plain files, not commits: git history does not carry them, so neither a push nor a clone does, and every clone that needs the collection applies it as well (`ledgerdb backup` archives them). The implementation lives at `internal/app/collection/` and is invoked through `internal/cli/cmd_collection.go`. Indexes are materialized later by the SQLite sidecar; the spec is just metadata at this stage.

Writes are not checked against the schema unless the collection enforces it. Add `--enforce-schema` to `collection apply` and every `put`, `patch` and `revert` in the collection is validated against the schema, a violation failing with exit code 2. The setting is stored in `collections/tasks/policy.json`, and re-applying the schema without the flag keeps it.

The `--indexes` flag accepts the bare comma-separated form for simple single-field indexes (`"status,assignee"`) or a JSON array for composite and unique indexes (`'[{"name":"by_status_assignee","fields":["status","assignee"]},{"name":"by_title","fields":["title"],"unique":true}]'`). Composite-with-unique support landed in commit `cdc4a85`. A `unique` spec is not enforced at write time: the sidecar records duplicate keys in its `ledger_index_violations` table instead of failing.

## 4. Write a document

`ledgerdb doc put <collection> <doc_id>` writes a full snapshot of the document. The payload comes from `--payload` (inline JSON) or `--file` (path to a JSON file). A payload that is not valid JSON fails with `invalid JSON: …` and exit code 2, and nothing is committed.

```bash
ledgerdb --repo ./ledgerdb.git doc put tasks task_0001 \
  --payload '{"title":"Ship v1","status":"todo","priority":"high"}'
```

The response carries three identifiers: the git commit hash, the TxV3 hash, and the ULID-shaped tx id. The implementation is `PutService` in `internal/app/doc/service.go`, wired in `internal/cli/cmd_doc.go`. Internally the service canonicalizes the JSON (`internal/infra/canonicaljson/`), encodes a TxV3 protobuf (`internal/infra/txv3/`), hashes it with SHA-256 (`internal/infra/hash/`), writes the blob to git, updates the `state/tasks/...` materialization, and CASes `refs/heads/main` (`mainRefName` at `internal/infra/gitrepo/tx_store.go:30`) from the previous head to the new commit. The objects of one write go into a single new pack file, and the ref moves with git's lock-file protocol; under the default `--durability full`, both are on stable storage before the command returns.

Add `--json` to the global flags if you want the response as a single JSON object — useful when scripting.

```bash
ledgerdb --json --repo ./ledgerdb.git doc put tasks task_0001 \
  --payload '{"title":"Ship v1","status":"todo","priority":"high"}'
```

## 5. Read a document

`ledgerdb doc get <collection> <doc_id>` reads the materialized state directly without replaying history. It is a constant-time read of one git tree entry; the cost does not grow with the document's history length.

```bash
ledgerdb --repo ./ledgerdb.git doc get tasks task_0001
```

The default output is the JSON payload. With `--json` the payload comes under `doc`, next to the `tx_hash`, `tx_id` and `op` of the state entry it was read from: `put` after a put, and `merge` after a patch, because a patch keeps its RFC 6902 operations in the document's stream and stores the merged document in `state/` (so its hash differs from the one `doc patch` printed). A deleted document fails with `document deleted` and exit code 3. The implementation is `internal/app/doc/get_service.go` and the writer is `writeGetResult` in `internal/cli/cmd_doc.go`.

## 6. Patch a document

`ledgerdb doc patch <collection> <doc_id>` applies an RFC 6902 JSON Patch and writes a new transaction. The next `get` returns the patched state; the doc log carries one entry per write: `put`, `patch` or `delete` (a `revert` is recorded as a `put` of the earlier version, or as a `delete` when it reverts to a tombstone).

```bash
ledgerdb --repo ./ledgerdb.git doc patch tasks task_0001 \
  --ops '[{"op":"replace","path":"/status","value":"doing"},{"op":"add","path":"/assignee","value":"alice"}]'
ledgerdb --repo ./ledgerdb.git doc patch tasks task_0001 \
  --ops '[{"op":"replace","path":"/status","value":"done"}]'
ledgerdb --repo ./ledgerdb.git doc get tasks task_0001
```

The patch service is `internal/app/doc/patch_service.go`. It re-reads the current state, applies the patch in memory (`internal/infra/jsonpatch/`), validates the result against the schema when the collection enforces one, and commits the resulting transaction with `Op = patch` and a `ParentHash` pointing at the prior tx. The state tree is updated to the new full snapshot, stored as a `merge` transaction. A patch that is not valid JSON, or that does not apply (a `replace` of a missing path, a failed `test`), fails with `invalid JSON: …` or `invalid patch: …` and exit code 2, and nothing is committed.

## 7. Read the history

`ledgerdb doc log <collection> <doc_id>` walks the per-document tx stream in commit order, newest first, and returns one entry per change.

```bash
ledgerdb --repo ./ledgerdb.git doc log tasks task_0001
```

Each line is `<tx_hash> <tx_id> <parent_hash> <unix_nano_timestamp> <op>`. After the steps above it prints four lines, newest first: the two patches, then the two puts from step 4 (the first put has an empty `parent_hash`). Read from the bottom, the chain is `put -> put -> patch -> patch`, each entry's `parent_hash` matching the `tx_hash` of the line below it. Verifying that the chain is intact is what `ledgerdb integrity verify` does; it recomputes every hash from genesis to head and reports any drift.

For long histories, the log supports cursor pagination (landed in `ec88eb6`): pass `--limit N` (default 100), and `--cursor <opaque>` for the pages after the first; when there are more entries, the response carries the next cursor (a `next-cursor:` line, or `next_cursor` with `--json`). The implementation is `internal/app/doc/log_service.go` (`LogPaginated`).

## 8. What just happened

```mermaid
sequenceDiagram
  participant You as You (ledgerdb CLI)
  participant Service as PutService
  participant TxV3 as txv3.Encoder
  participant Git as gitrepo.Store
  participant Repo as ./ledgerdb.git

  You->>Service: doc put tasks task_0001 {...}
  Service->>Service: canonicalize JSON, validate if the schema is enforced
  Service->>TxV3: encode Tx{Op=put, Snapshot, ...}
  TxV3-->>Service: bytes
  Service->>Git: write one pack, update documents/ and state/
  Service->>Git: CAS refs/heads/main old -> new
  Git->>Repo: commit + ref update
  Repo-->>Service: commit hash
  Service-->>You: commit, tx_hash, tx_id

  You->>Service: doc get tasks task_0001
  Service->>Git: read state/tasks/.../DOC_hash from HEAD tree
  Git-->>Service: payload bytes
  Service-->>You: payload JSON
```

Three actors, one bare repo on disk, two filesystem reads on a `get`, one commit and one ref-update on a `put`. There is no network step (assuming no remote configured) and no second process. Git keeps no write-ahead log: the objects of the write land in one new pack file, and the ref moves through `refs/heads/main.lock` and a rename, the lock-file protocol git itself uses.

## 9. A Go SDK example

For Go services the typed SDK is shorter and avoids the CLI's argument parsing and JSON I/O. The package is `github.com/osvaldoandrade/ledgerdb/pkg/ledgerdbsdk`. The shape is `Open(ctx, cfg)` → `Get`/`Put`/`Patch`/`Delete`/`Log` → `Close`. Everything goes through the same `internal/infra/gitrepo.Store` the CLI uses; there is no extra process or socket. Unlike the CLI, the SDK defaults to `ordered` durability (a crash never corrupts the repository, but a power loss may lose the last acknowledged writes); set `cfg.Durability = ledgerdbsdk.DurabilityFull` where every acknowledged write must survive a power loss.

```go
package main

import (
    "context"
    "fmt"
    "log"

    "github.com/osvaldoandrade/ledgerdb/pkg/ledgerdbsdk"
)

func main() {
    cfg := ledgerdbsdk.DefaultConfig("./ledgerdb.git")
    // AutoSync defaults to true; flip to false for offline-only operation.
    // AutoWatch defaults to false; flip on once you have a sidecar set up.

    ctx := context.Background()
    client, err := ledgerdbsdk.Open(ctx, cfg)
    if err != nil {
        log.Fatalf("open: %v", err)
    }
    defer client.Close()

    payload := []byte(`{"title":"Ship v1","status":"todo","priority":"high"}`)
    put, err := client.Put(ctx, "tasks", "task_0001", payload)
    if err != nil {
        log.Fatalf("put: %v", err)
    }
    fmt.Printf("commit=%s tx=%s id=%s\n", put.CommitHash, put.TxHash, put.TxID)

    doc, err := client.Get(ctx, "tasks", "task_0001")
    if err != nil {
        log.Fatalf("get: %v", err)
    }
    fmt.Printf("payload=%s op=%s\n", string(doc.Payload), doc.Op)
}
```

Run it against the same bare repo from the same shell:

```bash
go run ./your-tool
```

The `Open` call resolves the manifest the way the CLI does — `db.yaml` when it exists, otherwise the layout and history mode detected from the documents (`loadManifest` in `pkg/ledgerdbsdk/client.go`) — and constructs the underlying git store with the matching options. `Open` also opens the SQLite sidecar at `cfg.Index.DBPath`, which defaults to `<repo>/index.db` and is created if it does not exist; `ledgerdbsdk.New` returns a client without it. If `cfg.AutoWatch` is true, `Open` starts the watch loop as well — that path is covered in [Run With Sidecar Index](Get-Started-Run-With-Sidecar-Index).

`Client.Query(ctx, sql, args...)` runs SQL against the sidecar (`pkg/ledgerdbsdk/index.go`). It returns a standard `*sql.Rows`, so the rest of your code reads like any `database/sql` consumer. For paginated reads use `Client.QueryPaginated`, which enforces an `ORDER BY` and appends `LIMIT`/`OFFSET` for you.

## 10. Where to go next

You now have a single-node LedgerDB running locally and you have seen one document pass through it both via the CLI and via the typed SDK. The next moves depend on intent.

If you want SQL queries instead of just key-value reads, read [Run With Sidecar Index](Get-Started-Run-With-Sidecar-Index). It walks `ledgerdb index sync` and `ledgerdb index watch` end to end.

If you want a second machine reading and writing the same database, read [Run Distributed](Get-Started-Run-Distributed). It walks the git-remote sync model, `ledgerdb sync`, the optimistic CAS, and the conflict-resolution path.

If you want to run the watch loop as a long-lived process inside a container, read [Run In Docker](Get-Started-Run-In-Docker). The page presents a minimal Dockerfile that builds the CLI and runs `index watch` against a mounted volume.

For backup and restore (`ledgerdb backup`, `ledgerdb restore`, landed in `8842571`), the REPL (`ledgerdb repl`, landed in `a7b784c`), or `EXPLAIN QUERY PLAN` against the sidecar (`ledgerdb query explain`, also `a7b784c`), see the operations chapter. A repository you keep for months also wants `ledgerdb maintenance run` on a schedule and `ledgerdb doctor` in your monitoring; [Maintenance Runbook](Ops-Maintenance-Runbook) covers both. They are not in scope for this page.

## 11. Troubleshooting

Three problems account for almost every local-run failure.

The first is `open git repo: repository does not exist` (exit code 1) on any command that needs a repository. `--repo` defaults to `.`, so if you forget `--repo <path>` and you are not in the repo directory, there is no repository to open and the command fails fast. The fix is to pass `--repo` explicitly or `cd` into the repo first. A missing `db.yaml` on its own is not an error: the manifest load in `PersistentPreRunE` (`internal/cli/root.go`) then detects the layout and history mode from the documents, and only asks for `ledgerdb repair manifest` when the collections disagree.

The second is a sync conflict, which only happens when a remote is configured. `ledgerdb push` fails with `remote ahead; sync required` (`ErrSyncConflict` in `internal/domain/errors.go`) when origin has commits that local `main` lacks; a write with auto-sync, or `ledgerdb sync`, fails with `sync conflict: ... changed both locally and remotely` when the same document changed on both sides. Both exit with code `4` (`ExitConflict`). Run `ledgerdb --repo <repo> sync`: it replays local commits on top of the remote and pushes them, and when a document changed on both sides it stops, keeps the local commits under `refs/ledgerdb/conflicts/<timestamp>`, and lets you choose `--on-conflict theirs` or `--on-conflict ours`. [Run Distributed](Get-Started-Run-Distributed) walks through both cases.

The third is a `go build` failure during `install.sh`. The script needs both `git` and `go` on `$PATH` and a Go version recent enough to build the codebase: Go 1.26 or newer, which a Go 1.21 or later `go` command downloads by itself under the default `GOTOOLCHAIN=auto`. If `go install` fails for the same reason, check `go version` and `go env GOTOOLCHAIN`, and upgrade if needed.

A mistake in the command line itself fails before the command runs, with exit code 2 (`validation`): an unknown flag, a wrong number of arguments, an argument a command does not take, or a mistyped command or subcommand, which also gets suggestions when one is close (`ledgerdb doc gte` answers `Did you mean this?` with `get`).

Beyond these, `ledgerdb doctor` is the first health check: it inspects the repository without changing it, prints one line per check, and exits 0, 1 or 2 (ok, warn, critical). `ledgerdb integrity verify --deep` is the diagnostic of last resort. It verifies the hash chain of every document stream, replays every patch, and reports any document whose `state/` snapshot differs from the rebuilt one (`state_mismatch`). The implementation is `internal/app/integrity/verify_service.go`.

## See also

- [Get Started: Overview](Get-Started-Overview)
- [Run With Sidecar Index](Get-Started-Run-With-Sidecar-Index)
- [Run Distributed](Get-Started-Run-Distributed)
- [Run In Docker](Get-Started-Run-In-Docker)
