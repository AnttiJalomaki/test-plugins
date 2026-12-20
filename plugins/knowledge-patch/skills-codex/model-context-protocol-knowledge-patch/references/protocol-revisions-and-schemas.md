# Protocol Revisions and Schemas

## Discovery, lifecycle, and capabilities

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

### Mandatory lifecycle support
Version boundary: Changed in 2025-06-18

Support for the lifecycle operation changed from SHOULD to MUST.

Source: <https://modelcontextprotocol.io/specification/2025-06-18/changelog>

### Implementation descriptions
Version boundary: Added in 2025-11-25

During initialization, `Implementation` can carry an optional human-readable `description` aligned with the registry's `server.json` format.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/changelog>

## Metadata and logging

See [Roots, Sampling, and Logging](../SKILL.md#roots-sampling-and-logging).

### Removed methods and request-scoped logging
Version boundary: Removed in 2026-07-28

`ping`, `logging/setLevel`, and `notifications/roots/list_changed` are removed. Clients set the log level per request with `io.modelcontextprotocol/logLevel` in `_meta`, and servers must not emit `notifications/message` for requests that omit it.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### Metadata on additional interfaces
Version boundary: Added in 2025-06-18

Additional interface types can carry `_meta`. The revision specifies how to use the field.

Source: <https://modelcontextprotocol.io/specification/2025-06-18/changelog>

### Trace context metadata
Version boundary: Added in 2026-07-28

The OpenTelemetry propagation convention uses `traceparent`, `tracestate`, and `baggage` as `_meta` keys.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

## Schema definitions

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

## JSON-RPC errors

### JSON-RPC error-code allocation
Version boundary: Changed in 2026-07-28

`-32000` through `-32019` are implementation-defined, with existing SDK usage grandfathered, and `-32020` through `-32099` are reserved for MCP. `HeaderMismatch` is `-32020`, `MissingRequiredClientCapability` is `-32021`, and `UnsupportedProtocolVersion` is `-32022`, and the schema now includes `HeaderMismatchError`.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### Resource-not-found error
Version boundary: Changed in 2026-07-28

A missing resource now returns JSON-RPC `-32602` (Invalid Params) in place of `-32002`.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>
