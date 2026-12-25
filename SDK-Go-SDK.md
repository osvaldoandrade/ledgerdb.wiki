# SDK Go SDK

The Go SDK lives at [`pkg/ledgerdbsdk/`](../tree/main/pkg/ledgerdbsdk) and is the in-process surface for embedders. It opens the same git store and the same SQLite sidecar that the CLI opens, calls the same application services in `internal/app/*`, and returns Go values to the caller. There is no subprocess, no IPC, no serialisation overhead on the hot path. The package is small on purpose: one `Client`, a handful of typed result structs, a sentinel-error set, the index-watch lifecycle, and sync, maintenance and health checks. Everything else is the manifest-driven configuration of the underlying services. Add it with `go get github.com/osvaldoandrade/ledgerdb@latest`; building it needs Go 1.26 or newer (`GOTOOLCHAIN=auto` downloads it).

This page documents the public surface in source order: configuration in `pkg/ledgerdbsdk/config.go`, lifecycle in `client.go`, document operations in `doc.go`, query and index operations in `index.go`, sync in `sync.go`, maintenance and health in `maintenance.go`, errors in `errors.go`. The end of the page contrasts `pkg/ledgerdbsdk/` with the lower-level `pkg/ledgerdb/` core package and walks one end-to-end worked example.

## Configuration

`Config` in [`pkg/ledgerdbsdk/config.go`](../tree/main/pkg/ledgerdbsdk/config.go) is a plain struct. The required field is `RepoPath`; everything else has a sensible default. `AutoSync` makes each write fetch from `origin` before it and sync after it (`true` in `DefaultConfig`, `false` in a zero `Config`); `AutoWatch` controls whether `Open` starts the polling indexer on its own (default `false`). `SignCommits` and `SignKey` enable git commit signing through the underlying `gitrepo.Store`. `StreamLayout` and `HistoryMode` are normally left empty so the SDK reads them from the repository's `db.yaml`, or detects them from the documents when a clone has no `db.yaml`; if they are set explicitly they must match what the repository holds or `New` returns `ErrManifestMismatch`. `Durability` selects how writes reach stable storage: `DurabilityFull`, `DurabilityOrdered` or `DurabilityRelaxed`. Left empty it is `DurabilityOrdered` (`DefaultDurability`): the repository is never corrupted, but a power loss may lose the last acknowledged writes. The CLI and `serve` default to `full`; set `DurabilityFull` where every acknowledged write must survive a power loss.

The nested `IndexConfig` controls the SQLite sidecar: `DBPath` (default `<repo>/index.db`), `Mode` (`IndexModeState` or `IndexModeHistory`), `Interval` and `Jitter` for the watch loop, `BatchCommits` for SQLite transaction grouping in history mode (state mode applies up to 2,000 documents per transaction), `Fast` to relax SQLite durability (`synchronous=NORMAL`; the sidecar stays in WAL mode either way), `Fetch` to pull from `origin` before each sync, `OnlyChanges` to suppress watch results when nothing applied, and `EmitResults` to send summaries down the `WatchResults()` channel.

`DefaultConfig(repoPath)` returns an opinionated profile: auto-sync on, state mode, 1-second poll, 200 commits per SQLite transaction, `Fast` on, fetch on, only-changes on, results on. The CLI's defaults differ slightly — they target one-shot operators rather than embedded watchers — but the SDK defaults are tuned for the case where a long-running process wants near-real-time SQLite updates.

```go
cfg := ledgerdbsdk.DefaultConfig("/var/lib/myapp/ledger.git")
cfg.AutoWatch = true                // start watch in Open
cfg.Index.Interval = 500 * time.Millisecond
cfg.SignCommits = true
cfg.SignKey = "ABCD1234"
```

`normalizeConfig` in the same file fills missing defaults at `New`/`Open` time and returns `ErrRepoPathRequired` if `RepoPath` is empty. The check is a guardrail rather than a deep validation; the repository's actual readiness is established when the git store and SQLite index are opened.

## Lifecycle: New, Open, Close

