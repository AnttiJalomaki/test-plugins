# Compatibility and upgrade floors

## Tokio releases, Rust versions, and dependencies

### Yanked release
Version boundary: Changed in 1.39.0

Tokio 1.39.0 was yanked. The upstream changelog directs users to 1.39.1 instead.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Minimum Rust version and dependency upgrades
Version boundary: Changed in 1.39.0

Tokio requires Rust 1.70 and upgrades its dependencies to `mio` 1 and `windows-sys` 0.52.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.39.0>

### Windows and socket dependencies
Version boundary: Changed in 1.47.0

Tokio upgrades `windows-sys` from 0.52 to 0.59 and `socket2` to 0.6.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.47.0>

### Minimum Rust version
Version boundary: Changed in 1.48.0

Tokio requires Rust 1.71 or later.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Windows bindings dependency
Version boundary: Changed in 1.48.0

Tokio now depends on `windows-sys` 0.61.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Minimum Rust version for Windows signals
Version boundary: Changed in 1.53.1

Tokio restores compatibility with its minimum supported Rust version on Windows by removing the signal handler's use of `OnceLock::wait`.

Source: <https://github.com/tokio-rs/tokio/releases>

### Minimum supported Rust version
Version boundary: Changed in 1.54.0

Tokio now requires Rust 1.85 or newer.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.54.0>

### `parking_lot` is opt-in with `full`
Version boundary: Changed in 1.55.0

The `full` Cargo feature no longer enables `parking_lot`. To keep using it, enable `parking_lot` explicitly. With that feature enabled, the update to `parking_lot` 0.13 raises the minimum supported Rust version to 1.95.

Source: <https://github.com/tokio-rs/tokio/releases>

## Cargo features and configuration

### Selecting Mio's poll backend
Version boundary: Added in 1.30.0

Tokio honors Mio's `mio_unsupported_force_poll_poll` cfg for selecting the `poll` backend.

```sh
RUSTFLAGS='--cfg mio_unsupported_force_poll_poll' cargo build
```

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Cargo features for unstable task dumps and io_uring
Version boundary: Changed in 1.48.0

Tokio moves the opt-ins for unstable task dumps and io_uring from subsystem-specific `--cfg` flags to Cargo features. To opt in to task dumps, add `taskdump` to the Tokio dependency’s feature list.

```toml
[dependencies]
tokio = { version = "1.48", features = ["rt", "taskdump"] }
```

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.48.0>

### All-features builds
Version boundary: Changed in 1.54.0

Tokio can build with `--all-features` without setting the `tokio_unstable` cfg.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.54.0>

## WASI and Emscripten

### Multithreaded runtime on WASI Preview 1
Version boundary: Added in 1.38.0

Tokio supports the `rt-multi-thread` feature on the WASI Preview 1 target with threads.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Emscripten support
Version boundary: Added in 1.54.0

Tokio supports the `wasm32-unknown-emscripten` target, including JavaScript Promise Integration (JSPI) on that target.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.54.0>

### WebAssembly target support
Version boundary: Added in 1.55.0

Tokio supports the `net` Cargo feature on Emscripten and adds support for the `wasm32-wasip3` target.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>
