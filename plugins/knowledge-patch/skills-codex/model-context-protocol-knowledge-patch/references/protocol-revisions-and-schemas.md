# Protocol Revisions and Schemas

## Lifecycle and server discovery

### Mandatory lifecycle support
Version boundary: Changed in 2025-06-18

Support for the lifecycle operation changed from SHOULD to MUST.

Source: <https://modelcontextprotocol.io/specification/2025-06-18/changelog>

### Implementation descriptions
Version boundary: Added in 2025-11-25

During initialization, `Implementation` can carry an optional human-readable `description` aligned with the registry's `server.json` format.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/changelog>

### Stateless request metadata
Version boundary: Changed in 2026-07-28

The `initialize` and `notifications/initialized` handshake is gone. Every request carries `io.modelcontextprotocol/protocolVersion` and `io.modelcontextprotocol/clientCapabilities` in `_meta`, clients should include `io.modelcontextprotocol/clientInfo`, servers should include `io.modelcontextprotocol/serverInfo` in result `_meta`, and version mismatches return `UnsupportedProtocolVersionError`.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### Server discovery
Version boundary: Added in 2026-07-28

Servers must implement `server/discover` to advertise supported protocol versions, capabilities, and identity. Clients may call it before any other request to select a version, or use it as a backward-compatibility probe over stdio.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### Capability extensions
Version boundary: Added in 2026-07-28

`ClientCapabilities` and `ServerCapabilities` now include an `extensions` field for optional extensions outside the core protocol.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### Cache fields on server discovery
Version boundary: Added in 2026-07-28

The `server/discover` result must include the `CacheableResult` fields `ttlMs` and `cacheScope`.

Source: <https://modelcontextprotocol.io/specification/2026-07-28/changelog>

## Metadata, progress, and logging

### Descriptive progress updates
Version boundary: Added in 2025-03-26

A `ProgressNotification` can include a `message` field to report a descriptive status update.

Source: <https://modelcontextprotocol.io/specification/2025-03-26/changelog>

### Metadata on additional interfaces
Version boundary: Added in 2025-06-18

Additional interface types can carry `_meta`. The revision specifies how to use the field.

Source: <https://modelcontextprotocol.io/specification/2025-06-18/changelog>

### Removed methods and request-scoped logging
Version boundary: Removed in 2026-07-28

`ping`, `logging/setLevel`, and `notifications/roots/list_changed` are removed. Clients set the log level per request with `io.modelcontextprotocol/logLevel` in `_meta`, and servers must not emit `notifications/message` for requests that omit it.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### Trace context metadata
Version boundary: Added in 2026-07-28

The OpenTelemetry propagation convention uses `traceparent`, `tracestate`, and `baggage` as `_meta` keys.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

## Completion

### Completion capability
Version boundary: Added in 2025-03-26

Servers can use the `completions` capability to explicitly advertise support for argument autocompletion suggestions.

Source: <https://modelcontextprotocol.io/specification/2025-03-26/changelog>

### Context-aware completion requests
Version boundary: Added in 2025-06-18

`CompletionRequest` can carry previously resolved variables in `context` so completion can use those values.

Source: <https://modelcontextprotocol.io/specification/2025-06-18/changelog>

## Schema definitions and presentation

### Display titles in the schema
Version boundary: Added in 2025-06-18

The `title` field provides a human-friendly display name and lets `name` serve as the programmatic identifier.

Source: <https://modelcontextprotocol.io/specification/2025-06-18/changelog>

### Icon metadata
Version boundary: Added in 2025-11-25

Servers can expose icons as metadata on tools, resources, resource templates, and prompts.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/changelog>

### Default JSON Schema dialect
Version boundary: Changed in 2025-11-25

MCP schema definitions default to the JSON Schema 2020-12 dialect.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/changelog>

### Standalone request parameter schemas
Version boundary: Changed in 2025-11-25

Request payloads now have standalone parameter schemas that can be referenced independently of their JSON-RPC method definitions.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/changelog>

### Fractional schema values
Version boundary: Changed in 2026-07-28

`schema.json` now accepts fractional `minimum`, `maximum`, and numeric `default` values where the TypeScript definitions use `number`.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

## Tool and resource results

### Structured tool results and text fallback
Version boundary: Added in 2025-06-18

A tool can return a JSON object in `structuredContent` and, when it does, should also serialize the same JSON into a text block in `content` for older clients. If the tool declares an `outputSchema`, the server must return structured results that conform to it, and clients should validate them.

```json
{
  "content": [{"type": "text", "text": "{\"count\":3}"}],
  "structuredContent": {"count": 3}
}
```

Source: <https://modelcontextprotocol.io/specification/2025-06-18/server/tools>

### Resource links from tools
Version boundary: Added in 2025-06-18

A tool may return a `resource_link` item in `content` with a URI the client can fetch or subscribe to. Linked resources are not guaranteed to appear in `resources/list`.

```json
{"type": "resource_link", "uri": "file:///project/report.txt", "name": "report.txt"}
```

Source: <https://modelcontextprotocol.io/specification/2025-06-18/server/tools>

### Resources capability for embedded tool results
Version boundary: unversioned, documented as of 2025-06-18

Servers that embed resources in tool results should implement the `resources` capability.

Source: <https://modelcontextprotocol.io/specification/2025-06-18/server/tools>

### Tool input validation errors
Version boundary: Changed in 2025-11-25

Tool input validation failures should be returned as Tool Execution Errors so the calling model can correct the input.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/changelog>

### Deterministic tool ordering
Version boundary: Changed in 2026-07-28

Servers should return tools from `tools/list` in a deterministic order so clients can cache the list consistently.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### Cacheable results
Version boundary: Added in 2026-07-28

Results from `tools/list`, `prompts/list`, `resources/list`, `resources/read`, and `resources/templates/list` must include `ttlMs` and `cacheScope` via `CacheableResult`. `ttlMs` is a freshness hint in milliseconds, `cacheScope` is `"public"` or `"private"` and controls whether shared intermediaries may cache the response, and both fields complement existing `listChanged` notifications.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "resultType": "complete",
    "tools": [],
    "ttlMs": 30000,
    "cacheScope": "private"
  }
}
```

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### Resource-not-found error
Version boundary: Changed in 2026-07-28

A missing resource now returns JSON-RPC `-32602` (Invalid Params) in place of `-32002`.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### Tool schemas and structured results
Version boundary: Changed in 2026-07-28

`inputSchema` and `outputSchema` can use any JSON Schema 2020-12 keyword, and `structuredContent` can be any JSON value. The revision adds `$ref` resolution requirements and resource bounds for composition keywords.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

## Protocol errors

### JSON-RPC error-code allocation
Version boundary: Changed in 2026-07-28

`-32000` through `-32019` are implementation-defined, with existing SDK usage grandfathered, and `-32020` through `-32099` are reserved for MCP. `HeaderMismatch` is `-32020`, `MissingRequiredClientCapability` is `-32021`, and `UnsupportedProtocolVersion` is `-32022`, and the schema now includes `HeaderMismatchError`.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>
