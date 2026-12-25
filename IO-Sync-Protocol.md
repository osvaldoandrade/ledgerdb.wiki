# IO Sync Protocol

LedgerDB replicates by `git push` and `git fetch`. There is no LedgerDB synchronisation protocol; the wire is the git transfer protocol, and every transport that protocol supports — `file://`, `https://`, `ssh://`, `git://` — works without LedgerDB having to know about it. This page documents the glue code that drives fetch, integration and push on the operator's behalf, how authentication is acquired, and what happens when two writers reach the same remote with divergent history.

The implementation lives in `internal/infra/gitrepo`: `sync.go` (fetch, integration, replay and conflicts), `push.go` (push and the system-git fallbacks), `index_source.go` (`Store.Fetch`, the fetch used before writes and by the indexer) and `auth.go` (credentials). The CLI entry points are `internal/cli/cmd_sync.go` (`ledgerdb sync`), `cmd_repo.go` (`ledgerdb push`) and `autosync.go` (the sync around writes). The transfer itself is the standard `go-git/v5` library and, in the fallback for failures to authenticate or to agree on SSH algorithms, the system `git` binary.

## What gets shipped

There is exactly one ref on the wire under normal operation: `refs/heads/main`. Push sends it, fetch receives it. The objects shipped are whatever git's pack negotiation determines the remote is missing: TxV3 blobs, tree objects, commit objects, and (when configured) signed-commit signatures. The git smart protocol handles the negotiation; LedgerDB does not see the individual objects flow past.

Only what git versions travels. `db.yaml`, `collections/` (schemas, index specs, write policies) and `migrations/` are plain files in the repository directory, outside every commit, so no fetch or push carries them; a backup does (see [IO-Bundle-Format](IO-Bundle-Format)). `ledgerdb clone` writes a `db.yaml` whose layout and history mode it detects from the tree.

Push uses a non-forced refspec:

```go
var mainPushRefSpec = config.RefSpec(mainRefName + ":" + mainRefName)
// refs/heads/main:refs/heads/main
```

(from `internal/infra/gitrepo/push.go:30-32`). The lack of a leading `+` means non-fast-forward updates are rejected by the receiver. This is what makes concurrent writers across machines safe to deploy — a clone that fell behind cannot accidentally clobber the canonical history; its push fails, and `ledgerdb sync` fetches and integrates the remote work before pushing again.

Fetch writes only the remote-tracking ref:

```go
var remoteMainRefSpec = config.RefSpec("+" + mainRefName + ":" + remoteMainRefName)
// +refs/heads/main:refs/remotes/origin/main
```

(from `internal/infra/gitrepo/sync.go:62-64`). The `+` forces `refs/remotes/origin/main` to follow origin's `main`, which is bookkeeping, not history. No local branch is ever written by a fetch, and tags are not fetched. Local `main` moves afterwards, in a separate step, and only by compare-and-swap: a fast-forward when it has nothing unpublished, or the integration of `ledgerdb sync`. Releases before 0.3.0 fetched `+refs/heads/*:refs/heads/*`, which force-overwrote local `main` and dropped commits that had not been pushed yet.

## The push path

`Store.Push` (`push.go:46-52`), which `ledgerdb push` calls, and the push step of a sync both go through `pushMain` (`push.go:58-103`):

1. Open a repository handle of its own: network operations never hold the process-wide cached handle during network I/O.
2. Read the `origin` remote configuration. If there is no `origin`, return `nil` — a repository without a remote is a legitimate single-node deployment.
3. Compute the auth method for the remote URL (see below).
4. Call `repo.PushContext` with the `origin` remote and the `refs/heads/main:refs/heads/main` refspec. Inside a sync the push also requires origin's `main` to still be at the commit the fetch saw (`RequireRemoteRefs`), so a remote that moved in between is rejected up front.
5. Classify the error: `NoErrAlreadyUpToDate` is success, a rejection (non-fast-forward, "fetch first", a stale expected value, a remote that failed to lock the ref) is a push rejection, a failure to authenticate or to agree on SSH algorithms triggers a fallback to the system `git` binary, anything else is surfaced as-is.

The rejection detection is a string match against the reasons go-git and `git-receive-pack` give (`isPushRejection` at `push.go:164-183`). String matching is brittle but is what go-git exposes — there is no typed error for this condition. The detection is exercised by the integration tests.

