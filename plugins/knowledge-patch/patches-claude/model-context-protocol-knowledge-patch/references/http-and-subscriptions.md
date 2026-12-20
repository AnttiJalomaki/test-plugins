# Streamable HTTP, Sessions, and Resumption

## POST requests and responses

### Streamable HTTP POST bodies
Version boundary: Added in 2025-03-26

A POST body must be a single JSON-RPC request, notification, or response, a nonempty array of requests and/or notifications, or a nonempty array containing only responses. On a POST response stream, the server should send one JSON-RPC response per request in the POST and may batch those responses.

```json
[{"jsonrpc":"2.0","id":1,"method":"ping"}]
```

Source: <https://modelcontextprotocol.io/specification/2025-03-26/basic/transports>

### HTTP status for notifications and responses
Version boundary: Added in 2025-03-26

For a POST containing only JSON-RPC notifications or only responses, the server must return HTTP 202 with an empty body if it accepts the input. If it cannot accept the input, it must return an HTTP error status and may include a JSON-RPC error response without an `id`.

Source: <https://modelcontextprotocol.io/specification/2025-03-26/basic/transports>

### Removal of batched Streamable HTTP POSTs
Version boundary: Removed in 2025-06-18

Each JSON-RPC request, notification, or response must be sent in its own POST with a single message object as the body.

Source: <https://modelcontextprotocol.io/specification/2025-06-18/basic/transports>

### Invalid Origin responses
Version boundary: Changed in 2025-11-25

A Streamable HTTP server must respond with HTTP 403 Forbidden when the `Origin` header is invalid.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/changelog>

### Streamable HTTP request headers
Version boundary: Added in 2026-07-28

Streamable HTTP POST requests now require the standard `Mcp-Method` and `Mcp-Name` routing headers. Tool parameters can supply custom headers via `x-mcp-header`.

```http
Mcp-Method: tools/call
Mcp-Name: lookup
```

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

## HTTP protocol version header

### Negotiated version on subsequent HTTP requests
Version boundary: Added in 2025-06-18

Clients must send the negotiated protocol version in the `MCP-Protocol-Version` header on subsequent HTTP requests.

```http
MCP-Protocol-Version: 2025-06-18
```

Source: <https://modelcontextprotocol.io/specification/2025-06-18/changelog>

### Missing and unsupported HTTP protocol versions
Version boundary: Added in 2025-06-18

When `MCP-Protocol-Version` is absent and the server has no other way to determine the version, the server should assume `2025-03-26`. An invalid or unsupported header value must receive HTTP 400.

Source: <https://modelcontextprotocol.io/specification/2025-06-18/basic/transports>

## SSE routing and recovery

### SSE message routing
Version boundary: Added in 2025-03-26

A GET stream may carry server requests and notifications, which should be unrelated to concurrent client requests, and may carry JSON-RPC responses only when resuming a stream associated with a previous client request. The server must send each message on only one connected stream.

Source: <https://modelcontextprotocol.io/specification/2025-03-26/basic/transports>

### SSE resumption
Version boundary: Added in 2025-03-26

Servers may assign SSE event IDs, which must be unique across all streams in the session or across all streams with that client when sessions are unused. To resume, the client should send GET with `Last-Event-ID`, and the server may replay subsequent events from the disconnected stream only.

Source: <https://modelcontextprotocol.io/specification/2025-03-26/basic/transports>

### SSE response stream lifetime
Version boundary: unversioned, documented as of 2025-06-18

On the SSE stream opened in response to a POST, the server may send requests or notifications before the response, and these should relate to the originating request. The server should not close the stream before sending that response unless the session expires, and should close it after sending the response.

Source: <https://modelcontextprotocol.io/specification/2025-06-18/basic/transports>

### Polling and resuming SSE streams
Version boundary: Added in 2025-11-25

Servers may close SSE streams at will to support polling, including streams opened by GET. Server-initiated closure counts as a disconnection, resumption always uses GET regardless of how the original stream was opened, and event IDs should encode stream identity.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/changelog>

### SSE priming and retry intervals
Version boundary: unversioned, documented as of 2025-11-25

A server opening an SSE stream for a POST should immediately send an event with an ID and empty `data` to prime reconnection, and may close the connection after an ID has been sent while leaving the stream active. Before closing a connection for polling, the server should send an SSE `retry` field, including for GET streams, and the client must wait the specified milliseconds before reconnecting.

```text
id: stream1-0
data:

retry: 1000

```

Source: <https://modelcontextprotocol.io/specification/2025-11-25/basic/transports>

### Streamable HTTP response recovery
Version boundary: Changed in 2026-07-28

Streamable HTTP removes SSE resumption and redelivery, including `Last-Event-ID` and SSE event IDs. A broken response stream loses the in-flight request, which the client must issue again as a new request with a new request ID.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

## Sessions and subscriptions

### Streamable HTTP session handling
Version boundary: Added in 2025-03-26

An `Mcp-Session-Id` issued with `InitializeResult` must contain only visible ASCII (`0x21` through `0x7E`), and servers that require a session ID should return HTTP 400 when a request outside initialization lacks the header. Clients should send DELETE with that header when they are done with a session, and servers may return HTTP 405 if they disallow client-initiated termination.

Source: <https://modelcontextprotocol.io/specification/2025-03-26/basic/transports>

### Streamable HTTP sessions
Version boundary: Removed in 2026-07-28

Streamable HTTP removes protocol-level sessions and the `Mcp-Session-Id` header, and `tools/list`, `resources/list`, and `prompts/list` no longer vary by connection. Servers that need state across calls issue explicit handles that clients pass as ordinary tool arguments.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### Subscription stream
Version boundary: Changed in 2026-07-28

`subscriptions/listen` replaces the Streamable HTTP GET endpoint and `resources/subscribe` and `resources/unsubscribe` with one long-lived POST response stream. Clients opt in with `toolsListChanged`, `promptsListChanged`, `resourcesListChanged`, or `resourceSubscriptions`, and the server acknowledges the subscription and tags its notifications with `io.modelcontextprotocol/subscriptionId` while delivering request-scoped progress and log notifications on the originating request’s response stream.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

## Legacy transport compatibility

### Legacy HTTP+SSE fallback
Version boundary: Changed in 2025-03-26

To support a legacy server, a client should first POST `InitializeRequest` with `Accept: application/json, text/event-stream`. On an HTTP 4xx response, the client should GET the same URL and switch to legacy HTTP+SSE for subsequent communication if the first SSE event is `endpoint`.

Source: <https://modelcontextprotocol.io/specification/2025-03-26/basic/transports>

### HTTP+SSE transport
Version boundary: Deprecated in 2026-07-28

HTTP+SSE, already deprecated in `2025-03-26`, is formally classified as Deprecated under the feature lifecycle policy. Migrate to Streamable HTTP.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>
