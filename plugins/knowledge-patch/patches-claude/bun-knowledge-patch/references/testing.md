# Testing

Each item identifies its source batch; version-specific behavior is kept with the relevant API.

## Isolation, parallelism, concurrency, and sharding

### Concurrent test limitations (1.2.23)

Keep `expect.assertions()`, `expect.hasAssertions()`, and `toMatchSnapshot()` in serial tests. Concurrent tests support `toMatchInlineSnapshot()`, and `beforeAll` and `afterAll` hooks remain sequential.

### Concurrent tests (1.2.23)

Opt in within a file using `test.concurrent()` or `describe.concurrent()`, or use `bun test --concurrent` for the whole run. The default limit is 20 concurrent tests, adjustable with `--max-concurrency`, and `test.serial()` opts individual tests out of concurrency.

```toml
[test]
concurrentTestGlob = ["**/integration/**/*.test.ts", "**/*.concurrent.test.ts"]
```

### Crashed parallel test workers (1.3.14)

`bun test --parallel` aborts the run when a worker dies from a fatal signal.

### Environment settings in isolated tests (1.4.1)

Under `bun test --isolate`, changes to `process.env.TZ`, proxy settings, and TLS settings stay within the test file.

### Isolated test preloads and working directories (1.4)

`bun test --isolate` re-runs preloads for each file and waits for their top-level `await` before starting tests. A `process.chdir()` in one file no longer changes the working directory seen by the next file.

### Parallel test isolation and reports (1.4)

Use `bun test --parallel --no-isolate` to share a global object and module registry across files within each worker. Parallel runs merge coverage and JUnit reports and stop all workers on the first failure with `--bail`.

### Per-file test isolation and parallel workers (1.3.13)

`bun test --isolate` gives each test file a fresh global environment in the same process and cleans up timers, sockets, and subprocesses between files. `--parallel[=N]` runs files in up to `N` worker processes with isolation enabled, defaults to the CPU count when `N` is omitted, and sets `BUN_TEST_WORKER_ID` and `JEST_WORKER_ID` in each worker.

```sh
bun test --isolate ./tests
bun test --parallel=8 ./tests
```

### Reproduce a randomized test run (1.2.23)

Run `bun test --randomize` to shuffle execution order and print the seed. Pass that seed to `bun test --seed 12345` to enable randomization and reproduce the order.

### Shard tests across CI jobs (1.3.13)

`bun test --shard=2/3` selects the second of three 1-based shards. Bun sorts test files by path and assigns them round-robin after `--changed` filtering and before `--randomize` shuffles the selected shard. Empty shards exit successfully.

### Timing-based test scheduling (1.4)

Record per-file durations with `--update-timings`, then pass the timings file to balance shards by total duration or start the slowest files first in parallel workers.

```sh
bun test --timings=timings.json --update-timings
bun test --shard=1/3 --timings=timings.json
bun test --parallel --timings=timings.json
```

## Discovery, filtering, and selection

### Exclude paths from test discovery (1.3.11)

Set `[test].pathIgnorePatterns` in `bunfig.toml` to exclude matching files and prune matching directories during discovery. Repeated `--path-ignore-patterns` flags replace the config list entirely.

```toml
[test]
pathIgnorePatterns = ["vendor/**", "fixtures/**"]
```

```sh
bun test --path-ignore-patterns 'vendor/**' --path-ignore-patterns 'fixtures/**'
```

### Filtered suites and setup hooks (1.2.20)

`bun test` skips a suite's `beforeAll` hooks when the test filter excludes every test in that suite.

### Focused tests and snapshots in CI (1.2.23)

With `CI=true`, `bun test` errors on `test.only()` and requires `--update-snapshots` to create either file-based or inline snapshots. Set `CI=false` to disable these checks.

### Nested test declarations and focus (1.2.23)

Calling `test()` or `afterAll()` inside a test callback now throws. Within a `describe.only()` that contains `test.only()` calls, the runner selects the innermost focused tests.

### Run tests affected by Git changes (1.3.13)

