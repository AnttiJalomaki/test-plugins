# Reporting and Integrations

## Reporter callbacks and result data

### Test-case start timestamps — source batch 30.0.0

A reporter's `onTestCaseResult` hook receives the test case's start timestamp in `testCaseResult.startedAt`.

### Snapshot paths in custom reporters

Failure details passed to custom reporters now include the path to an external snapshot file for external snapshot failures.

### Console logs in verbose reporter results

Custom reporters can read buffered console output from `TestResult.console` with `verbose` enabled.

### Error causes in JSON failures — source batch 30.4.0

Both `jest-circus` and `jest-jasmine2` include `Error.cause` in the JSON test results' `failureMessages` output.

### Structured retry and unhandled errors

Reporter integrations can use `AssertionResult.retryMessages`, `Circus.RunResult.unhandledErrorsDetailed`, and `formatErrorStack` from `jest-message-util` to render nested causes and aggregate errors. The inner errors of an `AggregateError` also appear in `failureMessages`, `retryReasons`, and `unhandledErrors`.

## Coverage output and thresholds

### Terminal coverage with JSON test results — source batch 30.1-30.3

Jest prints the terminal coverage report while writing JSON test results to the file specified by `--outputFile`.

```sh
npx jest --coverage --json --outputFile=results.json
```

### Coverage thresholds for unmatched files — source batch 30.4.0

Jest applies the `global` coverage threshold to files outside the configured path and glob thresholds. Each path or glob threshold applies to its matching files.

## Tooling APIs and source maps

### Parsing CLI arguments from JavaScript — source batch 30.0.0

CLI integrations can import `buildArgv` from `jest-cli` to parse Jest arguments.

```js
import {buildArgv} from 'jest-cli';

const argv = await buildArgv(['--runInBand']);
```

### Custom sequencer context — source batch 30-guide

Jest supplies `globalConfig` and `contexts` to custom subclasses of `TestSequencer`.

### Programmatic runtime construction — source batch 30-guide

Pass `globalConfig` when constructing a Jest `Runtime`. The argument is required in Jest 30.

### Absolute Windows paths in source maps (30.5.2) — source batch 2026-09-jest-release-notes

Jest again honors absolute Windows paths in source-map `sources` entries and `sourceRoot`, so mapped locations can resolve to the original files. [Jest change #16439](https://github.com/jestjs/jest/pull/16439)
