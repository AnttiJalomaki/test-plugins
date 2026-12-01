# Lifecycle, Messages, Metadata, and Schemas

## Negotiate lifecycle and discovery

### Required lifecycle support (2025-06-18)

Clients and servers must support MCP lifecycle management, including initialization, capability negotiation, and session control.

### Stateless requests (2026-07-28)

The stable `2026-07-28` revision removes `initialize` and `notifications/initialized`. Send `io.modelcontextprotocol/protocolVersion` and `io.modelcontextprotocol/clientCapabilities` in every request's `params._meta`, with optional but recommended `io.modelcontextprotocol/clientInfo`. Servers should include `io.modelcontextprotocol/serverInfo` in result metadata and return `UnsupportedProtocolVersionError` on a version mismatch.

```json
{"jsonrpc":"2.0","id":1,"method":"server/discover","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}
```

### Server discovery (2026-07-28)

Servers must implement `server/discover` to advertise supported protocol versions, capabilities, and identity. Clients may call it before other operations to select a version or use it as a compatibility probe over stdio.

### Capability extensions (2026-07-28)

Advertise optional protocol extensions in the `extensions` field of `ClientCapabilities` and `ServerCapabilities`.

## Handle multi round-trip results

### Multi round-trip requests (2026-07-28)

A server that needs roots, sampling, or elicitation returns an `InputRequiredResult` with `resultType: "input_required"` and the requests in `inputRequests`. Retry the original operation with the answers in `inputResponses`. Successful results require a `resultType` discriminator, with `"complete"` for ordinary results. Clients must treat omitted discriminators from earlier revisions as `"complete"`.

## Display and annotate interfaces

### `_meta` on additional interfaces (2025-06-18)

Schema validators targeting this revision must accept `_meta` on the additional interface types that declare it.

### Display titles (2025-06-18)

Use `title` for the human-readable display label on interfaces that provide it. Use `name` as the programmatic identifier in protocol calls.

### Icon metadata (2025-11-25)

Servers can supply icons for tools, resources, resource templates, and prompts so clients can display them alongside those items.

### Implementation descriptions (2025-11-25)

Set the optional `description` field on `Implementation` to provide human-readable context during initialization.

```json
{"serverInfo": {"name": "reports", "version": "1.0.0", "description": "Access published reports."}}
```

## Report progress and configure logging and traces

### Descriptive progress notifications (2025-03-26)

In revision `2025-03-26`, `ProgressNotification` can include an optional `params.message` string with a human-readable status update.

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/progress",
  "params": {
    "progressToken": "import-1",
    "progress": 3,
    "total": 10,
    "message": "Imported 3 of 10 records"
  }
}
```

### Removed methods and request-scoped logging (2026-07-28)

Remove calls to `ping` and `logging/setLevel` and stop sending `notifications/roots/list_changed`. Set `io.modelcontextprotocol/logLevel` in a request's `_meta` to receive `notifications/message` for that request. Servers must suppress those messages when the field is absent.

### Trace context metadata (2026-07-28)

Propagate OpenTelemetry context using the `_meta` keys `traceparent`, `tracestate`, and `baggage`.

### Roots, Sampling, and Logging deprecation (2026-07-28)

Avoid adding Roots, Sampling, or Logging to new implementations. Pass file or directory inputs via tool arguments, resource URIs, or server configuration. Integrate directly with a model API for sampling and use stderr over stdio or OpenTelemetry for logging.

## Complete arguments

### Completion capability (2025-03-26)

In revision `2025-03-26`, a server can explicitly advertise support for argument autocompletion by including `completions` in the capabilities it returns during initialization.

```json
{
  "capabilities": {
    "completions": {}
  }
}
```

### Context-aware completion requests (2025-06-18)

Set `context` in the parameters of a `CompletionRequest` to pass previously resolved variables when asking the server to complete another variable.

## Validate schemas and handle errors

### Default JSON Schema dialect (2025-11-25)

Use JSON Schema 2020-12 to interpret MCP schemas that omit an explicit dialect.

### Standalone request parameter schemas (2025-11-25)

MCP defines request parameter schemas separately from RPC method definitions, so tooling can validate a request's `params` independently.

### Tool schemas and structured results (2026-07-28)

Tool `inputSchema` and `outputSchema` accept any JSON Schema 2020-12 keywords, and `structuredContent` accepts any JSON value. Validators must account for the revision's `$ref` resolution requirements and resource bounds for schema composition keywords.

### Fractional schema values (2026-07-28)

The generated `schema.json` accepts fractional numeric `minimum`, `maximum`, and `default` values.

### Resource-not-found error (2026-07-28)

Update missing-resource handling from JSON-RPC error `-32002` to `-32602` (`Invalid Params`).

### Error-code allocation (2026-07-28)

Use `-32000` through `-32019` for implementation-defined server errors and reserve `-32020` through `-32099` for MCP, with existing SDK usage grandfathered. The stable codes are `-32020` for `HeaderMismatch`, `-32021` for `MissingRequiredClientCapability`, and `-32022` for `UnsupportedProtocolVersion`. The schema now includes `HeaderMismatchError`.

## Cache lists and resources

### Cacheable results (2026-07-28)

`tools/list`, `prompts/list`, `resources/list`, `resources/read`, and `resources/templates/list` results require `ttlMs` and `cacheScope`. Use `ttlMs` as a freshness hint in milliseconds and `cacheScope` (`"public"` or `"private"`) to determine whether a shared cache may store the result. List-change notifications complement these hints.

```json
{"jsonrpc":"2.0","id":2,"result":{"resultType":"complete","tools":[],"ttlMs":30000,"cacheScope":"private"}}
```

### Deterministic tool ordering (2026-07-28)

Servers should return `tools/list` entries in a deterministic order so clients can reliably cache the list.
