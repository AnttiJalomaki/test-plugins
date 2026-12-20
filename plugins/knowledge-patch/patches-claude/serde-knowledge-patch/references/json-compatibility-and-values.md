# JSON Compatibility and Value APIs

## JSON parsing and map-key errors

### Enum object key validation
Version boundary: Changed in 1.0.150

`serde_json` now rejects non-string enum object keys.

Source: <https://github.com/serde-rs/json/releases/tag/v1.0.150>

### Invalid UTF-8 error location
Version boundary: Changed in 1.0.153

When `serde_json` reports invalid UTF-8, the error location points to the first bad byte.

Source: <https://github.com/serde-rs/json/releases/tag/v1.0.153>

### UTF-8 in boolean map-key errors
Version boundary: Changed in 1.0.156

When deserializing a map key as `bool`, `serde_json` now emits valid UTF-8 in the error message.

Source: <https://github.com/serde-rs/json/releases>

## JSON numbers

### Number formatting with `arbitrary_precision`
Version boundary: Changed in 1.0.149

With the `arbitrary_precision` feature enabled, `serde_json` aligns its number strings with `zmij`'s formatting. This can change the exact text of a number in tests that compare JSON byte for byte.

Source: <https://github.com/serde-rs/json/releases/tag/v1.0.149>

### Negative zero with `arbitrary_precision`
Version boundary: Changed in 1.0.152

With `arbitrary_precision` enabled, `serde_json` preserves the sign of the JSON number `-0`.

Source: <https://github.com/serde-rs/json/releases/tag/v1.0.152>

### Comparison with `f32::INFINITY`
Version boundary: Changed in 1.0.152

Large finite non-integer JSON numbers compare unequal to `f32::INFINITY`.

Source: <https://github.com/serde-rs/json/releases/tag/v1.0.152>

### Arbitrary precision when deserializing `Number` from `Value`
Version boundary: Changed in 1.0.155

With `serde_json`’s `arbitrary_precision` feature enabled, deserializing a `serde_json::Number` from a `serde_json::Value` preserves the number’s precision.

Source: <https://github.com/serde-rs/json/releases>

## JSON object maps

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

### Clone and debug JSON object iterators
Version boundary: Added in 1.0.143

The shared iterator returned by `serde_json::Map::iter()` implements `Clone` and `Debug`. Clone a partially consumed iterator to traverse the remaining entries independently, or format it with `{:?}`.

Source: <https://github.com/serde-rs/json/releases/tag/v1.0.143>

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

### Object key order in `no_std` builds
Version boundary: Added in 1.0.154

The `preserve_order` feature supports `no_std` builds, so JSON objects can retain insertion order there.

Source: <https://github.com/serde-rs/json/releases/tag/v1.0.154>

## Borrowed and raw JSON values

### Default for borrowed JSON values
Version boundary: Added in 1.0.142

`&serde_json::Value` implements `Default`, so `Option<&Value>::unwrap_or_default()` can fall back to a borrowed default value.

```rust
use serde_json::Value;

fn value_or_default(value: Option<&Value>) -> &Value {
    value.unwrap_or_default()
}
```

Source: <https://github.com/serde-rs/json/releases/tag/v1.0.142>

### Static `RawValue` literals
Version boundary: Added in 1.0.134

With serde_json's `raw_value` feature enabled, `serde_json::value::RawValue` provides the associated constants `NULL`, `TRUE`, and `FALSE` for the JSON literals `null`, `true`, and `false`. You can use them in constant expressions.

```rust
use serde_json::value::RawValue;

const FALLBACK: &RawValue = RawValue::NULL;
```

Source: <https://github.com/serde-rs/json/releases/tag/v1.0.134>

### Unchecked `RawValue` construction
Version boundary: Added in 1.0.151

`serde_json::value::RawValue::from_string_unchecked` constructs a `RawValue` from a `String` without checking that the string is valid JSON.

Source: <https://github.com/serde-rs/json/releases/tag/v1.0.151>

### JSON validation for `RawValue` deserialized from a map
Version boundary: Changed in 1.0.157

When deserializing a `RawValue` from a `serde_json::Map`, `serde_json` validates the raw contents and rejects invalid JSON.

Source: <https://github.com/serde-rs/json/releases>

### Stack overflow when deserializing nested `RawValue`
Version boundary: Changed in 1.0.157

`serde_json` prevents a stack overflow that could occur when deserializing nested `RawValue` values.

Source: <https://github.com/serde-rs/json/releases>

## JSON formatters

### Default for `CompactFormatter`
Version boundary: Added in 1.0.143

`serde_json::ser::CompactFormatter` implements `Default`, so it can be used with generic code that requires a default-constructible formatter.

Source: <https://github.com/serde-rs/json/releases>
