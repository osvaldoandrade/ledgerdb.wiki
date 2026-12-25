# Architecture Overview

This page is the full picture. It traces a write end to end from the CLI command through the persistent pre-run, through the application services, through the infrastructure adapters, into the bare git repository, and out again. It names the packages, the boundaries, and the call paths. Every other Concepts page narrows in on one slice of this picture; the Architecture Overview is the slice that lets you see all of them at once.

The codebase is laid out as a standard Go module under `github.com/osvaldoandrade/ledgerdb`, with three top-level source directories. `cmd/` holds binary entrypoints — currently just `cmd/ledgerdb/main.go`, an 11-line shim that calls into the public package. `internal/` holds everything the binary uses but does not export — the CLI, the application services, the infrastructure adapters, the domain types. `pkg/` holds the public, embeddable surface — the SDK and an `Execute()` re-export for embedders that want to host the CLI. The wireup root for the CLI is `internal/cli/root.go`, function `newRootCmd`, which constructs the cobra command tree and the persistent pre-run hook that loads the manifest; several commands (`sync`, `serve`, `doctor`, `repair`, `version`, `maintenance run`) add themselves to that tree through `registerCommand` (`internal/cli/registry.go`).

## Smart client, dumb storage

The single most important property of the architecture is that LedgerDB has no server. There is no daemon, no socket, no gRPC, no leader, no replication coordinator. Every process that runs `ledgerdb` is a complete instance of the database: it opens the bare git repository directly, runs all the application logic in-process, optionally maintains an in-process SQLite sidecar, and exits. An application that does not want to start a process per call keeps one instance resident instead: the Go SDK in its own process, or `ledgerdb serve --stdio`, a child process that reads JSON Lines requests on stdin and answers on stdout, opens no socket, and runs the same commands with the same JSON output. Multi-host deployments are multi-replica deployments — each host runs its own instance, and they coordinate by fetching, replaying and pushing against a shared git remote (`ledgerdb sync`; see [Replication](Concepts-Replication)).

This is the "smart client / dumb storage" inversion of a conventional database. Mongo, Postgres, and most others put smarts in a server and have clients talk to it over the wire. LedgerDB puts smarts in the client (the CLI or the SDK) and treats storage (the bare git repo) as a static surface to read and write. The git host — GitHub, GitLab, a self-hosted gitea, a bare repo on shared NFS — knows nothing about LedgerDB; it just serves git.

This inversion has consequences worth naming up front:

- There is no embedded server, no gRPC service, no raft module, no leader election, no quorum, and no multi-shard parallel write coordinator. References to "sharding" in this documentation mean directory-layout sharding (the SHA-256-based path scheme in `internal/domain/hds.go`), not keyspace partitioning.
- Every state-changing command does a full round-trip to a commit landed on the local ref. There is no batching across commands: ten `doc put` invocations are ten commits, and as one-shot CLI calls they are also ten processes (through `serve --stdio` or the Go SDK they share one).
- The unit of deployment is the binary plus the bare repo. No service mesh, no health-check endpoint (`ledgerdb doctor` is a command), no load balancer in front of LedgerDB itself (the load balancer, if any, sits in front of the git remote).

## The big picture

