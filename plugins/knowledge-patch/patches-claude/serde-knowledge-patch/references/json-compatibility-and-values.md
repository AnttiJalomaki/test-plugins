# JSON Compatibility and Value APIs

## Quote keys in externally tagged enum objects

Since `serde_json` 1.0.150, deserializing an externally tagged enum from
a JSON object rejects non-string keys. Quote the variant name, as in
`{"Count": 3}`.

## Check number behavior

### Number strings with arbitrary precision

With `arbitrary_precision` enabled, `serde_json` 1.0.149 aligns its number
strings with `zmij`'s formatting. Tests that compare JSON number strings
byte for byte may need updated expectations.

### Negative zero with arbitrary precision

With `arbitrary_precision` enabled, `serde_json` 1.0.152 preserves the
negative sign when parsing the JSON number `-0`
(batch `2026-10-serde-rs-json-release-notes`).

### Compare finite numbers with infinity

In `serde_json` 1.0.152, large finite non-integer numbers in a `Value`
compare unequal to `f32::INFINITY` even when converting them to `f32`
would overflow (batch `2026-10-serde-rs-json-release-notes`).

## Check invalid UTF-8 error locations

In `serde_json` 1.0.153, parsing errors for invalid UTF-8 point to the
first bad byte. Tests that assert the error location may need updated
expectations (batch `2026-10-serde-rs-json-release-notes`).

## Use a borrowed default for a missing field

Since `serde_json` 1.0.142, `&serde_json::Value` implements `Default`,
so a missing field lookup can use `unwrap_or_default()` and return
a borrowed value.

```rust
use serde_json::{json, Value};

let settings = json!({});
let timeout: &Value = settings.get("timeout").unwrap_or_default();
```

## Work with JSON object maps

### Parse object text into a map

Since `serde_json` 1.0.143, `serde_json::Map<String, Value>` implements
`FromStr`, so you can call `.parse()` on JSON object text.

```rust
use serde_json::{Map, Value};

let fields: Map<String, Value> = r#"{"enabled":true}"#.parse().unwrap();
```

### Deserialize from an owned or borrowed map

Since `serde_json` 1.0.131, both `Map<String, Value>` and
`&Map<String, Value>` implement `Deserializer` and `IntoDeserializer`.
Pass a map directly to `Deserialize::deserialize`, or pass a reference
to keep the map available for reuse (batch `serde-json-value-apis`).

```rust
use serde::Deserialize;
use serde_json::{Map, Value};

#[derive(Deserialize)]
struct Config {
    enabled: bool,
}

let fields: Map<String, Value> = serde_json::from_str(r#"{"enabled":true}"#).unwrap();
let config = Config::deserialize(&fields).unwrap();
assert!(config.enabled);
assert!(fields.contains_key("enabled"));
```

### Clone and debug object iterators

Since `serde_json` 1.0.143, the iterator returned by
`serde_json::Map::iter()` implements `Clone` and `Debug`.
Cloning it gives an independent iterator over the remaining entries
from the same position.

## Work with raw JSON

### Use static raw literals

With the `raw_value` feature, `serde_json` 1.0.134 adds `RawValue::NULL`,
`RawValue::TRUE`, and `RawValue::FALSE`. Each is a `&'static RawValue`
usable directly where a raw JSON literal is required
(batch `serde-json-value-apis`).

```rust
use serde_json::value::RawValue;

let raw: &'static RawValue = RawValue::FALSE;
assert_eq!(raw.get(), "false");
```

### Wrap an owned string without JSON validation

With `raw_value` enabled, `serde_json` 1.0.151 provides
`serde_json::value::RawValue::from_string_unchecked`, which wraps an
owned `String` as raw JSON without validating it. Use it only when
the string is already known to contain exactly one valid JSON value.

## Preserve object key order in no_std builds

Starting in `serde_json` 1.0.154, `preserve_order` keeps JSON object keys
in insertion order in `no_std` builds. Disable default features and
enable `alloc` and `preserve_order`
(batch `2026-10-serde-rs-json-release-notes`).

```toml
[dependencies]
serde_json = { version = "1.0.154", default-features = false, features = ["alloc", "preserve_order"] }
```
