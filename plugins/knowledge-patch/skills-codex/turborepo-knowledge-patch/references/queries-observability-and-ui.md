# Queries, Observability, and Terminal UI

## Repository queries and package listings

### Query schema flag
Version boundary: Added in 2.5.0

Inspect the query schema with `turbo query --schema`.

Source: <https://turborepo.dev/blog/turbo-2-5>

### Package listings
Version boundary: Changed in 2.5.0

`turbo ls` includes package paths and graduates from the experimental phase.

Source: <https://turborepo.dev/blog/turbo-2-5>

### Dependents in package listings
Version boundary: Changed in 2.6.0

The JSON output of `turbo ls` includes package dependents.

Source: <https://turborepo.dev/blog/turbo-2-6>

### External dependencies in repository queries
Version boundary: Added in 2.8.0

Repository queries through `turbo query` can inspect external dependencies.

Source: <https://turborepo.dev/blog/2-8>

### Stable repository queries
Version boundary: Changed in 2.9.0

`turbo query` is stable. Run it without arguments to open GraphiQL, pass an inline query such as `turbo query '{ packages { items { name } } }'`, or load a query with `turbo query --file=my-query.gql`.

Source: <https://turborepo.dev/blog/2-9>

### Querying affected tasks and packages
Version boundary: Added in 2.9.0

`turbo query affected` returns JSON with affected tasks. Use `turbo query affected --tasks build` to select affected build tasks or `turbo query affected --packages` to return affected packages. GraphQL exposes task-level change detection through `affectedTasks`.

Source: <https://turborepo.dev/blog/2-9>

### Querying package details
Version boundary: Added in 2.9.0

`turbo query ls` lists packages, and `turbo query ls web` shows the dependencies and tasks for `web`. Use `turbo query ls --affected` or `turbo query ls --filter='./apps/*'` to narrow the list, and add `--output=json` for machine-readable output.

Source: <https://turborepo.dev/blog/2-9>

### Deprecated commands
Version boundary: Deprecated in 2.9.0

Use `turbo query affected` in place of `turbo-ignore`. The functionality of `turbo scan` is obsolete. Both deprecated commands warn when used.

Source: <https://turborepo.dev/blog/2-9>

### Experimental `turbo ls --output` flag
Version boundary: Changed in 2.10.10

The experimental label for `turbo ls` now applies only to its `--output` flag.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.10>

### Virtual tasks in affected queries
Version boundary: Changed in 2.10.12

Affected task queries include virtual tasks in their results.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.12>

### Native task listings
Version boundary: Changed in 2.10.13

Task listings include tasks provided by native toolchains.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Task plans in repository queries
Version boundary: Added in 2.11.0

`turbo query` can return a compact task plan.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Resolved CI settings in repository queries
Version boundary: Added in 2.11.0

`turbo query` exposes the resolved `experimentalCI` configuration for tasks.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Version in query JSON
Version boundary: Changed in 2.11.4

If a script consumes `turbo query` JSON, read the version from the JSON payload. Turborepo no longer prints the separate version banner with JSON output.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.4>

### Queries for single-package repositories and non-script tasks
Version boundary: Changed in 2.11.6

`turbo query` infers single-package mode and returns task metadata for non-script entrypoints.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.6>

### Task hashes and log files in queries
Version boundary: Added in 2.11.11

`turbo query` can return a task's hash and log file.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

## Graphs and run inspection

### Sidecars in run inspection
Version boundary: Changed in 2.6.0

Dry-run output and run summaries include the task's `with` field.

Source: <https://turborepo.dev/blog/turbo-2-6>

### DOT graph export
Version boundary: Changed in 2.6.0

Export a DOT graph with `turbo run build --graph=tasks.dot` even on machines without Graphviz.

Source: <https://turborepo.dev/blog/turbo-2-6>

### Devtools
Version boundary: Added in 2.7.0

Run `turbo devtools` to explore the package and task graphs. Both graphs reload as the repository changes.

Source: <https://turborepo.dev/blog/turbo-2-7>

### Deprecated graph export formats
Version boundary: Deprecated in 2.9.0

For `.png`, `.jpg`, or `.pdf` graph exports, switch to `.svg`, `.html`, `.mermaid`, or `.dot`. SVG rendering is native, as in `turbo run build --graph=tasks.svg`. Use `turbo query` in place of `--graph` with a `.json` filename.

Source: <https://turborepo.dev/blog/2-9>

### Profile filenames
Version boundary: Changed in 2.9.0

