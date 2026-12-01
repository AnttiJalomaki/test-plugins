# Matchers, Mocks, and Snapshots

## Assertion behavior and types

### Error instances in toThrow — source batch 30.0.0

When `toThrow` takes an instance of a custom error, a thrown error with the same message must also be an instance of that error class.

### Comparing structured clones — source batch 30.4.0

`toStrictEqual` can compare `structuredClone()` results across realms without failing solely because their constructors came from different realms.

### Assertion error identity — source batch 30.4.0

Test-file imports of `expect` or `@jest/expect` now share the same `JestAssertionError` class as the global `expect`.

### Exported matcher type (30.0.4) — source batch 30.0.0

TypeScript matcher integrations can import the `Inverse` type from `expect` to describe a `.not` branch.

### Matcher and function parameter types

TypeScript integrations can import `AsymmetricMatcher` and `FunctionParameters` from `@jest/expect-utils`.

## Mock behavior and types

### Mock path casing — source batch 30-guide

The path passed to `jest.mock()` must match the file's casing, including on case-insensitive file systems. For `filename.js`, use `jest.mock('./filename.js')`.

### Mock return values by argument

`mockFn.whenCalledWith(...args)` configures return values for calls with matching arguments. The argument list accepts asymmetric matchers, as in `mockFn.whenCalledWith(expect.any(String))`.

### Promise-returning mock overloads

The types for `mockResolvedValue()` and `mockRejectedValue()` account for Promise-returning overloads even when a later overload returns a non-Promise value.

## Table-driven titles and JSON values

### Test-case numbering in titles — source batch 30.0.0

In printf-style `test.each` titles, `%$` inserts the one-based test-case number.

```js
test.each([[2, 4], [3, 9]])('case %$: square of %i', (value, square) => {
  expect(value ** 2).toBe(square);
});
```

### Literal column names in table-driven tests (`main`)

`$variable` title interpolation treats regex metacharacters in column names literally. For example, `test.each([{'count(*)': 2}])('count is $count(*)', row => expect(row['count(*)']).toBe(2))` works with a column named `count(*)`.

### BigInt in JSON output and test titles

Jest serializes BigInt values such as `4n` as strings like `"4n"` in JSON test results and when formatting `%j` titles, including when a BigInt is nested in an object.

## Snapshot maintenance and formatting

### Refreshing snapshots after upgrading

Jest 30 replaces the `goo.gl` link in snapshot file headers. Run `npx jest --updateSnapshot` across the suite to refresh existing snapshot files, even when the serialized values are unchanged.

### Error causes in snapshots — source batch 30-guide

Snapshots of an `Error` now include its `cause` when present.

### Empty React children in snapshots — source batch 30-guide

The React snapshot serializer omits children whose value is an empty string.

### Buffer and view formatting — source batch 30-guide

Snapshots using `pretty-format` now show `ArrayBuffer` and `DataView` values in a human-readable format. Review the new output when updating affected snapshots.

### React 19 formatting — source batch 30.4.0

`pretty-format` supports React 19 values in snapshot and diagnostic output.

### Prettier 3 for inline snapshots — source batch 30.0.0

Jest's inline snapshot formatter supports Prettier 3.

### Snapshot assertions in expected-failure tests — source batch 30.0.0

A failing snapshot assertion can satisfy `test.failing` under `jest-circus`.

### Custom object serialization — source batch 30-guide

Use the matcher utilities' `SERIALIZABLE_PROPERTIES` hook to specify which properties of a custom object appear in snapshots and assertion errors. [Jest documentation](https://jestjs.io/docs/next/expect#serializable_properties)

### Snapshot utilities for tooling — source batch 30.0.0

Jest provides shared snapshot utilities for tooling in `@jest/util-snapshot`.
