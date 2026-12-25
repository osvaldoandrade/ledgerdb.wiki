# Get Started: Run Distributed

LedgerDB does not have a clustering layer. It does not run a consensus protocol, it does not elect a leader, it does not gossip membership. Replication is delegated to standard git: every node holds its own bare repo, points it at a shared remote, and synchronizes via git's fetch and push, with `ledgerdb sync` integrating the two sides. This page walks through the two-node case end to end — what the CLI does automatically, what the operator has to do, and what happens when two nodes write concurrently.

This is the topology to pick when you have more than one machine reading and writing the same database, when you need offline-first writes, or when you want every clone of the repo to be a full read/write replica. The model is AP across the mesh: each node is independently available, and convergence is eventually consistent through the remote. There is no CP mode; if you need strict serializability across nodes, LedgerDB is the wrong choice.

## 1. The model in one paragraph

Each node has a bare repo. Each bare repo has its own `db.yaml` manifest, which git does not version (`ledgerdb clone` writes one with the layout and history mode it detects), and shares the same `refs/heads/main` ancestry. Writes are local first: a `doc put` commits to the local repo and updates the local `refs/heads/main` via a CAS on the ref (`mainRefName` at `internal/infra/gitrepo/tx_store.go:30`). With `--sync` enabled (the default), the CLI fetches origin's `main` before each write and, after each successful commit, runs the same integration as `ledgerdb sync`: a fast-forward push or, when origin moved in the meantime, a replay of the local commits on top of origin's `main` followed by the push. A fetch never overwrites local `main`: it updates `refs/remotes/origin/main` and fast-forwards local `main` only when no local commit would be lost. When the same document changed on both sides, the sync stops with `ErrSyncConflict` (`internal/domain/errors.go`) and exit code 4, keeps the local commits under `refs/ledgerdb/conflicts/<timestamp>`, and leaves the decision to the operator. There is no built-in merge of two versions of a document — the conflict path is intentionally explicit.

## 2. Auto-fetch and auto-push

Auto-sync is on by default. The toggle is `--sync` on the root command (`internal/cli/root.go`), backed by the environment variable `LEDGERDB_AUTO_SYNC`, which `newRootCmd` reads in the same file. When auto-sync is on, every write command — `collection apply`, `doc put`, `doc patch`, `doc delete`, `doc revert`, `migrate apply`, `maintenance snapshot` — runs through `runWithAutoSync` (`internal/cli/autosync.go`):

```mermaid
sequenceDiagram
  participant CLI as ledgerdb (write cmd)
  participant Store as gitrepo.Store
  participant Local as local bare repo
  participant Remote as origin

  CLI->>Store: Fetch(ctx, repo)
  Store->>Remote: fetch refs/heads/main
  Remote-->>Store: refs/remotes/origin/main updated
  Store->>Local: fast-forward main only if no local commit is lost
  CLI->>Store: <write service>
  Store->>Local: write pack, CAS refs/heads/main
  Local-->>Store: new commit
  CLI->>Store: Sync(ctx, repo, PushFirst)
  Store->>Remote: push refs/heads/main:refs/heads/main
  Remote-->>Store: OK, or rejected because origin moved
  Note over Store,Remote: if rejected, fetch, replay the local commits on the fetched main and push again, up to 3 attempts
```

Disabling auto-sync produces an offline-first node: writes commit locally, nothing leaves the box, and `ledgerdb sync` is the explicit step to publish them later.

```bash
ledgerdb --sync=false --repo ./ledgerdb.git doc put tasks task_0001 \
  --payload '{"title":"Ship v1","status":"todo"}'
ledgerdb --repo ./ledgerdb.git sync   # explicit publish
```

The sync subcommand (`internal/cli/cmd_sync.go`) calls `Store.Sync`: fetch, integrate, push, retried when origin moves in between. `ledgerdb push` (`internal/cli/cmd_repo.go`) calls `Store.Push`, a plain fast-forward push that fails with `remote ahead; sync required` (exit code 4) once origin has moved. The same `LEDGERDB_AUTO_SYNC=false` env var produces the same offline mode without typing `--sync=false` every time; it does not affect `ledgerdb sync` or `ledgerdb push`, which always contact the remote.

## 3. Two-node walkthrough

The shapes are the same on one machine with two paths and on two machines with a shared host. The example below uses two paths under `/tmp` and a third bare repo as the "remote" — a plain filesystem path is a valid git remote.

### Set up the remote

```bash
git init --bare /tmp/ledgerdb-origin.git
```

That bare repo has no refs yet. Any LedgerDB node can push to it to seed it.

