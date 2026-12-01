# Transport Security, HTTP/2 Limits, and Tooling

## TLS key exchange and trust roots

### Post-quantum TLS key exchange by default

Attribution: `core-1.83.0`.

gRPC Core now enables post-quantum cryptography by default for TLS key exchange.

### S2A post-quantum key exchange by default

Attribution: `2026-09-grpc-grpc-java-release-notes`.

gRPC-Java's S2A transport now defaults to a post-quantum key exchange group.

### ML-KEM-1024 key exchange

Attribution: `2026-10-grpc-grpc-release-notes`.

gRPC Core 1.85.0 adds ML-KEM-1024 as a TLS key exchange option.

### Bundled TLS trust roots

Attribution: `2026-10-grpc-grpc-release-notes`.

gRPC Core 1.84.1 and 1.85.0 update the bundled CA roots used for TLS certificate verification.

Attribution: `2026-11-grpc-grpc-release-notes`.

gRPC Core 1.86.0 switches its bundled TLS trust roots to the Chromium root set.

### OpenSSL version support

Attribution: `2026-10-grpc-grpc-release-notes`.

gRPC Core 1.85.0 adds support for OpenSSL 4 and drops support for OpenSSL 1.0.2.

### Android OkHttp server TLS 1.3

Attribution: `java-1.83.0`.

The gRPC-Java OkHttp server transport now enables TLS 1.3 on Android.

### Netty TLS hostname verification

Attribution: `2026-10-grpc-grpc-java-release-notes`.

gRPC-Java 1.85.0 honors the endpoint identification algorithm configured on a Netty client's TLS context. An explicit empty string disables hostname verification. A `null` algorithm falls back to `HTTPS`.

### SPIFFE certificate extraction

Attribution: `2026-09-grpc-grpc-java-release-notes`.

When extracting SPIFFE certificates from JWKs, gRPC-Java uses only the first certificate in each `x5c` list. It skips JWK entries with a missing or empty `x5c` list and continues processing the remaining entries.

## Credential transport and proxy selection

### STS token exchange redirects

Attribution: `2026-09-grpc-grpc-go-release-notes`.

gRPC-Go stops the STS token exchange if the endpoint returns an HTTP redirect. Configure the token endpoint that handles the exchange directly.

### ALTS record frame size negotiation

Attribution: `2026-09-grpc-grpc-go-release-notes`.

gRPC-Go ALTS supports dynamic record frame size negotiation. `GRPC_GO_EXPERIMENTAL_ALTS_MAX_FRAME_SIZE` sets the maximum frame size, which defaults to 4 KiB and is capped at 512 KiB.

```sh
export GRPC_GO_EXPERIMENTAL_ALTS_MAX_FRAME_SIZE=65536
```

### Hostname suffix matching for `no_proxy`

Attribution: `2026-09-grpc-grpc-release-notes`.

gRPC Core now matches `no_proxy` domain suffixes at hostname label boundaries when deciding whether to bypass the proxy.

## HTTP/2 flow, limits, and stream handling

### gRPC-Go frame flood limits and transport throttling

Attribution: `go-1.82.1`.

gRPC-Go servers stop reading from a connection when it exceeds the HTTP/2 frame flood limit. The limit defaults to 100 frames, excludes DATA and HEADERS, and can be overridden with `GRPC_GO_EXPERIMENTAL_CONTROL_BUFFER_THROTTLE_LIMIT`.

```sh
export GRPC_GO_EXPERIMENTAL_CONTROL_BUFFER_THROTTLE_LIMIT=200
```

Attribution: `2026-10-grpc-grpc-go-release-notes`.

gRPC-Go now counts only peer-induced control frames toward `GRPC_GO_EXPERIMENTAL_CONTROL_BUFFER_THROTTLE_LIMIT`, whose default rises from 100 to 10,000. The transport closes client connections if reads stay throttled for 10 seconds.

### Netty server stream limits at startup

Attribution: `java-1.83.1`.

The gRPC Java Netty server now enforces its client-initiated stream limit from connection startup, before receiving the HTTP/2 `SETTINGS_ACK`.

### Netty handling of unknown GOAWAY error codes

Attribution: `2026-10-grpc-grpc-java-release-notes`.

The gRPC-Java Netty client in 1.84.1 and 1.85.0 treats an unrecognized HTTP/2 `GOAWAY` error code as `INTERNAL_ERROR` and shuts down the transport cleanly.

### HPACK never-indexed metadata keys

Attribution: `2026-10-grpc-grpc-java-release-notes`.

gRPC-Java 1.85.0 adds `NettyChannelBuilder.neverIndexMetadataKey` and `neverIndexMetadataKeys`. Use them to send selected outbound metadata keys with HPACK's never-indexed literal representation.

### HTTP error responses ending with an empty DATA frame

Attribution: `2026-09-grpc-grpc-go-release-notes`.

gRPC-Go preserves the HTTP-mapped RPC status code and response body when a non-gRPC HTTP response ends with an empty DATA frame.

### Truncated headers and message bodies

Attribution: `2026-09-grpc-grpc-go-release-notes`.

The gRPC-Go transport returns `io.ErrUnexpectedEOF` if EOF interrupts a partial header or message body read.

### Stream IDs after truncated HEADERS

Attribution: `2026-10-grpc-grpc-go-release-notes`.

