# Projects and Coverage

## Project discovery, inheritance, and execution

### Project discovery

(projects-and-coverage)

A directory matched by `test.projects` becomes a project even without its own config file. A file entry must start with `vitest.config` or `vite.config`, or match `vitest.<name>.config.*` or `vite.<name>.config.*`, where `<name>` allows letters, digits, underscores, and hyphens.

```ts
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: { projects: ['packages/!(business)', 'packages/business/*'] },
})
```

This selects projects directly under `packages/` and `packages/business/` while skipping `packages/business` itself. To exclude an entry from an ordinary glob, use a negation such as `['packages/*', '!packages/excluded']`.

### Default project names

(projects-and-coverage)

Vitest requires unique project names. Unnamed inline projects receive numeric names, while projects matched by globs use the nearest `package.json` name or fall back to the folder name.

### Inline and nested projects

(2026-09-vitest-release-notes)

Inline projects inherit the root config and share its Vite server by default. Remove redundant `extends: true` from inline projects and check whether project-local plugins duplicate plugins inherited from the root. Projects can also declare their own `test.projects` to group child projects.

### Root configuration scope

(projects-and-coverage)

Keep `test.coverage`, `test.reporters`, and `test.resolveSnapshotPath` in the root config, and use `defineProject()` in project config files to type-check supported options. Even when the root config is outside `test.projects`, Vitest runs its plugin hooks such as `configResolved` and `configureServer` and uses its plugins for global setup and custom coverage providers.

### Project group order

(3.2.0)

Set `test.sequence.groupOrder` in each project to run groups in ascending numeric order. Projects with the same value run together. With no group order configured, all projects run in parallel.

### Project watch settings

(2026-11-vitest-release-notes)

Projects inherit the root `watch` setting.

## Coverage providers and runtime boundaries

### Coverage runtime support

(projects-and-coverage)

The default `v8` provider also needs access to a coverage profiler, which rules out V8-based environments such as Cloudflare Workers. Set `test.coverage.provider` to `'istanbul'` for instrumentation-based coverage in environments that lack V8 profiling.

### Custom coverage providers

(projects-and-coverage)

Set `test.coverage` to `{ provider: 'custom', customProviderModule: './coverage-provider.ts' }` to load a custom provider from a module path or package name. The module must default-export a `CoverageProviderModule` object whose `getProvider()` returns a `CoverageProvider`. Both types are exported by `vitest`.

### Coverage across processes and threads

(2026-09-vitest-release-notes)

The V8 coverage provider now tracks code run in `node:child_process` and `node:worker_threads` contexts. Use distinct `test.coverage.reportsDirectory` paths for concurrent runs, since Vitest now fails if those runs target the same report directory.

## Selecting coverage and setting thresholds

### Changed-file coverage

(4.1.0)

Run `vitest run --coverage.enabled --coverage.changed` to run all tests and limit coverage output to changed files. You can also set `test.coverage.changed: true`.

### Coverage for uncovered external files

(2026-10-vitest-release-notes)

With `test.coverage.allowExternal` enabled, eligible external files can appear in coverage reports even when they have no coverage.

### Per-file coverage thresholds and automatic updates

(2026-09-vitest-release-notes)

`test.coverage.thresholds.perFile` accepts an object for configuring per-file thresholds. A `test.coverage.thresholds.autoUpdate` callback now also receives the previous threshold.

### Coverage ignore regions

(4.1.0)

Use provider-specific `ignore start` and `ignore stop` comments to exclude a block with either V8 or Istanbul. `@preserve` keeps the comments through transforms that strip ordinary comments.

```ts
/* v8 ignore start -- @preserve */
console.log('excluded from coverage')
/* v8 ignore stop -- @preserve */
```

Use `istanbul` in the two comments with the Istanbul provider.

### V8 coverage exclusions

(projects-and-coverage)

Use `/* v8 ignore next */` to exclude a whole syntax node, such as a function, class, ternary, `try`/`catch`, or individual `case` or `default` clause. Place `/* v8 ignore if */` or `/* v8 ignore else */` before the `if` statement to exclude the corresponding branch, or use `/* v8 ignore file */` to exclude the whole file.

```ts
switch (status) {
  case 'ready':
    return 'Ready'
  /* v8 ignore next -- @preserve */
  default:
    return 'Unknown'
}
```

The catch-only form `catch (error) /* v8 ignore next */ { ... }` requires Rolldown-based Vite.

### V8 coverage exclusions by AST node

(2026-11-vitest-release-notes)

The V8 coverage provider accepts `ignoreNode` to exclude selected AST nodes from coverage. In 5.1.1, the option's AST type follows the installed parser. [V8 `ignoreNode`](https://github.com/vitest-dev/vitest/issues/11688)

## Coverage reporters and HTML integration

### Custom coverage reporters

(projects-and-coverage)

Add a package name or an absolute local path to `test.coverage.reporter`. Istanbul loads the implementation, and a `[reporter, options]` entry passes the options to its constructor.

```ts
import { fileURLToPath } from 'node:url'
import { defineConfig } from 'vitest/config'

const reporter = fileURLToPath(new URL('./custom-reporter.cjs', import.meta.url))
export default defineConfig({
  test: { coverage: { reporter: [[reporter, { file: 'summary.txt' }]] } },
})
```

```js
// custom-reporter.cjs
const { ReportBase } = require('istanbul-lib-report')

module.exports = class CustomReporter extends ReportBase {
  constructor({ file }) {
    super()
    this.file = file
  }

  onStart(_root, context) {
    const writer = context.writer.writeFile(this.file)
    writer.println('Coverage report')
    writer.close()
  }
}
```

### Built-in HTML coverage in Vitest UI

(projects-and-coverage)

Vitest UI and the HTML test reporter can display coverage from the built-in `html`, `html-spa`, and `lcov` coverage reporters. `html` is included in the default coverage reporter list.

### Custom coverage HTML directories

(4.1.0)

Set `test.coverage.htmlDir` to the directory containing a custom coverage reporter's HTML output so Vitest can link it from the UI or HTML test report, including deployments under a URL subpath.
