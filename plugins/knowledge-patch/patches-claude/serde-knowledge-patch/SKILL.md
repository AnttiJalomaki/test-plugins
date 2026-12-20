---
name: serde-knowledge-patch
description: Use when checking Serde and serde_json version compatibility or working with Serde traits, derives, and JSON value APIs.
---

# Serde knowledge patch

## References

- [Core Traits and Dependencies](references/core-traits-and-dependencies.md)
- [JSON Compatibility and Value APIs](references/json-compatibility-and-values.md)

## Compatibility changes and deprecations

- [Minimum Serde version is 1.0.220](references/core-traits-and-dependencies.md#minimum-serde-version-is-10220)
- [Enum object key validation](references/json-compatibility-and-values.md#enum-object-key-validation)
- [`serde_if_integer128!` deprecation](references/core-traits-and-dependencies.md#serde_if_integer128-deprecation)
- [Direct dependency on `serde_core`](references/core-traits-and-dependencies.md#direct-dependency-on-serde_core)
- [`serde_derive` depends on `syn` 3](references/core-traits-and-dependencies.md#serde_derive-depends-on-syn-3)
- [Number formatting with `arbitrary_precision`](references/json-compatibility-and-values.md#number-formatting-with-arbitrary_precision)
- [Negative zero with `arbitrary_precision`](references/json-compatibility-and-values.md#negative-zero-with-arbitrary_precision)
- [Comparison with `f32::INFINITY`](references/json-compatibility-and-values.md#comparison-with-f32infinity)
- [Invalid UTF-8 error location](references/json-compatibility-and-values.md#invalid-utf-8-error-location)
- [`serialize_with` with Rust 2024 spans](references/core-traits-and-dependencies.md#serialize_with-with-rust-2024-spans)
- [Deprecation warnings in derived implementations](references/core-traits-and-dependencies.md#deprecation-warnings-in-derived-implementations)

## Common workflows

- [Depending on `serde_core` directly](references/core-traits-and-dependencies.md#depending-on-serde_core-directly)
- [Trait paths in compiler errors](references/core-traits-and-dependencies.md#trait-paths-in-compiler-errors)
- [Deserializer helper macro](references/core-traits-and-dependencies.md#deserializer-helper-macro)
- [`docsrs` across the dependency graph](references/core-traits-and-dependencies.md#docsrs-across-the-dependency-graph)
- [Parse JSON objects directly into `Map`](references/json-compatibility-and-values.md#parse-json-objects-directly-into-map)
- [Deserialize directly from a JSON object map](references/json-compatibility-and-values.md#deserialize-directly-from-a-json-object-map)
- [Clone and debug JSON object iterators](references/json-compatibility-and-values.md#clone-and-debug-json-object-iterators)
- [Default for borrowed JSON values](references/json-compatibility-and-values.md#default-for-borrowed-json-values)
- [Object key order in `no_std` builds](references/json-compatibility-and-values.md#object-key-order-in-no_std-builds)
- [Default for `CompactFormatter`](references/json-compatibility-and-values.md#default-for-compactformatter)
- [Static `RawValue` literals](references/json-compatibility-and-values.md#static-rawvalue-literals)
- [Unchecked `RawValue` construction](references/json-compatibility-and-values.md#unchecked-rawvalue-construction)
