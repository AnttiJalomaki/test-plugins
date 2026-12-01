# Execution and timers

## Setup, rejection handling, and retries

### Asynchronous setup after environment initialization

Source: `30-guide`.

Files in `setupFilesAfterEnv` can export an async function in CommonJS or use top-level `await` in ESM.

```js
// setup-after-env.cjs
module.exports = async () => {
  globalThis.testValue = await Promise.resolve('ready');
};
```

### Late promise rejection handlers

Source: `30-guide`.

`waitForUnhandledRejections` gives Jest an extra turn of the event loop to observe a late rejection handler before failing the test. Set it to `false` to skip the wait.

### Retrying an entire describe block

Source: `changelog`.

Set `jest.retryTimes(2, {entireDescribe: true})` inside a `describe` block to retry the group when one of its tests fails.

## Fake timers

### Fake-timer advancement

Source: `30.1-30.3`.

Use `jest.setTimerTickMode` to control how fake timers advance.

### Temporal in fake timers

Source: `30.4.0`.

`jest.advanceTimersByTime()` and `jest.advanceTimersByTimeAsync()` accept a `Temporal.Duration`. Both `jest.setSystemTime()` and the `now` option in `jest.useFakeTimers()` accept a `Temporal.Instant` or `Temporal.ZonedDateTime`, and fake timers can control `Temporal.Now` methods.

```js
jest.useFakeTimers({now: Temporal.Instant.from('2026-05-07T00:00:00Z')});
jest.advanceTimersByTime(Temporal.Duration.from({seconds: 1}));
```

## Worker lifecycle

### Restarting workers after each task (30.0.5)

Source: `30.0.0`.

Set `workerIdleMemoryLimit: 0` to restart worker child processes after every completed task.

### Worker shutdown timeout

Source: `30.4.0`.

Set `workerGracefulExitTimeout` in the Jest configuration to control how long workers have to exit before Jest force-kills them.

## Table-driven titles

### Test-case numbering in titles

Source: `30.0.0`.

In printf-style `test.each` titles, `%$` inserts the one-based test-case number.

```js
test.each([[2, 4], [3, 9]])('case %$: square of %i', (value, square) => {
  expect(value ** 2).toBe(square);
});
```

### Literal column names in table-driven tests (`main`)

Source: `changelog`.

`$variable` title interpolation treats regex metacharacters in column names literally. For example, `test.each([{'count(*)': 2}])('count is $count(*)', row => expect(row['count(*)']).toBe(2))` works with a column named `count(*)`.

## Reporters and result formatting

### Test-case start timestamps

Source: `30.0.0`.

A reporter's `onTestCaseResult` hook receives the test case's start timestamp in `testCaseResult.startedAt`.

### Error causes in JSON failures

Source: `30.4.0`.

Both `jest-circus` and `jest-jasmine2` include `Error.cause` in the JSON test results' `failureMessages` output.

### Structured retry and unhandled errors

Source: `changelog`.

Reporter integrations can use `AssertionResult.retryMessages`, `Circus.RunResult.unhandledErrorsDetailed`, and `formatErrorStack` from `jest-message-util` to render nested causes and aggregate errors. The inner errors of an `AggregateError` also appear in `failureMessages`, `retryReasons`, and `unhandledErrors`.

### Snapshot paths in custom reporters

Source: `changelog`.

Failure details passed to custom reporters now include the path to an external snapshot file for external snapshot failures.

### Console logs in verbose reporter results

Source: `changelog`.

Custom reporters can read buffered console output from `TestResult.console` with `verbose` enabled.

### BigInt in JSON output and test titles

Source: `changelog`.

Jest serializes BigInt values such as `4n` as strings like `"4n"` in JSON test results and when formatting `%j` titles, including when a BigInt is nested in an object.

## Custom runners

### Custom runner options in 30.4.1

Source: `30.4.0`.

Set `runner` to a tuple containing the runner path and an options object to pass options to a custom runner.

```js
module.exports = {
  runner: ['./custom-runner.cjs', {}],
};
```