```mermaid
flowchart TB
    subgraph "User surfaces"
        cli[ledgerdb CLI<br/>cmd/ledgerdb/main.go]
        sdk[Go SDK<br/>pkg/ledgerdbsdk]
        embed[Embedders<br/>pkg/ledgerdb.Execute]
    end

    subgraph "CLI layer (internal/cli)"
        root[newRootCmd<br/>persistent pre-run<br/>loads db.yaml]
        cmds[command handlers<br/>cmd_*.go]
        autosync[runWithAutoSync<br/>fetch -> fn -> sync]
    end

    subgraph "Application services (internal/app)"
        docsvc[doc: Put/Patch/Delete/Get/Log/Revert]
        colsvc[collection: Apply, ParseIndexSpecs]
        idxsvc[index: SyncService + Observer]
        intsvc[integrity: VerifyService]
        chainsvc[chain: per-document chain<br/>index, walk, replay]
        repsvc[repo: Init/Clone/Status/RepairManifest]
        mntsvc[maintenance: GC/Run/Snapshot]
        doctorsvc[doctor: health report]
        drsvc[dr: Backup/Restore/Truncate]
        migsvc[migrate]
        statsvc[stats, inspect]
    end

    subgraph "Domain (internal/domain)"
        domain[Transaction, Manifest, IndexSpec,<br/>StreamLayout, HistoryMode,<br/>HDSHash, StreamPath, StatePath]
    end

    subgraph "Infrastructure (internal/infra)"
        gitrepo[gitrepo.Store<br/>PutTx, LoadStreamHead,<br/>Push, Fetch, Sync, Clone, Bundle]
        packread[packread.Reader<br/>packed object reads]
        txv3[txv3.Encoder/Decoder<br/>tx.proto]
        canon[canonicaljson]
        jsonp[jsonpatch]
        hashpkg[hash.SHA256]
        ident[ident.ULIDGenerator]
        sqliteidx[sqliteindex.Store]
        schema[schema.JSONSchemaValidator]
        fs[filesystem.SchemaSource]
    end

    subgraph "External surfaces"
        bare[(Bare git repo<br/>refs, objects, db.yaml,<br/>collections/)]
        sqlite[(SQLite sidecar<br/>collection_* tables)]
        remote[(Git remote<br/>GitHub / GitLab / SSH)]
        gpg[gpg/ssh agent<br/>for signed commits]
    end

    cli --> root --> cmds
    sdk --> docsvc
    sdk --> idxsvc
    embed --> cli

    cmds -->|put/patch/delete/revert| autosync
    autosync --> docsvc
    cmds --> colsvc
    cmds --> idxsvc
    cmds --> intsvc
    cmds --> repsvc
    cmds --> mntsvc
    cmds --> doctorsvc
    cmds --> drsvc
    cmds --> migsvc
    cmds --> statsvc

    docsvc --> chainsvc
    intsvc --> chainsvc
    docsvc --> domain
    docsvc --> canon
    docsvc --> txv3
    docsvc --> hashpkg
    docsvc --> ident
    docsvc --> jsonp
    docsvc --> gitrepo

    colsvc --> schema
    colsvc --> fs
    colsvc --> gitrepo

    idxsvc --> txv3
    idxsvc --> canon
    idxsvc --> jsonp
    idxsvc --> hashpkg
    idxsvc --> sqliteidx
    idxsvc --> gitrepo

    intsvc --> txv3
    intsvc --> hashpkg
    intsvc --> jsonp
    intsvc --> gitrepo

    gitrepo --> bare
    gitrepo --> packread
    packread --> bare
    autosync --> gitrepo
    gitrepo -->|push/fetch| remote
    gitrepo -.->|signed commits| gpg
    sqliteidx --> sqlite
```

The diagram emphasises the dependency direction. The CLI layer depends on application services. Services depend on the domain and on infrastructure interfaces. Infrastructure depends on external systems. Domain has no dependencies outside the standard library. The boundaries are enforced by Go's `internal/` directory rule: nothing outside `github.com/osvaldoandrade/ledgerdb/` can import from `internal/`. Only `pkg/` and `cmd/` are accessible to embedders.

## The write path end to end

Walk through a single document write. A user runs:

```
ledgerdb doc put users alice --payload '{"name":"Alice","age":30}'
```

What happens:

