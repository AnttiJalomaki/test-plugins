# Developer tools and observability

## Inspect runs and export graphs

### Live dependency graphs and graph export

Run `turbo devtools` to explore the package and task dependency graphs in a browser. Both graphs reload as the repository changes. (2.7.0)

`turbo run build --graph=graph.svg` now renders SVG directly. The `.png`, `.jpg`, `.pdf`, and `.json` graph exports are deprecated. Use `.svg`, `.html`, `.mermaid`, or `.dot` for graph files, or `turbo query` for structured graph data. (2.9.0)

`turbo run build --graph=graph.dot` writes a DOT graph without requiring Graphviz to be installed. (2.6.0)

### Dry runs and cache provenance

JSON dry runs (`turbo run dev --dry=json`) and run summaries (`--summarize`) report each task's `with` dependencies. (2.6.0)

Run summaries surface the cached result's Git commit SHA and dirty-state hash as cache metadata. (2.9.0)

### Profiles and experimental traces

`turbo run build --profile` and `turbo run build --anon-profile` accept omitted filenames. `--profile` also writes a Markdown summary alongside the trace. (2.9.0)

Turborepo 2.11.12 introduces experimental `turbo trace`. Starting in 2.11.13, its graph directory is subject to the `cacheMaxAge` and `cacheMaxSize` limits. [#14992](https://github.com/vercel/turborepo/pull/14992) · [#15051](https://github.com/vercel/turborepo/pull/15051) (2026-11-turbo-release-notes)

### CLI and package-manager diagnostics

In 2.11.11, `turbo info` reports declared package manager versions and whether standard input is a terminal. [#14830](https://github.com/vercel/turborepo/pull/14830) · [#14981](https://github.com/vercel/turborepo/pull/14981) (2026-11-turbo-release-notes)

Package-manager errors now report their source paths, so you can locate the file that triggered an error. [#14296](https://github.com/vercel/turborepo/pull/14296) (2026-09-turbo-release-notes-3)

## Use terminal controls and task logs

### Terminal UI selection, search, and copying

The terminal UI restores the previous task selection, task-list visibility, and pinning across runs. Press `h` to toggle the list, `c` to copy mouse-selected logs to the clipboard, `j` or `k` to select a task, `p` to toggle pinning, `u` or `d` to scroll logs, and `m` to show all shortcuts. (2.4.0)

Press `/` in the terminal UI and type a query to restrict task selection to matching entries. (2.6.0)

Use the mouse wheel to scroll the task list in the terminal UI. (2.10.8)

You can switch between the terminal UI and streamed logs during a run. Click a task row to select it, or drag over log text and release the mouse to copy the selection. [#13203](https://github.com/vercel/turborepo/pull/13203) · [#13206](https://github.com/vercel/turborepo/pull/13206) · [#13208](https://github.com/vercel/turborepo/pull/13208) (2026-09-turbo-release-notes-2)

In `2.10.13-canary.1`, copying a selection in the terminal UI over SSH puts the text on your local clipboard. [#13847](https://github.com/vercel/turborepo/pull/13847) (github-releases)

### Restricted logs and color controls

The terminal UI is shown with either `--output-logs=errors-only` or `--output-logs=none` when the TUI is selected. (2.8.0)

The `errorsOnlyShowHash` future flag controls task-hash display with `--output-logs=errors-only`. (2.8.0)

Starting in 2.11.12, `--no-color` and `NO_COLOR` strip color from task output. [#15039](https://github.com/vercel/turborepo/pull/15039) (2026-11-turbo-release-notes)

### Experimental timestamped and structured logs

Select the experimental timestamped stream UI to include timestamps in streamed task logs. (2.8.0)

```bash
turbo run build --ui=stream-with-experimental-timestamps
```

Use `--json` to stream newline-delimited JSON with `timestamp` in epoch milliseconds, `source`, `level`, and `text` fields. `--log-file` keeps the normal terminal output and writes structured logs to `.turbo/logs/<epoch-millis>.json` by default. Supply a path with `--log-file=./build-log.json`. Both flags can be used together. (2.9.0)

```bash
turbo run build --json --log-file=./build-log.json
```

### Experimental OpenTelemetry metrics

Enable `futureFlags.experimentalObservability` and configure `experimentalObservability.otel` in the root `turbo.json` to send run metrics such as `turbo.run.duration_ms` and `turbo.run.tasks.cached` to an OTLP collector. The `runAttributes` setting controls metric cardinality. (2.9.0)

```json
{
  "futureFlags": { "experimentalObservability": true },
  "experimentalObservability": {
    "otel": { "enabled": true, "endpoint": "http://localhost:4317", "protocol": "grpc" }
  }
}
```

## Integrate editors and environment linting

### ESLint Flat Config

`eslint-config-turbo` and `eslint-plugin-turbo` support ESLint 9 Flat Config and remain compatible with ESLint 8. Spread the flat shareable config into the exported array, or register the plugin directly in `eslint.config.mjs`. (2.4.0)

```js
import turbo from "eslint-plugin-turbo";

export default [
  {
    plugins: { turbo },
    rules: { "turbo/no-undeclared-env-vars": "error" },
  },
];
```

### Biome environment checks

Biome 2.3.10 detects the Turborepo domain from repository dependencies. Enable the nursery rule in `biome.json` to catch environment variables missing from the Turborepo configuration. (2.7.0)

```json
{
  "linter": {
    "rules": {
      "nursery": {
        "noUndeclaredEnvVars": "error"
      }
    }
  }
}
```

### JSONC task references

The Turborepo language server resolves task references in JSONC configuration. [#14298](https://github.com/vercel/turborepo/pull/14298) (2026-09-turbo-release-notes-3)

## Scaffold and run generators

### Scaffolding and downloads

Use `npx create-turbo@latest --no-git` to scaffold a repository without initializing Git. (2.6.0)

In 2.11.11, downloads of examples and repositories honor `NO_PROXY`. [#14990](https://github.com/vercel/turborepo/pull/14990) (2026-11-turbo-release-notes)

### Concurrent generators, pnpm, and exit status

Concurrent `turbo gen` invocations use separate configuration bundles, so overlapping runs can load their generator configurations independently. (2.10.11)

Turborepo 2.11.1 allows esbuild to build when running generators with pnpm. [#14103](https://github.com/vercel/turborepo/pull/14103) (2026-09-turbo-release-notes-2)

In 2.11.11, `turbo gen` propagates its child process's exit status, so scripts can use it to detect generator failures. [#14985](https://github.com/vercel/turborepo/pull/14985) (2026-11-turbo-release-notes)

## Read documentation and agent guidance

### Markdown, search, and bundled documentation

Request `Accept: text/markdown` or append `.md` to a page path, such as `/docs.md`, to retrieve Markdown. The documentation index is at `https://turborepo.dev/sitemap.md`. (2.8.0)

```bash
curl -sL -H 'Accept: text/markdown' https://turborepo.dev/repo/docs
```

Pass a search query to `turbo docs` to print matching documentation pages in the terminal. (2.8.0)

```bash
turbo docs "package configurations"
```

The `turbo` npm package ships documentation for its version, so the docs are available locally after installation. [#14108](https://github.com/vercel/turborepo/pull/14108) (2026-09-turbo-release-notes-3)

The Turborepo docs expose WebMCP tools to compatible clients. [#14828](https://github.com/vercel/turborepo/pull/14828) (2026-10-turbo-release-notes)

### Agent skills and built-in guidance

Install the Turborepo skill to give a coding agent guidance on configuring and working in a Turborepo repository. (2.8.0)

```bash
npx skills add vercel/turborepo
```

Turborepo provides agent guidance matched to the Turborepo release in use. [#14250](https://github.com/vercel/turborepo/pull/14250) (2026-09-turbo-release-notes-3)

Built-in agent guidance is disabled by default starting in 2.11.8. [#14490](https://github.com/vercel/turborepo/pull/14490) (2026-10-turbo-release-notes)

Turborepo 2.11.12 adds the `turborepo@add` skill. [#15014](https://github.com/vercel/turborepo/pull/15014) (2026-11-turbo-release-notes)
