# Observability: Structured Logging

Structured logging is the narrative pillar in LedgerDB and the only one that is always on. Every CLI invocation — `init`, `put`, `query`, `index watch`, `maintenance gc`, all of them — runs through the same logger construction path, so any record it writes goes to stderr in either text or JSON. In v0.3.2 the only command that writes records is `serve`; the others report through their result on stdout and their error on stderr, and `index watch` reports each failed sync pass on stderr in its own format (both described below). The logger is not a library detail tucked inside a service; it is wired in `PersistentPreRunE` on the root cobra command so the level and format settings apply uniformly to every subcommand without each subcommand having to know about logging.

This page documents the logger configuration in `internal/platform/logger.go`, the `--log-level` and `--log-format` flags wired in `internal/cli/root.go`, the corresponding `LEDGERDB_LOG_*` environment overrides, the JSON-versus-text tradeoff, the fields of the records `serve` writes, and the error output of `index watch` and the one-shot commands.

## What this page covers

- How `platform.ConfigureLogger` builds an `slog.Logger` and installs it as the process default.
- The four-level model and what each level is for in a CLI context.
- The flag and environment-variable surface that controls level and format.
- The JSON-versus-text decision and when to flip.
- The structured fields `serve` uses, and the stderr output of `index watch`.
- How to ship logs from a long-running `index watch` or `serve` to an aggregator.

## What this page does not cover

- Distributed tracing. There is no `traceparent` propagation in v0.3.x. Log records do not carry a span context because no span exists. See [Observability Overview](Observability-Overview) for the roadmap.
- Per-request log throttling or sampling. The volume in a CLI is bounded by the operator's invocation rate; there is no sampler in the pipeline.
- Log shipping inside the binary. LedgerDB writes to stderr; everything from there onward is a deployment decision.

## Logger setup

The constructor lives at `internal/platform/logger.go:17-42`:

```go
func ConfigureLogger(levelValue, formatValue string, out io.Writer) (*slog.Logger, error) {
    level, err := ParseLogLevel(levelValue)
    if err != nil {
        return nil, err
    }
    format, err := ParseLogFormat(formatValue)
    if err != nil {
        return nil, err
    }
    handlerOpts := &slog.HandlerOptions{Level: level}
    var handler slog.Handler
    switch format {
    case LogFormatJSON:
        handler = slog.NewJSONHandler(out, handlerOpts)
    case LogFormatText:
        handler = slog.NewTextHandler(out, handlerOpts)
    default:
        return nil, fmt.Errorf("unsupported log format %q", formatValue)
    }
    logger := slog.New(handler)
    slog.SetDefault(logger)
    return logger, nil
}
```

Three decisions are baked in.

First, the level is a plain `slog.Level` selected at construction time, not a `slog.LevelVar`. That means the level cannot be raised or lowered at runtime; flipping `--log-level debug` for an investigation requires re-invoking the CLI. For a resident `ledgerdb serve` that is a process restart, which is acceptable because the process is owned by the application or supervisor that started it and a restart is a one-line operation.

Second, the handler is selected at construction time too. There is no per-record routing between JSON and text; the whole process emits one format. The text handler is the default because most LedgerDB invocations are interactive at a terminal, where the text form (`time=... level=INFO msg="..." key=value`) reads better than JSON.

Third, `slog.SetDefault(logger)` installs the constructed logger as the process default. Every piece of code that calls `slog.Info`, `slog.Warn`, `slog.Error`, or `slog.Debug` from anywhere in the binary will route through this handler. That is what lets the CLI configure logging once at the root command and let every service downstream use the package-level slog helpers without plumbing a logger argument through every constructor.

The output sink is `cmd.ErrOrStderr()` (`internal/cli/root.go:53`), which resolves to `os.Stderr` for normal invocations. The convention is that stdout carries the command's result (the JSON envelope for `--json`, the human-readable summary otherwise) and stderr carries log lines, errors, spinners, and progress text. Tools that scrape one without the other get a clean separation. Under `serve --stdio`, stdout carries only protocol lines; its records go to the process's stderr, and the stderr of each command it runs travels inside that request's response.

Errors are not log records. A command that fails prints one error on stderr, `Error (<kind>): <message>` as text, or with `--json` an indented JSON object `{ "code", "kind", "message", "retryable", "details"? }`, and exits with its code (1 internal, 2 validation, 3 not found, 4 conflict). `--log-level` and `--log-format` do not change that output.

## Flags and environment variables

The root command declares the two relevant flags at `internal/cli/root.go:72-73`:

```go
cmd.PersistentFlags().StringVar(&opts.LogLevel, "log-level", opts.LogLevel,
    "Log level (debug, info, warn, error)")
cmd.PersistentFlags().StringVar(&opts.LogFormat, "log-format", opts.LogFormat,
    "Log format (text, json)")
```

Both are persistent, which means they apply to every subcommand. The default values are pulled from environment variables earlier in the same file:

```go
LogLevel:  envDefault("LEDGERDB_LOG_LEVEL", "info"),
LogFormat: envDefault("LEDGERDB_LOG_FORMAT", "text"),
```

(`internal/cli/root.go:34-35`)

The precedence is the conventional one: an explicit `--log-level` flag wins over `LEDGERDB_LOG_LEVEL` wins over the built-in default of `info`. Same for format. An application that starts `ledgerdb serve --stdio` can set `LEDGERDB_LOG_FORMAT=json` once in the child's environment and never need to remember the flag at the call site. The REPL is the exception to inheritance: each line it runs starts from the environment and the defaults again, so `ledgerdb --log-level debug repl` does not change the level of the commands typed into it (see [SDK REPL And Query Explain](SDK-REPL-And-Query-Explain)).

`ParseLogLevel` at `internal/platform/logger.go:44-58` accepts `debug`, `info`, `warn`/`warning`, and `error`, case-insensitive, with leading and trailing whitespace trimmed. The empty string maps to `info` rather than rejecting; that keeps `LEDGERDB_LOG_LEVEL=""` behaving the same as unset. Any other value returns an error and the CLI exits with the message before doing real work: exit code 2 (`validation`) since v0.3.2, as for any flag value that does not parse, and 1 (`internal`) before.

`ParseLogFormat` at `internal/platform/logger.go:60-70` accepts only `text` and `json`. The empty string maps to `text`. Same case-insensitive, trim-whitespace policy, and the same exit code for any other value.

## The level model

Four levels, with discipline about what each means in a CLI process.

`debug` is for development and post-incident investigation. In v0.3.2 one record uses it: `serve` notes when it could not count the objects pending maintenance and skipped its idle maintenance check. The discipline is to use it for a bounded window, not as the steady-state setting.

`info` is the operational baseline. The default. One-shot commands write no records at this level or any other; their summary is the result on stdout. `serve` writes one info record per completed idle maintenance run. `index watch` writes no records either: its per-pass summaries go to stdout, and `--only-changes` (`internal/cli/cmd_index.go:288`) keeps passes that applied nothing out of them.

`warn` is for recoverable problems. `serve` writes one when the write-through sync of its `--index-db` sidecar fails after a write, and one when idle maintenance fails and will be retried after a backoff. The defining property is that the next request, or the next idle period, has a reasonable chance of succeeding without operator intervention. The comparable events of other commands are not records: a sync pass that fails in `index watch` is the stderr line described below, and a write that exhausts its compare-and-swap retries is an exit code 4 error.

`error` is for unrecoverable problems within the scope of the current invocation. In `serve` that is a request that panicked; the process answers it with an internal error and keeps serving the next one. For one-shot commands an unrecoverable problem is the non-zero exit and the error on stderr, not a record.

The discipline is to use `warn` for things that auto-recover and `error` for things that need human attention. Sustained `error` lines should page; sustained `warn` should not but should be inspected. The convention is enforced by code review, not by tooling — there is no schema check.

## Structured field conventions

LedgerDB does not use slog's `With(...)` to bind global fields like `service` or `env`, because the CLI is a single-binary single-process tool and those fields would be constant for every line. What it does use is per-record structured keys at call sites that have meaningful context.

The records `serve` writes carry `repo` (the repository path), `db` (the sidecar path) and `error` (the error text); the maintenance records add `strategy`, `pending_before`, `pending_after`, `duration` and `retry_in`, and the panic record carries `panic` and `stack`. Each message starts with `serve:`, as in `serve: index write-through failed`.

The audit log defines the short-key vocabulary for transactions and documents at `internal/app/index/audit.go:22-29`:

```go
type AuditRecord struct {
    Timestamp  string `json:"ts"`
    TxID       string `json:"tx_id"`
    Collection string `json:"collection"`
    DocID      string `json:"doc_id"`
    Op         string `json:"op"`
    Actor      string `json:"actor"`
}
```

These are the names to reuse when a record is about a specific transaction (`tx_id`), a collection (`collection`) or a document (`doc_id`). No record in v0.3.2 is about one of them: per-transaction events are in the audit log, not in slog.

What you will *not* find in fields: full document payloads, JSON Patch bodies, or any free-form blob from the transaction snapshot. Payloads can carry customer data and are unbounded in size; logs are searchable forever. The audit log records the `tx_id` and `op` so the reader can reconstruct what happened by looking up the tx blob in the Git store, not by reading it from the log file.

`index watch` reports a failed sync pass on stderr without going through slog, whatever `--log-level` says. As text it is one line, `index sync failed: <error> (consecutive errors: N, retrying in D)`. With `--json` it is a one-line JSON object:

```json
{"event":"index_sync_error","kind":"conflict","message":"last indexed commit not found in repo","consecutive_errors":3,"retry_in_ms":20000}
```

