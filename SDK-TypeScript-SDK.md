# SDK TypeScript SDK

The TypeScript SDK lives at [`packages/sdk-typescript/`](../tree/main/packages/sdk-typescript) and is published as `@osvaldoandrade/ledgerdb` on GitHub Packages (its `publishConfig` registry is `https://npm.pkg.github.com`). It is a CLI bridge, not a native binding. Every method on `LedgerDBClient` runs a `ledgerdb` command with the right flags, parses its JSON output, and resolves a Promise. By default the commands go to one resident `ledgerdb serve --stdio` process per client; with a binary that has no `serve`, or with `resident: false`, each call spawns the binary. There is no Go runtime in the Node process, no FFI, no native module to compile. The cost of that decision is a separate process and a JSON round trip per call (and one more process per `index watch`); the benefit is portability — the package needs Node 18 or newer and the downloaded binary, nothing else, which matters inside slim containers where adding a native module would mean adding a toolchain.

The sister package `@osvaldoandrade/ledgerdb` at [`npm/ledgerdb/`](../tree/main/npm/ledgerdb) is a thinner wrapper published on npmjs: it has no TypeScript surface, just a `bin/ledgerdb` shim that runs the downloaded binary (`bin/ledgerdb-bin`). It exists so that callers who only want the CLI on `PATH` (for shell scripts, for CI) can `npm i -g @osvaldoandrade/ledgerdb` without pulling in the TS API. The release pipeline publishes it at each release's version, with npm provenance. The two packages share the package name but live on different registries and are published from different directories, so `npm install @osvaldoandrade/ledgerdb` installs the SDK only when the `@osvaldoandrade` scope points at GitHub Packages:

```sh
npm config set @osvaldoandrade:registry https://npm.pkg.github.com
npm install @osvaldoandrade/ledgerdb
```

No release workflow publishes the SDK. Its version is the release it belongs to: the pull request that cuts a release bumps `package.json` and `package-lock.json` to that version, and [`test/version.test.js`](../tree/main/packages/sdk-typescript/test/version.test.js) fails until the SDK version is the newest release in `CHANGELOG.md`. Up to v0.3.1 the SDK said 0.1.0, a release that does not exist, so its postinstall failed by default. The resident mode, `maintain()`, `doctor()` and `close()` described on this page are in the source since v0.3.0, and `logPage()`, a `log()` that returns the whole history and the resolution of relative paths since v0.3.2: check that the version you install has them, or build the package from a release tag (`npm ci --ignore-scripts && npm run build` in `packages/sdk-typescript`; the build uses TypeScript 7, pinned by `package-lock.json`).

## How the bridge is wired

`LedgerDBClient` in [`packages/sdk-typescript/src/client.ts`](../tree/main/packages/sdk-typescript/src/client.ts) takes a `ClientConfig` and stores the resolved binary path, the merged environment, the index defaults and the resident-mode settings. Every call shape is identical:

```ts
private async execJson<T>(args: string[], writeOperation: boolean): Promise<T> {
    const fullArgs = [...this.baseArgs(writeOperation, true), ...args];
    const result = await this.run(fullArgs);
    try {
      return JSON.parse(result.stdout) as T;
    } catch (err) {
      const details = result.stderr.trim();
      throw new Error(`ledgerdb json parse failed: ${String(err)}${details ? `: ${details}` : ""}`);
    }
}
```

`baseArgs` prepends `--repo <repoPath>` and, when the call expects JSON, `--json`. For write operations it additionally appends `--sync=false` when the client was constructed with `autoSync: false`. `run` sends the arguments to the resident process when there is one, and otherwise calls `execFile` with `cwd: repoPath` and a `maxBuffer` of 10 MiB. In that per-call mode the 10 MiB cap is the implicit ceiling on a single response; callers retrieving very large documents or wide log pages should be aware that `execFile` rejects with `ERR_CHILD_PROCESS_STDIO_MAXBUFFER` if it is exceeded. Commands run with the repository as their working directory and also receive `--repo <repoPath>`, so the constructor resolves a relative `repoPath` against the working directory of the Node process (`path.resolve`) rather than leaving the CLI to resolve it inside the repository. Every `dbPath` is resolved the same way: `index.dbPath` (by default `index.db` in the repository, the path `indexDbPath` returns) and the `dbPath` options of `indexSync`, `startIndexWatch`, `maintain` and `doctor`.

