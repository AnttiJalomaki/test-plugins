# Migration and Compatibility

## Platform and dependency requirements

### Node.js 19 and 21 support

Jest 30 drops support for Node.js 19 and 21. Update any CI jobs and local environments that still use either release before upgrading.

### Babel peer dependency floor — source batch 30.0.0

Both `babel-jest` and `babel-preset-jest` now require `@babel/core` in the `^7.11` range.

## Package and API migrations

### Package imports for tools and plugins — source batch 30-guide

Jest packages expose ESM entry points through `exports`. Migrate private imports such as `jest-runner/build/testWorker` to documented package exports, since bundling removed internal file paths.

### Removed REPL package (30.0.1) — source batch 30.0.0

Jest removed and deprecated the `jest-repl` package in 30.0.1.

### Removed public mock types — source batch 30-guide

`MockFunctionMetadata`, `MockFunctionMetadataType`, and `SpyInstance` were removed from the public API. Use `jest.Spied<typeof target.method>` to annotate a spy on `target.method`.

### Source map callsite lookup

The standalone `getCallsite` export from `@jest/source-map` is deprecated. Use `getCallsite` on a `SourceMapSupport` instance.

## Environments and file patterns

### Custom jsdom environments — source batch 30-guide

The jsdom upgrade can break tests that mock `window.location`. Use `@jest/environment-jsdom-abstract` to compose a custom environment with your own jsdom implementation.

### jsdom 27 in custom environments — source batch 30.1-30.3

A custom environment based on `@jest/environment-jsdom-abstract` can use jsdom 27 as its implementation.

### jsdom types for custom environments

`@jest/environment-jsdom-abstract` now declares `@types/jsdom` as a peer dependency. Include it when installing the package for a custom environment.

### Glob matching — source batch 30-guide

Jest's `glob` dependency is now v10. Check brace expansions and extglobs if a glob-based file pattern changes behavior after upgrading.
