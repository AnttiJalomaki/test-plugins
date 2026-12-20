# Queries, Observability, and Terminal UI

## Affected detection and filters

### Renamed paths in affected detection
Version boundary: Changed in 2.4.0

Affected detection treats both the old and new paths of a renamed file as changed.

Source: <https://turborepo.dev/blog/turbo-2-4>

### Tasks omitted by filters
Version boundary: Changed in 2.5.0

When a filter omits a requested task, the run skips that task without raising an error for the omission.

Source: <https://turborepo.dev/blog/turbo-2-5>

### Directory filters
Version boundary: Changed in 2.8.0

Turborepo applies an explicit directory filter without injecting a package name.

Source: <https://turborepo.dev/blog/2-8>

### Task-level change detection and filtering
Version boundary: Added in 2.9.0

Enable these flags independently under `futureFlags` in `turbo.json`.

- `affectedUsingTaskInputs` makes `--affected` select at task granularity using `inputs` globs.
- `watchUsingTaskInputs` makes `turbo watch` rerun only tasks whose `inputs` match changed files.
- `filterUsingTasks` makes `--filter` use task `inputs` globs for Git-range filters and traverse the task graph for `...` selectors.

Source: <https://turborepo.dev/blog/2-9>

### Root package changes in affected runs
Version boundary: Changed in 2.9.0

A change to the root `package.json` no longer automatically marks the entire repository affected under `--affected`.

Source: <https://turborepo.dev/blog/2-9>

### Combining affected and filtered scopes
Version boundary: Changed in 2.10.0

`--affected` and `--filter` can be used together to intersect the two scopes. For example, `turbo run build --affected --filter=web` selects `web` only if affected, and `turbo query ls --affected --filter=web` applies the same intersection to package listings.

Source: <https://turborepo.dev/blog/2-10>

### Two-dot Git ranges in filters
Version boundary: Added in 2.10.0

Filter selectors accept a two-dot Git range, as in `turbo run build --filter='[main..HEAD]'`.

Source: <https://turborepo.dev/blog/2-10>

### Just-in-time inputs in affected detection
Version boundary: Changed in 2.10.6

Task-level affected detection checks changed files against the globs in just-in-time input objects.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.6>

### Affected detection across toolchains
Version boundary: Added in 2.10.10

Repository-level affected detection can account for changes across toolchains in the same repository.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.10>

### Remote base refs in GitHub Actions
Version boundary: Added in 2.10.8

In GitHub Actions, Turborepo can resolve remote base refs when the corresponding future flag is enabled.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.8>

### Invalid globs in affected task detection
Version boundary: Changed in 2.10.12

Affected task detection identifies the invalid glob in its diagnostic.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.12>

### Affected detection for uv lockfile changes
Version boundary: Changed in 2.10.13

Affected detection can mark individual workspace members when `uv.lock` changes.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Packages sharing a directory
Version boundary: Changed in 2.11.0

When multiple packages share the current directory, Turborepo infers all of them. Affected detection can attribute changes to every package that owns the changed path, and task logs stay separate for each package.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Static affected-package discovery
Version boundary: Added in 2.11.0

Static repository discovery can produce affected-package candidates. Turborepo can infer which Cargo and uv packages are affected from their static package inputs.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Root dependency changes in affected detection
Version boundary: Changed in 2.11.3

Affected detection treats changes to the root package's internal dependencies as global changes.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.3>

### Negated global dependencies in affected detection
Version boundary: Changed in 2.11.4

Affected detection honors negated globs in `globalDependencies` when deciding whether a changed file affects the entire repository.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.4>

### Directory glob validation in filters
Version boundary: Changed in 2.11.5

Turborepo validates the base path of a directory glob in a scope selector passed to `--filter`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.5>

### Cargo lockfile changes in affected detection
Version boundary: Changed in 2.11.9

Affected detection attributes `Cargo.lock` changes to the crates whose dependencies changed.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

### Task-level affected inputs
Version boundary: Changed in 2.11.10

Task-level affected detection matches changes to package configuration files and directory inputs.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.10>

### Lockfile changes in affected detection
Version boundary: Changed in 2.11.11

Lockfile comparisons honor the selected head ref, and Turborepo scopes `patchedDependencies` changes in pnpm v9 lockfiles to consuming packages and pnpm `overrides` changes to affected packages. In 2.11.12, task-level affected detection narrows task selection for lockfile changes.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>, <https://github.com/vercel/turborepo/releases/tag/v2.11.12>

### Global inputs in affected runs
Version boundary: Changed in 2.11.12

Affected detection checks `globalDependencies` before mapping changes to packages or lockfiles. A change to the root `.gitattributes` selects all tasks in affected runs.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.12>

### Exclude-self location filters
Version boundary: Changed in 2.11.12

Location filters preserve exclude-self behavior when the location is unbraced.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.12>

## Repository queries and listings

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

### Sidecars in run inspection
Version boundary: Changed in 2.6.0

Dry-run output and run summaries include the task's `with` field.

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

### Cache provenance in run summaries
Version boundary: Added in 2.9.0

Run summaries can surface the Git SHA and dirty hash recorded in cache metadata.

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

## Graphs and diagnostics

### DOT graph export
Version boundary: Changed in 2.6.0

Export a DOT graph with `turbo run build --graph=tasks.dot` even on machines without Graphviz.

Source: <https://turborepo.dev/blog/turbo-2-6>

### Devtools
Version boundary: Added in 2.7.0

Run `turbo devtools` to explore the package and task graphs. Both graphs reload as the repository changes.

Source: <https://turborepo.dev/blog/turbo-2-7>

### Profile filenames
Version boundary: Changed in 2.9.0

`--profile` and `--anon-profile` accept an omitted filename, as in `turbo run build --profile`. The `--profile` flag also writes a Markdown report alongside the trace.

Source: <https://turborepo.dev/blog/2-9>

### CLI environment diagnostics
Version boundary: Changed in 2.11.11

`turbo info` reports declared package manager versions and whether standard input is a terminal.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

### Experimental trace command
Version boundary: Added in 2.11.12

Turborepo provides an experimental `turbo trace` command. As of 2.11.13, its graph directory is subject to `cacheMaxAge` and `cacheMaxSize`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.12>, <https://github.com/vercel/turborepo/releases/tag/v2.11.13>

## Logs and telemetry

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
