---
name: serde-knowledge-patch
description: Load for version-specific Serde and serde_json guidance on upgrading Rust dependencies, using derives, building documentation, and working with JSON values.
---

# Serde and serde_json

## References

- [Core Traits and Dependencies](references/core-traits-and-dependencies.md)
- [JSON Compatibility and Value APIs](references/json-compatibility-and-values.md)

## Upgrade checks

- [Dependency and Rust version changes](references/core-traits-and-dependencies.md#dependency-and-rust-version-changes)
- [Enum object key validation](references/json-compatibility-and-values.md#enum-object-key-validation)
- [JSON validation for `RawValue` deserialized from a map](references/json-compatibility-and-values.md#json-validation-for-rawvalue-deserialized-from-a-map)
- [JSON number formatting, comparisons, and precision](references/json-compatibility-and-values.md#json-numbers)

## Deprecations

- [`serde_if_integer128!` deprecation](references/core-traits-and-dependencies.md#deprecated-macro)
- [Deprecation warnings in derived implementations](references/core-traits-and-dependencies.md#deprecation-warnings-in-derived-implementations)

## Common workflows

- [Choose a Serde dependency or implement a custom deserializer](references/core-traits-and-dependencies.md#choosing-and-implementing-serde-traits)
- [Diagnose derive and trait-bound issues](references/core-traits-and-dependencies.md#derive-compatibility-and-diagnostics)
- [Build documentation for a crate that depends on Serde](references/core-traits-and-dependencies.md#building-documentation)
- [Work with JSON object maps](references/json-compatibility-and-values.md#json-object-maps)
- [Work with borrowed values and `RawValue`](references/json-compatibility-and-values.md#borrowed-and-raw-json-values)
- [Use `CompactFormatter` with generic code](references/json-compatibility-and-values.md#json-formatters)
- [Interpret JSON parsing and map-key errors](references/json-compatibility-and-values.md#json-parsing-and-map-key-errors)