Resident mode starts `ledgerdb serve --stdio --repo <repoPath>` on the first call and checks that it answers a `--version` request within `startupTimeoutMs` (10 seconds by default). A binary that cannot answer, such as one without `serve`, makes the client run one process per call from then on. Requests are JSON lines that the server answers one at a time, in order, so concurrent calls queue. A request is never retried on another transport: if the server dies, the in-flight call rejects and the next call starts a new server, up to three restarts before the client falls back to one process per call. While no request is pending the child and its pipes are unref'd, so an idle client does not keep Node alive; `close()` ends the server, and later calls spawn one process each. `resident: false`, or `LEDGERDB_RESIDENT=0` (also `false` or `off`) in the environment, disables it. A `resident` object can also set `indexWriteThrough` (`serve --index-db <index.dbPath>`, which brings the sidecar to `main` after every write), `autoMaintenance`, `maintenanceIdleMs` and `maintenanceLooseThreshold`.

`resolveBinaryPath()` checks `LEDGERDB_BIN` first; if set and non-empty, it is used unchanged. Otherwise it resolves to `<package_dir>/bin/ledgerdb` (`.exe` on Windows). That path is the one the postinstall script populates. `binaryPath` in the `ClientConfig` takes precedence over both.

## The API surface

The public methods on `LedgerDBClient` mirror the CLI subset that the TS SDK chose to expose. Each call delegates to one CLI subcommand:

| Method | CLI command | Notes |
|---|---|---|
| `get(collection, docId)` | `doc get` | Returns `GetResult = { doc, tx_hash?, tx_id?, op? }`. |
| `put(collection, docId, payload)` | `doc put --payload <json>` | Returns `PutResult = { commit, tx_hash, tx_id }`. The payload is `JSON.stringify`'d unless it is already a string. |
| `patch(collection, docId, ops)` | `doc patch --ops <json>` | Same `PutResult`. |
| `delete(collection, docId)` | `doc delete` | Same `PutResult`. |
| `log(collection, docId)` | `doc log`, then `doc log --limit 5000 --cursor <next_cursor>` | Returns every `LogEntry` of the document, newest first. The first call has the CLI's default page size, 100, so a history that fits in it costs one call; the next calls follow `next_cursor` in pages of 5000 until the last page. Rejects if the binary returns the cursor it was given. |
| `logPage(collection, docId, opts?)` | `doc log [--limit <n>] [--cursor <cursor>]` | Returns one page, `LogPage = { entries, nextCursor? }`, newest first. `opts` is `LogPageOptions = { limit?, cursor? }`: pass a page's `nextCursor` as `cursor` to get the next one; the last page has no `nextCursor`. Without `limit` the page holds the CLI's default of 100 entries. |
| `revert(collection, docId, { txId, txHash })` | `doc revert --tx-id ...` or `doc revert --tx-hash ...` | Pass exactly one of `txId` or `txHash`; the CLI rejects both together as a validation error. |
| `indexSync(overrides?)` | `index sync` | Returns `IndexSyncResult`. |
| `startIndexWatch(options?)` | `index watch` | Spawns a child process and returns the `ChildProcess` handle; see below. |
| `push()` | `push` | Useful with `autoSync: false`. |
| `maintain(options?)` | `maintenance run` | Returns `MaintenanceResult`. Passes `--db <index.dbPath>` (or `options.dbPath`) unless `skipIndex`; `full`, `fsck` and `lockTimeoutMs` map to `--full`, `--fsck` and `--lock-timeout`. |
| `doctor(options?)` | `doctor` | Returns `DoctorReport`, also for `warn` and `critical` reports (exit codes 1 and 2); it rejects only when the repository cannot be inspected. Passes `--db` with `options.dbPath`, or with the index database when that file exists. |
| `close()` | — | Stops the resident process; later calls run one process each. |

The `IndexConfig` shape on the constructor maps directly onto `index` subcommand flags. `dbPath` becomes `--db`, `mode` becomes `--mode`, `intervalMs` becomes `--interval <N>ms`, `jitterMs` becomes `--jitter <N>ms`, `batchCommits` becomes `--batch-commits`, `fast` becomes `--fast`, `fetch === false` becomes `--fetch=false`, `onlyChanges` becomes `--only-changes`. `buildIndexArgs` enforces the same `interval > 0` guard the CLI does and throws `"index watch interval must be > 0"` early. The defaults are `<repoPath>/index.db`, `state` mode, 1000 ms, no jitter, 200 commits per batch, `fast`, fetch on and only-changes on.

`startIndexWatch` is the one method that never goes through `run`: it spawns `ledgerdb index watch` itself (`serve` refuses to run `index watch`) and returns the live `ChildProcess` so the caller can attach `data`, `error`, and `exit` listeners. The default `stdio` is `"inherit"`, which forwards the watcher's stdout/stderr to the Node process; pass `stdio: "pipe"` to capture them. `--json` is added only when `options.json` is true. Each per-iteration summary is then an indented JSON object spread over several lines, not a JSON Lines record, and each failed iteration a one-line `index_sync_error` JSON object on stderr.