The lifecycle in [`pkg/ledgerdbsdk/client.go`](../tree/main/pkg/ledgerdbsdk/client.go) is deliberately two-stage. `New(cfg)` normalises the config, resolves the manifest the way the CLI does (`db.yaml`, or the format detected from the documents when it is missing, with `ErrFormatAmbiguous` when the documents do not share one format), reconciles any manifest overrides, and constructs the `gitrepo.Store` with the chosen sign, history and durability options. It also switches the process to background pack compaction, since a client lives as long as its process. It does not open the SQLite index and it does not start the watch. `Open(ctx, cfg)` is the convenience wrapper that calls `New`, then `OpenIndex`, then (if `cfg.AutoWatch`) `StartIndexWatch`. The split exists because some callers — a CLI that only needs `Get` and `Put` from the ledger, an integrity verifier — never want the SQLite index opened at all, and paying the open cost just to immediately close it is wasteful.

`OpenIndex(ctx)` opens (or no-ops if already open) the SQLite store through `sqliteindex.OpenWithOptions` with the `Fast` flag honoured from config. It then `PingContext`s the DB to surface configuration errors early and stashes both `*sqliteindex.Store` and the underlying `*sql.DB` on the client behind a mutex. `Close()` stops the watch, waits for background pack compaction to finish, and closes the SQLite store. There is no separate `CloseIndex`; the index is conceptually owned by the client and shared with the watch loop.

The watch is the only piece of the client that runs its own goroutine (pack compaction runs on one too, for the whole process). `StartIndexWatch(ctx)` launches a single polling goroutine that calls `service.Sync(...)`, waits `Interval` plus a random share of `Jitter`, and repeats. A failed sync does not stop it: the error is offered on the `errs` channel and the next attempt waits with exponential backoff, starting at `Interval` and capped at one minute (or at `Interval`, if that is longer). When `EmitResults` is on and `OnlyChanges` does not suppress it, each summary is offered on the `results` channel. Both channels hold one value and the loop never blocks on them: an unread summary absorbs newer ones (counters summed, flags OR-ed, `LastCommit` the newest, `Collections` the largest), and a newer error replaces an unread one. `WatchResults()` and `WatchErrors()` expose the channels; `StopIndexWatch()` cancels the loop and waits for it to exit.

One detail worth flagging: `StartIndexWatch` derives the loop's context from the `ctx` passed in, so canceling that context also ends the loop, and both channels are closed when it ends (a later `StartIndexWatch` starts a new loop). The loop counts as finished before it closes them, so a `StartIndexWatch` called as soon as either channel is closed starts the new loop rather than returning `ErrWatchRunning`. After `StopIndexWatch()` or `Close()`, `WatchResults()` and `WatchErrors()` return `nil`, and receiving from a nil channel blocks forever. Take the channels while the watch runs, and select on your own `Done()` as well.

## Document operations

The document surface in [`pkg/ledgerdbsdk/doc.go`](../tree/main/pkg/ledgerdbsdk/doc.go) mirrors `ledgerdb doc *`. Every method takes a `context.Context`, a `collection` and `docID`, and returns either a typed result or a sentinel error.

`Get(ctx, collection, docID)` returns a `Doc{ Payload, TxHash, TxID, Op }`. `GetInto(ctx, collection, docID, target)` is the same call followed by `json.Unmarshal` into the supplied target; it returns a `DocMeta` carrying the same identifiers without the raw payload. Both go through `docapp.NewGetService`, which reads the document's `state/` entry and replays its stream from the newest snapshot only when that entry carries no snapshot, the same way the CLI does.

`Put(ctx, collection, docID, payload)` writes a snapshot and returns `PutResult{ CommitHash, TxHash, TxID }`. `PutJSON` is the marshal-then-Put convenience. Internally the call is wrapped in `withAutoSync`: if `cfg.AutoSync` is true, the SDK fetches before the put (the fetch only fast-forwards `main` and never discards a local commit) and syncs after it, which pushes the write and, when `origin` moved meanwhile, first replays it on top of the remote; otherwise it just runs the put. A sync conflict returns a `*SyncConflictError`, with the write committed locally and preserved under the ref it names. The fetch and the sync are blocking and run in the caller's goroutine. On a collection applied with `--enforce-schema`, `Put`, `Patch` and `Revert` validate the document against the collection schema and return `ErrSchemaViolation` when it does not match.

`Patch` (and `PatchJSON`) takes RFC 6902 patch operations and applies them through `docapp.NewPatchService`. `Put` and `Patch` return `ErrInvalidJSON` when the payload or the patch is not valid JSON (a syntax error, invalid UTF-8, a duplicate member name), and `Patch` returns `ErrInvalidPatch` when the patch is malformed or does not apply to the current document (a missing path, a failed `test`); no transaction is written in either case. `Delete` writes a tombstone. `Revert(ctx, collection, docID, opts)` rewinds the document by writing a new snapshot whose contents match an earlier transaction identified by `TxID` or `TxHash` (set one of them; both together are rejected).

