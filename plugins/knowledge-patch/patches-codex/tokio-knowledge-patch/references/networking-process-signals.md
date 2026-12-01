# Networking, processes, and signals

## Creating sockets, addresses, and readiness

### Nonblocking sockets for `from_std`

(1.44.0) Passing a blocking socket to Tokio's socket `from_std` conversions can now panic. Set the standard-library socket to nonblocking mode before converting it inside the runtime.

```rust
fn into_tokio(socket: std::net::TcpListener) -> std::io::Result<tokio::net::TcpListener> {
    socket.set_nonblocking(true)?;
    tokio::net::TcpListener::from_std(socket)
}
```

### Configuring a Unix socket before use

Since 1.36, `tokio::net::UnixSocket::new_stream()` or `new_datagram()` creates a socket that can be configured before connecting or listening. Use `bind(path)` to give it a local pathname first.

### Unix socket address conversions and cloning

(1.41.0) Tokio and standard-library Unix socket addresses convert in both directions via `From`. Use `let addr: tokio::net::unix::SocketAddr = std_addr.into();` when passing a standard-library address to Tokio code.

(1.46.0) `tokio::net::unix::SocketAddr` now implements `Clone`, so callers can retain a copy when passing an address by value.

### Unix abstract socket names

(1.48.0) On Linux, use `tokio::net::unix::SocketAddr::as_abstract_name()` to get the name as `Option<&[u8]>`. Pathname and unnamed sockets return `None`.

### Unix socket address methods

(1.53.0) Unix sockets now have methods that accept `tokio::net::unix::SocketAddr` directly. This lets callers use addresses such as Linux abstract socket names that have no filesystem path.

### Socket streams implement `AsRef<Self>`

(1.48.0-update-2) `tokio::net::TcpStream` and `tokio::net::UnixStream` now implement `AsRef` for their own type, so each stream can be passed directly to generic code with the corresponding `AsRef<TcpStream>` or `AsRef<UnixStream>` bound.

### Initial socket readiness

(2026-10-tokio-rs-tokio-release-notes) In Tokio 1.54, accepted sockets start with both read and write readiness, and endpoints from `UnixStream::pair` and `UnixDatagram::pair` start with write readiness. An immediate read after accepting can still return `WouldBlock`.

### Error readiness

Tokio 1.32 adds support for awaiting error readiness. On a stream with `ready`, use `stream.ready(tokio::io::Interest::ERROR).await?` to wait for an error event.

### Write readiness after short writes on ESP32

(1.50.0-update-2) Tokio corrects write readiness on ESP32 when a write accepts only part of the buffer, so readiness-based writers can continue sending the remaining bytes.

## TCP and UDP options and behavior

### Deprecated TCP linger setters

(1.49.0) `tokio::net::TcpStream::set_linger` and `tokio::net::TcpSocket::set_linger` are deprecated.

### Zero-linger TCP close

(1.50.0) Call `stream.set_zero_linger()?` on a `tokio::net::TcpStream` before closing it to request an abortive close. Closing the socket can discard unsent data and reset the connection at the peer.

### macOS TCP stream shutdown

(1.46.0) On macOS, this release fixes spurious errors from `stream.shutdown().await` on `tokio::net::TcpStream` when using `tokio::io::AsyncWriteExt`.

### TCP quick acknowledgements

(1.48.0) On Linux, use `tokio::net::TcpStream::set_quickack(true)` to request quick acknowledgements and `quickack()` to query the current `TCP_QUICKACK` setting. The kernel can change the setting during normal TCP operation.

### IPv6 traffic class

(1.49.0) Tokio networking now supports the `IPV6_TCLASS` socket option, which controls the traffic-class field of outgoing IPv6 packets.

### Binding a socket to a network interface

Since 1.21, on Linux, `TcpSocket` and `UdpSocket` can bind to a device with `socket.bind_device(Some(b"eth0"))?`. Use `socket.device()?` to inspect the binding.

### Peeking at the sender of a UDP datagram

