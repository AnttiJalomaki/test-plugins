# Dependency and release compatibility

## Cargo features

### Explicit axum-extra utility features (0.12.0)

Enable `cached` for `Cached`, `optional-path` for `OptionalPath`, and `with-rejection` for `WithRejection`. The handler, middleware, and routing utilities require `handler`, `middleware`, and `routing`, respectively.

```toml
[dependencies]
axum-extra = { version = "0.12", features = ["cached", "with-rejection"] }
```

### Removed axum-extra `async-stream` feature (0.12.0)

Remove `async-stream` from your `axum-extra` dependency's feature list when upgrading to 0.12.

### Typed routing enables routing in axum-extra

Starting in 0.12.3, selecting the `typed-routing` feature also enables `routing`, so typed-routing users can omit a separate `routing` entry from the feature list.

### Multipart requires an explicit axum-extra feature

From 0.10.0, enable axum-extra's `multipart` Cargo feature to use `axum_extra::extract::Multipart`.

## Protobuf compatibility

### axum-extra Protobuf uses prost 0.14 (0.12.0)

Use `prost = "0.14"` for message types passed to axum-extra's Protobuf integration so they implement the matching `prost::Message` trait.

## Rust toolchain requirements

### Axum minimum Rust versions

Axum 0.8.0 requires Rust 1.75, 0.8.5 raises the minimum to 1.78, and 0.8.9 raises it to 1.80.

### axum-core minimum Rust versions

Axum-core 0.5.0 requires Rust 1.75, and 0.5.3 raises the minimum to 1.78.

## Yanked dependencies

### Axum 0.8.2

Axum 0.8.2 was yanked for an unintended breaking change. Update lockfiles pinned to it to 0.8.3 or a later 0.8 release.

### axum-core 0.5.1

Axum-core 0.5.1 was yanked after an unintended breaking change. Select another 0.5 release if a dependency pins 0.5.1.

### axum-extra 0.11.0

The 0.11.0 release was yanked after an unintended breaking change. Use another release if your dependency pins 0.11.0.
