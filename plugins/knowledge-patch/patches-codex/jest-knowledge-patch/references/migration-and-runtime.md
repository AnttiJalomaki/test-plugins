# Migration and runtime

## Runtime support

### Node.js 19 and 21 support

Source: `upgrade-guide`.

Jest 30 drops support for Node.js 19 and 21. Update any CI jobs and local environments that still use either release before upgrading.

## Public packages and runtime integrations

### Package imports for tools and plugins

Source: `30-guide`.

Jest packages expose ESM entry points through `exports`. Migrate private imports such as `jest-runner/build/testWorker` to documented package exports, since bundling removed internal file paths.

### Removed REPL package (30.0.1)

Source: `30.0.0`.

Jest removed and deprecated the `jest-repl` package in 30.0.1.

### Programmatic runtime construction

Source: `30-guide`.

Pass `globalConfig` when constructing a Jest `Runtime`. The argument is required in Jest 30.

### Custom sequencer context

Source: `30-guide`.

Jest supplies `globalConfig` and `contexts` to custom subclasses of `TestSequencer`.

## Test sandbox APIs

### Node loader hooks inside tests

Source: `changelog`.

Calls to `module.register()` and `module.registerHooks()` inside tests now throw because those hooks would attach to the loader running Jest itself.

### Built-in modules from the test sandbox

Source: `changelog`.

Inside a test, `process.getBuiltinModule('process')` returns the sandbox's `process`, and `process.getBuiltinModule('node:module')` returns the sandbox's hooked module API.

## Source maps and leak detection

### Source map callsite lookup

Source: `changelog`.

The standalone `getCallsite` export from `@jest/source-map` is deprecated. Use `getCallsite` on a `SourceMapSupport` instance.

### Absolute Windows paths in source maps (30.5.2)

Source: `2026-09-jest-release-notes`.

Jest again honors absolute Windows paths in source-map `sources` entries and `sourceRoot`, so mapped locations can resolve to the original files. [Jest change #16439](https://github.com/jestjs/jest/pull/16439)

### Garbage collection for leak detection

Source: `30.1-30.3`.

`jest-leak-detector` lets you tune how aggressively it runs garbage collection for V8 heap snapshots. [Jest change #15793](https://github.com/jestjs/jest/pull/15793/)
