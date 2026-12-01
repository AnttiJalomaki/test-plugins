# CLI and Discovery

## CLI values and path selection

### Required CLI flag values — source batch 30-guide

Jest rejects value-taking flags when their arguments are missing. For example, use `--maxWorkers=50%` or `--selectProjects unit`.

### CLI test-path patterns — source batch 30.0.0

The CLI flag is now `--testPathPatterns` and can be repeated to supply multiple patterns. Jest matches relative CLI patterns against test paths relative to the project root.

```sh
npx jest --testPathPatterns=unit --testPathPatterns=integration
```

### Programmatic watch path filters — source batch 30-guide

Programmatic watch callers that supplied `testPathPattern` now need to pass a `TestPathPatterns` instance.

### Custom test file filters — source batch 30-guide

A module passed to `--filter` must return an object with a `filtered` array of test paths.

```js
module.exports = testPaths => ({
  filtered: testPaths.filter(path => path.endsWith('.unit.test.js')),
});
```

## Test discovery and collection

### Default discovery for module-format test files

Jest 30's default `testMatch` finds test files ending in `.mjs`, `.cjs`, `.mts`, and `.cts` when their names follow the usual test naming conventions, for example `smoke.test.mjs`.

### Single-string testMatch (30.0.5) — source batch 30.0.0

As of 30.0.5, `testMatch` accepts a single glob string, for example `testMatch: '**/*.unit.test.js'`.

### Saving the test list — source batch 30.0.0

Use `--outputFile` with `--listTests` to save the discovered test paths.

```sh
npx jest --listTests --json --outputFile=tests.json
```

### Discovering individual tests — source batch 30.4.0

Use `--collect-tests` to discover and list individual tests without running their bodies.

```sh
npx jest --collect-tests
```

### Expanded test collection results

`--collectTests` expands `test.each` and `describe.each` and reports status counts that account for `--testNamePattern` and focused tests such as `.only` or `fdescribe`. The `wouldRun` flag identifies which collected tests would execute in a real run.

### Rerunning files that failed to load or compile — source batch 30.1-30.3

`jest --onlyFailures` includes test files whose previous run failed during loading or compilation.

## Installed version reporting

### CLI version reporting (30.5.2) — source batch 2026-09-jest-release-notes

`jest --version` now reports the installed Jest release. Earlier builds affected by this bug could report the previous release. [Jest change #16422](https://github.com/jestjs/jest/pull/16422)
