# Networking, processes, and signals

## Socket addresses and platform support

### Unix abstract socket addresses
Version boundary: Changed in 1.39.3

The Unix socket API again accepts addresses in the abstract socket namespace.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Unix socket address conversions
Version boundary: Added in 1.41.0

Conversions between `tokio::net::unix::SocketAddr` and `std::os::unix::net::SocketAddr` let code pass Unix socket addresses between Tokio and the standard library.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Haiku networking
Version boundary: Added in 1.43.0

Tokio's networking APIs are available on Haiku OS.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Cygwin networking
Version boundary: Added in 1.46.0

Tokio adds networking support for Cygwin.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.46.0>

### Cloning Unix socket addresses
Version boundary: Added in 1.46.0

`tokio::net::unix::SocketAddr` implements `Clone`, so code can copy an address for later use or derive `Clone` for types that contain it.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.46.0>

### Abstract Unix socket names
Version boundary: Added in 1.48.0

Use `tokio::net::unix::SocketAddr::as_abstract_name()` to retrieve the name of an address in the Unix abstract socket namespace.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.48.0>

### Reflexive socket references
Version boundary: Added in 1.48.0

`TcpStream` and `UnixStream` implement `AsRef<Self>`, so each stream type satisfies a generic `AsRef<T>` bound where `T` is that stream type.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.48.0>

### Networking on `wasm32-wasip2`
Version boundary: Added in 1.51.0

Tokio supports networking on the `wasm32-wasip2` target.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Unix socket address methods
Version boundary: Added in 1.53.0

Unix sockets have new methods that take `tokio::net::unix::SocketAddr` values directly.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.53.0>

### NuttX networking
Version boundary: Added in 1.53.0

Tokio supports networking on the NuttX target OS.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.53.0>

## Socket options and shutdown

### TCP shutdown on macOS
Version boundary: Changed in 1.46.0

Tokio fixes a spurious error from `TcpStream::shutdown` on macOS.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.46.0>

### TCP quick acknowledgments
Version boundary: Added in 1.48.0

`tokio::net::TcpStream::quickack()` reads the TCP quick acknowledgment setting. `set_quickack(bool)` sets it on platforms that support the option.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.48.0>

### IPv6 traffic class
Version boundary: Added in 1.49.0

Tokio’s networking APIs support the IPv6 `TCLASS` socket option for configuring the traffic class of outgoing IPv6 packets.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### UDP receive errors on Linux
Version boundary: Changed in 1.51.1

On Linux, `tokio::net::UdpSocket::recv()` surfaces socket errors reported through `SO_ERROR`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Unix stream shutdown
Version boundary: Changed in 1.54.0

`UnixStream::shutdown` treats `ENOTCONN` as a successful shutdown.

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

### Initial socket readiness
Version boundary: Changed in 1.54.0

Sockets from `UnixStream::pair` and `UnixDatagram::pair` are initially marked writable. Accepted sockets are initially marked readable and writable.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.54.0>

## Unix socket permissions and peer credentials

### Peer credentials on GNU Hurd
Version boundary: Added in 1.51.0

On GNU Hurd, Tokio can retrieve peer credentials for Unix-domain sockets.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Unix socket peer process IDs on FreeBSD
Version boundary: Changed in 1.53.0

On FreeBSD, `tokio::net::unix::UCred::pid()` can now report the Unix socket peer's process ID.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.53.0>

### Unix peer credentials on QNX
Version boundary: Changed in 1.53.0

Tokio uses `getpeereid` on QNX to obtain the user and group IDs of a Unix socket peer.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Unix peer credentials on Fuchsia
Version boundary: Added in 1.54.0

Tokio supports the Unix socket peer credential type `UCred` on Fuchsia.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.54.0>

### Unix socket permissions
Version boundary: Added in 1.55.0

Tokio exposes `Permissions` and `mode_t` in `tokio::net::unix`. `UnixSocket::set_permissions` is available on Linux and Android.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Unix peer credentials on unsupported targets
Version boundary: Changed in 1.55.0

On ESP-IDF, Fuchsia, Hurd, NuttX, and Vita, `peer_cred` returns `io::ErrorKind::Unsupported`. Earlier releases could report root credentials on those targets.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

## Pipes

### Read mode for message-mode Windows named pipes
Version boundary: Changed in 1.26.0

Windows named pipes configured with `PipeMode::Message` use message read mode, so reads respect message boundaries.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Pipe read-write mode on Android
Version boundary: Added in 1.46.0

Android supports `tokio::net::unix::pipe::OpenOptions::read_write` for opening a pipe in read-write mode.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Custom I/O on Unix pipes
Version boundary: Added in 1.52.0

Both `tokio::net::unix::pipe::Sender` and `Receiver` now expose `try_io` for custom operations that use Tokio's pipe readiness tracking.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Pipe writers close on shutdown
Version boundary: Changed in 1.55.0

`AsyncWriteExt::shutdown()` closes the write end for both `tokio::net::unix::pipe::Sender` and `tokio::process::ChildStdin`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

## Child processes

### Stable Unix process groups
Version boundary: Changed in 1.40.0

`tokio::process::Command::process_group` is stable on Unix and configures the process group of a child process.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.40.0>

### Spurious pidfd wakeups
Version boundary: Changed in 1.43.2

Spurious pidfd wakeups during child-process handling no longer cause Tokio to panic.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Killing an exited child
Version boundary: Changed in 1.44.0

`tokio::process::Child::start_kill()` succeeds when the child has already exited.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.44.0>

### Custom process spawning
Version boundary: Added in 1.45.0

`tokio::process::Command::spawn_with` lets callers supply the process-spawning operation and get a Tokio child handle back.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Consuming process spawn callbacks
Version boundary: Changed in 1.48.0

`tokio::process::Command::spawn_with` accepts an `FnOnce` callback, so the callback can consume values it captures.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.48.0>

## Signals

### SIGINFO on illumos
Version boundary: Added in 1.43.0

On illumos, use `tokio::signal::unix::SignalKind::info()` to listen for `SIGINFO`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Realtime signals on illumos
Version boundary: Added in 1.43.0

Tokio's Unix signal API supports realtime signals on illumos.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Signal listener return values
Version boundary: unversioned, documented as of 2026-03-03

Tokio signal listeners guarantee that `recv()` never returns `None`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Unix signal driver initialization failure
Version boundary: Changed in 1.55.0

The Unix signal driver returns an error if it cannot create its socket pair.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>