`kind` is the CLI error kind (`internal`, `validation`, `not_found`, `conflict`), `consecutive_errors` counts the failures since the last success, and `retry_in_ms` is the backoff before the next attempt. A watcher that gives up after `--exit-after-errors` failures ends with the regular CLI error (`index watch gave up after N consecutive errors: <error>`) and the exit code of the last error.

The metrics layer pairs with this output rather than with log fields: `ledgerdb_sync_errors_total` counts the same failed passes with a `reason` from the low-cardinality buckets of `classifyErr` in `internal/app/index/service.go:104-127` (its `collection` label is always `_`). An operator pivots from `ledgerdb_sync_errors_total{reason="commit_not_found"}` to the watcher's stderr for the same window, where the `message` holds the full error.

## JSON versus text

The default is text because the CLI is interactive. A `serve` record is easier to read at a terminal as

```
time=2026-06-10T14:32:11.482Z level=WARN msg="serve: index write-through failed" db=/srv/ledger/index.db error="..."
```

than as the equivalent JSON one-liner. The text handler is also greppable in a way that JSON parsers occasionally surprise on.

The recommendation flips for a long-running process in production. For `serve`, set `LEDGERDB_LOG_FORMAT=json` so whatever captures its stderr gets structured records that aggregators (Loki, Vector, OpenSearch) parse natively. The set of fields is identical between the two formats — slog handlers are pure encoders — so flipping the format does not change what gets logged, only how it is encoded. For `index watch` the switch is `--json`, not `--log-format`: it turns each failure line on stderr into the JSON object above and each per-pass summary on stdout into an indented JSON object.

A subtle point: the `--log-format` flag is global, not per-record. There is no way to ask for JSON records from one part of a process and text from another. In practice this is fine because a production `serve` wants JSON throughout and interactive sessions want text throughout.

## Shipping logs to an aggregator

LedgerDB does no in-process log shipping. There is no file rotation, no buffered HTTP exporter, no Loki sink. Output goes to stderr and the deployment is expected to capture it. The conventions match what every other modern Go service does:

- Under `systemd`, `journalctl -u ledgerdb-watch -f` reads the stderr stream; `journalctl -o json` re-encodes the captured lines.
- Under `docker run`, the container runtime captures stderr; `docker logs` reads it; any docker log driver (`fluentd`, `gelf`, `awslogs`) ships it.
- Under `kubernetes`, the container runtime captures stderr to the node's log directory; the standard DaemonSet log shipper (Fluent Bit, Vector, Promtail) tails it and ships it to the aggregator of choice.

The reason the binary has no opinion on shipping is the same reason most CLI tools do not: the right shipper is a function of the host, not the application. A shipping pipeline inside the binary would couple LedgerDB to one aggregator and force the binary to retain a local buffer if the aggregator were unreachable. Stderr has the right failure mode: if the collector is down, the lines queue in the supervisor's buffer until either the collector returns or the buffer rotates, and LedgerDB itself does not block on logging. A `serve` process is the application's child, so its stderr goes wherever the application sends it; the TypeScript SDK keeps only the last 64 KiB of it, to quote in the error when the server exits, and forwards nothing.

A typical Loki query to find the sync errors of a watcher started with `--json`, for a recent incident window, looks roughly like:

```
{service="ledgerdb-watch"} | json | event="index_sync_error"
```

Adding `| kind="conflict"` narrows it to the failures the CLI classifies as conflicts, such as a missing last indexed commit. For a `serve` whose stderr an application captures under its own label, `{service="my-app"} | json | level="WARN" | msg=~"serve:.*"` surfaces failed write-throughs and maintenance runs, and `level="ERROR"` the panicked requests. No line carries a `tx_id`; for a single transaction the audit log is the record (see [Observability Audit Log](Observability-Audit-Log)).

## What logs do not tell you

Logs are narrative, not quantitative. You cannot derive a histogram from log lines, you cannot reliably count `level=WARN` occurrences or `index_sync_error` lines for a SLO, and you should not try. For "how fast is the index applying transactions" the answer is `rate(ledgerdb_tx_applied_total[5m])` (see [Observability Metrics](Observability-Metrics)). For "did this specific transaction commit on this specific replica" the answer is a grep against the JSON Lines audit file (see [Observability Audit Log](Observability-Audit-Log)). Logs are the place to look when you have a question shaped like "what was happening at this moment" and you already know roughly where to look.

## See also

- [Observability Overview](Observability-Overview)
- [Observability Metrics](Observability-Metrics)
- [Observability Audit Log](Observability-Audit-Log)
- [CLI Reference](SDK-CLI-Reference)
- `internal/platform/logger.go` — the constructor and the level/format parsers.
- `internal/cli/root.go` — where the flags and environment defaults are wired.
- `internal/cli/cmd_index.go` — `writeWatchFailure`, the stderr output of a failed sync pass.
- `internal/cli/cmd_serve.go` — the records `serve` writes.
- [Alerts](Ops-Alerts) — alert rules whose stderr-side companions are described here.