1. `cmd/ledgerdb/main.go` calls `ledgerdb.Execute()` (`pkg/ledgerdb/execute.go`), which calls `cli.Execute()` (`internal/cli/execute.go`).
2. The root cobra command (`internal/cli/root.go`) executes its persistent pre-run. Before it, cobra resolves the subcommand and parses its flags and arguments: an unknown command or flag, a flag value that does not parse, or arguments the command does not accept stop the invocation there with exit code 2 (`validation`; `isUsageError` in `internal/cli/usage.go` classifies these errors), and nothing runs. The pre-run configures the logger, then — unless the subcommand creates, repairs or only inspects a repository (`init`, `clone`, `restore`, `version`, `doctor`, `repair`, `serve`) — calls `gitrepo.LoadManifest(opts.RepoPath)` to read `db.yaml` and copies the manifest's `StreamLayout` and `HistoryMode` into `opts`. Without a `db.yaml` (it is not versioned, so clones lack it), `LoadManifest` detects the layout and history mode from the documents tree; an ambiguous result fails with exit code 2 and asks for `ledgerdb repair manifest`. This is the binding point between the persistent on-disk repository config and the per-command service wireup.
3. The `doc put` subcommand handler (`newDocPutCmd` in `internal/cli/cmd_doc.go:36-86`) reads the JSON payload (inline `--payload` or file `--file`), constructs a `*gitrepo.Store` via `newGitStore(opts)` (`internal/cli/gitstore.go`, which carries the sign flags, the resolved history mode and `--durability`), and constructs a `*doc.PutService` with eight collaborators: the store as the `WriteStore`, `canonicaljson.Canonicalizer{}`, `txv3.Encoder{}`, `hash.SHA256{}`, `platform.RealClock{}`, a new `ident.ULIDGenerator`, the resolved layout, and the resolved history mode. It also attaches a schema validator (`WithSchemaValidator`), which only acts on collections applied with `--enforce-schema`.
4. The handler wraps the call in `runWithAutoSync` (`internal/cli/autosync.go:13-24`). If auto-sync is on (the default), this first calls `autoFetch`: a `Store.Fetch` against `origin`, which updates `refs/remotes/origin/main` and fast-forwards local `main` only when that discards nothing. Without an `origin` remote the fetch is a no-op. If it fails for any other reason, it returns up the stack and nothing is written.
5. Inside the wrapper, `service.Put(ctx, repoPath, "users", "alice", payload)` runs. The service (`internal/app/doc/service.go:44-138`):
   - Validates the collection name (`domain.IsValidCollectionName`), validates that the doc ID and the payload are non-empty, normalises the repo path.
   - Computes `streamPath := domain.StreamPath(layout, "users", "alice")` — for a sharded layout this is `documents/users/<hash[0:2]>/<hash[2:4]>/DOC_<hash>`.
   - Calls `store.LoadStreamHead(ctx, repoPath, streamPath)` to read the document's current head transaction hash (empty for a new document). It does so in both history modes: append mode chains the new transaction to it, and both modes ask `PutTx` to check that it did not move.
   - Calls `canonicalizer.Canonicalize(ctx, payload)` to produce canonical JSON: RFC 8785 member ordering and escaping, with numbers kept exactly as sent. A payload that is not valid JSON fails here with `invalid JSON: …` (`ErrInvalidJSON`, exit code 2).
   - If the collection was applied with `--enforce-schema`, validates the canonical document against the collection schema and records the schema version.
   - Generates a new ULID via `idGen.NewID()`.
   - Constructs a `domain.Transaction` with the canonical payload as `Snapshot`, the loaded parent hash, the new ULID, the schema version, and the clock's `Now().UnixNano()`.
   - Calls `encoder.Encode(tx)` to produce deterministic protobuf bytes (`proto.MarshalOptions{Deterministic: true}.Marshal`).
   - Calls `hasher.SumHex(encoded)` for the tx hash.
   - Uses the same encoded bytes for the `state/` entry, so git stores one blob for both paths.
   - Hands the bundle to `store.PutTx(ctx, doc.TxWrite{...})`, with `ExpectedStreamHead` set to the head it read.
6. `Store.PutTx` (`internal/infra/gitrepo/tx_store.go:125-219`) takes the repository lock `ledgerdb.lock` shared (failing with "repository is busy" if maintenance holds it for 30 seconds), acquires the process's cached handle on the bare repository, computes the relative tx filename via `txFileName(tx)` (or `domain.TxCompactFile` in amend mode), and stages the tx blob, the HEAD pointer blob and the state-tree blobs in the write's object batch, which is published as one pack (`writeTxBlobs`). Then it enters the CAS loop:
   - Load `refs/heads/main` and its tree (`loadWriteBase`, which reads the ref the same way the compare-and-swap will).
   - Check the stream's current head against `write.Tx.ParentHash` (append mode) and `write.ExpectedStreamHead` (`checkStreamHead`). If either moved, return `ErrHeadChanged`.
   - Compose a new tree by applying the edits for the four affected file paths (`applyTreeEdits`): history tx, history HEAD, state tx, state HEAD.
   - Write a new commit object (`writeTxCommit`; with `--sign`, `git commit-tree -S`) referencing the new tree and the base commit as parent (or no parent in amend mode).
   - Take `refs/heads/main.lock`, compare the ref with the base commit and write the new value into the lock (`beginRefUpdate`), publish the pack, then rename the lock over the ref and append a reflog entry. With the default `full` durability, one write barrier orders the pack and the new ref value before the ref moves, and the device is flushed once before the write returns. If the ref moved or another writer holds the lock (`ErrReferenceHasChanged`), sleep a jittered backoff (`sleepWithBackoff`) and retry. Up to 5 attempts.