`ledgerdb push` reports a rejection as `domain.ErrSyncConflict`: exit code 4, `kind: "conflict"`, `retryable: false`, because the remote has commits the local repository lacks and running the same push again cannot succeed. Inside `ledgerdb sync` a rejection is not an error yet: the sync fetches, integrates and pushes again (see below). There is no merge commit — divergent histories are integrated by replaying the local-only commits on top of the remote tip, which keeps the bytes and the `parent_hash` of every replayed transaction unchanged.

## The system-git fallback

go-git's transport stack is comprehensive but does not cover every credential helper that the user might have configured, nor the user's SSH setup: it takes HTTPS tokens only from the environment (see [Auth](#auth)), offers only the SSH agent's keys, checks host keys against `~/.ssh/known_hosts` and `/etc/ssh/ssh_known_hosts`, takes only `Hostname` and `Port` from `~/.ssh/config`, and supports fewer algorithms than OpenSSH. When go-git fails to authenticate the user or the server, or to agree on SSH algorithms (`systemGitMayRecover` in `push.go`; [Transports](#transports) lists the failures it matches), LedgerDB re-runs the operation once with the system `git` binary (`pushWithSystemGit` and `fetchWithSystemGit` at `push.go:268-285`, and `cloneWithSystemGit` in `clone.go` for `ledgerdb clone`):

```
git -c gc.auto=0 -c maintenance.auto=false -C <repo> push --porcelain origin refs/heads/main:refs/heads/main
git -c gc.auto=0 -c maintenance.auto=false -C <repo> fetch --no-tags --refmap= origin +refs/heads/main:refs/remotes/origin/main
git -c gc.auto=0 -c maintenance.auto=false clone --bare --quiet --template= --origin origin -- <url> <path>
```

The child inherits the user's environment, so credential helpers and the SSH configuration apply, but it never prompts and never touches the caller's terminal (`runSystemGit` in `push.go`). Stdin reads from the null device. `GIT_TERMINAL_PROMPT=0` and `GCM_INTERACTIVE=never` turn off git's terminal prompts and the Git Credential Manager's interactive ones. `SSH_ASKPASS_REQUIRE=force` with `SSH_ASKPASS=false` sends OpenSSH's passphrase, password and host key questions to a program that answers none of them, so an unknown host key is refused and a passphrase-protected key that is not in the agent is skipped; OpenSSH releases before 8.4 ignore `SSH_ASKPASS_REQUIRE`, and a caller that set it keeps its own setup. Its output is captured (a resident `serve --stdio` process owns stdout for its protocol). It writes no upstream configuration. `--refmap=` keeps git from also applying the fetch refspec configured for `origin`, so even a mirror-style `+refs/heads/*:refs/heads/*` in the repository's config cannot overwrite local `main`. A push the remote refuses is classified as a rejection, as above. A clone made by the fallback is given the layout of a go-git clone (remote branches under `refs/remotes/origin/`, one local branch that `HEAD` names), and `GIT_DEFAULT_REF_FORMAT=files` keeps its refs in files, which go-git can open; when git fails too, nothing is left at the target path. This is what makes LedgerDB work with:

- macOS Keychain via `git-credential-osxkeychain`.
- Linux libsecret via `git-credential-libsecret`.
- Windows Credential Manager via `git-credential-manager-core`.
- `~/.netrc` files.
- GitHub CLI's `gh auth git-credential`.
- SSH remotes that need more of `~/.ssh/config` (an identity file, another known hosts file, an algorithm go-git lacks), or a key outside the agent that has no passphrase.

The fallback is best-effort. If the system `git` binary is missing (which is the case in some minimal container images), the operation fails with the original go-git error followed by the fallback's "not found" error. The expectation is that any operator with a real remote also has `git` installed; LedgerDB's reads and unsigned writes do not need it, while backups, maintenance and signed commits do.

## The fetch path

`Store.Fetch` (`index_source.go:19-29`, implemented by `fetchAndFastForward` and `fetchOriginMain` in `sync.go:342-505`) is the fetch that runs before an auto-synced write and before every `index sync` or `index watch` pass made with `--fetch` (the default):

1. Open a repository handle of its own and read the `origin` configuration. If there is no `origin`, return `nil`.
2. Compute the auth method.
3. Call `repo.FetchContext` with the `+refs/heads/main:refs/remotes/origin/main` refspec and no tags, holding a per-repository lock so two fetches in one process never write the same pack at once.
4. `NoErrAlreadyUpToDate` is success. A remote that is empty or has no `main` yet is not an error: there is nothing to integrate. A failure to authenticate or to agree on SSH algorithms falls back to the system `git` binary, as for push.
5. Flush the pack files the fetch wrote to disk, so `main` can never point into objects lost by a crash.
6. Fast-forward local `main` to the fetched tip, under the shared repository lock and by compare-and-swap, only when local `main` is missing or an ancestor of that tip. Diverged or unpublished local commits are left untouched; if a local writer moves `main` first, its commit stays and the next sync integrates the remote work on top of it.

A replica with unpublished commits therefore keeps indexing and reading its own `main` after a fetch, never the remote's.

## The sync cycle

`ledgerdb sync` (`Store.Sync`, `sync.go:148-194`) publishes local commits and integrates remote ones without discarding an acknowledged local commit. One cycle is fetch → integrate → push:

1. Fetch origin's `main` into `refs/remotes/origin/main` (steps 1–5 above). Without `origin`, nothing else runs.
2. Integrate, holding the repository lock shared (maintenance holds it exclusively, so the objects written here cannot be pruned before `main` references them). Compared with the remote tip, local `main` is either behind (fast-forward), ahead (nothing to integrate) or diverged. Diverged local-only commits are replayed on top of the remote tip, one commit at a time, with per-document conflict detection (see [Conflict behaviour](#conflict-behaviour)).
3. Move local `main` to the result, by compare-and-swap from the value read at the start of the pass. A local write that landed in the meantime fails the swap and restarts the cycle.
4. Push without force, requiring origin's `main` to still be the fetched tip. After a successful push, `refs/remotes/origin/main` is advanced to the pushed commit.

When origin moves between fetch and push, or a local write moves `main` during integration, the cycle runs again, up to three attempts with jittered backoff. When every attempt is rejected by the remote, the sync fails with `domain.ErrRemoteChanged` (exit code 4, `retryable: true`): nothing was lost and running it again is safe. A history with merge commits made outside LedgerDB, which replay cannot linearise, is reported as a sync conflict instead.

## Auth

`authForURL` at `internal/infra/gitrepo/auth.go:20-48` returns an `AuthMethod` for HTTP and HTTPS URLs by consulting environment variables in priority order:

- `LEDGERDB_GIT_TOKEN` — the LedgerDB-namespaced token.
- `GITHUB_TOKEN` — the standard GitHub Actions / API token name.
- `GH_TOKEN` — the GitHub CLI token name.

The first non-empty value becomes the password in a `transport.http.BasicAuth`. The username defaults to `x-access-token` (which is what GitHub expects for token authentication over HTTPS) and is overridable via `LEDGERDB_GIT_USERNAME`.

For non-HTTP transports (SSH, `git://`, `file://`), `authForURL` returns `nil` and lets go-git's defaults apply. SSH uses the user's SSH agent (go-git offers the agent's keys and checks host keys against `~/.ssh/known_hosts` and `/etc/ssh/ssh_known_hosts`; when that fails, the system-git fallback connects with OpenSSH); `git://` is anonymous; `file://` is filesystem permissions. This is the simplest sensible behaviour — LedgerDB does not own SSH key management, and exposing flags to control it would be re-implementing what `~/.ssh/config` already does well.

The HTTPS auth path expects the remote URL to end with `.git`. `Store.SetRemote` at `internal/infra/gitrepo/remote.go:24-28`, which `ledgerdb init --remote <url>` uses, appends the suffix automatically if missing for `http://` and `https://` URLs; `ledgerdb clone <url>` uses the URL as given. This avoids a common confusion where a user pastes a browser URL like `https://github.com/user/repo` and gets a 404 because the server does not serve git protocol on that path.

## Transports

| Transport | Use case                                  | Auth                                  | Notes                                  |
|-----------|-------------------------------------------|---------------------------------------|----------------------------------------|
| `file://` | Same-host replication, tests, dev loops   | Filesystem permissions                | Fastest; no network involved           |
| `https://`| The default for remote hosting providers  | Token via env or credential helper    | Falls back to system git on auth fail  |
| `ssh://`  | SSH-keyed remotes (GitHub, GitLab, etc.)  | SSH agent / `~/.ssh/config`           | go-git's SSH client; falls back to system git on auth, host key or algorithm fail |
| `git://`  | Anonymous read-only mirrors               | None                                  | Rare in practice                       |

The fallback to the system `git` binary is not tied to a transport (`systemGitMayRecover` in `push.go`). It runs when go-git reports an authentication failure (HTTP 401, 403 or 404, "authentication required", "authorization failed", "permission denied", "repository not found", or GitHub's "Permission to <repo> denied to <user>"), an SSH host key that go-git's known hosts files lack or record differently, no SSH algorithm in common with the server, a server that accepts none of the keys offered or disconnects after too many, no SSH agent, or no known hosts file at all. Network failures (a refused connection, an unknown host, a timeout), rejected pushes and cancellations are not retried: git would fail the same way, or the caller handles them.

The transport choice is encoded in the URL the operator passed to `ledgerdb clone <url>` or `ledgerdb init --remote <url>`. There is no LedgerDB-level configuration that overrides it; everything below is standard git.

## The auto-push / auto-fetch loop

Operators rarely call `Push` and `Fetch` directly. The integration points are:

- **Sync around a write.** `doc put`, `doc patch`, `doc delete`, `doc revert`, `collection apply`, `maintenance snapshot` and `migrate apply` run fetch → write → sync (`runWithAutoSync` in `internal/cli/autosync.go`). It is on by default; the root-level `--sync=false` flag, or `LEDGERDB_AUTO_SYNC=false`, turns it off for batch scripts and machines without a remote. A repository without an `origin` remote skips it. The fetch before the write only fast-forwards. After the write, the sync first tries a plain fast-forward push, since a write based on a fresh fetch is usually one commit ahead, and runs the full fetch → integrate → push cycle only when that push is rejected. A conflict leaves the write committed locally, preserved under `refs/ledgerdb/conflicts/`, and the command exits with code 4. The Go SDK does the same when `Config.AutoSync` is set (the default in `DefaultConfig`), and `serve --stdio` runs the same commands with the same flags.
- **`ledgerdb sync`.** The full cycle on demand, with `--on-conflict fail|theirs|ours` (default `fail`). Auto-sync always uses `fail`. `ledgerdb push` only pushes.
- **Fetch during indexing.** `ledgerdb index sync` and `ledgerdb index watch` fetch before reading new commits when `--fetch` is set (the default): `SyncService.Sync` (`internal/app/index/service.go:52-90`) calls the configured `Fetcher`, which is `Store.Fetch`. Origin's commits land in `refs/remotes/origin/main`, local `main` fast-forwards when that discards nothing, and the indexer then processes local `main`.

The polling interval is set by `--interval` on `index watch` (default 5s, with optional `--jitter`) and is typically a few seconds for low-latency indexing or several minutes for analytical workloads; a failing pass is retried with exponential backoff capped at one minute. There is no push-side equivalent; auto-sync runs after each write, not on an interval.

## Conflict behaviour

The conflict story has three layers. The first two are compare-and-swap rules on a ref; the third is per document.

**Local CAS** — when two writers on the same repository (goroutines or processes) call `PutTx`, the compare-and-swap loop in `putTxLocked` (`internal/infra/gitrepo/tx_store.go:150-219`) serialises them: `refs/heads/main` only moves under its lock file (`refs/heads/main.lock`) and only if it still holds the commit the write was built on. A loser whose document moved fails the stream check on retry and gets `domain.ErrHeadChanged`; a write that loses five times in a row to writes on other documents gets the same error. The CLI reports both with exit code 4 and `retryable: true`. This is fast because everything is local.

**Push CAS** — when two machines push divergent histories to the same remote, the receiver rejects the second push as a non-fast-forward. `ledgerdb sync` then fetches, integrates and pushes again (see [The sync cycle](#the-sync-cycle)); `ledgerdb push` alone reports `domain.ErrSyncConflict`.

**Document conflicts** — when both sides have new commits, integration replays each local-only commit on top of the remote tip, one document stream at a time (the stream's `documents/` and `state/` directories together, `replayer.replay` in `sync.go:981-1031`). A stream the remote did not touch since the histories diverged is applied as it is: its tx blobs and subtrees are reused by hash, so the transaction bytes and the document's `parent_hash` chain do not change, and the replayed commit keeps its author and message. A replayed commit whose original was signed is signed again, with `--sign-key` when given and otherwise git's default signing key, even when the sync was not given `--sign` (`commitReplayed`); if signing fails, the sync fails before `main` moves. A stream changed on both sides is a conflict. Before any resolution, the local tip is saved under `refs/ledgerdb/conflicts/<UTC timestamp>` (an existing conflicts ref at the same commit is reused), so no local commit is lost whatever happens next. Then `--on-conflict` decides:

- `fail` (the default, and what auto-sync uses) leaves local `main` untouched and exits with code 4. With `--json`, the error on stderr has `kind: "conflict"`, `retryable: false` and `details` with the conflicting `docs` (`collection`, `doc_id`, `stream`), `conflicts_ref`, `local_head` and `remote_head`.
- `theirs` keeps the remote version of every conflicting document and replays the rest of the local work. The local versions stay reachable from the conflicts ref.
- `ours` replays the rest of the local work, then writes one new transaction per conflicting document on top of its remote head, holding the local final state, so each stream keeps a valid hash chain.

A multi-writer topology is therefore a set of clones that share a remote: each one writes locally, offline if need be, and integrates with `ledgerdb sync`. Read-only clones can be unlimited — every clone is a full copy of the repository and any number of indexers, query workers, or analytics jobs can fetch and read without affecting each other.

## A diagram of one auto-push

```mermaid
sequenceDiagram
    participant C as CLI / SDK
    participant S as gitrepo.Store
    participant L as Local bare repo
    participant R as Remote (origin)

    C->>S: Fetch()
    S->>R: FetchContext(+refs/heads/main:refs/remotes/origin/main)
    R-->>S: missing objects, if any
    S->>L: fast-forward main by CAS, only if main is behind

    C->>S: PutTx(tx)
    S->>L: one pack + CAS of refs/heads/main under main.lock
    S-->>C: PutResult{commit, tx_hash}

    C->>S: Sync(PushFirst)
    S->>S: authForURL(remoteURL)
    S->>R: git smart protocol: PushContext(refs/heads/main:refs/heads/main)

    alt fast-forward
        R-->>S: ok
        S->>L: advance refs/remotes/origin/main
        S-->>C: nil
    else rejected (origin moved)
        R-->>S: "non-fast-forward" / "fetch first"
        S->>R: fetch origin's main again
        S->>L: replay local commits on the remote tip, CAS main
        S->>R: push, requiring origin's main = fetched tip
        S-->>C: nil, or SyncConflictError (exit 4)
    else auth failure
        R-->>S: authentication required / permission denied
        S->>S: pushWithSystemGit(repoPath)
        S->>R: exec git push --porcelain origin refs/heads/main:refs/heads/main
    end
```

The fallback re-uses the user's environment, which is the only way to reach credential helpers and SSH configuration that go-git doesn't speak natively.

## Bundle alternative for air-gapped environments

When neither side of the replication can reach the other over a live network, `git bundle` is the cold-transport substitute. A LedgerDB backup wraps `git bundle create --all` output in a tar.gz together with `db.yaml`, `collections/` and `migrations/`, and a `backup.json` that records the SHA-256 of every archived file; the transport medium is a USB stick, an object-store upload, an email attachment. The receiver verifies every hash before writing anything and fetches every ref into a fresh bare repo. The full mechanism — including the verification, the integrity re-check on restore, and the sidecar embedding option — is documented in [IO-Bundle-Format](IO-Bundle-Format).

The bundle path does not interact with the sync path; they are independent transports. A site can run `ledgerdb sync` for live replication and `ledgerdb backup` for periodic cold copies without either knowing about the other.

## What this page does not cover

The on-disk shape of what gets pushed — the object database, the ref structure, the tree layout — is on [IO-Git-Object-Layout](IO-Git-Object-Layout). The bundle format used for offline transport is on [IO-Bundle-Format](IO-Bundle-Format). The replication-and-sync model at the conceptual level (offline-first, multi-replica reads, write authority) is on [Replication-and-Synchronization-Strategy](Concepts-Replication).

The application semantics of `ErrSyncConflict` — what the CLI prints, how the SDK surfaces it, what the recovery procedure looks like — is on [Conflict Resolution](Concepts-Conflict-Resolution).

## See also

- [IO-Overview](IO-Overview)
- [IO-Git-Object-Layout](IO-Git-Object-Layout)
- [IO-Bundle-Format](IO-Bundle-Format)
- [Replication-and-Synchronization-Strategy](Concepts-Replication)