### Node A: initialize, apply the schema and publish the first document

```bash
ledgerdb init \
  --repo /tmp/node-a/ledgerdb.git \
  --name "tasks-cluster" \
  --layout sharded \
  --history-mode append \
  --remote file:///tmp/ledgerdb-origin.git

cat > /tmp/task.json <<'EOF'
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["title", "status"],
  "properties": {
    "title": { "type": "string" },
    "status": { "type": "string", "enum": ["todo", "doing", "done"] },
    "assignee": { "type": "string" }
  }
}
EOF

ledgerdb --repo /tmp/node-a/ledgerdb.git collection apply tasks \
  --schema /tmp/task.json \
  --indexes "status,assignee"

ledgerdb --repo /tmp/node-a/ledgerdb.git doc put tasks task_0001 \
  --payload '{"title":"Ship v1","status":"todo","assignee":"alice"}'
```

The `init --remote` flag wires `origin` immediately (`internal/app/repo/init_service.go:58`). The `collection apply` writes the schema and the index spec into node A's repository directory (`collections/tasks/`); those files are outside git history, so it commits and pushes nothing. The first `doc put` runs through `runWithAutoSync`: it fetches from origin (nothing to fetch — the remote is empty), commits locally, and pushes. The remote now carries the first commit.

### Node B: clone the same remote

```bash
ledgerdb clone file:///tmp/ledgerdb-origin.git /tmp/node-b/ledgerdb.git

ledgerdb --repo /tmp/node-b/ledgerdb.git collection apply tasks \
  --schema /tmp/task.json \
  --indexes "status,assignee"
```

`ledgerdb clone` (`internal/cli/cmd_repo.go`) uses the same `gitrepo.Store` machinery. It needs at least one commit on the remote — cloning an empty one fails with `remote repository is empty` — which is why node A published a document first. The clone is a bare repo with the same `refs/heads/main` and the same git settings as `init`. Since `db.yaml` is not versioned, `clone` writes one with the layout and history mode detected from the documents. Collection definitions are not versioned either, so node B applies the same one; its sidecar indexes and schema enforcement read it there. From here on the two nodes are symmetric.

### Both nodes write

Node A's `task_0001` is already on the remote. Node B writes a different document:

```bash
ledgerdb --repo /tmp/node-b/ledgerdb.git doc put tasks task_0002 \
  --payload '{"title":"Migrate index","status":"doing","assignee":"bob"}'
```

Node B's write auto-fetched (the clone already carried node A's commit), committed locally, and pushed as a fast-forward. Had node A pushed again in between, the sync after node B's commit would have replayed it on top of node A's work without intervention, because the two writes touched different documents. Node B now carries both commits. Node A does not see `task_0002` yet: reads never fetch, so node A picks up node B's commit with its next sync-enabled write or an explicit `ledgerdb sync`. After that, both nodes can `doc get` either document.

```bash
ledgerdb --repo /tmp/node-a/ledgerdb.git sync
ledgerdb --repo /tmp/node-a/ledgerdb.git doc get tasks task_0002
ledgerdb --repo /tmp/node-b/ledgerdb.git doc get tasks task_0001
```

The auto-fetch before each write is what keeps the local view current for writers; `doc get`, `doc log` and the other reads use the local `refs/heads/main` as it is. If you suppress auto-sync (`--sync=false`), node A sees node B's `task_0002` only after `ledgerdb sync`. A plain `git fetch` is not enough: it moves `refs/remotes/origin/main`, not the `refs/heads/main` that LedgerDB reads.

## 4. The conflict path

Now the interesting case. Both nodes write to the same document with no fetch in between.

```bash
# Node A patches task_0001
ledgerdb --repo /tmp/node-a/ledgerdb.git doc patch tasks task_0001 \
  --ops '[{"op":"replace","path":"/status","value":"doing"}]'

# Node B, before fetching, patches task_0001 differently
ledgerdb --sync=false --repo /tmp/node-b/ledgerdb.git doc patch tasks task_0001 \
  --ops '[{"op":"replace","path":"/assignee","value":"charlie"}]'

# Node B now tries to push
ledgerdb --repo /tmp/node-b/ledgerdb.git push
```

Node B's push is rejected because origin's `main` moved (`isPushRejection` in `internal/infra/gitrepo/push.go`). The CLI reports `remote ahead; sync required` (`ErrSyncConflict`) and exits with code `4` (`ExitConflict` in `internal/cli/errors.go`). Node B's local commit is intact — the commit happened, the CAS on `refs/heads/main` succeeded locally — but the remote has refused to accept it.

