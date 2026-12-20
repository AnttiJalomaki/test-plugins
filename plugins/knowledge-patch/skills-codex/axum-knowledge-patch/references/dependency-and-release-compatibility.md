# Dependency and release compatibility

## Cargo features

### Utilities require explicit Cargo features
Version boundary: Changed in 0.12.0

Enable the corresponding `axum-extra` feature for each utility you use. `Cached` requires `cached`, handler utilities require `handler`, middleware utilities require `middleware`, `OptionalPath` requires `optional-path`, routing utilities require `routing`, and `WithRejection` requires `with-rejection`.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-extra-v0.12.0>

### The `async-stream` feature was removed
Version boundary: Removed in 0.12.0

`axum-extra` removed the accidentally exposed `async-stream` Cargo feature. Drop it from the feature list of any `axum-extra` dependency that enables it.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-extra-v0.12.0>

### `typed-routing` enables `routing`
Version boundary: Changed in 0.12.3

Enabling the `typed-routing` Cargo feature also enables `routing`, making the routing utilities available through that dependency.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-extra-v0.12.3>

### `tower-log` is opt-in
Version boundary: unversioned, documented as of 2026-12-21

Axum no longer enables `tower-log` by default. Enable the Cargo feature explicitly to keep `tower`’s `log` feature enabled through axum.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum/CHANGELOG.md>

## Rust version requirements

### Minimum Rust version increases within 0.8
Version boundary: Changed in 0.8.0, 0.8.5, and 0.8.9

The minimum Rust version is 1.75 in 0.8.0, rises to 1.78 in 0.8.5, and rises to 1.80 in 0.8.9.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum/CHANGELOG.md>

### axum-core raises its minimum Rust version
Version boundary: Changed in 0.5.3

`axum-core` 0.5.3 requires Rust 1.78 or newer.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-core/CHANGELOG.md>

## Yanked releases

### 0.8.2 was yanked
Version boundary: Changed in 0.8.2

Axum 0.8.2 was yanked from crates.io after an unforeseen breaking change.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum/CHANGELOG.md>

### axum-core 0.5.1 was yanked
Version boundary: Changed in 0.5.1

`axum-core` 0.5.1 was yanked from crates.io because of an unforeseen breaking change.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-core/CHANGELOG.md>

## Dependency versions

### The `prost` dependency moves to 0.14
Version boundary: Changed in 0.12.0

`axum-extra` now uses `prost` 0.14 for protobuf support.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-extra-v0.12.0>
