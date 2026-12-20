# Testing and Assertions

## Running tests, discovery, and isolation

### Programmatic test runner options
Version boundary: Added in 23.0.0

With `run` imported from `node:test`, `run({ cwd: process.cwd(), argv: ['--fixture=small'], coverage: true })` sets the working directory, passes an argument to the test files, and enables coverage. The returned stream emits `test:summary` for end-of-run reporting.

Source: <https://nodejs.org/en/blog/release/v23.0.0#2024-10-16-version-2300-current-rafaelgss>

### Stable test isolation
Version boundary: Changed in 23.6.0

Test isolation in the built-in test runner is now stable.

Source: <https://nodejs.org/en/blog/release/v23.6.0#commits>

### TypeScript test discovery
Version boundary: Changed in 23.10.0

The built-in test runner changed the default glob it uses to discover TypeScript tests when no test files are specified.

Source: <https://nodejs.org/en/blog/release/v23.10.0#other-notable-changes>

### Automatic subtest completion
Version boundary: Changed in 24.0.0

The test runner waits for a parent's subtests to finish automatically. In this release, `test()` and `t.test()` no longer return completion promises.

Source: <https://nodejs.org/en/blog/release/v24.0.0#test-runner-enhancements>, <https://nodejs.org/en/blog/release/v24.0.0#semver-major-commits>

### Global test setup and teardown
Version boundary: Added in 24.0.0

The test runner supports an experimental setup module with hooks that run before and after the entire test run. Run `node --test --test-global-setup=./setup.mjs` with the following exports in `setup.mjs`.

```js
export function globalSetup() {
  console.log('Preparing test fixtures')
}

export function globalTeardown() {
  console.log('Cleaning up test fixtures')
}
```

Source: <https://nodejs.org/en/blog/release/v24.0.0#semver-minor-commits>

### Per-test timeouts
Version boundary: Changed in 24.0.0

The test runner applies `--test-timeout` per test.

Source: <https://nodejs.org/en/blog/release/v24.0.0#semver-patch-commits>

### Default TypeScript test discovery
Version boundary: Changed in 24.1.0

When no test paths are given, the test runner uses the default TypeScript discovery glob from before the change in 23.10.0.

Source: <https://nodejs.org/en/blog/release/v24.1.0#notable-changes>

### Test preloads without process isolation
Version boundary: Changed in 24.1.0

With `--test-isolation=none`, the test runner follows the same preloading behavior for `--require` and `--import`.

Source: <https://nodejs.org/en/blog/release/v24.1.0#commits>

### Test completion promises restored
Version boundary: Changed in 24.3.0

In `node:test`, both `test()` and `t.test()` return completion promises again, so callers can await either call.

Source: <https://nodejs.org/en/blog/release/v24.3.0#notable-changes>

### Timeouts in programmatic test runs
Version boundary: Changed in 24.4.0

The programmatic `run({ timeout })` call from `node:test` now passes its timeout through to child test processes when process isolation is enabled.

Source: <https://nodejs.org/en/blog/release/v24.4.0#commits>

### Rerunning failed tests
Version boundary: Added in 24.7.0

The built-in test runner can rerun only the tests that failed in the previous run.

Source: <https://nodejs.org/en/blog/release/v24.7.0#commits>

### Expected failures in the test runner
Version boundary: Added in 25.5.0

`node:test` supports marking an individual test case as expected to fail.

Source: <https://nodejs.org/en/blog/release/v25.5.0#other-notable-changes>

### Environment variables in programmatic test runs
Version boundary: Added in 24.14.0

Pass an `env` object to `run()` from `node:test` to set environment variables for the child processes that run test files.

```js
import { run } from 'node:test';

run({ env: { TEST_MODE: 'integration' } });
```

Source: nodejs-24.14.0-changelog-v24.md

### Reporting rerun test failures
Version boundary: Changed in 24.18.0

Failures on retry are now reported when using `--test-rerun-failures`. The spec reporter also shows which attempt a result was replayed from.

Source: <https://nodejs.org/en/blog/release/v24.18.0>

### Test watch working directory without isolation
Version boundary: Changed in 26.4.0

The test runner's watch mode now honors the configured working directory when isolation is `none`.

