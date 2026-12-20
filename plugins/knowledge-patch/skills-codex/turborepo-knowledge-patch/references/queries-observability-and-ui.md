# Queries, Observability, and Terminal UI

## Stable repository queries and schema discovery

### Stable repository queries

(2.9.0) `turbo query` is now stable. Run `turbo query` by itself to open GraphiQL, or use `turbo query --file=my-query.gql` to run a saved query against the package and task graphs.

### GraphQL schema

(2.5.0) Run `turbo query --schema` to print the GraphQL schema for repository queries.

### External dependencies in repository queries

(2.8.0) The repository query API can return external package dependencies.

## Affected queries and package details

### Querying affected tasks and packages

(2.9.0) `turbo query affected` emits JSON for CI and replaces the deprecated `turbo-ignore`. By default it returns affected tasks. Use `--tasks` to select task names or `--packages` to return affected packages. The GraphQL API also exposes `affectedTasks` for task-level change detection.

```bash
turbo query affected --tasks build
turbo query affected --packages
```

### Querying package details

(2.9.0) `turbo query ls` lists packages and accepts `--affected` or a `--filter` selector. Pass a package name, as in `turbo query ls web`, to inspect its dependencies and tasks. Use `--output=json` for scripts.

```bash
turbo query ls --filter='./apps/*' --output=json
```

### Virtual tasks in affected queries

(2.10.12) The task results from `turbo query affected` now include affected virtual tasks.

### Query support for single-package repositories and native tasks