7. On success, `PutTx` returns a `PutResult{CommitHash, TxHash, TxID}` and then, with every lock released, merges small packs if compaction is due (inline in a one-shot CLI call, on a background goroutine in the Go SDK and `serve`). The service returns the result. The CLI handler calls `writePutResult` to print it. The wrapper then runs `autoSync`, a `Store.Sync` that first tries a plain fast-forward push to `origin`. If the remote moved in between, the sync fetches it and replays the new commit on top; only when the same document also changed remotely does it stop with a sync conflict (exit code 4). The write then stays committed locally and is preserved under `refs/ledgerdb/conflicts/<timestamp>` until `ledgerdb sync --on-conflict theirs|ours` resolves it.

The whole sequence runs in a single process and, in a one-shot CLI call, on one goroutine. Wall-clock time depends on process start, on the durability level, on the depth of the path (tree updates are linear in it) and on whether auto-sync is on (the network round-trip dominates if so). In the v0.3.0 measurements on the scale harness's team workload (macOS), a one-shot `doc put` with auto-sync off took about 25 ms with the default `full` durability, process start included, and a put in a long-lived Go process took 3.5 ms with `ordered` and 12.5 ms with `full`. With auto-sync on against a remote git host, add a fetch and a push round-trip.

## The package layout

`cmd/ledgerdb/main.go` is the binary entrypoint. Eleven lines. Calls `os.Exit(ledgerdb.Execute())`.

`pkg/ledgerdb/execute.go` re-exports `cli.Execute()` so embedders that want to host the CLI inside another binary can do so without depending on `internal/`.

`pkg/ledgerdb/doc.go` is the package doc comment for the public surface.

`pkg/ledgerdbsdk` is the Go SDK. `client.go` is the constructor and lifecycle (`New`, `Open`, `Close`); `doc.go` is the document operation surface (Put/Patch/Delete/Revert wrapped in optional auto-sync, plus Get, Log, Fetch and Push); `index.go` is the sidecar access (OpenIndex, SyncIndex, StartIndexWatch/StopIndexWatch, Query, QueryPaginated, GetIndexed); `sync.go` is `Sync`; `maintenance.go` is `Maintain` and `Doctor`; `config.go` is the configuration struct; `errors.go` is the SDK's error sentinels. The SDK is what an embedded application calls when it does not want to shell out to the CLI; it holds a `gitrepo.Store` and an optional `sqliteindex.Store` and provides the same operations the CLI exposes, in-process.

`internal/cli` is the cobra command tree. `root.go` constructs the root command and the persistent pre-run. Command handlers live in one `cmd_*.go` file per command group — for example `cmd_repo.go` (init, clone, status, push), `cmd_doc.go`, `cmd_collection.go`, `cmd_index.go`, `cmd_integrity.go`, `cmd_maintenance.go` and `cmd_maintenance_run.go`, `cmd_sync.go`, `cmd_doctor.go`, `cmd_serve.go`, `cmd_backup.go`, `cmd_restore.go`, `cmd_repair.go` and `cmd_version.go`; `registry.go` holds `registerCommand`. `autosync.go` holds the auto-sync wrapper. `execute.go` is the top-level entrypoint that constructs a fresh root and runs one invocation (`serve` runs its requests through the same path, in-process). `errors.go` maps errors to exit codes and to the JSON error object; `ui.go` is the renderer for human-readable output (colors, key-value formatting, progress spinners).