Source: <https://nodejs.org/en/blog/release/v26.4.0>

### Test tags and filtering
Version boundary: Added in 24.19.0

The test runner accepts a `tags` option and can filter which tests run by tag name.

Source: <https://raw.githubusercontent.com/nodejs/node/v24.19.0/doc/changelogs/CHANGELOG_V24.md>

### Test name and function in the options object
Version boundary: unversioned, documented as of 2026-08-05

`TestOptions` in `node:test` documents `name` and `fn` as part of the API.

```js
import { test } from 'node:test'

test({ name: 'options form', fn() {} })
```

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

### Boolean expressions in test tag filters
Version boundary: Changed in 26.8.0

Test tag filters support Boolean expressions. The test runner applies tag filtering to tests and exempts test file wrappers.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### Accessing the active test context
Version boundary: Added in 24.19.0

`getTestContext()` in `node:test` gives helpers access to the active test context without requiring callers to pass the test callback’s context argument.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Test order randomization
Version boundary: Added in 24.16.0

The built-in test runner can randomize test order to expose dependencies on state left by earlier tests.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Concurrent test worker IDs
Version boundary: Added in 24.15.0

The test runner exposes a worker ID during concurrent execution. Tests can use it to assign separate resources to each worker.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Cleanup hooks after a runtime test skip
Version boundary: Changed in 24.15.0

The test runner runs `afterEach` when a test skips itself during execution.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Inherited test TODO status
Version boundary: Changed in 24.8.0

The built-in test runner now propagates a parent test's `todo` status to its subtests.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Directory discovery with `--test`
Version boundary: Changed in 26.8.0

`node --test` again searches directories for matching test files.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V26.md>

### Test suite status and diagnostics
Version boundary: Added in 26.1.0

`SuiteContext` exposes `passed`, `attempt`, and `diagnostic()`. The retry attempt number is zero-based.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V26.md>

## Reporters, events, and coverage

### Default test reporter in redirected output
Version boundary: Changed in 23.0.0

The test runner defaults to `spec` even when stdout is redirected. Use `node --test --test-reporter=tap` for consumers that expect TAP.

Source: <https://nodejs.org/en/blog/release/v23.0.0#semver-major-commits>

### Coverage include and exclude globs
Version boundary: Changed in 23.0.0

The test runner accepts glob patterns for coverage includes and excludes.

```sh
node --test --experimental-test-coverage --test-coverage-include='src/**/*.js' --test-coverage-exclude='src/**/fixtures/**'
```

Source: <https://nodejs.org/en/blog/release/v23.0.0#other-notable-changes>

### Source maps for test coverage
Version boundary: Changed in 23.1.0

The test runner requires `--enable-source-maps` to apply source maps to coverage results.

Source: nodejs-23.1.0-changelog-v23.md

### Coverage excludes test files by default
Version boundary: Changed in 23.5.0

The built-in test runner excludes test files from coverage by default.

Source: nodejs-23.5.0-changelog-v23.md

### JUnit test file attributes
Version boundary: Added in 25.0.0

The test runner's `junit` reporter supports a `file` attribute in its XML output.

Source: <https://nodejs.org/en/blog/release/v25.0.0#semver-patch-commits>

### JUnit test suite timestamps
Version boundary: Added in 26.5.0

The test runner’s JUnit reporter includes test suite timestamps in its XML output.

Source: <https://nodejs.org/en/blog/release/v26.5.0>

### Parent IDs in test events
Version boundary: Added in 24.19.0

Test runner events that have a `testId` now carry a `parentId` field for relating tests to their parents.

Source: <https://raw.githubusercontent.com/nodejs/node/v24.19.0/doc/changelogs/CHANGELOG_V24.md>

### TypeScript coverage after type stripping
Version boundary: Changed in 24.19.0

The test runner excludes lines erased by TypeScript type stripping from coverage.

Source: <https://raw.githubusercontent.com/nodejs/node/v24.19.0/doc/changelogs/CHANGELOG_V24.md>

### Test context logging
Version boundary: Added in 26.6.0

Use `context.log()` within a test to emit a `test:log` event for test reporters.

```js
import { test } from 'node:test';

test('setup', (context) => {
  context.log('Setup complete');
});
```