`--profile` and `--anon-profile` accept an omitted filename, as in `turbo run build --profile`. The `--profile` flag also writes a Markdown report alongside the trace.

Source: <https://turborepo.dev/blog/2-9>

### Cache provenance in run summaries
Version boundary: Added in 2.9.0

Run summaries can surface the Git SHA and dirty hash recorded in cache metadata.

Source: <https://turborepo.dev/blog/2-9>

### CLI environment diagnostics
Version boundary: Changed in 2.11.11

`turbo info` reports declared package manager versions and whether standard input is a terminal.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

## Observability and task logs

### Logs for non-cached tasks
Version boundary: Changed in 2.6.0

Turborepo creates log files for non-cached tasks.

Source: <https://turborepo.dev/blog/turbo-2-6>

### Log files for non-cached tasks
Version boundary: Changed in 2.7.0

Turborepo reverted automatic log-file creation for non-cached tasks.

Source: <https://turborepo.dev/blog/turbo-2-7>

### Experimental timestamps in streamed logs
Version boundary: Added in 2.8.0

The `stream-with-experimental-timestamps` UI mode adds timestamps to streamed task logs.

Source: <https://turborepo.dev/blog/2-8>

### Task hashes in errors-only output
Version boundary: Added in 2.8.0

The `errorsOnlyShowHash` future flag lets errors-only log output show task hashes.

Source: <https://turborepo.dev/blog/2-8>

### Experimental OpenTelemetry metrics
Version boundary: Added in 2.9.0

Enable experimental OTLP export in `turbo.json` to send metrics such as `turbo.run.duration_ms`, `turbo.run.tasks.cached`, and `turbo.run.tasks.failed` to a collector. The `runAttributes` setting gives you control over metric cardinality.

```json
{
  "futureFlags": { "experimentalObservability": true },
  "experimentalObservability": {
    "otel": {
      "enabled": true,
      "endpoint": "http://otel-collector.example.com:4317",
      "protocol": "grpc"
    }
  }
}
```

Source: <https://turborepo.dev/blog/2-9>

### Experimental structured logs
Version boundary: Added in 2.9.0

`turbo run build --json` streams newline-delimited JSON to the terminal, with `timestamp`, `source`, `level`, and `text` fields per record. `turbo run build --log-file` writes structured logs to `.turbo/logs/<epoch-millis>.json` while keeping normal terminal output. Use `--log-file=./build-log.json` for a custom path, and combine it with `--json` to stream JSON to the terminal as well.

Source: <https://turborepo.dev/blog/2-9>

### Color in task logs
Version boundary: Changed in 2.11.12

`--no-color` and `NO_COLOR` strip color from task output.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.12>

### Structured log destinations
Version boundary: Changed in 2.11.15

Structured log paths must stay within the repository.

Source: <https://github.com/vercel/turborepo/releases>

## Terminal UI

### Persistent terminal UI controls
Version boundary: Changed in 2.4.0

The terminal UI restores the selected task, its pinned state, and task-list visibility on the next run. Use `p` to toggle whether the highlighted task stays selected as task states change, `h` to toggle the task list, `c` to copy mouse-selected logs to the clipboard, `j` and `k` to navigate tasks, `u` and `d` to scroll logs, and `m` to show all keybindings.

Source: <https://turborepo.dev/blog/turbo-2-4>

### Terminal task search
Version boundary: Added in 2.6.0

Press `/` in the terminal UI and enter a query to limit task selection to matching tasks.

Source: <https://turborepo.dev/blog/turbo-2-6>

### Terminal UI with restricted logs
Version boundary: Changed in 2.8.0

The terminal UI can display with `--output-logs=errors-only` or `--output-logs=none`.

Source: <https://turborepo.dev/blog/2-8>

### Mouse-wheel task list scrolling
Version boundary: Changed in 2.10.8

Use the mouse wheel to scroll the task list in the terminal UI.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.8>

### Terminal UI clipboard over SSH
Version boundary: Changed in 2.10.13

Copying a selection from the terminal UI over SSH puts the selection on the local clipboard.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Terminal UI controls
Version boundary: Added in 2.11.0

During a run, toggle between the terminal UI and streamed logs or click a task row to select it. Releasing the mouse after making a text selection copies it to the clipboard.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Interactive task picker
Version boundary: Added in 2.11.16

`turbo run` offers an interactive picker for selecting tasks to run.

Source: <https://github.com/vercel/turborepo/releases>
