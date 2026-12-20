# JSON Compatibility and Value APIs

## Handle parsing and numeric compatibility

### String keys in enum objects

(Source batch: `1.0.150`.)

When deserializing an externally tagged enum from a JSON object, `serde_json`
now rejects non-string keys. Quote the variant name, as in `{"Count": 3}`.

### Number formatting with `arbitrary_precision`

(Source batch: `1.0.149`.)

With the `arbitrary_precision` feature enabled, `serde_json` now aligns its
number strings with `zmij`’s formatting. Tests that compare JSON number strings
byte for byte may need updated expectations.

### Negative zero with `arbitrary_precision`

(Source batch: `2026-10-serde-rs-json-release-notes`.)

With `arbitrary_precision` enabled, `serde_json` 1.0.152 preserves the negative
sign when parsing the JSON number `-0`.

### Comparing JSON numbers with `f32::INFINITY`

(Source batch: `2026-10-serde-rs-json-release-notes`.)

In `serde_json` 1.0.152, large finite non-integer numbers in a `Value` compare
unequal to `f32::INFINITY` even when converting them to `f32` would overflow.

### Location of invalid UTF-8 errors

(Source batch: `2026-10-serde-rs-json-release-notes`.)

In `serde_json` 1.0.153, parsing errors for invalid UTF-8 point to the first bad
byte. Tests that assert the error location may need updated expectations.

## Work with borrowed JSON values

### Borrowed JSON values implement `Default`

(Source batch: `1.0.142`.)

`&serde_json::Value` implements `Default`, so a missing field lookup can use
`unwrap_or_default()` and return a borrowed value.

```rust
use serde_json::{json, Value};

let settings = json!({});
let timeout: &Value = settings.get("timeout").unwrap_or_default();
```

## Parse, deserialize, and iterate object maps

### Parse JSON objects directly into `Map`

(Source batch: `1.0.143`.)

`serde_json::Map<String, Value>` implements `FromStr`, so you can call
`.parse()` on JSON object text.

```rust
use serde_json::{Map, Value};

let fields: Map<String, Value> = r#"{"enabled":true}"#.parse().unwrap();
```

### Deserialize directly from a JSON object map

(Source batch: `serde-json-value-apis`.)

Since `serde_json` 1.0.131, both `Map<String, Value>` and `&Map<String, Value>`
implement `Deserializer` and `IntoDeserializer`. Pass a map directly to
`Deserialize::deserialize`, or pass a reference to keep the map available for
reuse.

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

### Clone and debug JSON object iterators

(Source batch: `1.0.143`.)

The iterator returned by `serde_json::Map::iter()` implements `Clone` and
`Debug`. Cloning it gives you an independent iterator over the remaining entries
from the same position.

## Use raw JSON values

### Construct `RawValue` without JSON validation

(Source batch: `1.0.151`.)

With the `raw_value` feature enabled,
`serde_json::value::RawValue::from_string_unchecked` wraps an owned `String` as
raw JSON without validating it. Use it only when the string is already known to
contain exactly one valid JSON value.

### Static `RawValue` literals

(Source batch: `serde-json-value-apis`.)

With the `raw_value` feature, `serde_json` 1.0.134 adds `RawValue::NULL`,
`RawValue::TRUE`, and `RawValue::FALSE`. Each is a `&'static RawValue` that can
be used directly where a raw JSON literal is required.

```rust
use serde_json::value::RawValue;

let raw: &'static RawValue = RawValue::FALSE;
assert_eq!(raw.get(), "false");
```

## Preserve object key order without the standard library

### Preserve object key order in `no_std` builds

(Source batch: `2026-10-serde-rs-json-release-notes`.)

Starting in `serde_json` 1.0.154, `preserve_order` keeps JSON object keys in
insertion order in `no_std` builds. Disable default features and enable `alloc`
and `preserve_order`.

```toml
[dependencies]
serde_json = { version = "1.0.154", default-features = false, features = ["alloc", "preserve_order"] }
```
