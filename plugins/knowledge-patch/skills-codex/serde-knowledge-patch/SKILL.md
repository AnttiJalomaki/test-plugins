---
name: serde-knowledge-patch
description: "Serde"
---

# Serde Knowledge Patch

## Reference files

- [Core Traits and Dependencies](references/core-traits-and-dependencies.md)
- [JSON Compatibility and Value APIs](references/json-compatibility-and-values.md)

## Compatibility changes

- [Direct dependency on `serde_core`](references/core-traits-and-dependencies.md#direct-dependency-on-serde_core)
- [Minimum Serde version is 1.0.220](references/core-traits-and-dependencies.md#minimum-serde-version-is-10220)
- [`serde_derive` depends on `syn` 3](references/core-traits-and-dependencies.md#serde_derive-depends-on-syn-3)
- [Enum object key validation](references/json-compatibility-and-values.md#enum-object-key-validation)
- [Number formatting with `arbitrary_precision`](references/json-compatibility-and-values.md#number-formatting-with-arbitrary_precision)

## Deprecations

- [`serde_if_integer128!` deprecation](references/core-traits-and-dependencies.md#serde_if_integer128-deprecation)
- [Deprecation warnings in derived implementations](references/core-traits-and-dependencies.md#deprecation-warnings-in-derived-implementations)

## Common workflows

- [Depending on `serde_core` directly](references/core-traits-and-dependencies.md#depending-on-serde_core-directly)
- [Trait paths in compiler errors](references/core-traits-and-dependencies.md#trait-paths-in-compiler-errors)
- [Deserializer helper macro](references/core-traits-and-dependencies.md#deserializer-helper-macro)
- [Parse JSON objects directly into `Map`](references/json-compatibility-and-values.md#parse-json-objects-directly-into-map)
- [Deserialize directly from a JSON object map](references/json-compatibility-and-values.md#deserialize-directly-from-a-json-object-map)
- [Static `RawValue` literals](references/json-compatibility-and-values.md#static-rawvalue-literals)
- [`docsrs` across the dependency graph](references/core-traits-and-dependencies.md#docsrs-across-the-dependency-graph)
