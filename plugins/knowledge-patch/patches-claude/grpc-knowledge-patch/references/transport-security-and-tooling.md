# Transport Security, HTTP/2 Limits, and Tooling

## TLS, credentials, and identities

### Post-quantum TLS key exchange by default

_(core-1.83.0)_

gRPC Core now enables post-quantum cryptography by default for TLS key exchange.

### Bundled TLS trust roots

_(2026-10-grpc-grpc-release-notes)_

gRPC Core 1.84.1 and 1.85.0 update the bundled CA roots used for TLS certificate verification.

_(2026-11-grpc-grpc-release-notes)_

gRPC Core 1.86.0 switches its bundled TLS trust roots to the Chromium root set.

### ML-KEM-1024 key exchange

_(2026-10-grpc-grpc-release-notes)_

gRPC Core 1.85.0 adds ML-KEM-1024 as a TLS key exchange option.

### OpenSSL version support

_(2026-10-grpc-grpc-release-notes)_

gRPC Core 1.85.0 adds support for OpenSSL 4 and drops support for OpenSSL 1.0.2.

### Android OkHttp server TLS 1.3

_(java-1.83.0)_

The gRPC-Java OkHttp server transport now enables TLS 1.3 on Android.

### S2A post-quantum key exchange by default

_(2026-09-grpc-grpc-java-release-notes)_

gRPC-Java's S2A transport now defaults to a post-quantum key exchange group.

### Netty TLS hostname verification

_(2026-10-grpc-grpc-java-release-notes)_

gRPC-Java 1.85.0 honors the endpoint identification algorithm configured on a Netty client's TLS context. An explicit empty string disables hostname verification. A `null` algorithm falls back to `HTTPS`.

### SPIFFE certificate extraction

_(2026-09-grpc-grpc-java-release-notes)_

When extracting SPIFFE certificates from JWKs, gRPC-Java uses only the first certificate in each `x5c` list. It skips JWK entries with a missing or empty `x5c` list and continues processing the remaining entries.

### Call credentials security level

_(2026-11-grpc-grpc-java-release-notes)_

gRPC-Java adds `CallCredentials.allowedSecurityLevel()` for querying the transport security level allowed by call credentials.

### Asynchronous Binder security policies

_(2026-09-grpc-grpc-java-release-notes)_

gRPC-Java Binder servers can now load their `SecurityPolicy` asynchronously.

### Context-based Binder permission policies

_(2026-10-grpc-grpc-java-release-notes)_

gRPC-Java 1.85.0 adds a `SecurityPolicies.hasPermissions` overload that takes an Android `Context`. The overload that takes a `PackageManager` is deprecated.

### STS token exchange redirects

_(2026-09-grpc-grpc-go-release-notes)_

gRPC-Go stops the STS token exchange if the endpoint returns an HTTP redirect. Configure the token endpoint that handles the exchange directly.

### ALTS record frame size negotiation

_(2026-09-grpc-grpc-go-release-notes)_

gRPC-Go ALTS supports dynamic record frame size negotiation. `GRPC_GO_EXPERIMENTAL_ALTS_MAX_FRAME_SIZE` sets the maximum frame size, which defaults to 4 KiB and is capped at 512 KiB.

```sh
export GRPC_GO_EXPERIMENTAL_ALTS_MAX_FRAME_SIZE=65536
```

## HTTP/2 framing, metadata, and transport lifecycle

### Netty server stream limits at startup

_(java-1.83.1)_

The gRPC Java Netty server now enforces its client-initiated stream limit from connection startup, before receiving the HTTP/2 `SETTINGS_ACK`.

### Netty handling of unknown GOAWAY error codes

_(2026-10-grpc-grpc-java-release-notes)_

The gRPC-Java Netty client in 1.84.1 and 1.85.0 treats an unrecognized HTTP/2 `GOAWAY` error code as `INTERNAL_ERROR` and shuts down the transport cleanly.

### HPACK never-indexed metadata keys

_(2026-10-grpc-grpc-java-release-notes)_

gRPC-Java 1.85.0 adds `NettyChannelBuilder.neverIndexMetadataKey` and `neverIndexMetadataKeys`. Use them to send selected outbound metadata keys with HPACK's never-indexed literal representation.

### Go frame flood limits and control-buffer throttling

_(go-1.82.1)_

gRPC-Go servers stop reading from a connection when it exceeds the HTTP/2 frame flood limit. The limit defaults to 100 frames, excludes DATA and HEADERS, and can be overridden with `GRPC_GO_EXPERIMENTAL_CONTROL_BUFFER_THROTTLE_LIMIT`.

```sh
export GRPC_GO_EXPERIMENTAL_CONTROL_BUFFER_THROTTLE_LIMIT=200
```

_(2026-10-grpc-grpc-go-release-notes)_

gRPC-Go now counts only peer-induced control frames toward `GRPC_GO_EXPERIMENTAL_CONTROL_BUFFER_THROTTLE_LIMIT`, whose default rises from 100 to 10,000. The transport closes client connections if reads stay throttled for 10 seconds.

### HTTP error responses ending with an empty DATA frame

_(2026-09-grpc-grpc-go-release-notes)_

