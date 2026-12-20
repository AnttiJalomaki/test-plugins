---
name: tokio-knowledge-patch
description: "Tokio"
---

# Tokio knowledge patch

## References

- [Compatibility and upgrade floors](references/compatibility.md)
- [Async I/O and filesystem](references/io-and-filesystem.md)
- [Networking, processes, and signals](references/networking-process-signals.md)
- [Runtime, tasks, and scheduling](references/runtime-and-tasks.md)
- [Synchronization and channels](references/synchronization.md)
- [Companion crates](references/tokio-util-and-stream.md)

## Breaking changes and upgrade checks

See [Rust and dependency versions](references/compatibility.md#rust-and-dependency-versions) and [Cargo features and build configuration](references/compatibility.md#cargo-features-and-build-configuration).

### `parking_lot` is opt-in with `full`
Version boundary: Changed in 1.55.0

The `full` Cargo feature no longer enables `parking_lot`. To keep using it, enable `parking_lot` explicitly. With that feature enabled, the update to `parking_lot` 0.13 raises the minimum supported Rust version to 1.95.

Source: <https://github.com/tokio-rs/tokio/releases>

### Yanked release
Version boundary: Changed in 1.39.0

Tokio 1.39.0 was yanked. The upstream changelog directs users to 1.39.1 instead.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Alternate multi-threaded runtime
Version boundary: Removed in 1.45.0

Tokio removed the unstable alternate multi-threaded runtime.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Blocking sockets passed to `from_std`
Version boundary: Changed in 1.44.0

Tokio’s socket `from_std` methods panic when given a blocking socket. Set the standard-library socket to nonblocking mode before converting it.

```rust
#[tokio::main]
async fn main() -> std::io::Result<()> {
    let listener = std::net::TcpListener::bind("127.0.0.1:0")?;
    listener.set_nonblocking(true)?;
    let _listener = tokio::net::TcpListener::from_std(listener)?;
    Ok(())
}
```

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.44.0>

## Deprecations

### One-way in-memory I/O moves to `tokio-util`
Version boundary: Deprecated in 1.55.0

`tokio::io::simplex` is deprecated in favor of `tokio_util::io::simplex::new`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### AsyncFd registration
Version boundary: Deprecated in 1.51.6 and 1.53.3

Tokio adds `AsyncFd::register` and `AsyncFd::register_with_interest` and deprecates `AsyncFd::new`, `AsyncFd::with_interest`, `AsyncFd::try_new`, and `AsyncFd::try_with_interest`.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.51.6>, <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.53.3>

### Deprecated TCP linger setters
Version boundary: Deprecated in 1.49.0

Tokio deprecates `TcpStream::set_linger` and `TcpSocket::set_linger`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

## Common workflows

- [Build a runtime or use a local runtime](references/runtime-and-tasks.md#runtime-construction-and-configuration)
- [Spawn and join tasks](references/runtime-and-tasks.md#task-spawning-joining-and-identifiers)
- [Use cooperative scheduling in custom futures](references/runtime-and-tasks.md#cooperative-scheduling-and-blocking)
- [Use timeouts and Tokio macros](references/runtime-and-tasks.md#async-macros-and-timeouts)
- [Batch receives and manage mpsc permits](references/synchronization.md#mpsc-channels-and-permits)
- [Acquire semaphore permits or RwLock guards from synchronous code](references/synchronization.md#semaphores-and-reader-writer-locks)
- [Buffer, copy, and chain async I/O](references/io-and-filesystem.md#buffering-copying-and-reader-adapters)
- [Construct files from owned OS handles and update file metadata](references/io-and-filesystem.md#files-os-handles-and-metadata)
- [Work with Unix socket addresses and check platform support](references/networking-process-signals.md#socket-addresses-and-platform-support)
- [Configure and spawn child processes](references/networking-process-signals.md#child-processes)
- [Encode and decode frames](references/tokio-util-and-stream.md#framing-codecs-and-io-adapters)
- [Batch reads and track closure in a StreamMap](references/tokio-util-and-stream.md#streammap-batching-and-close-notifications)
