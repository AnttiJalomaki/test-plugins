---
name: serde-knowledge-patch
description: "Serde"
---

# Serde knowledge patch

## Reference index

- [Core Traits and Dependencies](references/core-traits-and-dependencies.md) covers trait paths, derive behavior, deserializer forwarding, and documentation builds.
- [JSON Compatibility and Value APIs](references/json-compatibility-and-values.md) covers objects and maps, borrowed values and `RawValue`, number handling, formatters, and deserialization errors.

## Compatibility changes and deprecations

### Enum object key validation
Version boundary: Changed in 1.0.150

`serde_json` now rejects non-string enum object keys.

Source: <https://github.com/serde-rs/json/releases/tag/v1.0.150>

### Direct dependency on `serde_core`
Version boundary: Changed in 1.0.144

`serde_json` now depends directly on `serde_core` for the Serde traits it uses, replacing its direct dependency on `serde`.

Source: <https://github.com/serde-rs/json/releases/tag/v1.0.144>

### Minimum Serde version is 1.0.220
Version boundary: Changed in 1.0.145

`serde_json` 1.0.145 requires `serde` 1.0.220 or later.

Source: <https://github.com/serde-rs/json/releases/tag/v1.0.145>

### Serde’s minimum Rust version
Version boundary: Changed in 1.0.230

The `serde` crate’s declared minimum Rust version (`rust-version`) now matches `serde_derive`’s.

Source: <https://github.com/serde-rs/serde/releases>

### `serde_if_integer128!` deprecation
Version boundary: Deprecated in 1.0.221

Code that uses `serde::serde_if_integer128!` to conditionally include `i128` or `u128` support can now trigger a deprecation warning.

Source: <https://github.com/serde-rs/serde/releases/tag/v1.0.221>

## Common workflows

### Depending on `serde_core` directly
Version boundary: Added in 1.0.220

Crates that derive `Serialize` or `Deserialize` must depend on `serde`. Crates that handwrite Serde implementations or only use the traits as bounds may depend directly on `serde_core` or use `serde`, which re-exports the same traits and is the recommended choice if in doubt.

Source: <https://docs.rs/serde_core/latest/serde_core/>

### Parse JSON objects directly into `Map`
Version boundary: Added in 1.0.143

`serde_json::Map<String, Value>` implements `FromStr`, so you can parse a JSON object string directly into a map with `.parse()`.

```rust
use serde_json::{Map, Value};

fn main() -> Result<(), serde_json::Error> {
    let object: Map<String, Value> = r#"{"enabled":true}"#.parse()?;
    assert_eq!(object.get("enabled"), Some(&Value::Bool(true)));
    Ok(())
}
```

Source: <https://github.com/serde-rs/json/releases/tag/v1.0.143>

### Deserialize directly from a JSON object map
Version boundary: Added in 1.0.131

Both `serde_json::Map<String, Value>` and `&Map<String, Value>` implement `serde::Deserializer` and `serde::de::IntoDeserializer`. Pass either form directly to a type's `Deserialize::deserialize` method.

```rust
use serde::Deserialize;
use serde_json::{Map, Value};

#[derive(Deserialize)]
struct Settings {
    enabled: bool,
}

fn main() -> Result<(), serde_json::Error> {
    let mut object = Map::new();
    object.insert("enabled".into(), Value::Bool(true));

    assert!(Settings::deserialize(&object)?.enabled);
    assert!(Settings::deserialize(object)?.enabled);
    Ok(())
}
```

Source: <https://github.com/serde-rs/json/releases/tag/v1.0.131>
