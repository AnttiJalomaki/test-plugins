# Developer tools and observability

## Terminal UI and interactive task selection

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

## Local microfrontends

### Local microfrontend proxy
Version boundary: Added in 2.6.0

Put `microfrontends.json` in the parent app and run `turbo dev` to use the proxy at `localhost:3024`. This configuration sends `/docs` and its subpaths to port 3001 and all other requests to port 3000.

```json
{
  "$schema": "https://turborepo.dev/microfrontends/schema.json",
  "applications": {
    "web": { "development": { "local": 3000 } },
    "docs": {
      "development": { "local": 3001 },
      "routing": [{ "paths": ["/docs", "/docs/:path*"] }]
    }
  }
}
```

Source: <https://turborepo.dev/blog/turbo-2-6>

### Microfrontend proxy selection
Version boundary: Added in 2.6.0

Installing `@vercel/microfrontends` in the repository makes Turborepo use that package's proxy for local development.

Source: <https://turborepo.dev/blog/turbo-2-6>

### Root microfrontend configuration
Version boundary: Changed in 2.7.0

Repositories using `@vercel/microfrontends` can place `microfrontends.json` at the repository root.

Source: <https://turborepo.dev/blog/turbo-2-7>

### Local microfrontend routing
Version boundary: Changed in 2.11.6

The local microfrontend proxy matches route patterns with negative lookaheads the same way production does.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.6>

## Graphs, profiling, and tracing

See [Deprecated graph export formats](../SKILL.md#deprecated-graph-export-formats).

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

### Experimental trace command
Version boundary: Added in 2.11.12

Turborepo provides an experimental `turbo trace` command. As of 2.11.13, its graph directory is subject to `cacheMaxAge` and `cacheMaxSize`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.12>, <https://github.com/vercel/turborepo/releases/tag/v2.11.13>

### Import kinds in `turbo trace`
Version boundary: Changed in 2.11.15

`turbo trace` distinguishes static imports, dynamic imports, `require` calls, and type-only imports.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.15>

## Logs, run diagnostics, and metrics

### Sidecars in run inspection
Version boundary: Changed in 2.6.0

Dry-run output and run summaries include the task's `with` field.

Source: <https://turborepo.dev/blog/turbo-2-6>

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

### Cache provenance in run summaries
Version boundary: Added in 2.9.0

Run summaries can surface the Git SHA and dirty hash recorded in cache metadata.

Source: <https://turborepo.dev/blog/2-9>

### Native uv task diagnostics
Version boundary: Changed in 2.10.13

Turborepo reports why uv task caching is disabled or why its uv identity probe failed.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### CLI environment diagnostics
Version boundary: Changed in 2.11.11

`turbo info` reports declared package manager versions and whether standard input is a terminal.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

### Color in task logs
Version boundary: Changed in 2.11.12

`--no-color` and `NO_COLOR` strip color from task output.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.12>

### Structured log destinations
Version boundary: Changed in 2.11.15

Structured log paths must stay within the repository.

Source: <https://github.com/vercel/turborepo/releases>

## Generators and editor tooling

### Concurrent generator runs
Version boundary: Changed in 2.10.11

Concurrent generator runs use separate configuration bundles to avoid interference between runs.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.11>

### pnpm generators and esbuild
Version boundary: Changed in 2.11.1

Generators running under pnpm allow esbuild builds.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.1>

### Task references in JSONC editors
Version boundary: Changed in 2.11.5

The Turborepo language server resolves task references using the JSONC syntax tree, so editor navigation can resolve references in JSONC configuration files.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.5>

### Generator exit status
Version boundary: Changed in 2.11.11

`turbo gen` propagates its child process's exit code.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

## Documentation and agent guidance

### Agent Skill
Version boundary: Added in 2.8.0

Install the Turborepo Agent Skill with `npx skills add vercel/turborepo` to give your coding agent Turborepo and monorepo guidance.

Source: <https://turborepo.dev/blog/2-8>

### Markdown documentation
Version boundary: Added in 2.8.0

Request Markdown with `curl -sL -H 'Accept: text/markdown' https://turborepo.dev/repo/docs` or append `.md` to a documentation route, as in <https://turborepo.dev/docs.md>. Discover pages through the machine-readable sitemap at <https://turborepo.dev/sitemap.md>.

Source: <https://turborepo.dev/blog/2-8>

### Versioned documentation
Version boundary: Added in 2.7.6

Version-specific documentation is hosted on release subdomains. For example, the 2.7.6 docs are at <https://v2-7-6.turborepo.dev/docs>.

Source: <https://turborepo.dev/blog/2-8>

### Documentation search from the CLI
Version boundary: Added in 2.8.0

Run `turbo docs "package configurations"` to print the documentation pages matching that query.

Source: <https://turborepo.dev/blog/2-8>

### Documentation bundled with the npm package
Version boundary: Added in 2.11.5

The `turbo` npm package ships a local copy of the documentation for the installed release.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.5>

### Version-matched agent guidance
Version boundary: Added in 2.11.5

Turborepo provides coding-agent guidance that corresponds to the Turborepo release in use.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.5>

### Agent guidance default
Version boundary: Changed in 2.11.8

Automatic agent guidance is disabled by default.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.8>

### WebMCP for documentation
Version boundary: Added in 2.11.10

The Turborepo documentation site exposes WebMCP to clients that support it.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.10>

### Turborepo add skill
Version boundary: Added in 2.11.12

Turborepo provides an agent skill named `turborepo@add`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.12>