Since 1.27, `socket.peek_sender().await?` returns the next UDP datagram's source address without consuming the datagram or copying its payload into a caller-provided buffer.

### Linux UDP receive errors in 1.51.1

(1.51.0) On Linux, `tokio::net::UdpSocket::recv` now surfaces pending socket errors from `SO_ERROR` in the receive result.

## Unix pipes

### Anonymous and named Unix pipes

Since 1.36, `tokio::net::unix::pipe::pipe()` creates an anonymous `(Sender, Receiver)` pair. For a named FIFO, use `pipe::OpenOptions` to open its sender or receiver by path, available since 1.26.

### Read-write named pipes on Android

(1.46.0) On Android, `tokio::net::unix::pipe::OpenOptions` now supports `read_write(true)` when opening a named pipe.

### Nonblocking Unix pipe operations

(1.52.0) `tokio::net::unix::pipe::Sender` and `Receiver` now have `try_io` for custom nonblocking writes and reads that use Tokio's readiness tracking.

```rust
use std::io;
use tokio::net::unix::pipe::Receiver;

fn try_pipe_read(
    pipe: &Receiver,
    read: impl FnOnce() -> io::Result<usize>,
) -> io::Result<usize> {
    pipe.try_io(read)
}
```

## Unix peer credentials and shutdown

### Unix peer credentials on Hurd

(1.51.0) On GNU Hurd, `tokio::net::UnixStream::peer_cred()` can now retrieve the credentials of a connected peer.

### FreeBSD peer process IDs

(1.53.0) On FreeBSD, `tokio::net::unix::UCred::pid()` can now return the connected peer’s process ID. Get the credentials with `stream.peer_cred()?.pid()` on a `UnixStream`.

### QNX peer credentials

(1.53.0) On QNX, `UnixStream::peer_cred()` uses `getpeereid` to obtain the peer’s effective user and group IDs.

### Fuchsia Unix peer credentials

(2026-10-tokio-rs-tokio-release-notes) Tokio 1.54 supports `tokio::net::unix::UCred` on Fuchsia, so Unix socket code can query peer credentials there.

### Unix stream shutdown

(2026-10-tokio-rs-tokio-release-notes) In Tokio 1.54, shutting down a `UnixStream` treats `ENOTCONN` as success.

## Child processes

### Stable Unix process groups

(1.40.0) `tokio::process::Command::process_group` is available on stable builds on Unix with the `process` feature. Set `command.process_group(0)` before spawning to place the child in a new process group.

### Custom process spawning and consuming callbacks

(1.45.0) `tokio::process::Command` now exposes `spawn_with` as an entry point for custom child spawning.

(1.48.0) `tokio::process::Command::spawn_with` now accepts an `FnOnce` callback, so the callback can consume values it captures when spawning the child.

### Killing an already-exited child

(1.44.0) `tokio::process::Child::start_kill()` now succeeds for an already-exited child. Use `wait().await` to obtain the exit status.

### Linux child-process waiting and spurious pidfd wakeups

(1.43.0) Tokio 1.43.2 fixes a panic that could occur while waiting for a Linux child process when its pidfd woke spuriously.

(1.47.1) On the Tokio 1.47 line, use 1.47.1 or later for the spurious pidfd wakeup fix.

## Signals

### illumos signals

(1.43.0) On illumos, `tokio::signal::unix::signal(SignalKind::info())` registers for `SIGINFO`. The Unix signal API also accepts illumos realtime signals.

### Windows console shutdown signals

(1.44.0) Tokio fixes delivery of `CTRL_CLOSE`, `CTRL_LOGOFF`, and `CTRL_SHUTDOWN` on Windows. With the `signal` feature, register for those events with `tokio::signal::windows::ctrl_close()`, `ctrl_logoff()`, or `ctrl_shutdown()`.

### Signal listeners stay open

(1.50.0) Signal listeners retain the `Option` return type on `recv().await` and only yield `Some(())`. A receive stays pending between signals, so a listener loop needs a separate exit condition.