(2026-10-turbo-release-notes) `turbo query` detects single-package mode automatically and reports task metadata for non-script entrypoints. Affected and filtered listings also populate their task graphs. [#14351](https://github.com/vercel/turborepo/pull/14351) · [#14350](https://github.com/vercel/turborepo/pull/14350) · [#14366](https://github.com/vercel/turborepo/pull/14366)

## Query plans, CI settings, task hashes, and version payloads

### Task planning in queries

(2026-09-turbo-release-notes-2) `turbo query` exposes a compact task plan. [#14068](https://github.com/vercel/turborepo/pull/14068)

### Resolved CI settings in queries

(2026-09-turbo-release-notes-2) `turbo query` exposes each task's resolved `experimentalCI` configuration. [#13264](https://github.com/vercel/turborepo/pull/13264)

### Task hashes and logs in queries

(2026-11-turbo-release-notes) In 2.11.11, task results from `turbo query` expose each task's hash and log file. [#14995](https://github.com/vercel/turborepo/pull/14995) · [#14996](https://github.com/vercel/turborepo/pull/14996)

### Query version in JSON

(2026-09-turbo-release-notes-2) Starting in 2.11.4, scripts that parsed the version banner can read the version directly from the `turbo query` JSON payload. [#14229](https://github.com/vercel/turborepo/pull/14229)

## Package and native task listings

### Package paths

(2.5.0) `turbo ls` now includes package paths in its output.

### Dependents in package listings

(2.6.0) `turbo ls --output=json` includes package dependents.

### Experimental `ls --output`

(2.10.10) The experimental label in `ls` help now applies only to the `--output` flag.

### Native task listings

(2026-09-turbo-release-notes-1) Task listings now include native tasks, such as Cargo and uv tasks. [#13889](https://github.com/vercel/turborepo/pull/13889)

## Graph exploration and export

### Devtools

(2.7.0) Run `turbo devtools` to explore the package and task dependency graphs in a browser. Both graphs reload as the repository changes.

### DOT graph export

(2.6.0) `turbo run build --graph=graph.dot` writes a DOT graph without requiring Graphviz to be installed.

### Graph export formats

(2.9.0) `turbo run build --graph=graph.svg` now renders SVG directly. The `.png`, `.jpg`, `.pdf`, and `.json` graph exports are deprecated. Use `.svg`, `.html`, `.mermaid`, or `.dot` for graph files, or `turbo query` for structured graph data.

## Experimental metrics and structured logs

### Experimental OpenTelemetry metrics

(2.9.0) Enable `futureFlags.experimentalObservability` and configure `experimentalObservability.otel` in the root `turbo.json` to send run metrics such as `turbo.run.duration_ms` and `turbo.run.tasks.cached` to an OTLP collector. The `runAttributes` setting controls metric cardinality.

```json
{
  "futureFlags": { "experimentalObservability": true },
  "experimentalObservability": {
    "otel": { "enabled": true, "endpoint": "http://localhost:4317", "protocol": "grpc" }
  }
}
```

### Experimental structured logs

(2.9.0) Use `--json` to stream newline-delimited JSON with `timestamp` in epoch milliseconds, `source`, `level`, and `text` fields. `--log-file` keeps the normal terminal output and writes structured logs to `.turbo/logs/<epoch-millis>.json` by default. Supply a path with `--log-file=./build-log.json`. Both flags can be used together.

```bash
turbo run build --json --log-file=./build-log.json
```

## Profiling, experimental tracing, and run summaries

### Optional profile filenames

(2.9.0) `turbo run build --profile` and `turbo run build --anon-profile` accept omitted filenames. `--profile` also writes a Markdown summary alongside the trace.

### Experimental trace command

(2026-11-turbo-release-notes) Turborepo 2.11.12 introduces experimental `turbo trace`. Starting in 2.11.13, its graph directory is subject to the `cacheMaxAge` and `cacheMaxSize` limits. [#14992](https://github.com/vercel/turborepo/pull/14992) · [#15051](https://github.com/vercel/turborepo/pull/15051)

### Sidecars in run inspection

(2.6.0) JSON dry runs (`turbo run dev --dry=json`) and run summaries (`--summarize`) report each task's `with` dependencies.

### Cache provenance in run summaries

(2.9.0) Run summaries surface the cached result's Git commit SHA and dirty-state hash as cache metadata.

## Terminal selection, search, scrolling, and copying

### Persistent terminal UI controls

(2.4.0) The terminal UI restores the previous task selection, task-list visibility, and pinning across runs. Press `h` to toggle the list, `c` to copy mouse-selected logs to the clipboard, `j` or `k` to select a task, `p` to toggle pinning, `u` or `d` to scroll logs, and `m` to show all shortcuts.

### Terminal task search

(2.6.0) Press `/` in the terminal UI and type a query to restrict task selection to matching entries.

### Mouse-wheel task list scrolling

(2.10.8) Use the mouse wheel to scroll the task list in the terminal UI.

### Terminal UI controls

(2026-09-turbo-release-notes-2) You can switch between the terminal UI and streamed logs during a run. Click a task row to select it, or drag over log text and release the mouse to copy the selection. [#13203](https://github.com/vercel/turborepo/pull/13203) · [#13206](https://github.com/vercel/turborepo/pull/13206) · [#13208](https://github.com/vercel/turborepo/pull/13208)

### Clipboard copying over SSH

(github-releases) In `2.10.13-canary.1`, copying a selection in the terminal UI over SSH puts the text on your local clipboard. [#13847](https://github.com/vercel/turborepo/pull/13847)

## Log display and color

### Timestamped task logs

(2.8.0) Select the experimental timestamped stream UI to include timestamps in streamed task logs.

```bash
turbo run build --ui=stream-with-experimental-timestamps
```

### Hash output for errors-only logs

(2.8.0) The `errorsOnlyShowHash` future flag controls task-hash display with `--output-logs=errors-only`.

### Terminal UI with restricted logs

(2.8.0) The terminal UI is shown with either `--output-logs=errors-only` or `--output-logs=none` when the TUI is selected.

### Color in task logs

(2026-11-turbo-release-notes) Starting in 2.11.12, `--no-color` and `NO_COLOR` strip color from task output. [#15039](https://github.com/vercel/turborepo/pull/15039)

## CLI diagnostics and scan deprecation

### CLI diagnostics

(2026-11-turbo-release-notes) In 2.11.11, `turbo info` reports declared package manager versions and whether standard input is a terminal. [#14830](https://github.com/vercel/turborepo/pull/14830) · [#14981](https://github.com/vercel/turborepo/pull/14981)

### Deprecated scan command

(2.9.0) `turbo scan` now emits a deprecation warning.
