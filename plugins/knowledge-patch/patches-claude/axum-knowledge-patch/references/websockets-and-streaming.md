# WebSockets and streaming

## WebSockets

### WebSocket close frames are sent explicitly
Version boundary: Removed in 0.8.0

`WebSocket::close` was removed. Send the close frame explicitly with `socket.send(Message::Close(None)).await`.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-v0.8.0>

### HTTP/2 WebSocket routes can use `any`
Version boundary: Added in 0.8.0

HTTP/2 WebSocket upgrades use CONNECT. Register the upgrade handler with `any(ws_endpoint)` to accept upgrades over both HTTP/1.1 and HTTP/2.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-v0.8.0>

### WebSocket streams expose termination
Version boundary: Added in 0.8.5

`WebSocket` implements `FusedStream`, so callers can use `is_terminated()` to check whether the stream can yield more items.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-v0.8.5>

### WebSocket subprotocols can be selected dynamically
Version boundary: Added in 0.8.9

Use `WebSocketUpgrade::requested_protocols()` to inspect the protocols offered by the client and `set_selected_protocol` to set the chosen protocol.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-v0.8.9>

## Server-sent events

### Server-sent events can carry binary data
Version boundary: Added in 0.8.5

Server-sent events support writing arbitrary binary data.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-v0.8.5>

### SSE is available without the `tokio` feature
Version boundary: Changed in 0.8.5

`axum::response::sse` and `Sse` are available with axum’s `tokio` Cargo feature disabled.

Source: <https://github.com/tokio-rs/axum/releases/tag/axum-v0.8.5>

### Custom SSE payloads
Version boundary: unversioned, documented as of 2026-12-21

Use `sse::Event::raw` to send a server-sent event with a fully custom payload.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum/CHANGELOG.md>

## Reader and file streams

### Reader and file streams use larger default chunks
Version boundary: unversioned, documented as of 2026-12-21

The default read chunk size for `AsyncReadBody` and `FileStream` increases from 4 KiB to 64 KiB.

Source: <https://raw.githubusercontent.com/tokio-rs/axum/main/axum-extra/CHANGELOG.md>
