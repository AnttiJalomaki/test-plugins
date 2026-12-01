# PHP, Ruby, and Rust

## PHP runtime APIs and scalar behavior

### PHP runtime class names (34.0-announcement)

Replace `Google\Protobuf\Field_Kind` with `Google\Protobuf\Field\Kind`, `Google\Protobuf\Field_Cardinality` with `Google\Protobuf\Field\Cardinality`, and `Google\Protobuf\Internal\RepeatedField` with `Google\Protobuf\RepeatedField`.

### PHP scalar defaults (34.0-announcement)

The PHP runtime is slated to honor declared scalar defaults in proto2 and Editions. Review code that relied on the runtime silently ignoring those defaults.

### PHP null string assignments (34.0-announcement)

The pure-PHP runtime is slated to reject `null` for string fields, matching the upb-backed runtime.

### PHP setter parameter types (34.0)

Generated PHP setters now declare parameter types and use PHP’s argument type checks in place of redundant `GPBUtil` checks.

### PHP field presence (34.0)

Use `hasPresence()` to check whether a field tracks presence. The previous `hasOptionalKeyword()` helper was removed.

## PHP serialization and schema generation

### PHP JSON validation (34.0-announcement)

The parser is slated to reject out-of-range values, non-integer numbers for integer fields, multiple fields from the same oneof, and non-string values for string fields. The serializer is slated to reject `Infinity` and `NaN` as numeric values.

### PHP JSON default-value emission (34.0)

PHP’s JSON serializer has a print option to emit default-valued fields.

### PHP binary recursion limits (36.0)

Both PHP runtimes accept an optional recursion limit in `mergeFromString()` and `serializeToString()`. Pass it to bound the depth of nested messages during binary parsing and serialization. [Recursion limit](https://github.com/protocolbuffers/protobuf/pull/27874)

```php
$message->mergeFromString($input, 64);
$output = $message->serializeToString(64);
```

### Pure-PHP binary input size limit (36.0)

The pure-PHP `CodedInputStream` removes `total_bytes_limit`. Enforce any application-specific byte limit on the payload before parsing. [Limit removal](https://github.com/protocolbuffers/protobuf/commit/e171c67582a00aef3a04449f05273f31929a8250)

### PHP generator rejects Edition 2026 (protobuf-releases)

The PHP generator in v36.0-rc2 rejects schemas that declare `edition = "2026"`. [PHP edition check](https://github.com/protocolbuffers/protobuf/commit/020b9dbf530de51603344f73c021db1f9da96dea)

## Ruby runtime and generated signatures

### JRuby FFI default (30.0)

JRuby now uses the FFI implementation by default.

### Ruby RBS generation (34.0)

The Ruby generator can emit companion `.rbs` signatures for use with Ruby type checkers.

### Ruby oversized payload handling (35.0-update-2)

The Ruby C extension now handles payloads over 2 GB gracefully when rejecting them. [Payload handling change](https://github.com/protocolbuffers/protobuf/commit/918ad5bff3f174a417dded6b58ceab4cf6720e65)

## Rust distribution and generated type paths

### Crate versions and runtime re-exports (36.0; 36.1)

(36.0) From 36.0, crates.io release versions drop the `-release` suffix, and the `google-protobuf` crate re-exports the Rust API under a `0.x.y` version. Update Cargo version pins accordingly. [Version suffix](https://github.com/protocolbuffers/protobuf/commit/e7b3391b436adf78d3cd4b8a972b397b7ead32b1) [Re-export](https://github.com/protocolbuffers/protobuf/commit/96e772fb8719501dd688d96179a6f0ca33c1c472)

(36.1) The `google-protobuf` crate now provides the Rust runtime API, and the `protobuf` crate re-exports it. [Crate dependency change](https://github.com/protocolbuffers/protobuf/commit/fbf3069a7a29be3ecda2cea3455ec26895d3f81f)

### Generated view and sibling message collisions (34.0; 35.0-update-2)

(34.0) The Rust generator disambiguates a message’s generated view type when a sibling enum in the same scope has that name, as with a message `Xyz` and enum `XyzView`.

(35.0-update-2) With two sibling messages declared as `Xyz` and `XyzView`, the Rust generator mangles the name of the declared `XyzView` message. Update references to that generated message type after regenerating. [Name mangling rule](https://github.com/protocolbuffers/protobuf/commit/63d6ef01b0e669333dda6fd91728862725c38968)

### Rust generated types in public file modules (2026-09-protocolbuffers-protobuf-release-notes)

The Rust generator exposes each generated file module publicly and uses it in canonical type paths. When symbols from different `.proto` files collide within one crate, use the generated file module to qualify each type because the generator can omit the conflicting crate-root re-exports. [Public modules](https://github.com/protocolbuffers/protobuf/commit/7ed8a4bd72ba92b741fae08d6f05cbf987b7bcf1) [Canonical paths](https://github.com/protocolbuffers/protobuf/commit/7390c85c5ce3707ab236aeb511eeeaba49c2f4fa) [Collision handling](https://github.com/protocolbuffers/protobuf/commit/30780158a07394a22eba3d57527ef32cac795e76)

```rust
use generated_protos::first_file_module::Record as FirstRecord;
use generated_protos::second_file_module::Record as SecondRecord;
```

## Rust accessors, traits, and mutable messages

### Rust optional accessors (35.0)

Generated `*_opt()` accessors now return Rust's standard `Option`. Change explicit `protobuf::Optional` types and match on `Some(value)` and `None`.

### Rust singular-field trait (35.0)

Use the new `Singular` trait to constrain generic code to types supported as singular protobuf fields.

### Rust map traits (35.0)

Replace `ProxiedInMapValue` with `MapValue` in generic bounds. Rust map keys can no longer satisfy the key bound through `f32` or `f64`.

### Rust mutable messages can be sent between threads (34.0)

The `MessageMut` trait now has a `Send` bound. Mutable message handles can be moved to another thread subject to their lifetimes.

### Repeated-message insertion and mutable traversal (35.0; 36.0; 2026-09-protocolbuffers-protobuf-release-notes)

(35.0) Call `push_default()` on a mutable repeated-message field to append a default element and get a mutable handle to that element.

```rust
let mut items = message.items_mut();
let mut item = items.push_default();
item.set_id(42);
```

(36.0) Mutable repeated-message fields now support iterating over mutable element handles, so you can edit each nested message in place during traversal. [Mutable iteration](https://github.com/protocolbuffers/protobuf/commit/70590a527ee1929a3834a0e749d513635a2a091d)

(2026-09-protocolbuffers-protobuf-release-notes) `RepeatedMutIter` drops its iterator trait implementations and provides inherent `next()` and `next_back()` methods. For reverse traversal, replace `.rev()` with a loop that calls `next_back()` on the mutable iterator. [Trait removal](https://github.com/protocolbuffers/protobuf/commit/7aca0ec15c71505aced9eaf3ca3412d41aeb4d7e) [Inherent methods](https://github.com/protocolbuffers/protobuf/commit/2198c6b4016cae3f76595ed3b50b23c3bd8c0add)

```rust
while let Some(item) = iter.next_back() {
    update(item);
}
```

### Rust constant string views (35.0)

`ProtoStr` can now be used in const contexts.

### Rust borrowed values implement AsView (35.0)

A reference `&T` now implements `AsView` whenever `T` implements it. Generic functions that take an `AsView` can accept those references directly.
