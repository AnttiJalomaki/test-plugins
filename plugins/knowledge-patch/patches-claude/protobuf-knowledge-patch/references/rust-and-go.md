# Rust and Go generated APIs

## Rust crate distribution and generated names

### Runtime crates and re-export direction

(36.0)

From 36.0, crates.io release versions drop the `-release` suffix, and the `google-protobuf` crate re-exports the Rust API under a `0.x.y` version. Update Cargo version pins accordingly. [Version suffix](https://github.com/protocolbuffers/protobuf/commit/e7b3391b436adf78d3cd4b8a972b397b7ead32b1) [Re-export](https://github.com/protocolbuffers/protobuf/commit/96e772fb8719501dd688d96179a6f0ca33c1c472)

(36.1)

The `google-protobuf` crate now provides the Rust runtime API, and the `protobuf` crate re-exports it. [Crate dependency change](https://github.com/protocolbuffers/protobuf/commit/fbf3069a7a29be3ecda2cea3455ec26895d3f81f)

### Rust generated types in public file modules

(2026-09-protocolbuffers-protobuf-release-notes)

The Rust generator exposes each generated file module publicly and uses it in canonical type paths. When symbols from different `.proto` files collide within one crate, use the generated file module to qualify each type because the generator can omit the conflicting crate-root re-exports. [Public modules](https://github.com/protocolbuffers/protobuf/commit/7ed8a4bd72ba92b741fae08d6f05cbf987b7bcf1) [Canonical paths](https://github.com/protocolbuffers/protobuf/commit/7390c85c5ce3707ab236aeb511eeeaba49c2f4fa) [Collision handling](https://github.com/protocolbuffers/protobuf/commit/30780158a07394a22eba3d57527ef32cac795e76)

```rust
use generated_protos::first_file_module::Record as FirstRecord;
use generated_protos::second_file_module::Record as SecondRecord;
```

### Rust generated view name collisions

(34.0)

The Rust generator disambiguates a message’s generated view type when a sibling enum in the same scope has that name, as with a message `Xyz` and enum `XyzView`.

### Rust mangling for sibling message names

(35.0-update-2)

With two sibling messages declared as `Xyz` and `XyzView`, the Rust generator mangles the name of the declared `XyzView` message. Update references to that generated message type after regenerating. [Name mangling rule](https://github.com/protocolbuffers/protobuf/commit/63d6ef01b0e669333dda6fd91728862725c38968)

## Rust accessors, traits, and mutable messages

### Rust optional accessors

(35.0)

Generated `*_opt()` accessors now return Rust's standard `Option`. Change explicit `protobuf::Optional` types and match on `Some(value)` and `None`.

### Rust singular-field trait

(35.0)

Use the new `Singular` trait to constrain generic code to types supported as singular protobuf fields.

### Rust map traits

(35.0)

Replace `ProxiedInMapValue` with `MapValue` in generic bounds. Rust map keys can no longer satisfy the key bound through `f32` or `f64`.

### Rust repeated-message insertion

(35.0)

Call `push_default()` on a mutable repeated-message field to append a default element and get a mutable handle to that element.

```rust
let mut items = message.items_mut();
let mut item = items.push_default();
item.set_id(42);
```

### Mutable repeated-message iteration

(36.0)

Mutable repeated-message fields now support iterating over mutable element handles, so you can edit each nested message in place during traversal. [Mutable iteration](https://github.com/protocolbuffers/protobuf/commit/70590a527ee1929a3834a0e749d513635a2a091d)

(2026-09-protocolbuffers-protobuf-release-notes)

`RepeatedMutIter` drops its iterator trait implementations and provides inherent `next()` and `next_back()` methods. For reverse traversal, replace `.rev()` with a loop that calls `next_back()` on the mutable iterator. [Trait removal](https://github.com/protocolbuffers/protobuf/commit/7aca0ec15c71505aced9eaf3ca3412d41aeb4d7e) [Inherent methods](https://github.com/protocolbuffers/protobuf/commit/2198c6b4016cae3f76595ed3b50b23c3bd8c0add)

```rust
while let Some(item) = iter.next_back() {
    update(item);
}
```

### Rust mutable messages can be sent between threads

(34.0)

The `MessageMut` trait now has a `Send` bound. Mutable message handles can be moved to another thread subject to their lifetimes.

### Rust constant string views

(35.0)

`ProtoStr` can now be used in const contexts.

### Rust borrowed values implement AsView

(35.0)

A reference `&T` now implements `AsView` whenever `T` implements it. Generic functions that take an `AsView` can accept those references directly.

## Go API and enum migrations

### Keeping Go's Open Struct API

(protobuf-editions)

Edition 2023 defaults to `API_OPEN`, and Edition 2024 and later default to `API_OPAQUE`. Pin `API_OPEN` at file scope during migration if Go callers still access the generated struct fields directly.

```proto
edition = "2024";
import option "google/protobuf/go_features.proto";

option features.(pb.go).api_level = API_OPEN;
```

### Go API level per message

(edition-2026-guide)

Import `google/protobuf/go_features.proto` and set `api_level` inside a message to migrate generated Go APIs one message at a time. For example, retain exported fields and add accessors with `API_HYBRID` in a file that defaults to `API_OPAQUE`.

```proto
message LegacyRecord {
  option features.(pb.go).api_level = API_HYBRID;
}
```

### Go enum prefix migration

(edition-2026-guide)

From Edition 2024, `strip_enum_prefix` can be set per file, enum, or enum value. `STRIP_ENUM_PREFIX_KEEP` is the default, `STRIP_ENUM_PREFIX_STRIP` emits the shorter Go names, and `STRIP_ENUM_PREFIX_GENERATE_BOTH` emits both names for source compatibility.

```proto
import "google/protobuf/go_features.proto";

option features.(pb.go).strip_enum_prefix = STRIP_ENUM_PREFIX_GENERATE_BOTH;
```
