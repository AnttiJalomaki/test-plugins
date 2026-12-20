# JSON Compatibility and Value APIs

## Objects and maps

### Clone and debug JSON object iterators
Version boundary: Added in 1.0.143

The shared iterator returned by `serde_json::Map::iter()` implements `Clone` and `Debug`. Clone a partially consumed iterator to traverse the remaining entries independently, or format it with `{:?}`.

Source: <https://github.com/serde-rs/json/releases/tag/v1.0.143>

### Object key order in `no_std` builds
Version boundary: Added in 1.0.154

The `preserve_order` feature supports `no_std` builds, so JSON objects can retain insertion order there.

Source: <https://github.com/serde-rs/json/releases/tag/v1.0.154>

## Borrowed values and raw JSON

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

## Numbers and formatting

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

### Default for `CompactFormatter`
Version boundary: Added in 1.0.143

`serde_json::ser::CompactFormatter` implements `Default`, so it can be used with generic code that requires a default-constructible formatter.

Source: <https://github.com/serde-rs/json/releases>

## Deserialization errors

### Invalid UTF-8 error location
Version boundary: Changed in 1.0.153

When `serde_json` reports invalid UTF-8, the error location points to the first bad byte.

Source: <https://github.com/serde-rs/json/releases/tag/v1.0.153>

### UTF-8 in boolean map-key errors
Version boundary: Changed in 1.0.156

When deserializing a map key as `bool`, `serde_json` now emits valid UTF-8 in the error message.

Source: <https://github.com/serde-rs/json/releases>