`bun test --changed` selects test files affected by staged, unstaged, or untracked changes, including changes to their transitive imports. Pass a Git ref to compare against it. With `--watch`, Bun recomputes the selection on each restart and keeps watching when there are no changes.

```sh
bun test --changed=main --watch
```

### Successful test runs with zero matches (1.3.1)

`bun test --pass-with-no-tests` exits with status 0 when it finds no tests or the active filters match none. A failing test still produces a nonzero exit status.

### Test filters with zero matches (1.2.18)

`bun test -t 'checkout'` exits with an error if no test name matches the regex. Tests excluded by the filter are omitted from the skipped-test output.

### Test name filtering with `--grep` (1.3.6)

`bun test --grep 'should handle'` filters test names the same way as `--test-name-pattern` or `-t`.

### TypeScript aliases in changed-test selection (1.3.14)

`bun test --changed` follows imports through `tsconfig.json` path aliases such as `@/*`, including when the alias is the only dependency path from a test to a changed file.

## Hooks, timeouts, retries, and cleanup

### Default test retries (1.3.10)

Set a default retry count with `bun test --retry 3` or `[test].retry` in `bunfig.toml`, with explicit per-test counts taking precedence. JUnit XML reports each attempt as a separate `<testcase>`, including failed attempts for a test that eventually passes.

```toml
[test]
retry = 3
```

### Default test timeouts (1.2-guide)

Change the default timeout for the current scope or module with `jest.setTimeout(60_000)` or import `setDefaultTimeout` from `bun:test` and call `setDefaultTimeout(60_000)`.

### Final test cleanup (1.3.2)

Register `onTestFinished()` from `bun:test` inside a running test to run a callback after all `afterEach` hooks. It accepts async and `done`-style callbacks and requires a serial test.

```ts
import { afterEach, expect, onTestFinished, test } from "bun:test";

let tornDown = false;
afterEach(() => {
  tornDown = true;
});

test.serial("checks teardown", () => {
  onTestFinished(() => {
    expect(tornDown).toBe(true);
  });
});
```

### Per-test retries and repetitions (1.3.3)

Pass `retry` or `repeats` in the third argument to `test()`. A retried test passes as soon as one attempt succeeds. A repeated test fails as soon as one run fails.

```ts
import { expect, test } from "bun:test";

test("recover from an intermittent failure", () => {
  expect(Math.random()).toBeGreaterThan(0.1);
}, { retry: 3 });

test("check for intermittent failures", () => {
  expect(Date.now()).toBeGreaterThan(0);
}, { repeats: 20 });
```

### Test hook timeout arguments (1.3.2)

`beforeAll`, `beforeEach`, `afterAll`, and `afterEach` accept a callback followed by an options object or a numeric timeout.

```ts
import { beforeEach } from "bun:test";

beforeEach(() => {}, 1_000);
```

### Test hook timeouts and cleanup (1.2.23)

Hooks such as `beforeAll` and `beforeEach` now honor an explicit timeout. `afterAll` runs even if its corresponding `beforeAll` fails, and a failed async `beforeEach` prevents its test from running.

### Test timeouts during synchronous subprocesses (1.2.10)

A `bun test` timeout now also terminates a child process that is still running in `Bun.spawnSync()` when the test reaches its deadline.

## Mocks, assertions, snapshots, and fake timers

### Assert mock return values (1.2.20)

`bun:test` can match any return value, the last call's return value, or the return value of a specific 1-based call. All three matchers use deep equality and accept asymmetric matchers.

```js
import { expect, mock, test } from "bun:test";

test("mock return values", () => {
  const double = mock((n) => n * 2);
  double(2);
  double(3);
  expect(double).toHaveReturnedWith(4);
  expect(double).toHaveLastReturnedWith(6);
  expect(double).toHaveNthReturnedWith(2, 6);
});
```

### Compile-time type assertions (1.2.20)

Import `expectTypeOf` from `bun:test` for type assertions with Vitest-compatible syntax. The assertions are no-ops at runtime, so run `bunx tsc --noEmit` with the test files included in the TypeScript project.

```ts
import { expectTypeOf } from "bun:test";

expectTypeOf((n: number) => String(n)).returns.toEqualTypeOf<string>();
```

