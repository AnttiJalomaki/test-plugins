# Async I/O and filesystem

## Reading and adapting I/O

### ReadBuf as a writable bytes buffer
Version boundary: Added in 1.28.0

`tokio::io::ReadBuf` implements `bytes::BufMut`, allowing it to be passed to APIs that fill a generic `BufMut`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Buffered reads through joined I/O
Version boundary: Added in 1.38.0

`tokio::io::Join` implements `AsyncBufRead` when its reader does, so a joined reader and writer can use `AsyncBufReadExt` methods.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Seekable empty reader
Version boundary: Added in 1.39.0

`tokio::io::empty()` returns an `Empty` that implements `AsyncSeek`, so it can also stand in for an empty input in code that requires `AsyncRead + AsyncSeek`.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.39.0>

### Relaxed I/O trait bounds
Version boundary: Changed in 1.45.0

Some Tokio I/O trait implementations now accept pinned `!Unpin` types.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Public chained-reader type
Version boundary: Added in 1.48.0

Use `tokio::io::Chain<A, B>` to name the return type of `AsyncReadExt::chain` in a field or function signature.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.48.0>

### Zero-length reads in `Chain`
Version boundary: Changed in 1.53.0

Reading into an empty buffer leaves `tokio::io::Chain` on its current reader. Subsequent reads can still consume data from that reader.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.53.0>

## Copying, buffering, and flushing

### Reading during async copies
Version boundary: Changed in 1.39.0

`tokio::io::copy` and `copy_bidirectional` can read more input while a write is in progress.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.39.0>

### Vectored `write_buf` calls
Version boundary: Changed in 1.50.0

A single `AsyncWriteExt::write_buf` call can now write multiple chunks from a buffer using vectored I/O.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Positive I/O buffer sizes
Version boundary: Changed in 1.54.0

`File::set_max_buf_size` and `copy_bidirectional_with_sizes` reject zero buffer sizes. Creating a `BufReader`, `BufStream`, or in-memory pipe with zero capacity panics.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.54.0>

### Cooperative buffered copying and flushing
Version boundary: Changed in 1.54.0

`tokio::io::copy_buf` participates in cooperative scheduling and flushes the writer when the reader stalls.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.54.0>

### Partial lines after an I/O error
Version boundary: Changed in 1.54.0

Tokio's line reading preserves a partial line when an I/O error interrupts the read.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.54.0>

### `BufWriter` seek recovery
Version boundary: Changed in 1.55.0

`BufWriter` clears its pending seek state after a flush or pre-seek error, so a later seek can start fresh.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

## In-memory streams

### One-way in-memory I/O
Version boundary: Added in 1.40.0

`tokio::io::SimplexStream` provides a one-way in-memory stream between a writer and a reader.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.40.0>

### One-way in-memory I/O moves to `tokio-util`
Version boundary: Deprecated in 1.55.0

`tokio::io::simplex` is deprecated in favor of `tokio_util::io::simplex::new`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

## Standard streams

### Ordering across stdout handles
Version boundary: unversioned, documented as of 2026-07-17

Writes through multiple `tokio::io::stdout()` handles can appear out of order.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.53.0>

### Standard output and error flush on shutdown
Version boundary: Changed in 1.55.0

`AsyncWriteExt::shutdown()` on `tokio::io::Stdout` or `tokio::io::Stderr` flushes pending writes.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

## Files

### File read buffer limit
Version boundary: Changed in 1.25.0

Tokio increases the maximum file read buffer size to 2 MiB.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Filesystem support on WASI
Version boundary: Changed in 1.41.0

The `tokio::fs` APIs are available on the WASI target when the `fs` feature is enabled.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Zero-length file reads
Version boundary: Changed in 1.44.0

A zero-length read on `tokio::fs::File` no longer starts a background read.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.44.0>

### File buffer limits when cloning
Version boundary: Changed in 1.48.0

`tokio::fs::File::try_clone()` preserves the configured maximum buffer size. The new `File::max_buf_size()` getter reports that limit.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.48.0>

### Constructing files from owned OS handles
Version boundary: Added in 1.53.0

`tokio::fs::File` implements `From<OwnedFd>` on Unix and `From<OwnedHandle>` on Windows, so code can transfer ownership of an existing descriptor or handle directly into a Tokio file.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.53.0>

### Setting file timestamps
Version boundary: Added in 1.54.0

`tokio::fs::File::set_times` accepts a `tokio::fs::FileTimes` value to update timestamps. `File::set_modified` sets the modification time directly.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.54.0>

### File operations wait for pending I/O
Version boundary: Changed in 1.55.0

`File::metadata` and `File::set_permissions` now wait for in-flight operations on the file handle. Tokio also waits for in-flight operations before reporting a saved write error.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

## Unstable io_uring filesystem support

### Unstable io_uring filesystem support
Version boundary: Added in 1.48.0

The unstable io_uring backend supports `tokio::fs::write`, `tokio::fs::File::open`, and opening files through `tokio::fs::OpenOptions`.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.48.0>

### Unstable io_uring file reads
Version boundary: Added in 1.49.0

The unstable io_uring filesystem backend supports `tokio::fs::read` for whole-file reads.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Interrupted writes with unstable io_uring
Version boundary: Changed in 1.49.0

With the unstable io_uring backend, `tokio::fs::write` handles interruptions reported as `EINTR`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Permission errors with unstable io_uring
Version boundary: Changed in 1.49.0

The runtime disables the unstable io_uring backend on `EPERM`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Opcode checks for unstable io_uring filesystem operations
Version boundary: Changed in 1.50.0

The unstable io_uring filesystem backend checks whether the kernel supports the opcodes it needs.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.50.0>

### Cancelling an open with unstable io_uring
Version boundary: Changed in 1.51.1

Cancelling an open operation on the unstable io_uring backend no longer leaks the file descriptor.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Unstable io_uring support for `File` reads
Version boundary: Added in 1.52.0

The unstable io_uring filesystem backend now supports reads through the `AsyncRead` implementation of `tokio::fs::File`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Unstable io_uring support for existence checks and renames
Version boundary: Added in 1.53.0

The unstable io_uring filesystem backend now covers `tokio::fs::try_exists` and `tokio::fs::rename`.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.53.0>

### Unstable io_uring fallback without an I/O driver
Version boundary: Changed in 1.54.0

With unstable `io_uring` filesystem support enabled, Tokio falls back when the runtime has no I/O driver.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.54.0>

## Descriptor registration and readiness

### Immediate `AsyncFd` I/O attempts
Version boundary: Added in 1.42.0

`AsyncFd::try_io` and `AsyncFd::try_io_mut` attempt I/O directly through the registered descriptor, with shared or mutable access to the wrapped object, respectively.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Write readiness after short writes on ESP32
Version boundary: Changed in 1.50.0

Tokio corrects write readiness reporting on ESP32 when a write accepts fewer bytes than requested.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.50.0>

### Borrowed AIO registration
Version boundary: Added in 1.52.0

`AioSource::register_borrowed` supports I/O-safe registration with a borrowed file descriptor.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### AsyncFd registration
Version boundary: Deprecated in 1.51.6 and 1.53.3

Tokio adds `AsyncFd::register` and `AsyncFd::register_with_interest` and deprecates `AsyncFd::new`, `AsyncFd::with_interest`, `AsyncFd::try_new`, and `AsyncFd::try_with_interest`.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.51.6>, <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.53.3>
