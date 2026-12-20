# Async I/O and filesystem

## Descriptor registration and immediate I/O

### AsyncFd registration

(2026-10-tokio-rs-tokio-release-notes) Tokio 1.51.6, 1.53.3, and 1.54 add `AsyncFd::register(fd)` and `AsyncFd::register_with_interest(fd, interest)`. Migrate calls to the deprecated `new`, `with_interest`, `try_new`, and `try_with_interest` methods to the new registration APIs.

### Recovering a descriptor with the older registration APIs

Since 1.37, use `AsyncFd::try_new(fd)` or `AsyncFd::try_with_interest(fd, interest)` when you need the original I/O object if registration fails. The error retains the object along with the I/O error.

### Immediate `AsyncFd` I/O

(1.42.0) Use `AsyncFd::try_io` or `try_io_mut` to attempt a nonblocking operation for one readiness interest. They return `WouldBlock` if there is no cached readiness or if the operation would block, and clear the cached readiness when the operation returns `WouldBlock`.

```rust
use std::io::{self, Read};
use std::os::unix::net::UnixStream;
use tokio::io::{unix::AsyncFd, Interest};

fn try_read(fd: &mut AsyncFd<UnixStream>, buf: &mut [u8]) -> io::Result<usize> {
    fd.try_io_mut(Interest::READABLE, |stream| stream.read(buf))
}
```

### Borrowed AIO source registration

(1.52.0) `AioSource::register_borrowed` lets AIO sources register using a borrowed file descriptor. The descriptor stays owned by the caller.

## I/O adapter types and trait bounds

### Public chained-reader type

(1.48.0-update-2) With the `io-util` feature, use `tokio::io::Chain<T, U>` to name the return type of `AsyncReadExt::chain` in signatures.

```rust
use tokio::io::{AsyncRead, AsyncReadExt, Chain};

fn concatenate<T: AsyncRead, U: AsyncRead>(first: T, second: U) -> Chain<T, U> {
    first.chain(second)
}
```

### Buffered read and write halves in one adapter

`tokio::io::join(reader, writer)` combines separate read and write handles into an I/O object. Since 1.38, the resulting `Join` also implements `AsyncBufRead` when its reader does, so a `BufReader` can supply `fill_buf` through the combined object.

### Seekable empty reader

(1.39.0) `tokio::io::empty()` now returns an `Empty` that implements `AsyncSeek`, so it can stand in for an empty input in APIs that require both `AsyncRead` and `AsyncSeek`.

### Relaxed I/O trait bounds

(1.45.0) Some Tokio I/O trait implementations now accept `!Unpin` types, so generic I/O code can use those implementations without requiring `Unpin`.

## Buffer capacities and empty operations

### Positive I/O buffer sizes

(2026-10-tokio-rs-tokio-release-notes) Tokio 1.54 requires positive sizes for `File::set_max_buf_size`, `BufReader` and `BufStream` capacities, in-memory pipe capacity, and both buffers passed to `copy_bidirectional_with_sizes`.

### One-way in-memory I/O

(1.40.0) With the `io-util` feature, `tokio::io::simplex(capacity)` creates the read and write halves of a bounded in-memory `SimplexStream`. Use the pair when bytes only need to flow from one endpoint to the other.

### Empty memory-stream I/O

(2026-10-tokio-rs-tokio-release-notes) Starting in Tokio 1.54, zero-length reads and writes on in-memory streams complete immediately, even when a nonempty operation would have to wait.

### Empty reads on chained readers

(1.53.0) A zero-length read on `tokio::io::Chain` leaves the chain on its current reader. Subsequent reads can still consume any remaining data from the first reader before advancing to the second.

### Empty file reads

Starting in 1.44, a zero-length read on `tokio::fs::File` leaves background I/O unstarted.

## File handles, buffers, and timestamps

### Files from owned descriptors and handles

(1.53.0) `tokio::fs::File::from(fd)` takes ownership of an `OwnedFd` on Unix. On Windows, `tokio::fs::File::from(handle)` takes ownership of an `OwnedHandle`.