### Cron with fake timers (1.4)

`jest.setSystemTime()` and `jest.advanceTimersByTime()` work together, and the fake clock can drive `Bun.cron` schedules.

### Exact repetition counts in assertions (1.2.20)

`toIncludeRepeated` requires exactly the specified number of occurrences.

### Fake timers in `bun:test` (1.3.4)

`jest.useFakeTimers()` accepts an optional `{ now }` with a number or `Date`, and `advanceTimersByTime(ms)` and `advanceTimersToNextTimer()` advance the clock. Use `runAllTimers()` to run pending timers, `runOnlyPendingTimers()` to run only the timers that are already queued, `getTimerCount()` and `clearAllTimers()` to inspect and clear the queue, and `isFakeTimers()` to check whether fake timers are active.

```ts
import { expect, jest, test } from "bun:test";

test("runs a scheduled callback", () => {
  jest.useFakeTimers();
  try {
    let called = false;
    setTimeout(() => {
      called = true;
    }, 1000);
    jest.advanceTimersByTime(1000);
    expect(called).toBe(true);
  } finally {
    jest.useRealTimers();
  }
});
```

### Fake timers with Testing Library (1.3.6)

`jest.useFakeTimers()` now works with `@testing-library/react` and `@testing-library/user-event`. With fake timers active, `jest.advanceTimersByTime(0)` runs pending `setTimeout(fn, 0)` callbacks.

### Global mocking API in tests (1.3.1)

`bun test` provides a typed `vi` global in test files. Use `vi.fn()`, `vi.mock()`, and `vi.spyOn()` without importing `vi`.

```ts
test("records a call", () => {
  const fn = vi.fn();
  fn();
  expect(fn).toHaveBeenCalled();
});
```

### Inline snapshot indentation (1.2.1, 1.2.13)

**1.2.1:**

`bun test` detects the indentation of `toMatchInlineSnapshot()` template literals and preserves it when updating snapshots.

**1.2.13:**

`toMatchInlineSnapshot()` now recognizes hard tabs as indentation when matching inline snapshots.

### Iterable containment assertions (1.4-2)

`toContain()` compares array and iterable elements using `===`, so `-0` matches `0` and `NaN` never matches itself. Use `expect([...values].some(Number.isNaN)).toBe(true)` to assert the presence of `NaN`.

### Mock resets (1.4-2)

`jest.resetAllMocks()` and `vi.resetAllMocks()` now reset mock implementations along with call history. A reset spy returns `undefined` until restored. Use `clearAllMocks()` to clear calls while retaining implementations.

### Object matcher compatibility (1.4-4)

`expect.any(Object)` now matches `null` and rejects functions, matching Jest.

### Scope-based mock restoration (1.3.9)

`mock()` and `spyOn()` from `bun:test` implement `Symbol.dispose` as an alias for `mockRestore()`. Declare a mock or spy with `using` to restore it at scope exit.

```js
import { expect, spyOn, test } from "bun:test";

test("restores a spy at scope exit", () => {
  const service = { status: () => "ready" };
  {
    using spy = spyOn(service, "status").mockReturnValue("busy");
    expect(service.status()).toBe("busy");
  }
  expect(service.status()).toBe("ready");
});
```

### Stricter matcher types (1.3-guide)

Some `bun:test` matchers accept a type argument to widen the type used for comparison. For example, `expect(null).not.toBe<string | null>("hello")` allows the comparison with a string.

## Reporting, CI, and editor integration

### Exclude paths from test coverage (1.2.19)

Set `coveragePathIgnorePatterns` under `[test]` in `bunfig.toml` to a glob string or an array of globs. Matching files are omitted from coverage reports.

```toml
[test]
coveragePathIgnorePatterns = ["**/fixtures/**", "**/test-utils.ts"]
```

### Failure-only test reporting (1.3.1)

Run `bun test --only-failures` or set the following in `bunfig.toml` to print individual failures and keep the final test summary.

```toml
[test]
onlyFailures = true
```

### JUnit output on early exit (1.3.10)

