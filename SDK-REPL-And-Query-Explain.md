# SDK REPL And Query Explain

Two of the commands on [SDK CLI Reference](SDK-CLI-Reference) deserve their own page because they are the operator tools that fall outside the usual "one-shot subcommand" shape: `ledgerdb repl` is the interactive shell, and `ledgerdb query explain` is the SQLite-plan inspector. Both were added in commit `a7b784c` and both target the same audience — somebody who has a repository in front of them and is trying to figure out what is in it, what a query will cost, or how a sequence of writes will compose. This page walks through each in detail, citing the implementing files, and ends with a small set of patterns that combine the two.

## The REPL

The REPL is implemented in [`internal/cli/cmd_repl.go`](../tree/main/internal/cli/cmd_repl.go). It is short — a hair over 200 lines — because most of what it does is delegate back to the cobra root command. The structure is: read a line, tokenise it into argv, prepend the `--repo` and `--json` values the REPL was started with, dispatch through a fresh root command, render any error through the standard CLI error path. The loop is conceptually `while line := scanner.Scan() { dispatchReplCommand(line) }` and most of the file is the tokeniser and the inheritance plumbing.

### Invocation

```
ledgerdb repl              # interactive against stdin
ledgerdb repl --script <path>   # batch read from a file, no prompt, exit at EOF
```

In interactive mode the REPL prints `LedgerDB REPL. Type \h for help, \q or exit to quit.` once and then loops with the prompt `ledgerdb> ` (or `<repo-path>> ` if `--repo` is not `.`). In script mode it suppresses the banner and the prompt, reads each non-empty line, and dispatches it the same way. There is no comment syntax: a line that starts with `#` fails as an unknown command. Script mode is the right shape for migrations driven by a versioned set of commands or for repeatable demos. `repl` itself takes no arguments: a script path given without `--script` (`ledgerdb repl ./bootstrap.repl`) fails with exit code 2 (`validation`) before the REPL starts.

The REPL inherits two of its parent's persistent flags. `--repo` and `--json`, as given on the outer invocation, are captured at the REPL's entry and re-prepended to every inner command unless the user already supplied that flag. The implementation lives in `replInheritedArgs`; the helper `replArgsContainFlag` is the textual check that prevents double-prepending. Every other global flag (`--sync`, `--durability`, `--sign`, `--sign-key`, `--log-level`, `--log-format`) starts again from its default, or from its `LEDGERDB_*` environment variable, on every line, whatever the outer invocation said: `ledgerdb --sync=false repl` still auto-syncs each write, and `ledgerdb --sign repl` writes unsigned commits. Set the environment variable (`LEDGERDB_AUTO_SYNC=false`, `LEDGERDB_GIT_SIGN=true`) or repeat the flag on the line. Because the dispatch builds a fresh `newRootCmd()` each iteration, the inner commands see a clean cobra state — no leftover flags from the previous line, no cobra "command already executed" complaints.

### What you can type at the prompt

Anything that is a valid `ledgerdb` command. There is no separate REPL language. `doc put users u1 --payload '{"name":"alice"}'` works at the prompt the same way it works in a shell. So does `index sync --db ./index.db --mode state`. So does `stats`. The tokeniser supports double-quoted strings (with `\"` and `\\` escapes), single-quoted strings (no escape handling, suitable for JSON payloads with embedded double quotes), and unquoted bare tokens, where a backslash escapes the next character. Quote JSON: unquoted, `{"name":"alice"}` loses its double quotes and reaches the command as `{name:alice}`. The implementation is `splitReplLine` and the rules are deliberately simpler than `bash` — there is no command substitution, no variable expansion, no piping.

The REPL adds three built-ins:

| Input | Effect |
|---|---|
| `\h` or `help` | Print the short help text (`printReplHelp`). |
| `\q`, `exit`, `quit` | Leave the REPL with exit code 0. |
| empty line | Skip; re-prompt. |

There is no command history file, no readline binding, no tab completion. The REPL uses `bufio.NewScanner` with a 1 MiB buffer (`scanner.Buffer(make([]byte, 64*1024), 1024*1024)`) which is enough for any single-line `doc put --payload <json>` but not for multi-line input. Multi-line input is therefore handled by the shell or the editor that feeds the REPL — either pipe a multi-line `here-doc` in, or use `--script` against a file.