The gRPC-Go server records stream IDs even when a `HEADERS` frame is truncated. Reusing an ID from such a frame triggers an HTTP/2 protocol error.

### End-of-stream on request HEADERS

Attribution: `2026-10-grpc-grpc-go-release-notes`.

The gRPC-Go server terminates the stream immediately when a `HEADERS` frame has `END_STREAM` set, preventing a server handler from hanging on a message read.

### Requests without an authority

Attribution: `2026-10-grpc-grpc-go-release-notes`.

The gRPC-Go server rejects requests missing both `:authority` and `Host` with HTTP 400 and gRPC status `Internal`.

### Stream resets after early response trailers

Attribution: `2026-11-grpc-grpc-java-release-notes`.

The gRPC-Java Netty and OkHttp clients reset the stream if response trailers arrive before the client sends `END_STREAM` on the request.

## Metadata, shutdown, and resolver behavior

### Outgoing metadata validation

Attribution: `2026-09-grpc-grpc-go-release-notes`.

gRPC-Go fails an RPC with `codes.Internal` if per-RPC credentials, `balancer.PickResult.Metadata`, or a resolver address provide invalid metadata keys or values.

### Single-key outgoing metadata lookup

Attribution: `2026-10-grpc-grpc-go-release-notes`.

Use gRPC-Go's `metadata.ValueFromOutgoingContext` to read metadata for one key from an outgoing context without copying the entire metadata map.

```go
values := metadata.ValueFromOutgoingContext(ctx, "x-request-id")
```

### Forceful stop during graceful shutdown

Attribution: `2026-10-grpc-grpc-go-release-notes`.

In gRPC-Go, `Server.Stop()` can force the server to terminate while `Server.GracefulStop()` is waiting for active handlers.

### Graceful Netty server connection shutdown

Attribution: `2026-11-grpc-grpc-java-release-notes`.

The gRPC-Java Netty server drains a connection before closing it during graceful shutdown.

### OkHttp TLS handshake read timeout

Attribution: `2026-11-grpc-grpc-java-release-notes`.

The gRPC-Java OkHttp transport applies a socket read timeout during the TLS handshake.

### c-ares writes to closed sockets

Attribution: `2026-11-grpc-grpc-release-notes`.

gRPC Core 1.86.0 avoids raising `SIGPIPE` when the EventEngine's c-ares resolver writes to a closed TCP socket. This prevents those writes from terminating processes with the default signal handling.

## Core channel construction

### Child channel options

Attribution: `2026-10-grpc-grpc-release-notes`.

gRPC Core 1.85.0 adds support for passing options to child channels under gRFC A110.

### Non-xDS sidechannel factory

Attribution: `2026-11-grpc-grpc-release-notes`.

gRPC Core 1.86.0 adds a channel factory for sidechannel communication in deployments without xDS.

## Code generation and build tooling

### Android API level 24 minimum

Attribution: `2026-09-grpc-grpc-java-release-notes`.

gRPC-Java 1.84.0 requires Android API level 24 (Android 7.0 Nougat) or later.

### Protobuf Edition 2026 support

Attribution: `2026-09-grpc-grpc-java-release-notes`.

The gRPC-Java compiler plugin supports `EDITION_2026` when built against Protobuf 7.35.0 (v35.0) or later.

### Bazel protoc toolchain selection

Attribution: `2026-10-grpc-grpc-java-release-notes`.

In gRPC-Java 1.85.0, `java_grpc_library` and `java_lite_grpc_library` use the same `protoc` binary and options as `java_proto_library`, as selected through Protobuf's `proto_lang_toolchain`.

### Bazel builds with JDK 25

Attribution: `2026-11-grpc-grpc-java-release-notes`.

The gRPC-Java Bazel `WORKSPACE` supports JDK 25 builds with `rules_java` 9.1.0.

### Linux ARM64 `protoc` build

Attribution: `core-1.83.0`.

C# `Grpc.Tools` now builds `protoc` for Linux ARM64 on `manylinux_2_28` and fixes an ARM64 segmentation fault in the tool.

### Native macOS ARM64 support in `Grpc.Tools`

Attribution: `2026-09-grpc-grpc-release-notes`.

gRPC C# ships universal macOS binaries in `Grpc.Tools`, so its code generation tools can run natively on Apple Silicon.

## Objective-C, Ruby, and PHP runtime APIs

### Manual receipt of unary responses

Attribution: `2026-11-grpc-grpc-release-notes`.

In gRPC Objective-C 1.81.2, `GRPCUnaryProtoCall` exposes `receiveNextMessage`. Use `[call receiveNextMessage]` to request delivery of the response when using manual receive flow control.

### Ruby 3.1 support removed

Attribution: `2026-11-grpc-grpc-release-notes`.

gRPC Ruby 1.81.2 drops support for Ruby 3.1.

### Composed Ruby call credential lifetime

Attribution: `2026-11-grpc-grpc-release-notes`.

A composed `CallCredentials` object in gRPC Ruby 1.81.2 retains its source credentials, so the caller can let the original Ruby references go out of scope.

### PHP callback recursion checks

Attribution: `2026-11-grpc-grpc-release-notes`.

gRPC Core 1.78.2 disables PHP's infinite recursion check during callbacks from Core into PHP.