The error model is one class. A non-zero exit rejects with `LedgerDBCommandError`, an `Error` whose message is the original message plus a trimmed copy of stderr, and which exposes `exitCode`, `stdout`, `stderr` and `kind`. `kind` comes from the CLI's JSON error object on stderr (`{ code, kind, message, retryable, details? }`), which the JSON methods get because they pass `--json`: `not_found`, `validation`, `conflict` or `internal`. A payload or `ops` string that is not JSON rejects with `kind` `validation` (exit code 2) and a CLI message that starts with `invalid JSON: `, and a patch that is malformed or does not apply (a `replace` of a missing path, a failed `test`) the same way with `invalid patch: `; a CLI older than v0.3.2 reports both as `internal` (exit code 1). `push()` runs without `--json`, so its errors carry no `kind`. Callers needing `retryable` or `details` parse `stderr` themselves. Output that is not valid JSON rejects with a plain `Error` ("ledgerdb json parse failed").

## Postinstall and binary resolution

[`packages/sdk-typescript/scripts/postinstall.js`](../tree/main/packages/sdk-typescript/scripts/postinstall.js) is the half of the package that nobody usually reads but everybody depends on. It runs on `npm install` and downloads a prebuilt `ledgerdb` binary from GitHub Releases. The asset name is derived from the host platform and arch through the `platformMap` and `archMap` tables — `darwin`, `linux`, `windows` and `amd64`, `arm64` — and assembled into `ledgerdb-<platform>-<arch>[.exe]`. The release tag is `v<package.version>` by default and can be overridden with `LEDGERDB_RELEASE_TAG`. The base URL is `https://github.com/osvaldoandrade/ledgerdb/releases/download/<tag>` and can be overridden with `LEDGERDB_DOWNLOAD_BASE`, which is the right knob for testing against a forked or staged release. Because the SDK's version is the release it belongs to (see above), the default tag downloads the CLI of that same release. `LEDGERDB_RELEASE_TAG` installs another release instead; resident mode needs one with `serve` (v0.3.0 or newer).

The script downloads the release's `SHA256SUMS.txt` first and installs the binary only when its SHA-256 matches the listed one; the download goes to a temporary file that is renamed into place after the check. It follows at most five redirects, refuses a redirect to anything but HTTPS, and drops credential headers when a redirect leaves the original host. On a platform or architecture outside the two tables it prints a warning and installs nothing.

The script honours two skip switches. `LEDGERDB_SKIP_DOWNLOAD=1` (or `=true`) exits cleanly without downloading; `LEDGERDB_BIN=<path>` does the same and signals that the SDK should use that binary at runtime. Both are the right thing in CI where the binary is already provisioned and an HTTPS round trip would be wasted, or in offline development. If the download fails for any reason, the script removes the partial file and exits non-zero with a hint pointing at the two skip switches.

On runtime, `resolveBinaryPath()` in `client.ts` mirrors the same logic: prefer `LEDGERDB_BIN`, then fall back to the bundled binary. The two ends of the pipeline therefore agree without sharing state.

The `npm/ledgerdb/` package uses the same download-and-verify pattern (`npm/ledgerdb/scripts/postinstall.js`) with different knobs: it always downloads the release that matches its own version, into `bin/ledgerdb-bin`, takes the repository from `LEDGERDB_GH_OWNER` and `LEDGERDB_GH_REPO`, sends `GITHUB_TOKEN` or `GH_TOKEN` when set, has no skip switch, and fails on an unsupported platform. It ships only the `bin/ledgerdb` shim, no TypeScript. It is the right install for a developer who wants `ledgerdb` on `PATH` and nothing else.

## Tradeoffs

The honest comparison with the Go SDK is dominated by the spawn cost in per-call mode. There a `doc put` from `LedgerDBClient.put` is one `fork`/`execve` to start the binary, one full git operation, one JSON encode, and one stdout drain, and a one-shot `doc get` takes about 10 ms on the measured team workload, most of it process start. Resident mode removes the process start: the same `doc get` through `serve` takes 0.3 ms (p50), and what remains is the JSON round trip over the pipes and a server that handles one request at a time. For a workload doing a handful of writes per request either mode is invisible; for a workload doing thousands of small writes per second the per-call mode dominates. The right pattern in that case is one of three:

The first is to move to the Go SDK described on [SDK Go SDK](SDK-Go-SDK). It removes the process boundary entirely and is the right answer if the host application is already Go or can host a Go sidecar.