Source: <https://nodejs.org/en/blog/release/v26.6.0>

### Entry files in test events
Version boundary: Added in 26.6.0

`TestStream` events can include `entryFile` to identify the test entry file associated with the event.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

### Test coverage for files the tests never load
Version boundary: Added in 26.7.0

Use `--test-coverage-include-all` to include source files the tests never load in the coverage report.

```console
node --test --experimental-test-coverage --test-coverage-include-all
```

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

### Coverage in the dot test reporter
Version boundary: Changed in 26.8.0

The `dot` test reporter now prints coverage and diagnostic information.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### Unordered test events in process isolation
Version boundary: Changed in 24.18.0

In process isolation mode, the test runner no longer buffers unordered events, so reporters can receive them as they arrive.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Test hierarchy in JUnit reports
Version boundary: Changed in 26.8.0

The JUnit test reporter reflects the test hierarchy in the XML `classname` attribute.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V26.md>

### Dotfiles in coverage exclusions
Version boundary: Changed in 26.8.0

The test runner’s default coverage exclusion patterns now match dotfiles.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V26.md>

## Mocking and snapshots

### Stable test runner mock timers
Version boundary: Changed in 23.1.0

The test runner’s `MockTimers` API is stable. It can mock `Date` and timers including `setTimeout`, `setInterval`, and `setImmediate` across the globals, `node:timers`, and `node:timers/promises`.

```js
import { mock } from 'node:test';
mock.timers.enable({ apis: ['Date'], now: new Date('1970-01-01') });
```

Source: nodejs-23.1.0-changelog-v23.md

### Mock timers support `scheduler.wait()`
Version boundary: Added in 23.1.0

The test runner’s mock timers can now control `scheduler.wait()` from `node:timers/promises`.

Source: nodejs-23.1.0-changelog-v23.md

### Repeated Date mocking
Version boundary: Changed in 23.3.0

The test runner throws if you try to mock `Date` while it is already mocked.

Source: <https://nodejs.org/en/blog/release/v23.3.0#commits>

### Stable test runner snapshots
Version boundary: Changed in 23.4.0

Snapshot testing in `node:test` is stable.

Source: nodejs-23.4.0-changelog-v23.md

### File snapshots in the test runner
Version boundary: Added in 23.7.0

Inside a `node:test` test, `t.assert.fileSnapshot('ready\n', './ready.txt')` compares the value with the snapshot in the specified file.

Source: <https://nodejs.org/en/blog/release/v23.7.0#notable-changes>

### Special characters in snapshot keys
Version boundary: Changed in 23.9.0

The `node:test` runner now allows special characters in snapshot keys.

Source: <https://nodejs.org/en/blog/release/v23.9.0#commits>

### Object property mocking
Version boundary: Added in 24.3.0

The test runner can replace the value of an object property for a test.

```js
import assert from 'node:assert/strict'
import { test } from 'node:test'

test('overrides a setting', (t) => {
  const settings = { retries: 3 }
  t.mock.property(settings, 'retries', 0)
  assert.equal(settings.retries, 0)
})
```

Source: <https://nodejs.org/en/blog/release/v24.3.0#notable-changes>

### Module mock exports
Version boundary: Changed in 25.9.0

Pass one `exports` object to `mock.module()` in place of `defaultExport` and `namedExports`. Its `default` property supplies the default export, and its other own enumerable properties supply named exports.

```js
// Inside a test with module mocking enabled
t.mock.module('node:fs', {
  exports: { readFileSync: () => 'fixture' },
});
```

Run `npx codemod @nodejs/mock-module-exports` to migrate existing tests.

Source: <https://nodejs.org/en/blog/release/v25.9.0#test-runner-module-mocking-improvements>

### Mock timers for abort deadlines
Version boundary: Added in 24.16.0

The test runner's mock timers support `AbortSignal.timeout()`, so advancing mocked time can trigger an abort deadline.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

## Assertions

### Deep equality for URLs
Version boundary: Changed in 23.1.0

`assert.deepEqual()` can now fail for two `URL` objects with different URL values.

Source: nodejs-23.1.0-changelog-v23.md

### Error cause in deep assertions
Version boundary: Changed in 23.3.0

