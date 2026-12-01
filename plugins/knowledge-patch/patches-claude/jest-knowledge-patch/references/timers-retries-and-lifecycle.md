# Timers, Retries, and Lifecycle

## Promise rejection handling and asynchronous setup

### Late promise rejection handlers — source batch 30-guide

`waitForUnhandledRejections` gives Jest an extra turn of the event loop to observe a late rejection handler before failing the test. Set it to `false` to skip the wait.

### Asynchronous setup after environment initialization — source batch 30-guide

Files in `setupFilesAfterEnv` can export an async function in CommonJS or use top-level `await` in ESM.

```js
// setup-after-env.cjs
module.exports = async () => {
  globalThis.testValue = await Promise.resolve('ready');
};
```

## Global cleanup and leak detection

### Global cleanup between test files — source batch 30-guide

Set `testEnvironmentOptions.globalsCleanup` to `'on'` to clean up globals, keep the default `'soft'` for warnings, or use `'off'` to disable the feature. Use `protectProperties(globalThis.myCache)` from `jest-util` to protect a specific global object.

```js
export default {
  testEnvironmentOptions: {
    globalsCleanup: 'on',
  },
};
```

### Garbage collection for leak detection — source batch 30.1-30.3

`jest-leak-detector` lets you tune how aggressively it runs garbage collection for V8 heap snapshots. [Jest change #15793](https://github.com/jestjs/jest/pull/15793/)

## Fake timers and Temporal

### Fake-timer advancement — source batch 30.1-30.3

Use `jest.setTimerTickMode` to control how fake timers advance.

### Temporal in fake timers — source batch 30.4.0

`jest.advanceTimersByTime()` and `jest.advanceTimersByTimeAsync()` accept a `Temporal.Duration`. Both `jest.setSystemTime()` and the `now` option in `jest.useFakeTimers()` accept a `Temporal.Instant` or `Temporal.ZonedDateTime`, and fake timers can control `Temporal.Now` methods.

```js
jest.useFakeTimers({now: Temporal.Instant.from('2026-05-07T00:00:00Z')});
jest.advanceTimersByTime(Temporal.Duration.from({seconds: 1}));
```

## Group retries

### Retrying an entire describe block

Set `jest.retryTimes(2, {entireDescribe: true})` inside a `describe` block to retry the group when one of its tests fails.