Errors from inner commands are normalised through `NormalizeError` and written through `writeCLIError` (see `internal/cli/errors.go`) just as they would be at the top level. The REPL does not exit on error; it logs the error to stderr and re-prompts. This matters for script-mode runs where a single failure should not abort a batch unless the operator wants it to — wrap the script in `set -e`-equivalent tooling if abort-on-error is required. The REPL itself exits 0 at the end of the input even when lines failed, so such tooling has to read stderr (one JSON error object per failure with `--json`) rather than the exit code.

### Interactive workflow

A typical session is investigative. An operator who has just been handed a repository with an unfamiliar shape does roughly this:

```
$ ledgerdb --repo ./incoming.git repl
LedgerDB REPL. Type \h for help, \q or exit to quit.
./incoming.git> status
Path: /srv/ledger/incoming.git
Bare: true
Head: 9c8e1ab4...
Manifest: payments (v2)
Manifest Created: 2025-03-02T09:14:55Z
Stream Layout: sharded
History Mode: append
./incoming.git> stats
Repo
  Path: /srv/ledger/incoming.git
  Layout: sharded
  History: append
  ...
Collections
  Name                     Docs       Avg Chain    Max Chain    Last Tx
  invoices                 12483      4.21         147          2025-09-12T11:04:32Z
  customers                1180       2.05         9            2025-09-12T11:01:18Z
Replication
  Ahead origin/main: 0
  Behind origin/main: 0
./incoming.git> doc log invoices inv_0001 --limit 5
...
./incoming.git> \q
```

The REPL is not a replacement for `ledgerdb` in a shell pipeline, nor for `ledgerdb serve --stdio`, the resident JSON Lines protocol meant for programs. It is a way to keep one process, and with it the cached repository handle and pack indexes, across many sequential commands, and a way to keep a single repository context across many lookups without retyping `--repo`. Both matter when the repo is large and the operator is exploring. It does not save the `git fetch` of auto-synced writes: each write still fetches and syncs on its own.

### Script mode

```
$ cat ./bootstrap.repl
collection apply users --schema schemas/user.json --indexes email
doc put users u1 --payload '{"email":"alice@example.com","name":"Alice"}'
doc put users u2 --payload '{"email":"bob@example.com","name":"Bob"}'
$ ledgerdb --repo ./data.git repl --script ./bootstrap.repl
```

Script mode is the right shape for repeatable seeds, smoke tests, and demos. The script is a sequence of CLI invocations; the REPL just makes them cheaper to run together. Use `--json` on the outer command if the script's output is being consumed by another program — every inner command will emit JSON because the flag is inherited. Pass any other global flag inside the script or through its `LEDGERDB_*` environment variable, since only `--repo` and `--json` carry over.

## query explain

`ledgerdb query explain` is implemented in [`internal/cli/cmd_query_explain.go`](../tree/main/internal/cli/cmd_query_explain.go). It opens the SQLite sidecar read-only, runs `EXPLAIN QUERY PLAN <sql>` against it, and renders the resulting tree of plan rows. The whole file is about 150 lines and opens its own read-only connection; the other commands that open the sidecar are `index sync` and `index watch`, `doctor --db`, `maintenance run --db`, `backup --include-sidecar` and `serve --index-db`.

### Invocation

```
ledgerdb query explain "<sql>" [--db <path>]
```

`--db` defaults to `<repo>/index.db` (the default the Go and TypeScript SDKs use; `index sync` and `index watch` have no default and require `--db`). The query must be a single string argument; the surrounding shell is responsible for quoting it. An unquoted query that the shell splits into several arguments fails with `accepts 1 arg(s), received <n>` and exit code 2 (`validation`). Output is either the rendered tree (default) or a JSON array of `{ id, parent, detail }` rows (with `--json`).

### What the plan looks like

SQLite's `EXPLAIN QUERY PLAN` returns one row per planning decision: the join order, whether a temp B-tree is needed, which index (if any) is used to satisfy a `WHERE` clause. The CLI parses each row into `explainPlanRow{ ID, Parent, Detail }` and uses the parent column to compute nesting depth (`childIndentByParent`). The rendered output is then a bulleted tree under a single `QUERY PLAN` header.

```
$ ledgerdb query explain \
    "SELECT doc_id FROM collection_invoices WHERE json_extract(payload,'$.assignee') = 'alice' ORDER BY doc_id"
QUERY PLAN
- SCAN collection_invoices USING INDEX sqlite_autoindex_collection_invoices_1
```

A plan that uses an index reads differently:

```
$ ledgerdb query explain \
    "SELECT doc_id FROM collection_invoices WHERE json_extract(payload,'$.status') = 'open' ORDER BY doc_id"
QUERY PLAN
- SEARCH collection_invoices USING INDEX idx_collection_invoices_status (<expr>=?)
- USE TEMP B-TREE FOR ORDER BY
```

The difference between the two is the load-bearing observation. The first query asks SQLite to read every row (in `doc_id` order, through the primary key's own index), decode `payload` as JSON, extract `$.assignee`, and compare — a full table scan whose cost grows with collection size. The second query lets SQLite use the index created by the `collection apply --indexes status` step, then sort the matching rows by `doc_id` in a temporary B-tree. `index sync` creates that index on the collection table as an expression index, `CREATE INDEX "idx_collection_invoices_status" ON "collection_invoices" (json_extract(payload, '$.status'))`; there is no `status` column. Once the index exists, the planner picks it for a `WHERE` clause that uses the same expression, which the plan shows as `<expr>=?`.

The point of `query explain` is therefore to confirm that the index a caller expected to be hit actually is. The two common failure modes are: the query spells the field differently from the index expression (`payload->>'$.status'`, another path, or a bare `status`, which fails with `no such column`), so the plan falls back to `SCAN`; and an index was declared as composite but the query does not constrain its first field, so SQLite cannot search it. Both are caught immediately by running the query through `query explain` before pushing it into application code.

### Reading nested plans

For multi-table or subquery plans the parent column carries the nesting. `childIndentByParent` walks the rows in order and computes a depth per `ID`. A `JOIN` shows up as a flat list of `SEARCH`/`SCAN` rows; a subquery shows up as a child block under its parent row. The current renderer does not draw connecting lines; it just indents two spaces per level. Combined with `--json` it is straightforward to feed the plan into a downstream parser if a richer visualisation is needed.

The connection is opened with `mode=ro` and `db.SetMaxOpenConns(1)` so the explain never mutates the sidecar and never holds more than one connection. That matters when running `query explain` against a database that the watch loop is concurrently writing to: the sidecar runs in WAL mode, so the explain reads without waiting for the writer and does not hold up the write. The database file must exist, though; against a missing sidecar the command fails with `unable to open database file`.

### Constraints

The query argument is `EXPLAIN QUERY PLAN`'d verbatim. SQLite will reject syntactically invalid SQL with its own error, which the CLI surfaces as a `KindInternal` error (exit code 1). The command does not run the query itself — there is no result set returned, only the plan — so a query that would be slow to execute is still cheap to explain. Use `query explain` liberally during development; the cost is bounded.

## Combining the two

The two commands compose naturally. The right pattern when adding a new collection or a new query is:

1. `ledgerdb collection apply <name> --schema <path> --indexes <fields>` to declare the collection.
2. `ledgerdb index sync --db <path>` (or a running `index watch`) to create the indexes.
3. `ledgerdb query explain "<sql>"` to confirm the planner picks the right index.
4. Iterate on the SQL or the index spec until the plan reads `SEARCH ... USING INDEX ...` for the rows that matter.

For interactive exploration, drive steps 3 and 4 from inside the REPL:

```
ledgerdb> query explain "SELECT * FROM collection_invoices WHERE json_extract(payload,'$.status') = 'open' ORDER BY doc_id"
QUERY PLAN
- SEARCH collection_invoices USING INDEX idx_collection_invoices_status (<expr>=?)
- USE TEMP B-TREE FOR ORDER BY
ledgerdb> query explain "SELECT * FROM collection_invoices WHERE json_extract(payload,'$.assignee') = 'alice' ORDER BY doc_id"
QUERY PLAN
- SCAN collection_invoices USING INDEX sqlite_autoindex_collection_invoices_1
```

The second result is the cue to add `assignee` to the collection's index list. The REPL keeps the repo context across iterations; `query explain` is the fast feedback loop.

## See also

- [SDK CLI Reference](SDK-CLI-Reference) — the rest of the CLI surface.
- [SDK Go SDK](SDK-Go-SDK) — `Client.Query` and `Client.QueryPaginated` use the same SQLite sidecar that `query explain` inspects.
- [Querying and Indexing Strategy](Concepts-Indexing) — design context for the indexes that show up in the plan.
- [SDK TypeScript SDK](SDK-TypeScript-SDK) — `serve --stdio`, the resident process that programs use instead of the REPL.