`bun test --bail` writes the JUnit file specified by `--reporter-outfile` when a failure triggers an early exit.

### JUnit test reports (1.2-guide)

Use `bun test --reporter=junit --reporter-outfile=junit.xml` or set `junit = "junit.xml"` under `[test.reporter]` in `bunfig.toml`.

### Test inspector events (1.3.7)

Debugger clients that connect to `bun test --inspect` after discovery starts can receive `TestReporter.found`, `TestReporter.start`, and `TestReporter.end` events without `--inspect-wait`.

### VS Code Test Explorer integration (1.3-guide)

Install the Bun extension for VS Code to discover, run, and debug `bun:test` tests in Test Explorer.

## Node tests and framework integration

### Node test contexts and subtests (1.4-3)

`node:test` supports inline subtests via `await t.test("child", fn)` and nested `t.describe()`, along with `t.plan()`, `t.waitFor()`, `getTestContext()`, test tags, runtime `t.skip()` and `t.todo()`, and `(t, done)` callbacks. The per-test `t.mock` tracker resets when the test ends and supports timers and property mocks. Use `assert.register()` to register custom assertions.

### Node test runner limits (nodejs-compatibility)

Run `node:test` files with `bun test` and supply an explicit `files` list to `run()` because discovery through `globPatterns` is unsupported. `test.only()` and `{ only: true }` leave selection unchanged, subtests run serially regardless of `concurrency`, and `node:test` snapshots, reporters, `mock.module()`, test abort signals, and coverage are unavailable.

### Playwright on Bun (1.4)

Playwright supports `connectOverCDP()`, `playwright test` with `playwright.config.ts`, and `playwright test --ui` on Bun. It can launch Chromium on Windows.

### Programmatic Node test runs (1.4-3)

Call `run({ files: ["./app.test.js"] })` from `node:test` to run each file in its own child process and consume results as events or object-mode chunks. A test configured with `expectFailure: true` passes when its body throws and otherwise reports `failureType: "expectedFailure"`.

### Run multiple files using `node:test` (1.2.20)

`bun test` can run multiple files that import `node:test` in the same invocation.

### Running basic `node:test` tests (1.2.6)

Bun's test runner now runs basic tests written with `node:test`. This implementation still lacks subtests, mocks, snapshots, timers, custom reporters, and the programmatic API.

### Skipped suites in `node:test` (1.4-update-2)

A suite marked `skip` no longer executes its registration callback. A suite with both `{ skip: true, todo: true }` is reported as skipped.

### Test globals in imported helpers (1.2.5)

Files imported by a test can now use the test runner's globals. For example, a test can import a helper that registers custom matchers with `expect.extend(...)` at module scope.

### Vitest on Bun (1.4)

Vitest runs on Bun with both the `threads` and `forks` pools, including runs with `--coverage`.

## Test declarations and failure behavior

### Chain test qualifiers (1.2.23)

Qualifiers such as `.failing`, `.skip`, `.only`, and `.each` can be chained on `test` and `describe` where applicable. For example, `test.failing.each([1, 2])("rejects %i", n => expect(n).toBe(0))` expects each case to fail.

### Errors between tests (1.2-guide)

An uncaught exception or unhandled rejection between test cases now fails the `bun test` run.

### Expected-failure tests (1.2.5)

A `test.failing(name, fn)` test passes when its callback throws and fails when the callback completes successfully.

### Expected-failure tests with `done` callbacks (1.2.10)

In a `test.failing` callback, calling `done(error)` passes the test and calling `done()` fails it.

```js
import { test } from "bun:test";

test.failing("callback reports an error", (done) => {
  done(new Error("expected error"));
});
```

### Non-string test suite labels (1.2.5)

`describe()` accepts numbers, functions, and classes as labels. A named function or class supplies its name to the suite.

### Object fields in parameterized test titles (1.2.19)

With object rows in `test.each()`, substitute a field with `$field` or a nested field with `$object.field` in the title.

```js
import { expect, test } from "bun:test";

test.each([{ user: { name: "Ada" }, count: 1 }])(
  "$user.name has $count item",
  ({ count }) => expect(count).toBe(1),
);
```