`ledgerdb sync` is the next step. It fetches origin's `main`, replays node B's local-only commits on top of it with their transaction bytes unchanged, and pushes. Here both nodes changed `task_0001`, so it stops instead: it exits with code `4`, names the document (under `details.docs` in the `--json` error), saves node B's tip under `refs/ledgerdb/conflicts/<timestamp>`, and leaves local `main` untouched.

```bash
ledgerdb --repo /tmp/node-b/ledgerdb.git sync
```

There is no automatic merge of two versions of one document. The operator chooses one of three paths:

1. Keep the remote version. `ledgerdb --repo /tmp/node-b/ledgerdb.git sync --on-conflict theirs` keeps origin's version of every conflicting document and replays the rest of node B's local work. Node B's patch leaves `main` but stays reachable from the conflicts ref.
2. Replay the local change on top of the remote. After `--on-conflict theirs`, re-issue the same `doc patch` from node B. The new commit has the right parent and pushes cleanly. `--on-conflict ours` is the blunt alternative: it writes node B's final version of each conflicting document as a new transaction on top of origin's, so the hash chain stays valid, but node A's change to that document is overwritten.
3. Reconcile out of band. The conflicts ref keeps node B's commits for as long as you need them; LedgerDB's CLI does not expose merge tooling beyond `theirs` and `ours`.

Option 2 is the typical answer. The application logic that issued the patch knows whether the patch is still valid against the new state — for example, "set status to doing if not already done" is idempotent; "increment a counter" is not. The decision is application-level, which is why LedgerDB stays out of it.

## 5. The two-node convergence picture

```mermaid
flowchart LR
  A[Node A bare repo] -- "git push refs/heads/main" --> O[(origin bare repo)]
  O -- "git fetch refs/heads/main" --> A
  B[Node B bare repo] -- "git push refs/heads/main" --> O
  O -- "git fetch refs/heads/main" --> B
  A -. CAS .-> A
  B -. CAS .-> B
```

The remote is the single source of truth at convergence time. Each node CASes its own `refs/heads/main` locally on every write; that local CAS protects against concurrent writes inside one node. The push step protects against concurrent writes across nodes. The fetch step, followed by the fast-forward or replay that `ledgerdb sync` performs, is what brings remote progress into local view.

## 6. Signing