`internal/domain` holds the small set of types every other package talks. `tx.go` defines `Transaction` and the `TxOp` constants (put, patch, delete, merge). `manifest.go` defines `Manifest` and the version-2 default. `index.go` defines `IndexSpec`. `config.go` defines `StreamLayout` and `HistoryMode` enums. `hds.go` defines the SHA-256 path hashing. `storage.go` defines the on-disk path constants. `names.go` defines `IsValidCollectionName`. `errors.go` defines the sentinels `ErrHeadChanged`, `ErrSyncConflict`, `ErrRemoteChanged` and `ErrInvalidConflictPolicy`, plus the `SyncConflict` and `SyncConflictError` types a sync reports. `collection_policy.go` defines `CollectionPolicy` (`enforce_schema`). `status.go` defines `RepoStatus`. There is no behaviour in this package beyond validators and constructors; the types are plain Go structs.

`internal/app` is the application services layer. Most subdirectories are one bounded context, with `ports.go` defining the interfaces the service depends on, `service.go` (or a more specific name like `verify_service.go`) defining the service itself, `types.go` defining the option/result structs, and `errors.go` defining the typed errors. The contexts are:

- `app/collection` — apply collection schemas, index specs and the schema-enforcement policy
- `app/doc` — put, patch, delete, get, log, revert
- `app/chain` — the per-document chain logic (index, lazy walk, replay) shared by reads, maintenance, integrity and disaster recovery
- `app/index` — sync the SQLite sidecar, the watch loop and its observer hooks
- `app/integrity` — verify the parent-hash chain and, with `--deep`, the `state/` snapshots
- `app/repo` — init, clone, status and manifest repair of repositories
- `app/maintenance` — git gc, `maintenance run`, snapshot compaction
- `app/doctor` — the repository health report
- `app/dr` — backup, backup verification, restore, truncate (which only records a plan)
- `app/migrate` — schema migrations
- `app/stats` — repository statistics, diff
- `app/inspect` — decode arbitrary tx blobs
- `app/paths` — shared path normalisation

`internal/infra` is the adapter layer. Each subdirectory is an implementation of one or more ports declared by the application services:

- `infra/gitrepo` — the heart of the system; implements every store interface (`WriteStore`, `ReadStore`, `CommitSource`, `Fetcher`, `IndexSpecReader`, `StreamLister`) by talking to a bare git repository via `go-git`, LedgerDB's own pack reader and selective fallback to system `git`; it also moves refs with git's lock-file protocol and implements sync
- `infra/packread` — reads packed objects with a binary search over the pack indexes on disk instead of loading them into memory
- `infra/txv3` — protobuf encoder/decoder with the `tx.proto` schema
- `infra/canonicaljson` — canonical JSON (RFC 8785 member ordering and escaping; numbers keep their exact text)
- `infra/jsonpatch` — RFC 6902 patch executor wrapping `evanphx/json-patch`
- `infra/hash` — SHA-256
- `infra/ident` — ULID generation
- `infra/sqliteindex` — the SQLite sidecar implementation
- `infra/sqlitemaint` — sidecar checkpoint and optimize for `maintenance run --db`, and the sidecar probe behind `doctor --db`
- `infra/schema` — JSON Schema validation of collection schemas and of documents in collections that enforce one, using LedgerDB's copy of `santhosh-tekuri/jsonschema` v5.3.1 in `internal/thirdparty/jsonschema`
- `infra/filesystem` — file-system schema source

`internal/platform` holds two cross-cutting concerns: `Clock` (a real clock backed by `time.Now()`) and a structured logger configuration. `internal/buildinfo` holds the version, commit and build date stamped into the binary at link time.

## Roles inside one process

A running `ledgerdb` CLI process is single-threaded in the common case. There is one goroutine doing CLI handling, one for the spinner if one is shown, and zero background workers. State changes complete synchronously before the process exits, including the pack compaction a write may trigger. `integrity verify` is the one routine command that fans out: its checks run on a pool of `--workers` goroutines (default: the number of CPUs).

The exceptions are the long-running commands:

