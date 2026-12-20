# Compatibility and upgrade floors

## Toolchain and dependency floors

### Tokio toolchain and platform dependencies

(1.39.0) Tokio 1.39 requires Rust 1.70 or later. It also moves to Mio 1 and `windows-sys` 0.52.

(1.48.0) Tokio 1.48 requires Rust 1.71 or later. Its Windows dependency moves to `windows-sys` 0.61.

(2026-10-tokio-rs-tokio-release-notes) Tokio 1.54 raises its minimum supported Rust version to 1.85. Upgrade the toolchain before moving to the 1.54 line.

### `tokio-util` toolchain and dependency floors

The minimum Rust version rose to 1.56 in `tokio-util` 0.7.8, 1.63 in 0.7.11, 1.70 in 0.7.12, and 1.71 in 0.7.17. Version 0.7.18 requires Tokio 1.44.0 or later.

(2026-10-tokio-release-notes) `tokio-util` 0.7.20 requires Rust 1.85 or later.

### Minimum Rust versions

`tokio-stream` 0.1.13 requires Rust 1.56, 0.1.15 requires Rust 1.63, and 0.1.16 requires Rust 1.70.

## Cargo features and supported targets

### Cargo features when migrating from 0.2

Tokio 0.3 consolidates `rt-core` and `rt-util` into `rt`, renames `rt-threaded` to `rt-multi-thread`, and consolidates `tcp`, `udp`, `uds`, and `dns` into `net`. Use those feature names when moving a 0.2 manifest to 1.x.

### Cargo features for unstable subsystems

(1.48.0) Select the unstable task dump and io_uring support with the `taskdump` and `io-uring` Cargo features. Continue building with `RUSTFLAGS="--cfg tokio_unstable"`.

```toml
[dependencies]
tokio = { version = "1.48", features = ["rt", "taskdump", "io-uring"] }
```

### All-features builds

(2026-10-tokio-rs-tokio-release-notes) Tokio 1.54 can build with `--all-features` while `tokio_unstable` is unset.

### I/O builder feature gate

(2026-10-tokio-rs-tokio-release-notes) In Tokio 1.54, `Builder::enable_io()` is available whenever the `rt` Cargo feature is enabled.

### WebAssembly runtime features

Tokio 1.21 stabilizes `sync`, `macros`, `io-util`, `rt`, and `time` on WebAssembly. Tokio 1.38 adds `rt-multi-thread` support for the threaded WASI Preview 1 target then named `wasm32-wasi-preview1-threads`.

### Filesystem support on WASI

(1.41.0) The filesystem target gate now includes WASI. In a WASI build with `--cfg tokio_unstable`, enable Tokio's `fs` feature to compile `tokio::fs`.

### WASI Preview 2 networking

(1.51.0) Tokio's `net` feature now supports the `wasm32-wasip2` target.

### Emscripten support

(2026-10-tokio-rs-tokio-release-notes) Tokio 1.54 supports the `wasm32-unknown-emscripten` target, including JavaScript Promise Integration (JSPI).

### Haiku networking support

(1.43.0) Tokio's `net` feature now supports Haiku.

### Cygwin networking

(1.46.0) Tokio's `net` feature now supports Cygwin.

### NuttX networking

(1.53.0) Tokio’s `net` feature now supports NuttX (`target_os = "nuttx"`).

## Upgrade fixes

### Upgrading within the 1.39 line

(1.39.0) Tokio 1.39.0 was yanked, and 1.39.1 reverted its buggy timer-wheel change. Use 1.39.3 to also pick up the fix for `select!` expressions that rely on temporary lifetime extension in 1.39.2 and the restoration of Unix abstract-namespace socket support in 1.39.3.

### WebAssembly regression fixed in 1.45.1

(1.45.0) Use 1.45.1 or later on `wasm32-unknown-unknown`. The patch disables time-based metrics on that target to prevent the `Instant::now()` panics introduced in 1.45.0.

### Blocking-pool hang fixed in 1.52.1

(1.52.0) Tokio 1.52.0 can hang in `spawn_blocking` because of its sharded blocking queue. Use 1.52.1 or later on the 1.52 line for the fix.

### Windows minimum Rust version restored in 1.53.1

(1.53.0) Use 1.53.1 when building Windows signal support with Tokio’s minimum supported Rust version. The 1.53.0 Windows signal handler used `OnceLock::wait`, which requires a newer compiler.
