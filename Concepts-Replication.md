# Replication

LedgerDB does not implement its own replication protocol. It delegates the entire data-plane problem to git. A push from one repository to another is `git push`; a pull is `git fetch`. Cold transport — moving data between hosts with no network connectivity — is `git bundle create` and `git bundle verify`/`fetch`. Push, fetch and clone go through `go-git`, with a fallback to the system `git` binary when `go-git` cannot authenticate the user or the server or agree on SSH algorithms; bundles always use the system `git` binary. On top of them, `ledgerdb sync` integrates remote work into local history without discarding local commits. The code is in `internal/infra/gitrepo`: `push.go`, `sync.go`, `clone.go`, `bundle.go`, and `index_source.go` for the fetch entry point.

This means everything you know about git's replication model applies. Pushes are atomic per ref. Fetches are non-destructive. Two clones of the same repository converge by each fetching from a shared upstream and replaying their local writes on top of it (`ledgerdb sync`), not by talking to each other. Eventual consistency holds as long as somebody pushes. Strong consistency requires a single primary writer with all other replicas in read-only mode. There is no built-in leader election, no quorum, no consensus algorithm — those would all be reimplementations of mechanisms git does not have.

This page covers the git surface LedgerDB exposes, `ledgerdb sync` and the conflicts it reports, the auto-sync wrapper that makes CLI writes sync-aware, the bundle path for offline transport, and the consistency story under partitions. It does not cover authentication mechanics in detail (the relevant code is `internal/infra/gitrepo/auth.go`) nor the compare-and-swap loop that orders writers inside one repository — that is [Conflict Resolution](Concepts-Conflict-Resolution).

## The git operations LedgerDB uses

Five operations are wrapped:

**Push** (`Store.Push` at `internal/infra/gitrepo/push.go:46-52`, built on `pushMain` at `push.go:58-103`) — calls `repo.PushContext` with the fixed refspec `refs/heads/main:refs/heads/main` and the configured auth. The refspec is never forced, so a push can only fast-forward origin and never discards remote work. On a rejection (origin's main moved since our last fetch), `Store.Push` returns `domain.ErrSyncConflict` ("remote ahead; sync required", exit code 4, not retryable), so callers can distinguish "integrate the remote first" from "the network is broken"; `ledgerdb sync` is the command that integrates. When go-git cannot authenticate the user or the server, or agree on SSH algorithms (`systemGitMayRecover` in `push.go`), it falls back to the system `git push --porcelain origin refs/heads/main:refs/heads/main` — go-git takes HTTPS tokens only from the environment, offers only the SSH agent's keys, checks host keys against `~/.ssh/known_hosts` and `/etc/ssh/ssh_known_hosts`, takes only `Hostname` and `Port` from `~/.ssh/config` and supports fewer algorithms than OpenSSH, so the fallback gives operators an escape hatch when the embedded library cannot negotiate. Network failures and cancellations are not retried. The fallback runs with stdin closed and git's terminal and GUI prompts and the prompts of OpenSSH 8.4 and later disabled, captures its output and writes no upstream configuration, so it can never hang a background writer. `ledgerdb push` runs this operation alone.

**Fetch** (`Store.Fetch` at `internal/infra/gitrepo/index_source.go:26-29`, built on `fetchOriginMain` and `fastForwardMain` in `sync.go`) — calls `repo.FetchContext` with the single refspec `+refs/heads/main:refs/remotes/origin/main`. The `+` force-updates the remote-tracking ref only; a fetch never writes a local branch. Fetch then moves local `refs/heads/main` to the fetched tip, by compare-and-swap, only when that cannot discard anything: local main is missing or is an ancestor of origin's main. Unpublished or diverged local commits are left untouched for `ledgerdb sync` to integrate. Releases before 0.3.0 fetched `+refs/heads/*:refs/heads/*`, which force-overwrote local main and silently dropped commits that had not been pushed yet. Fetch is used by the auto-sync wrapper before writes and by `index sync` and `index watch` before each sync iteration (`--fetch`, default true). Its system-git fallback fetches the same refspec with `--refmap=`, so a mirror-style fetch refspec in the repository's git config cannot force-update local main either. If there is no `origin` remote, the call returns nil — fetch is a no-op for repositories that were never given a remote.

**Sync** (`Store.Sync` at `internal/infra/gitrepo/sync.go:148-194`; the CLI command is in `internal/cli/cmd_sync.go`, the Go SDK method is `Client.Sync`) — fetch, integrate, push. It is the only operation that rewrites local commits; their transactions survive byte for byte, and no local write is discarded. The next section describes it.

**Clone** (`Store.Clone` at `internal/infra/gitrepo/clone.go:27-65`) — wraps `git.PlainCloneContext` with `bare = true`, asking for `refs/heads/main` and falling back to the remote's `HEAD` when the remote has no `main`. When go-git fails in a way the push fallback covers, the clone runs once more as `git clone --bare`, under the same no-prompt rules and after removing what the failed attempt left, and the result is given the refs and configuration of a go-git clone: remote branches under `refs/remotes/origin/`, and one local branch, `main` or else the branch the remote's `HEAD` names (`cloneWithSystemGit` in `clone.go`). The cloned repository is bare just like the source; LedgerDB does not maintain a working tree because there is nothing to check out (the bare repo's tree-only state is the data). Clone applies the same git configuration as `ledgerdb init` (`gc.auto=0`, `receive.autogc=false`, `core.logAllRefUpdates=true`) and writes the `db.yaml` it detects from the documents tree, because `db.yaml` is not versioned and a clone never receives it. When the detected format is ambiguous, the clone is kept, no `db.yaml` is written, and the command fails asking for `ledgerdb repair manifest`. Clone creates missing parent directories and refuses to clobber an existing target (`ensureClonePath` at `clone.go:221-241`).

**Bundle** (`Store.Bundle` and `Store.RestoreBundle` at `internal/infra/gitrepo/bundle.go:19-71`) — shells out to system `git bundle create --all` and `git bundle verify`/`fetch` because go-git does not implement the bundle format. A bundle is a single file containing every git object reachable from every ref; it is the standard git tool for moving repositories between disconnected hosts. The restore path creates a fresh bare repository through `Store.Init` (so it gets the same configuration as `ledgerdb init`), verifies the bundle, fetches every ref from it, and then points HEAD at `refs/heads/main` as a best-effort cleanup.

Anything else — `merge`, `cherry-pick`, `reset --hard`, any rebase other than the replay `ledgerdb sync` performs — is outside LedgerDB's CLI surface. An operator who needs these has the bare repository and can run system git directly, with one constraint: LedgerDB history must stay linear. `ledgerdb sync` refuses to replay local history that contains merge commits, and the indexer rejects merge commits.

## Sync: fetch, integrate, push

`ledgerdb sync [--on-conflict fail|theirs|ours]` publishes local commits and integrates remote ones without discarding an acknowledged local commit. One cycle runs three steps:

1. **Fetch** origin's main into `refs/remotes/origin/main`, as above.
2. **Integrate** it into local main, holding the repository lock shared so maintenance cannot prune objects the sync is writing. If local main is behind, it fast-forwards. If it is ahead, there is nothing to integrate. If both sides have new commits since a common ancestor, or the two histories share no commit (amend-mode commits have no parent), the local-only commits are replayed, oldest first, on top of origin's main. Local main only moves by compare-and-swap from the value read at the start of the step; a local write that lands in between makes the sync run the cycle again.
3. **Push** without force, requiring origin's main to still be at the fetched commit. When origin moved in between, the whole cycle runs again after a jittered backoff, up to 3 attempts; after that the sync fails with `ErrRemoteChanged` ("remote changed during sync; retry", exit code 4, `retryable: true`). Nothing is lost, and running it again is safe.

A replayed commit keeps its tree edits, author and message. One whose original was signed is signed again, with `--sign-key` when given and otherwise git's default signing key, even when the sync itself was not given `--sign` (`commitReplayed` in `sync.go`). Transaction blobs and stream subtrees are reused by hash, so every transaction keeps its bytes and its hash, and every document's parent-hash chain stays valid. Conflicts are detected per document stream: its `documents/` and `state/` entries together (any other tree path is a unit of its own). For each unit a local commit changed, replay compares the unit on the new base (origin's tip plus what was replayed so far) with the version the local commit started from. When they are the same, origin did not touch the unit since the histories diverged and the local change is applied; when the new base already holds the commit's result, nothing is needed; anything else is a conflict, and that change is not applied.

`--on-conflict` decides what happens to the conflicting documents:

- `fail` (the default) stops. Local main is left untouched, and the command exits 4 with `kind: "conflict"`, `retryable: false` and `details` holding `docs` (each with `collection`, `doc_id` and `stream`), `conflicts_ref`, `local_head` and `remote_head`.
- `theirs` keeps origin's version of each conflicting document and replays the rest of the local work.
- `ours` replays the rest, then writes one new transaction per conflicting document on top of origin's head, holding the local final state (a put, or a delete when the document was deleted locally), so every stream keeps a valid chain. The local intermediate transactions of those documents do not reach main.

Whatever the policy, the local tip is saved under `refs/ledgerdb/conflicts/<UTC timestamp>` before any resolution (an existing conflicts ref that already holds the same tip is reused), so every local commit stays reachable. Conflicts refs are local: sync pushes only `main`.

## The auto-sync wrapper

The CLI's persistent `--sync` flag (default true, controlled by `LEDGERDB_AUTO_SYNC`) wraps every state-changing command in a fetch, the write, then a sync. The implementation is `runWithAutoSync` (`internal/cli/autosync.go:13-24`):

```go
func runWithAutoSync(cmd *cobra.Command, opts *RootOptions, store *gitrepo.Store, fn func() error) error {
    if !opts.AutoSync { return fn() }
    if err := autoFetch(cmd, opts, store); err != nil { return err }
    if err := fn(); err != nil { return err }
    return autoSync(cmd, opts, store)
}
```

The wrapper is applied at every write command site: collection apply, doc put/patch/delete/revert, maintenance snapshot, migrate apply. Read commands are not wrapped — there is no point in pushing nothing back. `truncate` is not wrapped either.

The behaviour pattern is "synchronise on every interaction". Each `doc put` from a developer's terminal:

1. Fetches origin's main into `refs/remotes/origin/main` and fast-forwards local `refs/heads/main` to it when local main has nothing unpublished.
2. Reads the document's head, computes the parent_hash, encodes the tx, and enters the CAS loop on the local ref.
3. Runs a sync that first tries a plain fast-forward push (the write was built on a fresh fetch, so local main is usually one commit ahead of origin) and falls back to the full fetch, replay and push cycle when origin moved in between.

If two developers run `doc put` against different documents near-simultaneously, one push wins and the other is rejected; the losing command's sync fetches the winning commit, replays its own commit on top of it and pushes, with no action from the developer. If they wrote the same document, the replay reports a conflict: the command exits 4 with the document in `details`, the local write stays committed on local main and is also preserved under `refs/ledgerdb/conflicts/<timestamp>`, and `ledgerdb sync --on-conflict theirs|ours` settles it. Inside one repository, two writers of the same document are caught by the per-document head check from [Conflict Resolution](Concepts-Conflict-Resolution); across replicas, by the replay.

Auto-sync is off when `--sync=false` or `LEDGERDB_AUTO_SYNC=false`. Disabling it is the right move for offline use, for batch ingestion where you want to defer pushes, or for repositories that have no remote. In those cases the operator runs `ledgerdb sync` when ready (or `ledgerdb push`, which only succeeds as a fast-forward), or never pushes at all.

The SDK has the same pattern under `pkg/ledgerdbsdk` — `Client.withAutoSync` (`pkg/ledgerdbsdk/doc.go:270-288`) wraps Put, Patch, Delete and Revert identically and returns a `*SyncConflictError` (`errors.Is(err, ledgerdbsdk.ErrSyncConflict)`) on a conflict. `Config.AutoSync` is a plain boolean: `DefaultConfig` turns it on, and a `Config` built by hand leaves it off until it is set.

## The eventual-consistency model

Because every replica's state is derived from the git ref `refs/heads/main` on some authoritative remote, the system has the consistency model git itself has: eventually consistent under cooperation. Divergent histories are integrated automatically when they touch different documents; a document changed on both sides is never merged without an explicit decision.

```mermaid
sequenceDiagram
    autonumber
    participant A as Replica A
    participant Origin as Origin (e.g. GitHub)
    participant B as Replica B

    A->>Origin: fetch (no change)
    A->>A: doc put alice {age: 30}
    A->>Origin: push (commit X)
    Origin-->>A: ok

    B->>Origin: fetch (pulls commit X)
    B->>B: doc patch alice {age: 31}
    B->>Origin: push (commit Y, parent X)
    Origin-->>B: ok

    A->>Origin: fetch (pulls commit Y)
    A->>A: sees alice.age == 31
```

This is the cooperative case. Both replicas fetch before they write, push after, and the origin serialises their operations. The sequence is the same as a multi-writer git workflow with one shared remote.

The non-cooperative case is when replicas write without fetching. If A writes commit X' on top of X1 (the head A last saw) while B has already pushed commit Y on top of X1, A's push is rejected. `ledgerdb sync`, or the sync that follows A's next auto-synced write, fetches Y and replays X' on top of it as a new commit whose parent is Y. When X' and Y touched different documents, that is the end of it. When both changed the same document, the sync stops with a conflict, keeps A's commits under `refs/ledgerdb/conflicts/<timestamp>`, and A decides — `--on-conflict theirs`, `--on-conflict ours`, or a manual re-issue. The system surfaces the conflict; it never merges two versions of one document, and it never creates merge commits. Merge commits are explicitly rejected by the indexer (`commitTxsForRoot` in `internal/infra/gitrepo/index_source.go:311-313` returns `ErrMergeCommitUnsupported`).

## Behaviour under partitions

A network partition between a replica and the origin means fetch and push fail. With auto-sync off, writes still succeed locally — the CAS loop only operates on the local bare repo's ref, not on the remote — and accumulate in the local commit graph without making it to origin. When the partition heals, the next `ledgerdb sync` either pushes them as a fast-forward (no one else wrote during the partition) or replays them on top of what others pushed meanwhile; only documents changed on both sides need a decision.

The system is **CP-ish during normal operation with auto-sync on**: every write starts with a fetch that must reach the remote, so a partition takes the writer offline. (A write whose sync fails after the write committed stays committed locally, and the next sync publishes it.) It is **AP-ish during offline use with auto-sync off**: writes accumulate locally and replicate when the operator next runs `ledgerdb sync`, at the cost of explicit conflict handling when concurrent writers changed the same documents.

There is no quorum mechanism to choose between these modes dynamically. The choice is per-command (via the flag) or per-process (via the environment variable). The expected pattern for offline-first workloads is to keep auto-sync off, batch writes, and run `ledgerdb sync` at sync points with awareness of the conflict possibility. `ledgerdb doctor` warns when local main is ahead of or behind `refs/remotes/origin/main` as of the last fetch, which is how an operator notices unpublished work. It also warns about any repository in the amend history mode that has that ref, because amend commits make every update of a document origin already holds a conflict (see [History Modes](Concepts-History-Modes)).

## Bundles for cold transport

When the network is unavailable or unwanted — air-gapped environments, regulated zone transfers, archival snapshots — `ledgerdb backup` (`internal/app/dr/backup.go`, wired at `internal/cli/cmd_backup.go`) produces a single gzip-compressed tar archive built around a git bundle. The bundle contains every git object reachable from every ref. Next to it, the archive holds the files git does not track (`db.yaml`, `collections/`, `migrations/`), an optional snapshot of the SQLite sidecar (`--include-sidecar`), and a `backup.json` manifest with the SHA-256 of every file. The archive is written to a temporary file and renamed into place, so a failed backup never replaces a good one. It is transportable by any means the operator chooses: USB stick, encrypted S3 upload, courier.

`Store.Bundle` shells out to `git bundle create <path> --all`. The system git binary is required because go-git does not implement the bundle format. The bundle is a complete, verifiable archive of the git data at the moment of the call.

`Store.RestoreBundle` runs the reverse: init a bare repo at the destination, `git bundle verify <path>` to check that the bundle is intact, `git fetch <path> refs/*:refs/*` to pull every ref into the new repo, `git symbolic-ref HEAD refs/heads/main` to set the HEAD. `ledgerdb restore` checks every hash recorded in the archive before writing anything, then restores the git data, `db.yaml`, `collections/` and `migrations/`; the sidecar is never restored (rebuild it with `ledgerdb index sync`). After restore, the new repository is functionally equivalent to a fresh clone of the original — same commits, same objects, same hashes — plus the manifest and collection definitions a clone would lack.

Bundles compose with verification: `ledgerdb restore` runs `integrity verify --deep` on the restored repository unless `--skip-verify` is given, and removes the target if anything fails; `ledgerdb backup verify <file>` runs the same restore and check in a temporary directory. The bundle's git-side integrity check covers transport corruption; LedgerDB's chain check covers content-level correctness.

## What the SDK does

The SDK (`pkg/ledgerdbsdk`) embeds the same model: a `Client` holds a `gitrepo.Store`, an optional `sqliteindex.Store`, and the state of an optional index watch goroutine (`pkg/ledgerdbsdk/client.go:16-30`). `ledgerdbsdk.Open` opens the sidecar and, when `Config.AutoWatch` is set, calls `StartIndexWatch`, which runs the same watch loop the CLI exposes, in-process. Auto-sync is not a goroutine: it runs inline around each write. The SDK's doc operations are the same as the CLI's plus the auto-sync wrapping, and `Fetch`, `Push` and `Sync` are exposed directly. The SDK does not expose backup or restore; use the CLI for those (`gitrepo` is an internal package, so code outside the LedgerDB module cannot call it).

This is the "smart-client" half of the architecture. Each SDK consumer is a complete LedgerDB instance from git's perspective; replication between them is via shared remotes, not via SDK-to-SDK communication. There is no service to point a client at, no connection pool, no server-side load balancing — the application embeds the whole stack.

## What is not provided

- **No multi-writer leader election.** Two processes opening the same bare repository and writing concurrently are racing at the ref level. The CAS loop handles small races correctly, but a high-conflict workload across distinct nodes is not what this system is for. Use a shared remote as the serialisation point; let local replicas be primarily readers.
- **No partial replication.** LedgerDB fetches and pushes one ref, `refs/heads/main`, with the full history behind it. There is no way to push only one collection's history; the unit of replication is the whole of `main`. Other refs stay local, including `refs/ledgerdb/conflicts/*`, `refs/ledgerdb/verified*` and the branches `truncate` creates. Collection definitions (`collections/<name>/` with `schema.json`, `indexes.json` and `policy.json`), `migrations/` and `db.yaml` are files beside the git data, not part of history, so git does not replicate them: apply collections on every replica that needs their schemas or indexes (`clone` writes a detected `db.yaml`). Operators who need per-collection replication should use per-collection repositories.
- **No replication factor.** The number of replicas is whatever the operator's git hosting topology provides. GitHub's mirroring, GitLab's geo-replication, a corporate gitolite setup, or a single shared NFS-mounted bare repo all count as "replication" for LedgerDB.
- **No replication ordering guarantees beyond per-commit atomicity.** A push of N commits is atomic only at the ref level — either every commit lands or none do, but two unrelated pushes serialise in arbitrary order. This is acceptable because per-document chains are independent and the indexer processes commits one at a time.

## See also

- [Conflict Resolution](Concepts-Conflict-Resolution) for the compare-and-swap loop, `ErrHeadChanged` and which conflicts are retryable
- [Storage Layout](Concepts-Storage-Layout) for the data git is replicating
- [Integrity and Verification](Concepts-Integrity-And-Verification) for verifying restored bundles
- [Architecture Overview](Concepts-Architecture-Overview) for the smart-client model
- [Indexing](Concepts-Indexing) for how the sidecar follows a remote via `git fetch`
