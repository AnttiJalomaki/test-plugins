# Configuration and Projects

## Configuration files and types

### Config-file paths in package.json — source batch 30.0.0

The `jest` field in `package.json` can point to a separate Jest configuration file.

```json
{
  "jest": "./config/jest.config.cjs"
}
```

### TypeScript config loading — source batch 30.0.0

Jest recognizes `jest.config.cts`. If Node is running with native TypeScript type stripping enabled, Jest can load a TypeScript config without a separate TypeScript loader.

### MTS configuration files — source batch 30.4.0

Jest recognizes `jest.config.mts` as a configuration file.

### TypeScript config module resolution — source batch 30.0.0

Jest can load its TypeScript config when the project's `tsconfig.json` uses `Node16`, `NodeNext`, or `Bundler` for `moduleResolution`.

### Configuration type exports — source batch 30.4.0

Import the configuration types from the public `jest` package.

```ts
import type {GlobalConfig, ProjectConfig} from 'jest';
```

## Multiple projects

### Project configuration options — source batch 30.0.0

Project configuration accepts `testTimeout` in milliseconds, along with `coverageReporters` and `reporters`.

### Per-project output settings — source batch 30.4.0

Set `verbose` or `silent` in an entry under `projects` to override the corresponding global setting for that project's tests.

### Project coverage configuration validation — source batch 30.4.0

Project configs can contain `collectCoverage` and `coverageProvider` without triggering a validation warning.

### Global settings in multi-project runs (30.5.1)

Jest warns if an individual project config sets `reporters`, `coverageReporters`, `workerIdleMemoryLimit`, `cwd`, `runnerOptions`, `maxWorkers`, or `coverageThreshold`. Put these settings in the root config (`--config` when supplied alongside `--projects`) or in the first `--projects` entry when there is no root config.

## Workers and custom runners

### Restarting workers after each task (30.0.5) — source batch 30.0.0

Set `workerIdleMemoryLimit: 0` to restart worker child processes after every completed task.

### Worker shutdown timeout — source batch 30.4.0

Set `workerGracefulExitTimeout` in the Jest configuration to control how long workers have to exit before Jest force-kills them.

### Custom runner options in 30.4.1 — source batch 30.4.0

Set `runner` to a tuple containing the runner path and an options object to pass options to a custom runner.

```js
module.exports = {
  runner: ['./custom-runner.cjs', {}],
};
```
