# Testing and Assertions

Use the version-specific guidance below. Source batch labels identify attribution; titles and prose retain any more specific release scope.

## Contents

- [Assertion migrations and deep comparison](#assertion-migrations-and-deep-comparison)
- [Test execution, discovery, isolation, and retries](#test-execution-discovery-isolation-and-retries)
- [Programmatic runs and coverage](#programmatic-runs-and-coverage)
- [Test context, plans, assertions, and tags](#test-context-plans-assertions-and-tags)
- [Mocks, timers, and snapshots](#mocks-timers-and-snapshots)
- [Reporter output, events, and tracing](#reporter-output-events-and-tracing)

## Assertion migrations and deep comparison

### Assertion APIs at end of life

**Source batch: 25.0.0.**

Use `assert.fail(message)` for explicit failures. The multiple-argument overload and `assert.CallTracker` reached end of life. [assert.fail change](https://github.com/nodejs/node/pull/58532) · [CallTracker change](https://github.com/nodejs/node/pull/58006)

### Deep comparison of weak collections

**Source batch: 23.0.0.**

Deep comparisons in `node:assert` and `util.isDeepStrictEqual()` compare `WeakMap` and `WeakSet` instances by identity. Two distinct weak collections fail the comparison even if they contain the same entries.

### Error causes in deep assertions

**Source batch: 23.3.0.**

`assert.deepStrictEqual()` distinguishes a missing `cause` property from an explicitly undefined cause. For example, `new Error('failed')` and `new Error('failed', { cause: undefined })` now fail the comparison.

### Deep comparison of promises and invalid dates

**Source batch: 25.0.0.**

Deep comparisons match promises by identity. Two invalid `Date` instances now compare equal. [Promise comparison](https://github.com/nodejs/node/pull/59448) · [Date comparison](https://github.com/nodejs/node/pull/57627)

### Deep equality without prototype checks

**Source batch: 24.9.0.**

Pass `true` as the third argument to `util.isDeepStrictEqual()` to skip prototype and constructor comparisons.

```js
import { isDeepStrictEqual } from 'node:util';

class Point { x = 1; }
console.log(isDeepStrictEqual(new Point(), { x: 1 }, true)); // true
```

### Deprecated native error check

**Source batch: 24.2.0.**

`util.types.isNativeError()` is documentation-deprecated in favor of `Error.isError(value)`.

### Partial deep strict assertions

**Source batch: 23.4.0.**

Use the experimental `assert.partialDeepStrictEqual(actual, expected)` to match a subset of nested properties, array elements, or set members. Extra entries in `actual` are allowed.

```js
import assert from 'node:assert/strict';

assert.partialDeepStrictEqual(
  { response: { status: 200, tags: ['cached', 'public'] } },
  { response: { tags: ['public'] } },
);
```

**Source batch: 23.5.0.** Partial assertions for maps and array buffers.

`assert.partialDeepStrictEqual()` accepts maps and array buffers. For maps, the expected entries can be a subset of the actual entries.

**Source batch: 23.6.0.** Signed zero in partial assertions.

`assert.partialDeepStrictEqual([0], [-0])` now throws because the array elements have different signs.

**Source batch: 23.7.0.** Partial assertions for URLs and files.

`assert.partialDeepStrictEqual()` now handles `URL` and `File` values and shows a diff when a partial comparison fails.

**Source batch: 23.11.0.** Partial comparisons of errors.

`assert.partialDeepStrictEqual()` can match an expected `Error` while allowing extra properties on the actual error.

```js
import assert from 'node:assert/strict';

const actual = Object.assign(new Error('Write failed'), { code: 'EIO' });
assert.partialDeepStrictEqual(actual, new Error('Write failed'));
```

### Configurable assertion instances

**Source batch: 24.6.0.**

Construct `Assert` from `node:assert` to configure assertion behavior for one instance. Call methods on the instance to keep its options in effect.

```js
import { Assert } from 'node:assert';

const checks = new Assert({ diff: 'full' });
checks.deepStrictEqual({ ready: true }, { ready: true });
```

### Programmatic assertion diffs

**Source batch: 23.11.0.**

`diff()` from `node:util` exposes the comparison used by assertion errors. Call `diff('port=80', 'port=443')` to get edit tuples for the two strings.

### Source-mapped assertion messages

**Source batch: 24.9.0.**

With source maps enabled, automatically generated assertion messages can show the failed expression from the original source.

### Formatted assertion messages

**Source batch: 26.0.0.**

Pass printf-style substitutions as arguments after the assertion message. [Assertion change](https://github.com/nodejs/node/pull/58849)

```js
import assert from 'node:assert/strict';

assert(false, 'Expected at least %d items', 3);
```

## Test execution, discovery, isolation, and retries

### Test and subtest completion

**Source batch: 24.0.0.**

Parents automatically wait for their subtests to finish. In 24.0.0, `test()` and `t.test()` no longer return completion promises, so an `await t.test(...)` no longer orders subsequent work after that subtest.

**Source batch: 24.3.0.** Test completion promises.

`node:test` restores the completion promises returned by `test()` and `t.test()`. Parent tests automatically wait for their subtests, and `await t.test(...)` lets you run code in the parent after a specific subtest finishes.

### Global test setup and teardown

**Source batch: 24.0.0.**

Run `node --test --test-global-setup=./setup.mjs` to run hooks once across the test run. The module can export `globalSetup` and `globalTeardown`, and either hook can be asynchronous.

```js
// setup.mjs
export function globalSetup() { console.log('Starting test run'); }
export function globalTeardown() { console.log('Finished test run'); }
```

### Per-test CLI timeout

**Source batch: 24.0.0.**

`node --test --test-timeout=5000` applies the 5,000 ms timeout to each test case.

### Stable test isolation controls

**Source batch: 23.6.0.**

Test isolation is stable. To run test files in the same process, use `node --test --test-isolation=none`.

### Test preloads without process isolation

**Source batch: 24.1.0.**

With `--test-isolation=none`, both `--require` and `--import` preload modules before the test files run in the shared process.

```sh
node --test --test-isolation=none --require ./setup.cjs --import ./setup.mjs
```

### Timeouts in isolated test runs

**Source batch: 24.4.0.**

The `timeout` passed to `run()` from `node:test`, as in `run({ timeout: 5000 })`, now reaches isolated test processes.

### V8 options in isolated tests

**Source batch: 25.4.0.**

The test runner forwards V8 options to the child processes it uses for test isolation. [V8 option forwarding](https://github.com/nodejs/node/pull/60999)

### TypeScript test discovery and syntax errors

**Source batch: 23.0.0.** TypeScript test discovery and errors.

Default test discovery includes TypeScript test files with `--experimental-strip-types` enabled. Type stripping reports invalid syntax as `ERR_INVALID_TYPESCRIPT_SYNTAX`, and a build without TypeScript support reports `ERR_NO_TYPESCRIPT` when stripping is requested.

**Source batch: 23.10.0.** TypeScript test discovery.

The default discovery glob for TypeScript tests changed in this release. Pass the file path explicitly to run a TypeScript test independently of discovery, as in `node --test test/example.test.ts`.

**Source batch: 24.1.0.** Restored TypeScript test discovery.

`node --test` restores the default TypeScript discovery patterns used before 23.10.0. With type stripping enabled, it discovers files such as `math.test.ts`, `math.test.cts`, and `math.test.mts` using the regular test naming patterns.

### Test discovery from a directory

**Source batch: 26.8.0.**

`node --test` again searches directories passed as arguments. For example, `node --test test` discovers tests inside the `test` directory. [Directory discovery](https://github.com/nodejs/node/pull/64637)

### Rerunning failed tests

**Source batch: 24.7.0.**

Run `node --test --test-rerun-failures=.test-results.json` twice with the same state file to skip tests recorded as passing on the previous run.

**Source batch: 24.18.0.** Failure reporting on test retries.

`--test-rerun-failures` now reports failures that occur on a retry. The spec reporter also identifies results replayed from an earlier attempt. [Retry failures](https://github.com/nodejs/node/pull/63431) · [Spec reporter](https://github.com/nodejs/node/pull/63429)

### Expected test failures

**Source batch: 25.5.0.**

The `node:test` runner can mark an individual test case as expected to fail while continuing to run it. [Expected failures](https://github.com/nodejs/node/pull/60669)

### Exit status for test suite errors

**Source batch: 25.9.0.**

The test runner sets a nonzero process exit status when a test suite encounters an error. [Test runner exit status](https://github.com/nodejs/node/pull/62282)

### Randomized test execution in 24.16.0

**Source batch: nodejs-24.20.0-changelog-part-002.**

The built-in test runner can randomize test order to expose tests that depend on state left behind by other tests. [Test order randomization](https://github.com/nodejs/node/pull/61747)

### Concurrent test worker IDs in 24.15.0

**Source batch: nodejs-24.20.0-changelog-part-002.**

The test runner exposes a worker ID during concurrent execution. Use it to allocate separate fixture directories or other resources to each worker. [Test worker ID](https://github.com/nodejs/node/pull/61394)

### Watch mode working directory without test isolation

**Source batch: 24.19.0.**

When test isolation is disabled, watch mode now respects the test runner's configured working directory. [Watch working directory](https://github.com/nodejs/node/pull/63690)

## Programmatic runs and coverage

### Programmatic test runs and coverage filtering

**Source batch: 23.0.0.**

`node:test`'s `run()` accepts `cwd`, `execArgv` for Node.js flags, `argv` for test-script arguments, and `coverage: true`. Coverage include and exclude patterns support globs in both the API and the `--test-coverage-include` and `--test-coverage-exclude` flags.

```js
import { run } from 'node:test';
import { lcov } from 'node:test/reporters';

run({ coverage: true, coverageIncludeGlobs: ['src/**/*.js'] })
  .compose(new lcov())
  .pipe(process.stdout);
```

### Environment variables for programmatic test runs

**Source batch: 24.14.0.**

Pass `env` to `node:test`'s `run()` to set the environment for isolated test processes. It defaults to `process.env`. [Test runner option](https://github.com/nodejs/node/pull/61367) · [Default](https://github.com/nodejs/node/pull/61659)

```js
import { run } from 'node:test';

run({ env: { ...process.env, TZ: 'UTC' } });
```

### Source maps for test coverage

**Source batch: 23.1.0.**

The test runner remaps coverage to original source locations only when `--enable-source-maps` is enabled. Pass it alongside `--experimental-test-coverage` for transpiled code with source maps.

```sh
node --enable-source-maps --experimental-test-coverage --test
```

### Test files excluded from coverage

**Source batch: 23.5.0.**

The test runner now excludes test files from coverage reports by default.

### Coverage of type-stripped TypeScript

**Source batch: 24.19.0.**

The built-in test runner excludes lines erased by TypeScript type stripping from coverage calculations. [Type-stripped coverage](https://github.com/nodejs/node/pull/63510)

### Coverage for files the tests never load

**Source batch: 26.7.0.**

Pass `--test-coverage-include-all` to include unexecuted source files in the test runner's coverage report. Pair it with an include glob to scope the report to the source tree. [Include-all coverage](https://github.com/nodejs/node/pull/64830)

```sh
node --test --experimental-test-coverage --test-coverage-include-all --test-coverage-include='src/**/*.js'
```

### Dotfiles in coverage exclusions in 26.8.0

**Source batch: nodejs-26.6.0-changelog-part-001.**

The test runner’s default coverage exclusion patterns now match dotfiles. This can change totals for projects with hidden files that match those patterns. [Coverage exclusion matching](https://github.com/nodejs/node/pull/63401)

## Test context, plans, assertions, and tags

### Stable test plans

**Source batch: 23.4.0.**

The `node:test` API `t.plan()` is stable for declaring the expected number of assertions and subtests.

### Waiting for a test condition

**Source batch: 23.7.0.**

`await t.waitFor(fn)` retries while `fn` throws or rejects and fails if the timeout expires. Use a throwing assertion to express the condition.

```js
import assert from 'node:assert/strict';
import { test } from 'node:test';
test('becomes ready', async (t) => {
  let ready = false;
  setTimeout(() => { ready = true; }, 10);
  await t.waitFor(() => assert.ok(ready), { timeout: 1000 });
});
```

### Custom test assertions

**Source batch: 23.7.0.**

Register a named assertion with `assert.register()` from `node:test` and call it through `t.assert`.

```js
import { strictEqual } from 'node:assert/strict';
import { assert, test } from 'node:test';
assert.register('isEven', (value) => strictEqual(value % 2, 0));
test('even number', (t) => t.assert.isEven(4));
```

### Accessing the active test context

**Source batch: 24.19.0.**

Import `getTestContext()` from `node:test` to access the current test's context from a helper without passing the context through each call. [Test context accessor](https://github.com/nodejs/node/pull/62501)

```js
import { getTestContext, test } from 'node:test';

function reportFixture() {
  getTestContext().diagnostic('fixture ready');
}

test('fixture setup', () => reportFixture());
```

### Test suite context

**Source batch: nodejs-26.6.0-changelog-part-002.**

In 26.1.0, `SuiteContext` exposes `passed`, a zero-based `attempt`, and `diagnostic(message)`. Suite hooks can use these to report the outcome and associate diagnostics with the retry attempt. [Suite context](https://github.com/nodejs/node/pull/62504)

### Test name and function in options

**Source batch: 26.7.0-update-2.**

The `node:test` `TestOptions` API supports `name` and `fn`. Pass both in an options object to define a test without positional name or callback arguments. [TestOptions API](https://github.com/nodejs/node/pull/64946)

```js
import assert from 'node:assert/strict';
import { test } from 'node:test';

test({
  name: 'adds two numbers',
  fn() {
    assert.equal(2 + 2, 4);
  },
});
```

### Test tags and filtering

**Source batch: 24.19.0.** Test tags.

Set `tags` in a `node:test` test's options to label the test. The runner can select tests by tag name. [Test tags and filtering](https://github.com/nodejs/node/pull/63221)

```js
import assert from 'node:assert/strict';
import { test } from 'node:test';

test('URL scheme', { tags: ['smoke'] }, () => {
  assert.equal(new URL('https://example.test').protocol, 'https:');
});
```

**Source batch: 26.8.0.** Boolean test tag filters.

Test tag filters now accept boolean expressions over tags. The filter applies to tests inside a file while leaving the test file wrapper eligible to run. [Filter expressions](https://github.com/nodejs/node/pull/63054) · [Test file wrappers](https://github.com/nodejs/node/pull/65170)

## Mocks, timers, and snapshots

### Module mocks and export migration

**Source batch: 25.9.0.** Module mock exports.

Pass `exports` to `t.mock.module()` in place of `defaultExport` and `namedExports`. The `default` property supplies the default export, and the other own enumerable properties supply named exports. [Module mock change](https://github.com/nodejs/node/pull/61727)

```js
import assert from 'node:assert/strict'
import { test } from 'node:test'

// Run with --experimental-test-module-mocks and an existing settings.mjs.
test('mocks settings', async (t) => {
  t.mock.module('./settings.mjs', {
    exports: { default: { enabled: true }, mode: 'test' }
  })
  const { default: settings, mode } = await import('./settings.mjs')
  assert.equal(settings.enabled, true)
  assert.equal(mode, 'test')
})
```

To migrate existing tests automatically, run `npx codemod @nodejs/mock-module-exports`. [Migration recipe](https://github.com/nodejs/userland-migrations/tree/main/recipes/mock-module-exports)

**Source batch: 24.0.0.** JSON module mocks.

With `--experimental-test-module-mocks`, pass `defaultExport` to `t.mock.module()` and load the mocked JSON with its usual import attribute. This example uses an existing `settings.json` next to the test.

```js
import assert from 'node:assert/strict';
import { test } from 'node:test';

test('loads mocked settings', async (t) => {
  t.mock.module('./settings.json', { defaultExport: { enabled: true } });
  const { default: settings } = await import('./settings.json', { with: { type: 'json' } });
  assert.equal(settings.enabled, true);
});
```

**Source batch: nodejs-26.6.0-changelog-part-001.** Module mocks for conditional exports in 26.8.0.

`t.mock.module()` supports dual packages with conditional exports that resolve to different entry points for `import` and `require`. [Dual-package mocks](https://github.com/nodejs/node/pull/62943)

### Mocking object properties

**Source batch: 24.3.0.**

Use `t.mock.property(object, key, value)` to temporarily replace a property. The test context restores the original when the test ends.

```js
import assert from 'node:assert/strict';
import { test } from 'node:test';

const settings = { retries: 3 };

test('override retries', (t) => {
  t.mock.property(settings, 'retries', 0);
  assert.equal(settings.retries, 0);
});
```

### Mocking scheduler waits

**Source batch: 23.1.0.**

Mocking `setTimeout` with `node:test` now also controls `scheduler.wait()` from `node:timers/promises`.

```js
import { test } from 'node:test';
import { scheduler } from 'node:timers/promises';

test('scheduler wait', async ({ mock }) => {
  mock.timers.enable({ apis: ['setTimeout'] });
  const waiting = scheduler.wait(100);
  mock.timers.tick(100);
  await waiting;
});
```

### Repeated Date mocking

**Source batch: 23.3.0.**

In `node:test`, enabling a `Date` mock while `Date` is already mocked throws. Reset the active timer mock before enabling a fresh one.

### Mocking abort deadlines in 24.16.0

**Source batch: nodejs-24.20.0-changelog-part-002.**

Mock timers advance deadlines created by `AbortSignal.timeout()`, allowing tests to assert cancellation without waiting for wall-clock time. [AbortSignal mock timers](https://github.com/nodejs/node/pull/60751)

```js
import assert from 'node:assert/strict';
import { test } from 'node:test';

test('deadline aborts', (t) => {
  t.mock.timers.enable();
  const signal = AbortSignal.timeout(10);
  t.mock.timers.tick(10);
  assert.equal(signal.aborted, true);
});
```

### Test snapshot assertions

**Source batch: 23.4.0.** Stable snapshot testing.

Snapshot assertions with `t.assert.snapshot()` in `node:test` are stable.

**Source batch: 23.7.0.** File-backed snapshot assertions.

`t.assert.fileSnapshot(value, path)` compares a serialized value with an individual snapshot file. Run `node --test --test-update-snapshots` to write the expected file.

```js
import { test } from 'node:test';
test('report', (t) => t.assert.fileSnapshot('Ready', 'report.snapshot.txt'));
```

**Source batch: 23.9.0.** Special characters in snapshot keys.

The `node:test` snapshot runner now supports special characters in snapshot keys derived from test names.

## Reporter output, events, and tracing

### Default and constructible test reporters

**Source batch: 23.0.0.**

The CLI defaults to `spec` even with redirected output. Use `--test-reporter=tap` for TAP output, or instantiate `lcov` with `new lcov()` when wiring up the reporter programmatically.

### Test summary events

**Source batch: 23.0.0.**

The stream returned by `run()` emits `test:summary` with counts and a success flag. Use the event with an undefined `file` for the overall totals.

### Test queue event types

**Source batch: 23.7.0.**

Custom test reporters can read `data.type` on `test:enqueue` and `test:dequeue` events to distinguish `suite` from `test`.

### Parent IDs in test reporter events

**Source batch: 24.19.0.**

Events with `data.testId` now carry `data.parentId`. Custom reporters can use these IDs to associate nested tests with their parents. [Parent test IDs](https://github.com/nodejs/node/pull/63435)

### Entry files in test reporter events

**Source batch: 26.6.0.**

Use `data.entryFile` on test stream events to group output by the file the runner started from, including when a test is defined in an imported file. [Test entry files](https://github.com/nodejs/node/pull/64309)

### Logging from a test

**Source batch: 26.6.0.**

Call `context.log()` from a test to emit a `test:log` event that a custom reporter can handle. [Test log events](https://github.com/nodejs/node/pull/64389)

```js
import { test } from 'node:test';

test('load fixture', (context) => {
  context.log('fixture loaded');
});
```

### Test diagnostic levels in 24.2.0

**Source batch: nodejs-24.20.0-changelog-part-004.**

Custom reporters can read `event.data.level` on `test:diagnostic` records to distinguish diagnostic severity. [Diagnostic level](https://github.com/nodejs/node/pull/57923)

### Test watch restart events in 24.2.0

**Source batch: nodejs-24.20.0-changelog-part-004.**

The stream returned by `run({ watch: true })` emits `test:watch:restarted` when a file change triggers a rerun. [Watch restart event](https://github.com/nodejs/node/pull/57903)

### JUnit output

**Source batch: 25.0.0.** Source paths in JUnit reports.

The built-in `junit` test reporter now includes a `file` attribute in its XML output. [JUnit reporter change](https://github.com/nodejs/node/pull/59432)

**Source batch: 26.5.0.** JUnit report timestamps.

The built-in JUnit test reporter adds a `timestamp` attribute to the `<testsuites>` element. [JUnit timestamp](https://github.com/nodejs/node/pull/64029)

**Source batch: 26.8.0.** JUnit test hierarchy.

The built-in JUnit reporter now includes the test hierarchy in `classname` values. Account for the hierarchy when grouping results by class. [JUnit class names](https://github.com/nodejs/node/pull/60220)

### Test runner tracing

**Source batch: nodejs-26.6.0-changelog-part-002.**

In 26.1.0, the test runner publishes through `TracingChannel`, giving OpenTelemetry integrations a way to trace test execution. [Test runner instrumentation](https://github.com/nodejs/node/pull/62502)