`Log(ctx, collection, docID)` returns the full document history as `[]LogEntry`. `LogPaginated(ctx, collection, docID, opts)` returns a `LogPage` with `Entries` and `NextCursor`, newest first; `opts` is a `LogOptions{ Limit, Cursor }`, and `Cursor` is the opaque base64 token returned as `NextCursor` from a previous call (the same token `ledgerdb doc log --cursor` takes). The cursor is meaningful only for the same doc on the same repository state; the SDK returns `ErrInvalidCursor` if it is corrupted or version-mismatched.

`Fetch(ctx)`, `Push(ctx)` and `Sync(ctx, opts)` are exposed for callers that want explicit control of replication and have therefore set `AutoSync: false`. `Fetch` and `Push` are thin wrappers over `store.Fetch` and `store.Push`; `Sync` is described below.

## The Query surface

[`pkg/ledgerdbsdk/index.go`](../tree/main/pkg/ledgerdbsdk/index.go) exposes three query primitives. `DB()` returns the underlying `*sql.DB` once `OpenIndex` has succeeded. `Query(ctx, sql, args...)` is a thin pass-through to `db.QueryContext`. Both are for callers who want the full `database/sql` surface — streaming `*sql.Rows`, custom scan, prepared statements — without the SDK pretending to be an ORM.

`QueryPaginated(ctx, sql, args, cursor, limit)` is the cursor-paginated variant. It enforces three constraints: the query must include `ORDER BY` (best-effort textual check via `hasOrderBy`) or it returns `ErrMissingOrderBy`; the query must not include its own `LIMIT`/`OFFSET` because the SDK appends them; and the cursor must be one the SDK itself emitted (it returns `ErrInvalidCursor` for anything else). Rows are materialised into `[]QueryRow` (`map[string]any`) because pagination already implies bounded page size; use `Query()` for streaming reads. The default page size when `limit <= 0` is `DefaultQueryPageLimit = 100`. Cursors are versioned (`QueryCursorVersion = 1`) and base64-encoded JSON of `{ v, off }`; older cursors will be rejected at decode time when the schema changes.

The query path routes through the SQLite sidecar — there is no query path that goes against the git store directly. That is the load-bearing decision behind the SDK's `Open` lifecycle: a `Client` with no index opened can do all the document operations but not the query operations, and any `Query*` call against such a client returns `ErrIndexNotOpen` from `indexDB()`.

`GetIndexed(ctx, collection, docID)` is the key-value read against the SQLite mirror rather than against the git store. It is the right call when the watch loop has already applied the relevant transactions and the caller wants the latency of a SQLite point lookup. `GetIndexedInto` is the unmarshal-into convenience. Both return an `IndexedDoc` (`DocID`, `Payload`, `TxHash`, `TxID`, `Op`, `SchemaVersion`, `UpdatedAtUnixNano`, `Deleted`); a deleted document comes back with `Deleted` set, since the sidecar keeps its row. Both surface `ErrNotFound` when the row is absent and `ErrIndexNotOpen` when the index has not been opened.

## The Index watch lifecycle

`SyncIndex(ctx)` runs a single index sync and returns an `IndexSyncResult` summary, including `UniqueViolations`, the duplicate keys recorded for `unique` index specs in `ledger_index_violations` (uniqueness is reported, not enforced). It is the right entry point for callers who want to drive the sync cadence themselves — for example, from a custom scheduler — without standing up the polling goroutine.

`StartIndexWatch(ctx)` is the polling form. It validates that `Interval > 0` and `Jitter >= 0`, returns `ErrWatchRunning` if a watch is already active, and otherwise spawns the goroutine described in the lifecycle section above. Multiple watches per client are not supported; one repository, one watcher.

`StopIndexWatch()` cancels the watch context, which interrupts an in-flight sync, waits for the goroutine to exit, and returns `nil`: sync failures are reported only on `WatchErrors()`. `Close()` calls it for you. The contract is that after `Close()` returns, the SQLite handle is gone and `WatchResults()` returns `nil`.

## Sync, maintenance and health

