# Lifecycle, Messages, Metadata, and Schemas

## Lifecycle, discovery, and capabilities

See also [Stateless request metadata](../SKILL.md#stateless-request-metadata) and [Cache fields on server discovery](#cache-fields-on-server-discovery).

### Mandatory lifecycle support
Version boundary: Changed in 2025-06-18

Support for the lifecycle operation changed from SHOULD to MUST.

Source: <https://modelcontextprotocol.io/specification/2025-06-18/changelog>

### Implementation descriptions
Version boundary: Added in 2025-11-25

During initialization, `Implementation` can carry an optional human-readable `description` aligned with the registry's `server.json` format.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/changelog>

### Server discovery
Version boundary: Added in 2026-07-28

Servers must implement `server/discover` to advertise supported protocol versions, capabilities, and identity. Clients may call it before any other request to select a version, or use it as a backward-compatibility probe over stdio.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### Capability extensions
Version boundary: Added in 2026-07-28

`ClientCapabilities` and `ServerCapabilities` now include an `extensions` field for optional extensions outside the core protocol.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

## Progress, logging, and metadata

See also [Roots, Sampling, and Logging](../SKILL.md#roots-sampling-and-logging).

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

## Result caching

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

### Cache fields on server discovery
Version boundary: Added in 2026-07-28

The `server/discover` result must include the `CacheableResult` fields `ttlMs` and `cacheScope`.

Source: <https://modelcontextprotocol.io/specification/2026-07-28/changelog>

## JSON-RPC errors

### Resource-not-found error
Version boundary: Changed in 2026-07-28

A missing resource now returns JSON-RPC `-32602` (Invalid Params) in place of `-32002`.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### JSON-RPC error-code allocation
Version boundary: Changed in 2026-07-28

`-32000` through `-32019` are implementation-defined, with existing SDK usage grandfathered, and `-32020` through `-32099` are reserved for MCP. `HeaderMismatch` is `-32020`, `MissingRequiredClientCapability` is `-32021`, and `UnsupportedProtocolVersion` is `-32022`, and the schema now includes `HeaderMismatchError`.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

## Schemas and display metadata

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

## Argument completion

### Completion capability
Version boundary: Added in 2025-03-26

Servers can use the `completions` capability to explicitly advertise support for argument autocompletion suggestions.

Source: <https://modelcontextprotocol.io/specification/2025-03-26/changelog>

### Context-aware completion requests
Version boundary: Added in 2025-06-18

`CompletionRequest` can carry previously resolved variables in `context` so completion can use those values.

Source: <https://modelcontextprotocol.io/specification/2025-06-18/changelog>
