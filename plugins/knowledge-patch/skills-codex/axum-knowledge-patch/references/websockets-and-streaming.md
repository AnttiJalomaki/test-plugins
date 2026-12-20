# WebSockets and streaming

## WebSocket upgrades and lifecycle

### HTTP/1.1 and HTTP/2 upgrade routing (axum 0.8.0)

Register a `WebSocketUpgrade` handler with `.route("/ws", axum::routing::any(ws_endpoint))` to accept HTTP/1.1 GET upgrades and HTTP/2 extended CONNECT on the same path.

### Explicit WebSocket close frames (axum 0.8.0)

The inherent `WebSocket::close` method was removed. Send a close frame with `socket.send(Message::Close(None)).await?`, or pass a `CloseFrame` with a code and reason in `Some`.

### WebSocket stream termination in axum

From 0.8.5, `WebSocket` implements `FusedStream`. Use `is_terminated()` to check whether the stream has ended in a loop that polls several streams.

### Dynamic WebSocket subprotocol selection in axum

From 0.8.9, inspect the client's offers with `WebSocketUpgrade::requested_protocols()` and select one with `set_selected_protocol` before calling `on_upgrade`.

## Server-sent events

### Byte data in axum SSE

From 0.8.5, the server can write arbitrary bytes into SSE data fields, including bytes that cannot be represented in a Rust string.

### Axum SSE without the tokio feature

From 0.8.5, disabling axum's `tokio` feature leaves the `sse` module and `Sse` type available.

## Streaming request bodies

### Default body limits for axum-extra JsonLines

Starting in 0.12.5, `JsonLines` enforces axum's default request body limit. Configure `DefaultBodyLimit` for routes that accept larger newline-delimited JSON streams.