gRPC-Go preserves the HTTP-mapped RPC status code and response body when a non-gRPC HTTP response ends with an empty DATA frame.

### Outgoing metadata validation

_(2026-09-grpc-grpc-go-release-notes)_

gRPC-Go fails an RPC with `codes.Internal` if per-RPC credentials, `balancer.PickResult.Metadata`, or a resolver address provide invalid metadata keys or values.

### Truncated headers and message bodies

_(2026-09-grpc-grpc-go-release-notes)_

The gRPC-Go transport returns `io.ErrUnexpectedEOF` if EOF interrupts a partial header or message body read.

### Forceful stop during graceful shutdown

_(2026-10-grpc-grpc-go-release-notes)_

In gRPC-Go, `Server.Stop()` can force the server to terminate while `Server.GracefulStop()` is waiting for active handlers.

### Stream IDs after truncated HEADERS

_(2026-10-grpc-grpc-go-release-notes)_

The gRPC-Go server records stream IDs even when a `HEADERS` frame is truncated. Reusing an ID from such a frame triggers an HTTP/2 protocol error.

### End-of-stream on request HEADERS

_(2026-10-grpc-grpc-go-release-notes)_

The gRPC-Go server terminates the stream immediately when a `HEADERS` frame has `END_STREAM` set, preventing a server handler from hanging on a message read.

### Requests without an authority

_(2026-10-grpc-grpc-go-release-notes)_

The gRPC-Go server rejects requests missing both `:authority` and `Host` with HTTP 400 and gRPC status `Internal`.

### Single-key outgoing metadata lookup

_(2026-10-grpc-grpc-go-release-notes)_

Use gRPC-Go's `metadata.ValueFromOutgoingContext` to read metadata for one key from an outgoing context without copying the entire metadata map.

```go
values := metadata.ValueFromOutgoingContext(ctx, "x-request-id")
```

### Delayed request deserialization

_(2026-11-grpc-grpc-java-release-notes)_

For unary and server-streaming RPCs, the gRPC-Java server waits for the client to half-close before deserializing the request. If cancellation comes first, the server discards the buffered request bytes without deserializing them.

### Stream resets after early response trailers

_(2026-11-grpc-grpc-java-release-notes)_

The gRPC-Java Netty and OkHttp clients reset the stream if response trailers arrive before the client sends `END_STREAM` on the request.

### Graceful Netty server connection shutdown

_(2026-11-grpc-grpc-java-release-notes)_

The gRPC-Java Netty server drains a connection before closing it during graceful shutdown.

### OkHttp TLS handshake read timeout

_(2026-11-grpc-grpc-java-release-notes)_

The gRPC-Java OkHttp transport applies a socket read timeout during the TLS handshake.

### Binder stream lifecycle callbacks

_(2026-11-grpc-grpc-java-release-notes)_

The gRPC-Java Binder transport delivers `closed()` to streams started after shutdown and suppresses `onReady()` notifications for closed inbound streams.

## Connections, proxies, and channel options

### Hostname suffix matching for `no_proxy`

_(2026-09-grpc-grpc-release-notes)_

gRPC Core now matches `no_proxy` domain suffixes at hostname label boundaries when deciding whether to bypass the proxy.

### Child channel options

_(2026-10-grpc-grpc-release-notes)_

gRPC Core 1.85.0 adds support for passing options to child channels under gRFC A110.

### Non-xDS sidechannel factory

_(2026-11-grpc-grpc-release-notes)_

gRPC Core 1.86.0 adds a channel factory for sidechannel communication in deployments without xDS.

### c-ares writes to closed sockets

_(2026-11-grpc-grpc-release-notes)_

gRPC Core 1.86.0 avoids raising `SIGPIPE` when the EventEngine's c-ares resolver writes to a closed TCP socket. This prevents those writes from terminating processes with the default signal handling.

## Code generation and language runtimes

### Linux ARM64 `protoc` build

_(core-1.83.0)_

C# `Grpc.Tools` now builds `protoc` for Linux ARM64 on `manylinux_2_28` and fixes an ARM64 segmentation fault in the tool.

### Native macOS ARM64 support in `Grpc.Tools`

_(2026-09-grpc-grpc-release-notes)_

gRPC C# ships universal macOS binaries in `Grpc.Tools`, so its code generation tools can run natively on Apple Silicon.

### Manual receipt of unary responses

_(2026-11-grpc-grpc-release-notes)_

In gRPC Objective-C 1.81.2, `GRPCUnaryProtoCall` exposes `receiveNextMessage`. Use `[call receiveNextMessage]` to request delivery of the response when using manual receive flow control.

### Ruby 3.1 support removed

_(2026-11-grpc-grpc-release-notes)_

gRPC Ruby 1.81.2 drops support for Ruby 3.1.

### Composed Ruby call credential lifetime

_(2026-11-grpc-grpc-release-notes)_

A composed `CallCredentials` object in gRPC Ruby 1.81.2 retains its source credentials, so the caller can let the original Ruby references go out of scope.

### PHP callback recursion checks

_(2026-11-grpc-grpc-release-notes)_

gRPC Core 1.78.2 disables PHP's infinite recursion check during callbacks from Core into PHP.