Every write commits via `git`. Commits can be cryptographically signed for non-repudiation. The toggles are `--sign` and `--sign-key <id>` on the root command (`internal/cli/root.go`), backed by `LEDGERDB_GIT_SIGN` and `LEDGERDB_GIT_SIGN_KEY`. Passing `--sign-key` implies `--sign` (the root command's `PersistentPreRunE` turns it on).

```bash
ledgerdb --sign --sign-key 0xABCDEF1234567890 \
  --repo /tmp/node-a/ledgerdb.git \
  doc put tasks task_0003 \
  --payload '{"title":"Audit-grade write","status":"todo"}'
```

Signing uses whatever your system git is configured to use — GPG by default, SSH if `gpg.format=ssh` is set; signed commits are created with `git commit-tree -S`, so `git` must be on `$PATH`. The verification side is standard `git verify-commit <hash>` against the public key. LedgerDB does not enforce signing and does not verify signatures itself; verification is left to git.

When origin has moved, a sync replays the local commits on top of it as new commits. A replayed commit whose original was signed is signed again, with `--sign-key` when given and otherwise git's default signing key, even when neither the sync nor the write whose auto-sync runs it was given `--sign` (`commitReplayed` in `internal/infra/gitrepo/sync.go`). If signing fails, the sync stops before it moves `main` or pushes anything.

## 7. Auth for remotes

For HTTPS remotes, the git store reads credentials from environment variables (`internal/infra/gitrepo/auth.go`):

- `LEDGERDB_GIT_TOKEN` is the preferred password (or token).
- `GITHUB_TOKEN` and `GH_TOKEN` are read as fallbacks.
- `LEDGERDB_GIT_USERNAME` is the username; defaults to `x-access-token` which is what GitHub expects for token-based push.

When an in-process fetch, push or clone cannot authenticate the user or the server, or agree on SSH algorithms — an HTTPS push without a token, an SSH host key missing from the known hosts files go-git reads, a key the SSH agent does not hold (`systemGitMayRecover` in `internal/infra/gitrepo/push.go`) — LedgerDB runs it once more with the system `git` binary, so your credential helpers and your SSH configuration, agent and known hosts apply (`pushWithSystemGit` and `fetchWithSystemGit` in the same file, `cloneWithSystemGit` in `clone.go`). The retry never prompts: stdin is closed, and git's terminal and GUI prompts and the passphrase and host key prompts of OpenSSH 8.4 and later are disabled, so a missing credential fails instead of hanging. For SSH remotes LedgerDB passes no credentials of its own: the in-process client offers only the SSH agent's keys and checks host keys against `~/.ssh/known_hosts` and `/etc/ssh/ssh_known_hosts`, while the `git` retry uses OpenSSH with your whole `~/.ssh/config`. Network failures, such as a refused connection, are not retried. Check the remote with a `git push` from the same shell that needs no prompt.

## 8. Offline-first patterns

A node can operate fully offline. The recipe is `LEDGERDB_AUTO_SYNC=false` (or `--sync=false` per command), then an explicit `ledgerdb sync` when connectivity returns.

```bash
ledgerdb clone file:///tmp/ledgerdb-origin.git /tmp/node-laptop/ledgerdb.git

export LEDGERDB_AUTO_SYNC=false
ledgerdb --repo /tmp/node-laptop/ledgerdb.git doc put tasks task_0010 \
  --payload '{"title":"Worked on plane","status":"todo"}'
ledgerdb --repo /tmp/node-laptop/ledgerdb.git doc patch tasks task_0010 \
  --ops '[{"op":"replace","path":"/status","value":"done"}]'

# back online
ledgerdb --repo /tmp/node-laptop/ledgerdb.git sync
```

If the remote moved while the laptop was offline, `ledgerdb sync` replays the laptop's commits on top of it before pushing; only a document that also changed on the remote stops the sync, and then the choices from section 4 apply. A plain `ledgerdb push` would instead fail with `remote ahead; sync required` as soon as the remote has moved. The read-after-write story is unconditional: a local read always returns the local state, because `doc get` reads the local materialized state directly from the local tree. There is no quorum read, no lease, no "you might be behind" warning. If you want guaranteed freshness from the remote, run `ledgerdb sync` (or any sync-enabled write) first.

## 9. Operational notes

The remote can be anything that speaks git: GitHub, Gitea, a self-hosted gitolite, a plain SSH server with a bare repo, or even a shared filesystem path (as in the walkthrough above). LedgerDB does not care; it just needs `git fetch` and `git push` to work against it. The remote does not run any LedgerDB code — there is no LedgerDB daemon on the server side, and no special hooks are required.

Repo size grows linearly with history under `--history-mode append`. The standard maintenance commands apply. `ledgerdb maintenance run` does the routine work on each node — pack-refs, reflog expiry, repack, and a prune that keeps unreachable objects younger than two weeks — under the exclusive repository lock, so writers wait for it instead of racing it. It only reorganizes the local object store and pushes nothing (`maintenance gc` runs a plain `git gc` under the same lock, with git's own two-week prune expiry unless you pass `--prune`). `ledgerdb maintenance snapshot --threshold 50` compacts long patch chains into snapshot transactions; it is a write like any other and goes through the same auto-sync path, so a snapshot on one node propagates to the remote. `ledgerdb doctor` reports, among its other checks, how far local `main` is ahead of or behind `refs/remotes/origin/main`. For a repository in the amend history mode that has that ref, it warns even when `main` is in step with it: amend commits have no parent, so sync stops on every update of a document the remote already has. Use append mode, as in the walkthrough, for a repository that syncs.

Indexing in a distributed setup is per-node. Each node runs its own `ledgerdb index watch` against its local clone; the sidecar lives next to the local bare repo and never crosses the network. Two nodes can have slightly different views of "now" for a few seconds — exactly the gap between the latest commit on one node and the latest fetched commit on the other. See [Run With Sidecar Index](Get-Started-Run-With-Sidecar-Index) for the sidecar setup.

## 10. Where to go next

If you want to run the watch loop as a long-lived process — typical on a server-side node that holds an always-fresh sidecar for an application — read [Run In Docker](Get-Started-Run-In-Docker).

If you want the SQL query surface on top of the distributed setup, read [Run With Sidecar Index](Get-Started-Run-With-Sidecar-Index) and apply it once per node.

For the read-side conflict-detection story (how to tell that another node modified a doc you are about to patch), the integrity verifier and the doc log are the tools. `ledgerdb doc log` shows the parent hash for every transition; if the remote head's chain for the doc has diverged from what you expected, that is visible in the log.

## See also

- [Get Started: Overview](Get-Started-Overview)
- [Run Locally](Get-Started-Run-Locally)
- [Run With Sidecar Index](Get-Started-Run-With-Sidecar-Index)
- [Run In Docker](Get-Started-Run-In-Docker)
