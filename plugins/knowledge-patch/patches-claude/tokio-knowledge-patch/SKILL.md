---
name: tokio-knowledge-patch
description: Version-specific Tokio, tokio-util, and tokio-stream guidance for upgrades and API checks.
---

# Tokio knowledge patch

Load this skill when upgrading Tokio or checking which release changed an API, Cargo feature, or behavior in Tokio, `tokio-util`, or `tokio-stream`.

## Reference index

- [Compatibility and upgrade floors](references/compatibility.md)
- [Async I/O and filesystem](references/io-and-filesystem.md)
- [Networking, processes, and signals](references/networking-process-signals.md)
- [Runtime, tasks, and scheduling](references/runtime-and-tasks.md)
- [Synchronization and channels](references/synchronization.md)
- [Companion crates (tokio-util and tokio-stream)](references/tokio-util-and-stream.md)

## Breaking changes and upgrade requirements

For compiler and dependency floors, see [Rust versions and dependencies](references/compatibility.md#rust-versions-and-dependencies).

### Yanked release
Version boundary: Changed in 1.39.0

Tokio 1.39.0 was yanked. The upstream changelog directs users to 1.39.1 instead.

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

### Alternate multi-threaded runtime
Version boundary: Removed in 1.45.0

Tokio removed the unstable alternate multi-threaded runtime.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Blocking in `LocalSet`
Version boundary: Changed in 1.46.0

Tokio disallows `tokio::task::block_in_place` while polling or dropping a `LocalSet`.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.46.0>

### Nonzero `RwLock` reader limit
Version boundary: Changed in 1.47.5

An `RwLock` configured with `max_readers` must have a nonzero reader limit.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Nonzero runtime event interval
Version boundary: Changed in 1.50.0

`tokio::runtime::Builder::event_interval(0)` panics.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Runtime I/O poll limits
Version boundary: Changed in 1.54.0

`tokio::runtime::Builder::max_io_events_per_busy_tick` sets the I/O event limit for a busy tick. Passing zero to `Builder::max_io_events_per_tick` now panics.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.54.0>

### Positive I/O buffer sizes
Version boundary: Changed in 1.54.0

`File::set_max_buf_size` and `copy_bidirectional_with_sizes` reject zero buffer sizes. Creating a `BufReader`, `BufStream`, or in-memory pipe with zero capacity panics.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.54.0>

### Fallible spawning through the unstable task builder
Version boundary: Changed in 1.21.0

The unstable `tokio::task::Builder::spawn*` methods return an I/O result, so callers must handle or propagate spawn errors.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

## Deprecations

### Deprecated TCP linger setters
Version boundary: Deprecated in 1.49.0

Tokio deprecates `TcpStream::set_linger` and `TcpSocket::set_linger`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### AsyncFd registration
Version boundary: Deprecated in 1.51.6 and 1.53.3

Tokio adds `AsyncFd::register` and `AsyncFd::register_with_interest` and deprecates `AsyncFd::new`, `AsyncFd::with_interest`, `AsyncFd::try_new`, and `AsyncFd::try_with_interest`.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.51.6>, <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.53.3>

## Common workflows

- [Configure a local runtime](references/runtime-and-tasks.md#local-runtimes)
- [Make custom futures participate in cooperative scheduling](references/runtime-and-tasks.md#cooperative-scheduling-for-custom-futures)
- [Spawn and join tasks](references/runtime-and-tasks.md#spawning-and-joining-tasks)
- [Receive batches from mpsc channels](references/synchronization.md#batched-blocking-mpsc-receives)
- [Read, write, and copy asynchronously](references/io-and-filesystem.md#readers-writers-and-buffers)
- [Work with Unix sockets and peer credentials](references/networking-process-signals.md#unix-sockets-and-peer-credentials)
- [Encode and decode frames](references/tokio-util-and-stream.md#framing-and-codecs)
- [Read from a StreamMap](references/tokio-util-and-stream.md#stream-maps)
