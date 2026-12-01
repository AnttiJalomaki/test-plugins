# Configuration and CLI

## Configuration files and public types

### Config-file paths in package.json

Source: `30.0.0`.

The `jest` field in `package.json` can point to a separate Jest configuration file.

```json
{
  "jest": "./config/jest.config.cjs"
}
```

### TypeScript config loading

Source: `30.0.0`.

Jest recognizes `jest.config.cts`. If Node is running with native TypeScript type stripping enabled, Jest can load a TypeScript config without a separate TypeScript loader.

### MTS configuration files

Source: `30.4.0`.

Jest recognizes `jest.config.mts` as a configuration file.

### TypeScript config module resolution

Source: `30.0.0`.

Jest can load its TypeScript config when the project's `tsconfig.json` uses `Node16`, `NodeNext`, or `Bundler` for `moduleResolution`.

### Configuration type exports

Source: `30.4.0`.

Import the configuration types from the public `jest` package.

```ts
import type {GlobalConfig, ProjectConfig} from 'jest';
```

## Project settings

### Project configuration options

Source: `30.0.0`.

Project configuration accepts `testTimeout` in milliseconds, along with `coverageReporters` and `reporters`.

### Global settings in multi-project runs (30.5.1)

Source: `changelog`.

Jest warns if an individual project config sets `reporters`, `coverageReporters`, `workerIdleMemoryLimit`, `cwd`, `runnerOptions`, `maxWorkers`, or `coverageThreshold`. Put these settings in the root config (`--config` when supplied alongside `--projects`) or in the first `--projects` entry when there is no root config.

### Per-project output settings

Source: `30.4.0`.

Set `verbose` or `silent` in an entry under `projects` to override the corresponding global setting for that project's tests.

### Project coverage configuration validation

Source: `30.4.0`.

Project configs can contain `collectCoverage` and `coverageProvider` without triggering a validation warning.

## Test selection and file discovery

### Required CLI flag values

Source: `30-guide`.

Jest rejects value-taking flags when their arguments are missing. For example, use `--maxWorkers=50%` or `--selectProjects unit`.

### CLI test-path patterns

Source: `30.0.0`.

The CLI flag is now `--testPathPatterns` and can be repeated to supply multiple patterns. Jest matches relative CLI patterns against test paths relative to the project root.

```sh
npx jest --testPathPatterns=unit --testPathPatterns=integration
```

### Programmatic watch path filters

Source: `30-guide`.

Programmatic watch callers that supplied `testPathPattern` now need to pass a `TestPathPatterns` instance.

### Custom test file filters

Source: `30-guide`.

A module passed to `--filter` must return an object with a `filtered` array of test paths.

```js
module.exports = testPaths => ({
  filtered: testPaths.filter(path => path.endsWith('.unit.test.js')),
});
```

### Default discovery for module-format test files

Source: `upgrade-guide`.

Jest 30's default `testMatch` finds test files ending in `.mjs`, `.cjs`, `.mts`, and `.cts` when their names follow the usual test naming conventions, for example `smoke.test.mjs`.

### Single-string testMatch (30.0.5)

Source: `30.0.0`.

As of 30.0.5, `testMatch` accepts a single glob string, for example `testMatch: '**/*.unit.test.js'`.

### Glob matching

Source: `30-guide`.

Jest's `glob` dependency is now v10. Check brace expansions and extglobs if a glob-based file pattern changes behavior after upgrading.

### Rerunning files that failed to load or compile

Source: `30.1-30.3`.

`jest --onlyFailures` includes test files whose previous run failed during loading or compilation.

## Listing and collecting tests

### Saving the test list

Source: `30.0.0`.

Use `--outputFile` with `--listTests` to save the discovered test paths.

```sh
npx jest --listTests --json --outputFile=tests.json
```

### Discovering individual tests

Source: `30.4.0`.

Use `--collect-tests` to discover and list individual tests without running their bodies.

```sh
npx jest --collect-tests
```

### Expanded test collection results

Source: `changelog`.

`--collectTests` expands `test.each` and `describe.each` and reports status counts that account for `--testNamePattern` and focused tests such as `.only` or `fdescribe`. The `wouldRun` flag identifies which collected tests would execute in a real run.

## Coverage output and thresholds

### Terminal coverage with JSON test results

Source: `30.1-30.3`.

Jest prints the terminal coverage report while writing JSON test results to the file specified by `--outputFile`.

```sh
npx jest --coverage --json --outputFile=results.json
```

### Coverage thresholds for unmatched files

Source: `30.4.0`.

Jest applies the `global` coverage threshold to files outside the configured path and glob thresholds. Each path or glob threshold applies to its matching files.

## CLI integrations and version reporting

### Parsing CLI arguments from JavaScript

Source: `30.0.0`.

CLI integrations can import `buildArgv` from `jest-cli` to parse Jest arguments.

```js
import {buildArgv} from 'jest-cli';

const argv = await buildArgv(['--runInBand']);
```

### CLI version reporting (30.5.2)

Source: `2026-09-jest-release-notes`.

`jest --version` now reports the installed Jest release. Earlier builds affected by this bug could report the previous release. [Jest change #16422](https://github.com/jestjs/jest/pull/16422)