- `ledgerdb index watch` runs a loop that sleeps, syncs, retries failed syncs with backoff, and exits on context cancellation (SIGINT or SIGTERM). With `--metrics-addr`, a second goroutine runs an HTTP server. With `--audit-log`, a third goroutine flushes the buffered audit writer on a timer.
- `ledgerdb serve --stdio` (`internal/cli/cmd_serve.go`) stays resident and runs one request at a time, in-process. It merges write packs on a background goroutine and, unless `--auto-maintenance=false`, runs an incremental `maintenance run` between requests once it has been idle for `--maintenance-idle` and enough written objects have piled up.
- `ledgerdb repl` (`internal/cli/cmd_repl.go`) holds the process open for an interactive session in which each line runs a `ledgerdb` subcommand against the same repository; it does not run SQL.
- The SDK's `StartIndexWatch` (`pkg/ledgerdbsdk/index.go:358`) does the equivalent of `index watch` in an embedded process, and the SDK client merges write packs on a background goroutine.

There is no other background work. The auto-sync wrapper runs its fetch and its sync synchronously in the foreground; there is no async push queue, no upload retry daemon.

## The contract between layers

Every application service depends on its collaborators through interfaces declared in its `ports.go`. For example, `internal/app/doc/ports.go` declares `WriteStore`, `ReadStore`, `Canonicalizer`, `Encoder`, `Decoder`, `Patcher`, `Hasher`, `Clock`, `IDGenerator`. The `PutService` constructor takes the ones a put needs. The CLI wireup constructs the concrete implementations from `internal/infra/*` and `internal/platform` and passes them in. The service has no knowledge that the `WriteStore` is backed by git; it only knows the interface.

This is the seam that makes the application testable. Every service has a `*_test.go` that exercises it with mock implementations of the ports — `doc/service_test.go`, `collection/service_test.go`, `index/service_test.go`, and so on. The tests run in microseconds because they do not touch disk. The integration tests under `internal/infra/gitrepo/tx_store_integration_test.go` exercise the gitrepo-backed paths against a real bare repo in a tempdir.

The same seam is what makes the SDK possible. The SDK constructs the same services with the same infrastructure and exposes them through `ledgerdbsdk.Client` (`pkg/ledgerdbsdk`). An embedder that wants to swap, say, the canonicaliser for a different implementation could (in principle, with some refactoring) reimplement the port and inject it. The interfaces are small and stable.

## What lives outside the picture

Several things in real deployments are outside this process and outside the diagram. The git remote — GitHub, GitLab, gitea, a bare repo on shared storage — is the substrate the system runs on. Its availability, durability, and access control are the operator's problem; LedgerDB does not provide them. The GPG or SSH agent that signs commits (when `--sign` is on) is another external dependency, invoked via shelling out to system `git commit-tree -S`. The SQLite file is not part of git history and is per-replica; it is not part of the replication story. Container orchestrators, service meshes, secret managers, and the rest of the cloud-native stack are all outside scope.

The deployment footprint is small. One static binary, no external runtime dependencies (the system `git` binary is needed for backups and restores, signed commits, `maintenance gc`, `maintenance run`, `stats`, and the fallback of fetch, push and clone when the in-process client cannot authenticate or agree on SSH algorithms, but not for reads, writes or sync), embedded SQLite via the pure-Go `modernc.org/sqlite` driver. Operators who have run distributed databases will find the operational surface markedly smaller — there is one process to deploy (or one library to embed), one bare repo to back up, one SQLite file to rebuild on demand. The compactness is the point. The system is a document store on top of git, not a distributed database, and the operational footprint matches the role.

## See also

- [Overview](Concepts-Overview) for the elevator pitch
- [Documents and Collections](Concepts-Documents-And-Collections) for the data model the services operate on
- [Transactions and TxV3](Concepts-Transactions-And-TxV3) for the on-wire encoding
- [Storage Layout](Concepts-Storage-Layout) for the on-disk shape
- [Indexing](Concepts-Indexing) for the SQLite sidecar that completes the architecture
- [Replication](Concepts-Replication) for the multi-replica story
- [Conflict Resolution](Concepts-Conflict-Resolution) for what the CAS loop actually catches
- [Integrity and Verification](Concepts-Integrity-And-Verification) for the audit surface