When comparing errors, deep assertions distinguish a missing `cause` property from one explicitly set to `undefined`.

Source: <https://nodejs.org/en/blog/release/v23.3.0#commits>

### Experimental partial deep assertions
Version boundary: Added in 23.4.0

The experimental `assert.partialDeepStrictEqual(actual, expected)` checks for the expected structure while allowing extra properties in `actual`, including in nested objects. An expected array can match part of the actual array.

```js
import assert from 'node:assert';

assert.partialDeepStrictEqual({ ids: [1, 2, 3, 4], extra: true }, { ids: [2, 3] });
```

Source: nodejs-23.4.0-changelog-v23.md

### Stable test runner assertion plans
Version boundary: Changed in 23.4.0

`TestContext.plan()` in `node:test` is stable.

Source: nodejs-23.4.0-changelog-v23.md

### Partial assertions for maps and array buffers
Version boundary: Changed in 23.5.0

The experimental `assert.partialDeepStrictEqual()` supports partial `Map` comparisons and can compare `ArrayBuffer` instances.

Source: nodejs-23.5.0-changelog-v23.md

### Signed zero in partial strict assertions
Version boundary: Changed in 23.6.0

`assert.partialDeepStrictEqual([0], [-0])` now throws because the two zero values have different signs.

Source: <https://nodejs.org/en/blog/release/v23.6.0#commits>

### Poll assertions in the test runner
Version boundary: Added in 23.7.0

Use `await t.waitFor(() => t.assert.ok(isReady()))` inside a `node:test` test to retry an assertion until it succeeds or times out.

Source: <https://nodejs.org/en/blog/release/v23.7.0#notable-changes>

### Custom test runner assertions
Version boundary: Added in 23.7.0

Register a named assertion with `assert.register()` from `node:test` to call it through `t.assert` in a test.

```js
import { strictEqual } from 'node:assert/strict';
import { assert, test } from 'node:test';

assert.register('isEven', (n) => strictEqual(n % 2, 0));
test('even number', (t) => t.assert.isEven(4));
```

Source: <https://nodejs.org/en/blog/release/v23.7.0#notable-changes>

### Partial assertions for URLs and files
Version boundary: Changed in 23.7.0

The experimental `assert.partialDeepStrictEqual()` supports comparisons involving `URL` and `File` values.

Source: <https://nodejs.org/en/blog/release/v23.7.0#commits>

### Partial assertions for errors
Version boundary: Changed in 23.11.0

The experimental `assert.partialDeepStrictEqual()` now supports partial comparisons of `Error` objects.

Source: <https://nodejs.org/en/blog/release/v23.11.0#notable-changes>

### Assertion diffs through `node:util`
Version boundary: Added in 23.11.0

`util.diff()` exposes the comparison used to generate assertion error diffs.

```js
import { diff } from 'node:util';

console.log(diff(['ready', 'done'], ['ready', 'failed']));
```

Source: <https://nodejs.org/en/blog/release/v23.11.0#notable-changes>

### Deep strict comparison options
Version boundary: Changed in 24.9.0

`util.isDeepStrictEqual()` accepts a third argument to configure the comparison.

Source: <https://nodejs.org/en/blog/release/v24.9.0#commits>

### Deep comparisons of promises and invalid dates
Version boundary: Changed in 25.0.0

Deep equality checks in `node:assert` and `util.isDeepStrictEqual()` compare promises by identity and treat two invalid `Date` objects as equal.

Source: <https://nodejs.org/en/blog/release/v25.0.0#semver-major-commits>

### `assert.CallTracker`
Version boundary: Removed in 25.0.0

The assertion module's `CallTracker` class reached end of life.

Source: <https://nodejs.org/en/blog/release/v25.0.0#deprecations-and-removals>

### Formatted assertion messages
Version boundary: Added in 26.0.0

Assertion failures support printf-style messages, as in `assert.ok(false, 'Unexpected status %d', 503)`.

Source: <https://nodejs.org/en/blog/release/v26.0.0#semver-major-commits>

### Source maps in assertion messages
Version boundary: Added in 24.9.0

When source maps are enabled, `assert()` can show the original expression in a generated assertion message.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>