### File read buffer limit

Tokio 1.25 raised the maximum file read buffer size to 2 MiB. Since 1.37, `File::set_max_buf_size` allows a handle-specific limit.

### File buffer limits survive cloning

(1.48.0) `tokio::fs::File::try_clone().await` now preserves the limit configured with `set_max_buf_size`. Read the limit on either handle with `max_buf_size()`.

### Setting file timestamps

(2026-10-tokio-rs-tokio-release-notes) Tokio 1.54 adds `tokio::fs::File::set_modified` for setting the modification time and `File::set_times` with `tokio::fs::FileTimes` for setting file timestamps together.

```rust
async fn touch(file: &tokio::fs::File) -> std::io::Result<()> {
    file.set_modified(std::time::SystemTime::now()).await
}
```

## Copying, writing, and retaining partial lines

### Vectored writes with `write_buf`

(1.50.0-update-2) `tokio::io::AsyncWriteExt::write_buf` can submit multiple chunks of a `Buf` in one write when the writer supports vectored I/O. The returned byte count can span chunk boundaries, and the method advances the buffer by that count.

### Vectored writes to Sink

(2026-10-tokio-rs-tokio-release-notes) The writer returned by `tokio::io::sink()` supports vectored writes in Tokio 1.54. It can stand in for a vectored writer when testing code that uses `AsyncWrite::poll_write_vectored`.

### Cooperative copying and flushing

(2026-10-tokio-rs-tokio-release-notes) In Tokio 1.54, `tokio::io::copy_buf` participates in cooperative scheduling and flushes the writer when the reader stalls. This lets a peer receive buffered output while the copy is waiting for more input.

### Partial lines after an I/O error

(2026-10-tokio-rs-tokio-release-notes) Starting in Tokio 1.54, Tokio's line reader retains a partially read line across an I/O error.

### Output ordering across stdout handles

(1.53.0) Writes through multiple `tokio::io::stdout()` handles can be reordered. Serialize writes through one handle when their order matters.

## Unstable io_uring filesystem backend

For the Cargo feature and configuration requirements, see [Cargo features for unstable subsystems](compatibility.md#cargo-features-for-unstable-subsystems).

### Unstable io_uring filesystem operations

(1.48.0) With io_uring enabled, Tokio can now use it for `tokio::fs::write`, `tokio::fs::File::open`, and `tokio::fs::OpenOptions::open`.

### Unstable io_uring file reads

(1.49.0) `tokio::fs::read(path).await` can now use io_uring when the unstable backend is enabled.

### Unstable io_uring for opened files

(1.52.0) With the unstable io_uring backend enabled, `tokio::fs::File` reads through `AsyncRead` can use io_uring. This covers calls such as `file.read(&mut buf).await` through `AsyncReadExt`.

### Unstable io_uring file existence checks and renames

(1.53.0) With the unstable io_uring filesystem backend enabled, `tokio::fs::try_exists` and `tokio::fs::rename` can use io_uring.

### Interrupted writes with io_uring

(1.49.0-update-2) With the unstable io_uring backend enabled, `tokio::fs::write` now handles `EINTR` internally.

### Unstable io_uring permission fallback

(1.49.0) When io_uring initialization fails with `EPERM`, Tokio disables the backend and falls back to regular filesystem I/O.

### Unstable io_uring opcode checks

(1.50.0) Tokio checks whether the running kernel supports the io_uring opcodes used by its unstable filesystem backend. Filesystem io_uring availability depends on that opcode support.

### Unstable io_uring fallback without an I/O driver

(2026-10-tokio-rs-tokio-release-notes) In Tokio 1.54, the unstable io_uring filesystem backend falls back to regular filesystem I/O when the runtime has no I/O driver.

### Cancelled io_uring opens in 1.51.1

(1.51.0) The unstable io_uring backend now releases any file descriptor returned after an in-flight open is cancelled.
