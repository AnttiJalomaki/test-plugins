# Transport, Sessions, and Subscriptions

Each entry is scoped to its attributed revision; later revision changes are stated explicitly.

## Send HTTP messages and validate request headers

### Streamable HTTP POST bodies and outcomes (`2025-03-26-compat`)

Send JSON-RPC messages by POST to the MCP endpoint with `Accept: application/json, text/event-stream`. The body can be a single message, a nonempty batch of requests and notifications in any combination, or a nonempty batch of responses such as the following.

```json
[
  {"jsonrpc": "2.0", "id": 1, "result": {}},
  {"jsonrpc": "2.0", "id": 2, "result": {}}
]
```

For a POST containing only notifications or only responses, the server must return HTTP 202 with an empty body on acceptance or an HTTP error on rejection, optionally with a JSON-RPC error response with the `id` member omitted. For a POST containing a JSON-RPC request, the client must support both `application/json` and `text/event-stream` responses.

### Negotiated HTTP version, fallback, and rejection (`2025-06-18`, `2025-06-18-compat`)

After initialization, send the negotiated revision in `MCP-Protocol-Version` on each subsequent HTTP request.

```http
MCP-Protocol-Version: 2025-06-18
```

If `MCP-Protocol-Version` is absent and the server cannot determine the version from session state or another source, it should assume `2025-03-26`. A supplied invalid or unsupported version must receive HTTP 400.

### Invalid Origin responses (`2025-11-25`)

A Streamable HTTP server must return HTTP 403 Forbidden when the `Origin` header is invalid.

### Streamable HTTP routing headers (`2026-07-28`)

Streamable HTTP POSTs use the standard routing headers `Mcp-Method` and `Mcp-Name`. Tool parameters can supply custom headers through `x-mcp-header`.

```http
Mcp-Method: tools/call
Mcp-Name: export_report
```

## Manage HTTP sessions and cross-call state

### Session IDs, recovery, and client termination (`2025-03-26-compat`)

A server can return an `Mcp-Session-Id` header with `InitializeResult` using only visible ASCII (`0x21`–`0x7E`), and the client must echo it on every subsequent HTTP request. A server requiring the header should return HTTP 400 if a subsequent request omits it, and an HTTP 404 on a request carrying it requires a fresh `InitializeRequest` with the header omitted.

Clients should send `DELETE` with `Mcp-Session-Id` when finished. Servers may return HTTP 405 if client-initiated termination is unavailable.

### Session removal and cross-call state (`2026-07-28`)

Streamable HTTP drops MCP sessions and the `Mcp-Session-Id` header. The tools, prompts, and resources lists can no longer vary by connection. Carry cross-call state with explicit server-minted handles passed as ordinary tool arguments.

## Route streams, resume connections, and subscribe

### Standalone SSE message routing (`2025-03-26-compat`)

A GET to the MCP endpoint with `Accept: text/event-stream` opens a standalone SSE stream for server requests and notifications or returns HTTP 405 if standalone streaming is unavailable. The server must send each message on just one stream and may send JSON-RPC responses on a GET stream only when resuming an earlier request’s stream.

### SSE request stream lifetime (`2025-06-18-compat`)

On a POST response stream, server requests and notifications should relate to the client request that opened it. The server should keep that stream open until it sends the JSON-RPC response unless the session expires, then close it after sending the response.

### SSE resumption (`2025-03-26-compat`)

To resume after disconnection, the client should GET the MCP endpoint with `Last-Event-ID`, and the server may replay messages only from the disconnected stream. If the server assigns event IDs, they must be unique across all streams in the session or across all streams for that client when session management is disabled.

```http
GET /mcp HTTP/1.1
Host: api.example.com
Accept: text/event-stream
Last-Event-ID: event-42
Mcp-Session-Id: session-id
```

### Pollable SSE streams, priming, and reconnect delays (`2025-11-25`, `2025-11-25-compat`)

Streamable HTTP servers can close SSE streams to let clients poll, including streams opened by GET. Server-initiated closure counts as a disconnect and can be resumed via GET regardless of the opening method. Event IDs should encode the stream identity.

When a POST opens an SSE stream, the server should immediately send an event ID with an empty `data` field to establish a resume cursor. Before closing a POST or GET connection while its stream remains active, the server should send an SSE `retry` field, and the client must wait that many milliseconds before reconnecting.

```text
id: stream1-0
data:
retry: 1500

```

### Broken SSE streams (`2026-07-28`)

Streamable HTTP removes SSE event IDs, `Last-Event-ID` resumption, and message redelivery. A broken response stream loses the in-flight request, so the client must issue a new request with a fresh JSON-RPC ID.

### Subscription stream (`2026-07-28`)

Use the long-lived POST response to `subscriptions/listen` in place of the HTTP GET stream and `resources/subscribe` and `resources/unsubscribe`. Opt in with `toolsListChanged`, `promptsListChanged`, `resourcesListChanged`, or `resourceSubscriptions`. The server acknowledges the subscription and tags its notifications with `io.modelcontextprotocol/subscriptionId`. Request-scoped progress and log messages continue on their own request's response stream.

### Removed methods and request-scoped logging (`2026-07-28`)

Remove calls to `ping` and `logging/setLevel` and stop sending `notifications/roots/list_changed`. Set `io.modelcontextprotocol/logLevel` in a request's `_meta` to receive `notifications/message` for that request. Servers must suppress those messages when the field is absent.

## Handle legacy HTTP+SSE compatibility

### Legacy HTTP+SSE fallback (`2025-03-26-compat`)

Try a Streamable HTTP `InitializeRequest` POST to the supplied URL, then on any HTTP 4xx, GET the same URL and switch to legacy HTTP+SSE if the first SSE event is `endpoint`. Servers supporting both transports can keep the legacy SSE and POST endpoints alongside the MCP endpoint or share the POST endpoint.

### HTTP+SSE deprecation (`2026-07-28`)

Legacy HTTP+SSE is formally classified as Deprecated. Migrate to Streamable HTTP.
