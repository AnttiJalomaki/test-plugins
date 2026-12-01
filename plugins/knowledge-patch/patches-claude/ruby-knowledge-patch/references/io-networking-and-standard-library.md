# I/O, Networking, and Standard Library

## Opening TCP connections and handling DNS failures

### TCP fast fallback (3.4.0)

`Socket.tcp`, `TCPSocket.new`, and `TCPSocket.open` use Happy Eyeballs v2 by default to race IPv6 and IPv4 connection attempts. Disable it for one call with `fast_fallback: false`, or process-wide with `Socket.tcp_fast_fallback = false` or `RUBY_TCP_NO_FAST_FALLBACK=1`.

### Local TCP binding with fast fallback (2026-11-ruby-release-notes)

Specifying a local port disables TCP fast fallback. Ruby 4.0.10 also fixes an IPv4 local bind address on the fast-fallback path when a local port is omitted.

### TCP open deadlines (4.0.0)

`Socket.tcp` and `TCPSocket.new` accept `open_timeout:` for the initial connection. `TCPSocket.new` raises `IO::TimeoutError` when the caller's timeout expires. OS-level timeouts and some `Socket.tcp` timeout paths can raise `Errno::ETIMEDOUT`.

### Socket resolution error codes (3.4.0)

`Socket::ResolutionError#error_code` exposes the code for a name-resolution failure.

### Bundled `resolv` security update (ruby-ruby-news-current)

Upgrade the `resolv` gem bundled with Ruby to address CVE-2026-80212 and CVE-2026-80213.

### Ruby 4.0 DNS timeout fix (ruby-ruby-news-current)

Ruby 4.0.5 fixes CVE-2026-46727, a use-after-free in the pthread-based `getaddrinfo` timeout handler. Upgrade Ruby 4.0 installations to 4.0.5 or later.

## Reading, opening, and inspecting files

### IO timeouts and pipe commands (4.0.0)

`IO.select` accepts `Float::INFINITY` for an indefinite wait. Ruby removes implicit subprocess creation via a leading `|` in `Kernel#open` and the affected `IO` class methods.

### Negative IO read lengths (2026-11-ruby-release-notes)

The Ruby 4.0.10 backport for `IO#sysread` and `IO#pread` adds a negative-length check for calls that supply an output buffer.

### Byte-limited IO reads (2026-11-ruby-release-notes)

With a `nil` separator, `IO#gets(nil, limit)` now reads past a `0xFF` byte that occurs before the limit.

### Anonymous temporary files (3.4.0)

Use `Tempfile.create(anonymous: true)` when only an open file handle is needed. Ruby removes the temporary file's directory entry immediately, so the caller can use the handle without later cleaning up a pathname.

### File creation time on Linux (4.0.0)

`File::Stat#birthtime` can return file creation time on Linux when both the kernel and filesystem support it through `statx`.

## Handling standard library and process behavior

### Negative timeouts (3.4.0)

`Timeout.timeout` rejects negative durations.

### URI parser default (3.4.0)

`URI` now parses with its RFC 3986 parser by default, changing behavior for code that depended on RFC 2396 parsing.

### Net::HTTP request content type (4.0.0)

`Net::HTTP` removes the automatic `application/x-www-form-urlencoded` fallback for requests with a body. Set the `Content-Type` header explicitly if the server expects one.

### Failed process launches on Windows (2026-11-ruby-release-notes)

If `Process.spawn` fails to change to its `chdir:` directory on Windows, Ruby 4.0.10 restores the parent process's environment, umask, and redirections.
