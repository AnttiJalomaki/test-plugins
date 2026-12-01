# Assertions, mocks, and snapshots

## Mock calls and TypeScript types

### Removed public mock types

Source: `30-guide`.

`MockFunctionMetadata`, `MockFunctionMetadataType`, and `SpyInstance` were removed from the public API. Use `jest.Spied<typeof target.method>` to annotate a spy on `target.method`.

### Mock path casing

Source: `30-guide`.

The path passed to `jest.mock()` must match the file's casing, including on case-insensitive file systems. For `filename.js`, use `jest.mock('./filename.js')`.

### Mock return values by argument

Source: `changelog`.

`mockFn.whenCalledWith(...args)` configures return values for calls with matching arguments. The argument list accepts asymmetric matchers, as in `mockFn.whenCalledWith(expect.any(String))`.

### Promise-returning mock overloads

Source: `changelog`.

The types for `mockResolvedValue()` and `mockRejectedValue()` account for Promise-returning overloads even when a later overload returns a non-Promise value.

### Exported matcher type (30.0.4)

Source: `30.0.0`.

TypeScript matcher integrations can import the `Inverse` type from `expect` to describe a `.not` branch.

### Matcher and function parameter types

Source: `changelog`.

TypeScript integrations can import `AsymmetricMatcher` and `FunctionParameters` from `@jest/expect-utils`.

## Assertions and expected failures

### Error instances in toThrow

Source: `30.0.0`.

When `toThrow` takes an instance of a custom error, a thrown error with the same message must also be an instance of that error class.

### Comparing structured clones

Source: `30.4.0`.

`toStrictEqual` can compare `structuredClone()` results across realms without failing solely because their constructors came from different realms.

### Assertion error identity

Source: `30.4.0`.

Test-file imports of `expect` or `@jest/expect` now share the same `JestAssertionError` class as the global `expect`.

### Snapshot assertions in expected-failure tests

Source: `30.0.0`.

A failing snapshot assertion can satisfy `test.failing` under `jest-circus`.

## Snapshot refresh and formatting

### Refreshing snapshots after upgrading

Source: `release-blog`.

Jest 30 replaces the `goo.gl` link in snapshot file headers. Run `npx jest --updateSnapshot` across the suite to refresh existing snapshot files, even when the serialized values are unchanged.

### Error causes in snapshots

Source: `30-guide`.

Snapshots of an `Error` now include its `cause` when present.

### Empty React children in snapshots

Source: `30-guide`.

The React snapshot serializer omits children whose value is an empty string.

### Buffer and view formatting

Source: `30-guide`.

Snapshots using `pretty-format` now show `ArrayBuffer` and `DataView` values in a human-readable format. Review the new output when updating affected snapshots.

### React 19 formatting

Source: `30.4.0`.

`pretty-format` supports React 19 values in snapshot and diagnostic output.

### Custom object serialization

Source: `30-guide`.

Use the matcher utilities' `SERIALIZABLE_PROPERTIES` hook to specify which properties of a custom object appear in snapshots and assertion errors. [Jest documentation](https://jestjs.io/docs/next/expect#serializable_properties)

### Prettier 3 for inline snapshots

Source: `30.0.0`.

Jest's inline snapshot formatter supports Prettier 3.

### Snapshot utilities for tooling

Source: `30.0.0`.

Jest provides shared snapshot utilities for tooling in `@jest/util-snapshot`.