`Sync(ctx, opts)` in [`pkg/ledgerdbsdk/sync.go`](../tree/main/pkg/ledgerdbsdk/sync.go) is `ledgerdb sync` as a method. It fetches `origin`'s `main` into `refs/remotes/origin/main`, integrates it without discarding a local commit (a fast-forward, or a replay of the local commits on top of the remote with their transaction bytes unchanged) and pushes. `SyncOptions.OnConflict` decides what happens to a document changed on both sides: `ConflictFail`, the default, returns a `*SyncConflictError` listing the documents and leaves local `main` untouched; `ConflictTheirs` keeps the remote version; `ConflictOurs` writes the local version on top of it. Before any resolution the local tip is saved under `refs/ledgerdb/conflicts/<timestamp>`. `MaxAttempts` (default 3) bounds the cycles retried when the remote or the local `main` moves during the sync; a remote that keeps moving ends with `ErrRemoteChanged`, which is safe to retry. The returned `SyncResult` reports `Remote` (false when there is no `origin`), `FastForwarded`, `Replayed`, `Pushed`, `Attempts`, the heads before and after, and, for a resolved conflict, `Resolution`, `Conflicts` and `ConflictsRef`.

`Maintain(ctx, opts)` in [`pkg/ledgerdbsdk/maintenance.go`](../tree/main/pkg/ledgerdbsdk/maintenance.go) is `ledgerdb maintenance run`: it packs refs and objects, expires reflogs, prunes unreachable objects older than two weeks, and checkpoints and optimizes the configured sidecar when it exists, all under the exclusive repository lock, so writers in every process wait for it. `MaintainOptions.Full` repacks everything into one pack, `Fsck` adds a connectivity check (`ErrFsckFailed` when it reports problems), `SkipIndex` leaves the sidecar alone and `LockTimeout` bounds the wait for in-flight writers (two minutes when zero). `Doctor(ctx)` is the read-only `ledgerdb doctor`: a `DoctorReport` whose `Status` is the worst of its `Checks`, with the object counts, stale locks, divergence from `origin` and, when the configured index database exists, how many commits the sidecar is behind (`Index.BehindCommits`). `report.Check("sidecar")` looks up one check by name.

## Error model

[`pkg/ledgerdbsdk/errors.go`](../tree/main/pkg/ledgerdbsdk/errors.go) defines a small sentinel set: `ErrRepoPathRequired`, `ErrIndexNotOpen`, `ErrWatchRunning`, `ErrNotFound`, `ErrManifestMismatch`, `ErrInvalidCursor`, `ErrMissingOrderBy`, `ErrSyncConflict`, `ErrRemoteChanged`, `ErrInvalidConflictPolicy`, `ErrSchemaViolation`, `ErrInvalidJSON`, `ErrInvalidPatch` and `ErrHeadChanged`, plus the `*SyncConflictError` type, which matches `ErrSyncConflict` and carries the conflicting documents and the ref that preserves the local commits. `ErrFormatAmbiguous` (in `client.go`) and `ErrFsckFailed` (in `maintenance.go`) complete the set. They are the values to `errors.Is` against. `ErrSchemaViolation`, `ErrInvalidJSON`, `ErrInvalidPatch` and `ErrHeadChanged` are the errors of `internal/app/doc` and `internal/domain` themselves, exported under the SDK's name, and writes return them unchanged. Document-layer errors from `internal/app/doc` are translated through `mapDocErr` so the SDK boundary returns SDK errors; `ErrDocNotFound` becomes `ErrNotFound`, `ErrInvalidCursor` propagates as such. Sync errors go through `mapSyncErr` the same way. Other errors pass through as-is because they are typically unwrapped operating-system or git errors that the caller may want to inspect.

The SDK does not invent new error categories beyond what the underlying services return. If a write fails because the manifest disallows it, the underlying domain error surfaces; if a SQLite query fails because the table does not exist (i.e. the watch has not run against a new collection yet), the `*sql` error surfaces. Callers should not over-classify.

## Concurrency model

A single `Client` serialises through one repository on disk. Document writes go through `gitrepo.Store`, which writes the objects and moves `refs/heads/main` itself; a write runs the `git` binary only to sign a commit. Within one process, git reads and writes on a repository take turns on a process-wide repository handle, so concurrent goroutines on one `Client` are safe and simply queue. Writers in other processes race through compare-and-swap on `refs/heads/main`, up to five attempts with jittered backoff; contention past that, or a concurrent change to the same document, returns `ErrHeadChanged` (`stream head changed`). Nothing was written, and retrying can succeed; when another writer changed the same document, read it first if its changes matter, because a new `Put` replaces them. Every write holds `ledgerdb.lock` shared, so `Maintain` and other maintenance wait for in-flight writes and block new ones while they run; a blocked write waits up to 30 seconds, then fails with "repository is busy".

