# Testing

- [Test selection and discovery](#test-selection-and-discovery)
- [Scheduling, workers, and hooks](#scheduling-workers-and-hooks)
- [Assertions, snapshots, mocks, and timers](#assertions-snapshots-mocks-and-timers)
- [Coverage and JUnit reports](#coverage-and-junit-reports)
- [Node test runner](#node-test-runner)

Related topics

- [Utilities, streams, and other Node APIs](node-compatibility.md#utilities-streams-and-other-node-apis)

## Test selection and discovery

### Focused tests
Version boundary: Changed in Bun 1.2

Plain `bun test` now honors `test.only()` and runs the focused tests.

Source: <https://bun.sh/blog/bun-v1.2#test-only>

### Empty test-name matches fail
Version boundary: Changed in Bun 1.2.18

`bun test -t '<regex>'` fails if the regex matches zero tests. Tests excluded by the filter are omitted from the log.

Source: <https://bun.sh/blog/bun-v1.2.18>

### VS Code Test Explorer
Version boundary: Added in Bun 1.2.19

`bun test` can report test discovery, progress, and results to the official Bun VS Code extension for display in Test Explorer.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Setup hooks in filtered test runs
Version boundary: Changed in Bun 1.2.20

In `bun test`, a `describe` block's `beforeAll` hook runs only if the block contains a test that matches the current filter.

Source: <https://bun.sh/blog/bun-v1.2.20>

### Reproducible randomized test order
Version boundary: Added in Bun 1.2.23

`bun test --randomize` shuffles test order and prints the seed in the summary. Pass that value, as in `bun test --seed 12345`, to enable randomization and reproduce the order.

Source: <https://bun.sh/blog/bun-v1.2.23>

### Chained test and suite qualifiers
Version boundary: Added in Bun 1.2.23

Chain qualifiers such as `.failing`, `.skip`, `.only`, and `.each` on `test` and `describe`. For example, `test.failing.each([1, 2])("rejects %i", (n) => expect(n).toBe(0))` marks each parameterized case as expected to fail.

Source: <https://bun.sh/blog/bun-v1.2.23>

### Focused tests and new snapshots in CI
Version boundary: Changed in Bun 1.2.23

With `CI=true`, `bun test` errors on `test.only()` and on attempts to create a file or inline snapshot without `--update-snapshots`. Set `CI=false` to disable these checks.

Source: <https://bun.sh/blog/bun-v1.2.23>

### Nested focused tests
Version boundary: Changed in Bun 1.3

When `test.only()` is nested inside `describe.only()`, only the innermost focused tests run.

Source: <https://bun.sh/blog/bun-v1.3>

### Allow test runs with no matches
Version boundary: Added in Bun 1.3.1

`bun test --pass-with-no-tests` exits with status 0 when no tests are discovered or active filters match none. Actual test failures still produce a nonzero exit status.

Source: <https://bun.sh/blog/bun-v1.3.1>

### Show only test failures
Version boundary: Added in Bun 1.3.1

Run `bun test --only-failures` or set the following in `bunfig.toml` to hide passing test entries while retaining the final summary.

```toml
[test]
onlyFailures = true
```

Source: <https://bun.sh/blog/bun-v1.3.1>

### Test name filtering with `--grep`
Version boundary: Added in Bun 1.3.6

`bun test --grep "should handle"` is equivalent to passing `--test-name-pattern "should handle"` or `-t "should handle"`.

Source: <https://bun.sh/blog/bun-v1.3.6>

### Test debugger events after discovery starts
Version boundary: Changed in Bun 1.3.7

With `bun test --inspect`, debugger clients that attach after discovery starts can receive `TestReporter.found`, `TestReporter.start`, and `TestReporter.end` events without starting Bun with `--inspect-wait`.

Source: <https://bun.sh/blog/bun-v1.3.7>

### Exclude paths from test discovery
Version boundary: Added in Bun 1.3.11

Set `test.pathIgnorePatterns` in `bunfig.toml` to glob patterns that exclude files and prune matching directories during discovery. Repeat `--path-ignore-patterns` on the command line to supply multiple globs, which replace the configuration value entirely.

```toml
[test]
pathIgnorePatterns = ["vendor/**", "fixtures/**"]
```

```sh
bun test --path-ignore-patterns 'vendor/**' --path-ignore-patterns 'fixtures/**'
```

Source: <https://bun.sh/blog/bun-v1.3.11>

### Test sharding across CI jobs
Version boundary: Added in Bun 1.3.13

`bun test --shard=2/3` selects the second of three shards, distributing files round-robin in path order after `--changed` filtering and before `--randomize` shuffles the selected shard. Shard indexes start at 1, empty shards exit with status 0, and invalid arguments exit nonzero.

Source: <https://bun.sh/blog/bun-v1.3.13>

### Run tests affected by Git changes
Version boundary: Added in Bun 1.3.13

`bun test --changed` uses the transitive import graph to select tests affected by unstaged, staged, or untracked changes, and `bun test --changed=main` checks changes since a branch, tag, or commit. With `--watch`, edits to any local source file trigger a fresh selection, and the watcher stays alive when Git reports no changes.

Source: <https://bun.sh/blog/bun-v1.3.13>

## Scheduling, workers, and hooks

### Test timeouts with `Bun.spawnSync()`
Version boundary: Changed in Bun 1.2.10

The Bun test runner applies the test timeout to a child started with `Bun.spawnSync()` and terminates the child when the test reaches its deadline.

Source: <https://bun.sh/blog/bun-v1.2.10#fixed-test-timeout-behavior-with-spawnsync>

### Concurrent tests
Version boundary: Added in Bun 1.2.23

Use `test.concurrent` or `describe.concurrent` for async tests within a file, `bun test --concurrent` for the run, or `concurrentTestGlob` in `bunfig.toml` for matching files. Use `test.serial` to opt individual tests out, and `--max-concurrency` to override the default limit of 20.

```toml
[test]
concurrentTestGlob = ["**/integration/**/*.test.ts", "**/*-concurrent.test.ts"]
```

Source: <https://bun.sh/blog/bun-v1.2.23>

### Hooks and assertions in concurrent tests
Version boundary: Added in Bun 1.2.23

`beforeAll` and `afterAll` run sequentially, and concurrent tests support inline snapshots but not file snapshots. `expect.assertions()` and `expect.hasAssertions()` are unsupported with `test.concurrent` or `describe.concurrent`.

Source: <https://bun.sh/blog/bun-v1.2.23>

### Test and teardown registration inside tests
Version boundary: Changed in Bun 1.2.23

Calling `test()` or `afterAll()` inside a `test()` callback now throws an error.

Source: <https://bun.sh/blog/bun-v1.2.23>

### Test hook timeouts and cleanup
Version boundary: Changed in Bun 1.2.23

Hooks such as `beforeAll` and `beforeEach` accept a timeout and fail when they exceed it. An `afterAll` hook runs even if its corresponding `beforeAll` hook fails.

Source: <https://bun.sh/blog/bun-v1.2.23>

### Vitest mock and timer stubs
Version boundary: Added in Bun 1.2.23

`vi.resetAllMocks()`, `vi.useFakeTimers()`, and `vi.useRealTimers()` are stubs pending implementation.

Source: <https://bun.sh/blog/bun-v1.2.23>

### Cleanup after all per-test hooks
Version boundary: Added in Bun 1.3.2

Register `onTestFinished(fn)` from `bun:test` inside a test to run a callback after all `afterEach` hooks. It accepts async and done-style callbacks and requires a serial test, which you can select with `test.serial`.

```js
import { afterEach, expect, onTestFinished, test } from "bun:test";

const order = [];
afterEach(() => {
  order.push("afterEach");
});

test.serial("finishes after teardown", () => {
  onTestFinished(() => expect(order).toEqual(["afterEach"]));
});
```

Source: <https://bun.sh/blog/bun-v1.3.2>

### Lifecycle hook timeout arguments
Version boundary: Changed in Bun 1.3.2

`beforeAll`, `beforeEach`, `afterAll`, and `afterEach` in `bun:test` accept an options object or a numeric timeout as the second argument after the callback.

Source: <https://bun.sh/blog/bun-v1.3.2>

### Per-test retries and repeats
Version boundary: Added in Bun 1.3.3

In `bun:test`, set `retry` or `repeats` in the options after the test callback. With `retry`, one passing attempt is enough for the test to pass. With `repeats`, one failing run makes the test fail.

```js
import { test } from "bun:test";

test("retry a flaky check", () => {
  if (Math.random() > 0.1) throw new Error("check failed");
}, { retry: 3 });

test("check for intermittent failures", () => {
  if (Math.random() > 0.99) throw new Error("check failed");
}, { repeats: 20 });
```

Source: <https://bun.sh/blog/bun-v1.3.3>

### Default test retries
Version boundary: Added in Bun 1.3.10

Use `bun test --retry 3` or set the default in `bunfig.toml` to retry failing tests up to three times. A test's explicit `{ retry: N }` takes precedence over the global flag.

```toml
[test]
retry = 3
```

Source: <https://bun.sh/blog/bun-v1.3.10>

### Test file isolation and worker processes
Version boundary: Added in Bun 1.3.13

`bun test --isolate` enables experimental per-file isolation in the same process, resetting globals and cleaning up sockets, timers, and subprocesses between files. `bun test --parallel[=N]` uses up to `N` worker processes, defaults to the CPU count, and enables isolation within each worker, with grouped console output and `JEST_WORKER_ID` and `BUN_TEST_WORKER_ID` set in the worker environment.

```sh
bun test --isolate ./tests
bun test --parallel=8 ./tests
```

Source: <https://bun.sh/blog/bun-v1.3.13>

### Snapshot keys for repeated test runs
Version boundary: Changed in Bun 1.3.13

`toMatchSnapshot()` resets its snapshot counter between iterations under `--rerun-each`, `retry`, and `repeats`, so subsequent iterations use the same snapshot keys.

Source: <https://bun.sh/blog/bun-v1.3.13>

### Fatal worker signals in parallel tests
Version boundary: Changed in Bun 1.3.14

With `bun test --parallel`, a worker killed by a fatal signal such as `SIGSEGV` or `SIGABRT` now aborts the entire test run with an error. The coordinator no longer silently retries that worker.

Source: <https://bun.sh/blog/bun-v1.3.14>

### Timing-based test scheduling
Version boundary: Added in Bun 1.4.0

Use `--timings=<path>` with `--update-timings` to record per-file durations, slowest first. With those durations, `--shard` balances estimated elapsed time and keeps files with shared imports together, while `--parallel` gives each worker its slowest file first.

```sh
bun test --timings=timings.json --update-timings
bun test --shard=1/3 --parallel --timings=timings.json
```

Source: <https://bun.sh/blog/bun-v1.4>

### Shared state within a parallel test worker
Version boundary: unversioned, documented as of 2026-08-20

Pass `--no-isolate` to `bun test --parallel` to make each worker reuse its global object and module registry across its files. Parallel runs merge coverage and JUnit results across workers, and `--bail` stops every worker on the first failure.

Source: <https://bun.sh/blog/bun-v1.4>

### Working-directory and preload behavior in isolated tests
Version boundary: Changed in Bun 1.4.0

With `bun test --isolate`, a file's `process.chdir()` no longer affects the next file. Preloads run again in the fresh global, and their top-level `await` completes before the first test runs.

Source: <https://bun.sh/blog/bun-v1.4>

### Playwright compatibility
Version boundary: Added in Bun 1.4.0

Playwright runs on Bun, including browser control with `connectOverCDP()`, `playwright test` with `playwright.config.ts`, the `--ui` runner, and launching Chromium on Windows.

Source: <https://bun.sh/blog/bun-v1.4>

### Vitest worker pools and coverage
Version boundary: Added in Bun 1.4.0

Vitest runs under Bun with its threads and forks pools, including runs with `--coverage`.

Source: <https://bun.sh/blog/bun-v1.4>

### Running Jest under Bun
Version boundary: Changed in Bun 1.4.0

`bun --bun jest` can run Jest's own runner under Bun.

Source: <https://bun.sh/blog/bun-v1.4>

### Settings isolation between test files
Version boundary: Changed in Bun 1.4.1

With `bun test --isolate`, a test file's `process.env.TZ`, proxy, and TLS settings no longer carry into later files.

Source: <https://bun.sh/blog/bun-v1.4.1#bun-test-isolate-no-longer-leaks-between-files>

## Assertions, snapshots, mocks, and timers

### Indented inline snapshots
Version boundary: Added in Bun 1.2.1

`toMatchInlineSnapshot()` accepts indented multiline snapshots. The test runner detects and preserves their indentation when updating them.

Source: <https://bun.sh/blog/bun-v1.2.1#indented-inline-snapshots-in-bun-test>

### Stricter deep equality
Version boundary: Changed in Bun 1.2.2

`Bun.deepEquals()` now returns `false` for a Date and an object that merely inherits from `Date.prototype`, or for a typed array and a plain object with matching numeric keys and values. The same change applies to `expect(...).toEqual()`.

Source: <https://bun.sh/blog/bun-v1.2.2#fixed-bun-deepequals-on-empty-objects-with-same-prototype>

### Non-string test suite labels
Version boundary: Added in Bun 1.2.5

`describe()` accepts numbers, functions, and classes as labels, including anonymous functions and classes. Passing a named function or class uses its name as the label.

Source: <https://bun.sh/blog/bun-v1.2.5#non-string-describe-labels>

### Test globals in imported helpers
Version boundary: Changed in Bun 1.2.5

Files imported by a test suite can use the runner's `expect`, `test`, and `describe` globals. An imported helper can call `expect.extend()` to register custom matchers for the suite.

Source: <https://bun.sh/blog/bun-v1.2.5#using-jest-globals-in-imported-files>

### Completion callbacks in `test.failing()`
Version boundary: Changed in Bun 1.2.10

A `test.failing()` test that takes a `done` callback passes if it throws or calls `done(error)`. Calling `done()` without an error makes the test fail.

Source: <https://bun.sh/blog/bun-v1.2.10#fixed-test-failing-with-done-callbacks>

### Hard tabs in inline snapshots
Version boundary: Changed in Bun 1.2.13

`toMatchInlineSnapshot()` recognizes hard tabs when matching the indentation of multiline snapshots.

Source: <https://bun.sh/blog/bun-v1.2.13>

### Named substitutions in test.each titles
Version boundary: Added in Bun 1.2.19

With object rows, use `$property` to interpolate a row field into the title and `$object.property` for a nested field.

```js
import { expect, test } from "bun:test";

test.each([{ user: { name: "Ada" } }])("normalizes $user.name", ({ user }) => {
  expect(user.name.toUpperCase()).toBe("ADA");
});
```

Source: <https://bun.sh/blog/bun-v1.2.19>

### Mock return-value assertions
Version boundary: Added in Bun 1.2.20

`toHaveReturnedWith(value)` checks any call, `toHaveLastReturnedWith(value)` checks the most recent call, and `toHaveNthReturnedWith(n, value)` checks call number `n`, starting at 1. All three use deep equality and support asymmetric matchers.

Source: <https://bun.sh/blog/bun-v1.2.20>

### Type assertions in bun:test
Version boundary: Added in Bun 1.2.20

Import the Vitest-compatible `expectTypeOf` from `bun:test`. Assertions are no-ops at runtime. Run `bunx tsc --noEmit` to check them.

```ts
import { expectTypeOf } from "bun:test";

expectTypeOf((n: number) => String(n)).returns.toBeString();
```

Source: <https://bun.sh/blog/bun-v1.2.20>

### Clear all mock histories
Version boundary: Added in Bun 1.2.20

`mock.clearAllMocks()` from `bun:test` clears `.mock.calls` and `.mock.results` for all mocks while keeping their mock implementations active.

Source: <https://bun.sh/blog/bun-v1.2.20>

### Exact counts in toIncludeRepeated
Version boundary: Changed in Bun 1.2.20

The `bun:test` matcher `toIncludeRepeated` requires exactly the requested number of occurrences.

Source: <https://bun.sh/blog/bun-v1.2.20>

### Global vi in test files
Version boundary: Added in Bun 1.3.1

`bun test` provides the Vitest-style `vi` global and its types in test files by default. Calls such as `vi.fn()`, `vi.mock()`, and `vi.spyOn()` need no import.

Source: <https://bun.sh/blog/bun-v1.3.1>

### Fake timers in bun:test
Version boundary: Added in Bun 1.3.4

Use `jest.useFakeTimers({ now })` to control timers in a test, optionally setting the clock with a number or `Date`. The `jest` API also supports `advanceTimersToNextTimer()`, `runAllTimers()`, `runOnlyPendingTimers()` (only timers already pending), `getTimerCount()`, `clearAllTimers()`, and `isFakeTimers()`.

```js
import { expect, jest, test } from "bun:test";

test("runs a scheduled callback", () => {
  jest.useFakeTimers({ now: 0 });
  let called = false;
  setTimeout(() => { called = true; }, 1000);
  jest.advanceTimersByTime(1000);
  jest.useRealTimers();
  expect(called).toBe(true);
});
```

Source: <https://bun.sh/blog/bun-v1.3.4>

### Fake timers with React Testing Library
Version boundary: Changed in Bun 1.3.6

`jest.useFakeTimers()` works with `@testing-library/react` and `@testing-library/user-event`, including interactions such as `await user.click(button)`. `jest.advanceTimersByTime(0)` now fires callbacks scheduled with `setTimeout(fn, 0)`.

Source: <https://bun.sh/blog/bun-v1.3.6>

### Scoped test mocks and spies
Version boundary: Added in Bun 1.3.9

Mocks created by `mock()` and `spyOn()` in `bun:test` expose `Symbol.dispose` as an alias for `mockRestore()`. Declare them with `using` to restore them automatically at scope exit.

```js
import { expect, spyOn } from "bun:test";

const obj = { method: () => "original" };
{
  using spy = spyOn(obj, "method").mockReturnValue("mocked");
  expect(obj.method()).toBe("mocked");
}
expect(obj.method()).toBe("original");
```

Source: <https://bun.sh/blog/bun-v1.3.9>

### Mock reset semantics
Version boundary: Changed in Bun 1.4.0

`jest.resetAllMocks()` and `vi.resetAllMocks()` clear both implementations and call history. Use `clearAllMocks()` to keep the implementations.

Source: <https://bun.sh/blog/bun-v1.4>

### Containment assertion equality
Version boundary: Changed in Bun 1.4.0

`toContain()` compares iterable elements with `===`, so it matches `-0` with `0` and fails to match `NaN` with itself.

Source: <https://bun.sh/blog/bun-v1.4>

## Coverage and JUnit reports

### JUnit test reports
Version boundary: Added in Bun 1.2

Run `bun test --reporter=junit --reporter-outfile=junit.xml` to write a JUnit XML report. To enable it in `bunfig.toml`, set `junit = "junit.xml"` under `[test.reporter]`.

Source: <https://bun.sh/blog/bun-v1.2#junit-support>

### Exclude paths from test coverage
Version boundary: Added in Bun 1.2.19

Set `test.coveragePathIgnorePatterns` in `bunfig.toml` to a glob string or an array of glob strings. Matching paths are omitted from coverage reports.

```toml
[test]
coveragePathIgnorePatterns = ["**/__tests__/**", "**/test-fixtures.ts"]
```

Source: <https://bun.sh/blog/bun-v1.2.19>

### JUnit results for retries
Version boundary: Changed in Bun 1.3.10

The JUnit reporter emits a separate `<testcase>` for each attempt, with a `<failure>` on each failed attempt even if a later attempt passes.

Source: <https://bun.sh/blog/bun-v1.3.10>

### Final retry outcomes in JUnit reports
Version boundary: Changed in Bun 1.4.0

`bun test --reporter=junit` emits one `<testcase>` per test with its final outcome after retries. With `--bail`, Bun writes the JUnit output file whether the run stops on a test failure or on an unhandled rejection.

Source: <https://bun.sh/blog/bun-v1.4>

## Node test runner

### Initial `node:test` support
Version boundary: Added in Bun 1.2.6

Most basic tests imported from `node:test` should work with Bun's test runner. Subtests, mocks, snapshots, timers, custom reporters, and the programmatic API are still unimplemented.

Source: <https://bun.sh/blog/bun-v1.2.6#initial-support-for-node-test>

### Subtests and per-test mocks in `node:test`
Version boundary: Changed in Bun 1.4.0

`t.test()` and `t.describe()` run subtests inline, as do calls to `test()` and `describe()` inside a running test. `t.mock` resets after each test, and Bun supports `mock.timers`, `mock.property()`, `t.plan()`, `t.waitFor()`, `getTestContext()`, runtime `t.skip()` and `t.todo()`, tags, `assert.register()`, and callback-style tests.

```js
import { test } from "node:test";
test("parent", async (t) => {
  await t.test("child", (child) => child.assert.strictEqual(2 + 2, 4));
});
```

Source: <https://bun.sh/blog/bun-v1.4>

### Programmatic runs and expected failures in `node:test`
Version boundary: Added in Bun 1.4.0

`run({ files })` runs each file in its own child process and returns a `TestsStream` that reports test results and summaries as events and object-mode chunks. A test with `{ expectFailure: true }` passes if its body throws and fails with `failureType: "expectedFailure"` if its body passes.

```js
import { run } from "node:test";
run({ files: ["./app.test.js"] }).on("test:fail", ({ details }) => {
  console.error(details.error.message);
});
```

Source: <https://bun.sh/blog/bun-v1.4>

### Node test filtering and concurrency
Version boundary: unversioned, documented as of 2026-12-20

Run in-process `node:test` files with `bun test`. In `node:test`, `test.only()` and `{ only: true }` are accepted without filtering, `--test-only` and `t.runOnly()` are unavailable, and subtests run serially even when `concurrency` is set.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Programmatic Node test runner options
Version boundary: unversioned, documented as of 2026-12-20

`node:test` `run()` requires an explicit `files` list. Options such as `globPatterns`, `watch`, `coverage`, `shard`, `only`, and `testNamePatterns` throw `ERR_NOT_IMPLEMENTED`, and test-level `signal` aborts are unavailable.

Source: <https://bun.sh/docs/runtime/nodejs-compat>