The second is to keep one process resident and pipe commands to it, which is what resident mode does with `ledgerdb serve --stdio`, on by default. `serve` takes JSON requests with an id and answers each with the command's exit code, stdout and stderr. The REPL documented on [SDK REPL And Query Explain](SDK-REPL-And-Query-Explain) also reuses one process, but its output has no request framing, so it suits people rather than programs.

The third is to batch on the caller side. If the workload is "apply N transactions and then read", the right shape is one `migrate apply` or a script-driven REPL invocation rather than N independent `put` calls. The TS SDK exposes no batching primitive of its own.

The corresponding upside is that the TS SDK has no native dependencies. It works in any Node 18+ environment that can reach GitHub Releases at install time (or that has `LEDGERDB_BIN` set), and there is no `node-gyp`, no prebuilt `.node` artefact to keep current per Node version. For most service-side workloads — a few writes per request, the occasional `query explain` driven from an admin endpoint — that is the right tradeoff.

## When to pick the TS SDK versus a raw child process

If the application already spawns the CLI from JavaScript and only needs a few methods, importing the TS SDK pays for itself: it ships the Promise wrappers, the `--repo` / `--json` plumbing, the index-argument builder, the binary-resolution logic. If the application needs commands that are not in the TS SDK surface (`migrate apply`, `backup`, `truncate`, `query explain`, `repl --script`), spawning the binary directly through `node:child_process` is the right move; the SDK is not load-bearing in that case.

The SDK does not currently expose `collection apply`, `schema scaffold`, `integrity verify`, `sync`, `maintenance gc`, or any of the DR commands (`maintenance run` and `doctor` are `maintain()` and `doctor()`). They are reachable through `child_process`, or as requests to a `serve --stdio` process of your own, but they are not first-class on the TS surface.

## Worked example

```ts
import { LedgerDBClient, resolveBinaryPath } from "@osvaldoandrade/ledgerdb";
import { execFile } from "node:child_process";
import path from "node:path";
import { promisify } from "node:util";

const exec = promisify(execFile);
const repoPath = path.resolve("data.git"); // the client resolves a relative path the same way
const ledgerdb = resolveBinaryPath();       // the binary the SDK uses

async function main() {
  // collection apply is not in the SDK; shell out.
  await exec(ledgerdb, [
    "--repo", repoPath,
    "collection", "apply", "tasks",
    "--schema", "./schemas/task.json",
    "--indexes", "status",
  ]);

  const client = new LedgerDBClient({
    repoPath,
    index: { mode: "state", intervalMs: 1000, batchCommits: 200, fast: true },
  });

  await client.put("tasks", "t1", { title: "Ship v1", status: "open" });
  await client.put("tasks", "t2", { title: "Write docs", status: "open" });

  const watch = client.startIndexWatch({ stdio: "pipe", json: true });
  let pending = "";
  const indexed = new Promise<void>((resolve) => {
    watch.stdout?.on("data", (chunk) => {
      // Each summary is an indented JSON object whose closing brace ends a line.
      pending += chunk.toString();
      let end: number;
      while ((end = pending.indexOf("\n}\n")) !== -1) {
        const result = JSON.parse(pending.slice(0, end + 2));
        pending = pending.slice(end + 3);
        if (result.txs_applied > 0) {
          console.log("indexed", result.txs_applied, "tx(s) up to", result.last_commit);
          resolve();
        }
      }
    });
  });
  await indexed; // the first pass created the sidecar and applied both puts

  // Direct shell-out for the bits the SDK does not wrap.
  const explain = await exec(ledgerdb, [
    "--repo", repoPath, "--json",
    "query", "explain",
    "SELECT doc_id FROM collection_tasks WHERE json_extract(payload,'$.status') = 'open' ORDER BY doc_id",
  ]);
  console.log("plan:", JSON.parse(explain.stdout));

  // Stop the watcher and the resident process cleanly before exit.
  watch.kill("SIGTERM");
  await client.close();
}

main().catch((err) => { console.error(err); process.exit(1); });
```

The example highlights the two patterns side by side: the high-level `client.put` / `client.startIndexWatch` for the things the SDK wraps, and direct `execFile` for the things it does not. Both paths run the same binary.

## See also

- [SDK Overview](SDK-Overview) — frames the three surfaces and when each fits.
- [SDK CLI Reference](SDK-CLI-Reference) — the canonical list of commands the SDK shells out to.
- [SDK Go SDK](SDK-Go-SDK) — the in-process surface to compare against.
- [SDK REPL And Query Explain](SDK-REPL-And-Query-Explain) — the interactive shell, and `query explain` for the plans behind the sidecar queries.