The watch loop runs in its own goroutine and synchronises with the rest of the client through the SQLite-store mutex and through Go channels. The client's `*sql.DB` holds a single SQLite connection, so the watch's sync transactions and the client's own `Query`, `QueryPaginated` and `GetIndexed` calls take turns on it: a long query, or a `*sql.Rows` left open, delays the next sync. Other processes can read the sidecar while the watch writes, because it runs in WAL mode.

## `pkg/ledgerdbsdk/` versus `pkg/ledgerdb/`

The lower-level core package at `pkg/ledgerdb/` is two files. `doc.go` is a package comment. `execute.go` exports one function: `Execute() int`, which forwards to `internal/cli.Execute()`. Its real purpose is to be the build root for `-buildmode=archive` and `-buildmode=shared` so a foreign binary can link the LedgerDB CLI as a library (see the `build-core` and `build-core-shared` targets in the [`Makefile`](../tree/main/Makefile)). It is not the embedder API. Anything in a Go program that wants `Get`, `Put`, `Query`, `Log` should depend on `pkg/ledgerdbsdk/` instead and never reach into `internal/`.

## Worked example

The following program opens a repository, applies a collection, writes a handful of documents, waits until the index watch has applied the last of them, runs a paginated query against the SQLite sidecar, and exits cleanly.

```go
package main

import (
    "context"
    "encoding/json"
    "fmt"
    "log"
    "os/exec"
    "time"

    "github.com/osvaldoandrade/ledgerdb/pkg/ledgerdbsdk"
)

func main() {
    ctx := context.Background()

    // Collection apply is not (yet) part of the Go SDK surface; shell out for it.
    must(exec.Command("ledgerdb", "--repo", "./data.git",
        "collection", "apply", "tasks",
        "--schema", "./schemas/task.json",
        "--indexes", "status,assignee").Run())

    cfg := ledgerdbsdk.DefaultConfig("./data.git")
    cfg.AutoWatch = true
    client, err := ledgerdbsdk.Open(ctx, cfg)
    if err != nil {
        log.Fatal(err)
    }
    defer client.Close()

    var last ledgerdbsdk.PutResult
    for i := 0; i < 5; i++ {
        last, err = client.PutJSON(ctx, "tasks", fmt.Sprintf("t%d", i), map[string]any{
            "title":  fmt.Sprintf("task %d", i),
            "status": "open",
        })
        if err != nil {
            log.Fatal(err)
        }
    }

    // Wait for the watcher to apply the last commit.
    results := client.WatchResults()
    timeout := time.After(5 * time.Second)
    for caughtUp := false; !caughtUp; {
        select {
        case r := <-results:
            caughtUp = r.LastCommit == last.CommitHash
        case <-timeout:
            log.Fatal("index watch did not catch up")
        }
    }

    rows, next, err := client.QueryPaginated(ctx,
        `SELECT doc_id, payload FROM collection_tasks WHERE json_extract(payload,'$.status') = ? ORDER BY doc_id`,
        []any{"open"}, "", 3)
    if err != nil {
        log.Fatal(err)
    }
    for _, row := range rows {
        var payload map[string]any
        _ = json.Unmarshal(row["payload"].([]byte), &payload)
        log.Println(row["doc_id"], payload["title"])
    }
    log.Println("next cursor:", next)
}

func must(err error) { if err != nil { log.Fatal(err) } }
```

The example shells out for `collection apply` because the current `pkg/ledgerdbsdk/` does not expose a `Collection.Apply` method; the document and query surface is what is in the SDK today, and collection management is on the CLI path. It is not the only place where the Go SDK is currently less than complete with respect to the CLI: the disaster-recovery commands (`backup`, `restore`, `truncate`), `integrity verify`, `migrate` and `repair` are also CLI-only today.

## See also

- [SDK CLI Reference](SDK-CLI-Reference) — the canonical surface for everything in this package.
- [SDK TypeScript SDK](SDK-TypeScript-SDK) — the Node bridge to the CLI; useful contrast.
- [SDK REPL And Query Explain](SDK-REPL-And-Query-Explain) — how the same query path is used interactively.
- [Querying and Indexing Strategy](Concepts-Indexing) — design context for the SQLite sidecar.
- [Versioning and Conflict Resolution](Concepts-Versioning-And-Causality) — the per-doc stream model behind `Get`/`Put`/`Patch`.
