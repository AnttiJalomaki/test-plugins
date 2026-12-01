# Migration and Configuration

## Runtime requirements and imports

### Minimum Node.js and Vite versions (2026-09-vitest-release-notes)

Vitest 5 requires Node.js 22+ and Vite 6.4+.

### Installed Vite resolution (4.1.0)

Vitest supports Vite 8 and reuses the installed `vite` package when possible, keeping Vitest and the project on the same Vite types.

### Runner and assertion imports (2026-09-vitest-release-notes)

Vitest bundles its runner and assertion code into the main package and stops publishing `@vitest/runner`. Use the public exports from `vitest` for direct imports of test and assertion APIs, such as `import { expect, test } from 'vitest'`.

## Config discovery and VM behavior

### Config discovery (2026-09-vitest-release-notes)

Vitest 5 searches for a config in the current root without walking up parent directories. When running from a child package, pass its shared config explicitly, for example `vitest run --config ../vitest.config.ts`.

### CommonJS globals and ESM in VM pools (2026-09-vitest-release-notes)

Set `test.injectCjsGlobals: false` to disable Vitest's CommonJS global injection. VM pools now support `require()` of ES modules.

### CommonJS `this` in VM pools (2026-10-vitest-release-notes)

In VM pools, the top-level `this` of a CommonJS module is bound to `module.exports`.

### `import.meta.hot.data` in tests (2026-10-vitest-release-notes)

The `import.meta.hot` stub now exposes `data`, so Vite code can access that property under test.

### Writable `import.meta.env` (2026-11-vitest-release-notes)

Vitest 5.1.1 allows assignment to `import.meta.env`.

## Server configuration

### Automatic API port selection (2026-11-vitest-release-notes)

Set `test.api` to `{ port: 0 }` to let the OS choose an available port for the API server.

### Default file restrictions with an API token (2026-10-vitest-release-notes)

Vitest 5.0.5 preserves Vite's default `server.fs.deny` patterns when it adds the API token file to the deny list.

## Concurrency and test selection

### Concurrent and sequential execution (2026-09-vitest-release-notes)

Replace the sequential test and suite options with `{ concurrent: false }`. The explicit option also works on a top-level test when `test.sequence.concurrent` is enabled.

```ts
test('writes the shared fixture', { concurrent: false }, writeFixture)
```

### Concurrency limit covers test hooks (4.1.11)

The `maxConcurrency` limit for concurrent tests again covers the full test lifecycle, including per-test setup and teardown hooks.

### Test-name filters and parameterized titles (2026-09-vitest-release-notes; 2026-10-vitest-release-notes)

Vitest joins suite and test names with ` > ` for `-t` matching, as in `vitest run -t 'checkout > pays by card'`. String values substituted into `$` placeholders in `test.each` and `test.for` titles appear without quotes, and placeholder names can contain non-ASCII characters.

Set `taskTitleValueFormatTruncate` to `0` to keep full string values substituted into `$` placeholders in parameterized test titles.

### Static test listing and parser migration (4.1.0; 2026-09-vitest-release-notes)

In 4.1.0, use `vitest list --static-parse` to discover tests by parsing source without executing test modules; runtime-generated test declarations require regular collection.

`vitest list` now parses test files statically by default. Use `vitest list --no-static-parse` to collect tests generated at runtime. The programmatic parser is now `parseSpecifications`, and as of 5.0.1 the list command exits with status 1 if collection fails.

### CLI repeats and project selection (2026-09-vitest-release-notes)

Use `vitest run --repeats=2` to configure repeats for the run. `-p` is shorthand for `--project`, as in `vitest run -p unit`.

## Watching and rerun filters

### Watch triggers for non-imported files (3.2.0)

Use `test.watchTriggerPatterns` to select tests to rerun when a changed file is outside the import graph. The `testsToRun` callback receives the changed file and the regex match.

```ts
export default defineConfig({
  test: {
    watchTriggerPatterns: [{
      pattern: /^src\/templates\/(.*)\.html$/,
      testsToRun: (_file, match) => `api/tests/mailers/${match[1]}.test.ts`,
    }],
  },
})
```

### Project watch settings (2026-11-vitest-release-notes)

Projects inherit the root `watch` setting.

### Changed-test selection and counts (2026-10-vitest-release-notes)

`vitest run --changed` tracks project files and mocks and prints the number of affected tests alongside the total test count. Vitest 5.0.5 also handles quoted filenames in Git's output.

### Setup files and deleted imports with `--changed` (2026-11-vitest-release-notes)

Vitest runs setup files for the tests selected by `--changed`. The filter also selects tests affected by deletion of a file they imported.

### Rerun filters (2026-11-vitest-release-notes)

Use `vitest run --last-failed` to run only tests that failed in the previous run. Use `vitest run --since-last-run` to select tests affected by changes since the previous run.

### Flag restriction for `vitest related` (2026-11-vitest-release-notes)

As of 5.1.2, `vitest related` rejects `--changed`.

### Filter errors fail the run (2026-10-vitest-release-notes)

Vitest fails the run when Git-based change detection or a source-location filter encounters an error.
