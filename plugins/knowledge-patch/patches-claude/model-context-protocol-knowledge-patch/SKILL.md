---
name: model-context-protocol-knowledge-patch
description: Use when implementing or updating Model Context Protocol (MCP) clients and servers for the 2025-03-26, 2025-06-18, 2025-11-25, and 2026-07-28 protocol revisions.
---

# Model Context Protocol (MCP)

## References

- [Authorization, Registration, and Security](references/authorization.md)
- [Streamable HTTP, Sessions, and Resumption](references/http-and-subscriptions.md)
- [Elicitation, Sampling, Tools, and Tasks](references/interaction-patterns.md)
- [Lifecycle, Messages, Metadata, and Schemas](references/protocol-core.md)

## Breaking changes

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

### Streamable HTTP sessions
Version boundary: Removed in 2026-07-28

Streamable HTTP removes protocol-level sessions and the `Mcp-Session-Id` header, and `tools/list`, `resources/list`, and `prompts/list` no longer vary by connection. Servers that need state across calls issue explicit handles that clients pass as ordinary tool arguments.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### Multi Round-Trip Requests and result types
Version boundary: Added in 2026-07-28

Multi Round-Trip Requests replace server-initiated requests such as `roots/list`, `sampling/createMessage`, and `elicitation/create` with an `InputRequiredResult` carrying `inputRequests`, and the client retries the original request with `inputResponses`. All results require `resultType`, set to `"input_required"` for interim results or `"complete"` for ordinary results, and clients must treat an omitted field from an earlier-protocol server as `"complete"`.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### Other changes by revision

- **2026-07-28** · [Subscription stream](references/http-and-subscriptions.md#subscription-stream), [response recovery](references/http-and-subscriptions.md#streamable-http-response-recovery), [HTTP request headers](references/http-and-subscriptions.md#streamable-http-request-headers), and [request-scoped logging](references/protocol-core.md#removed-methods-and-request-scoped-logging).
- **2026-07-28** · [Tasks extension](references/interaction-patterns.md#tasks-extension), [URL elicitation completion](references/interaction-patterns.md#url-elicitation-completion), and [JSON-RPC errors](references/protocol-core.md#json-rpc-errors).
- **2025-11-25** · [Protected resource discovery fallback](references/authorization.md#oauth-protected-resource-discovery-fallback), [invalid Origin responses](references/http-and-subscriptions.md#invalid-origin-responses), and [tool input validation errors](references/interaction-patterns.md#tool-input-validation-errors).
- **2025-06-18** · [Mandatory lifecycle support](references/protocol-core.md#mandatory-lifecycle-support), [removal of batched POSTs](references/http-and-subscriptions.md#removal-of-batched-streamable-http-posts), and [protected resource metadata discovery](references/authorization.md#oauth-discovery-through-protected-resource-metadata).

## Deprecations

### Roots, Sampling, and Logging
Version boundary: Deprecated in 2026-07-28

Roots, Sampling, and Logging remain functional during deprecation, but new implementations should not add support for them. Pass files and directories through tool parameters, resource URIs, or server configuration in place of Roots, call LLM provider APIs directly in place of Sampling, and use `stderr` for stdio logging or OpenTelemetry in place of Logging.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### Transport, sampling context, and registration

- [HTTP+SSE transport](references/http-and-subscriptions.md#httpsse-transport)
- [Sampling context soft-deprecation](references/interaction-patterns.md#sampling-context-soft-deprecation) and [sampling context values](references/interaction-patterns.md#sampling-context-values)
- [Dynamic Client Registration](references/authorization.md#dynamic-client-registration)

## Common workflows

- Check [lifecycle requirements, server discovery, and capabilities](references/protocol-core.md#lifecycle-discovery-and-capabilities).
- Discover authorization metadata, register clients, and handle tokens using [authorization server discovery](references/authorization.md#authorization-server-discovery), [client registration](references/authorization.md#client-registration), [grants and scopes](references/authorization.md#grants-and-scopes), and [token binding, audience, and consent](references/authorization.md#token-binding-audience-and-consent).
- Send HTTP requests and handle streams using [POST bodies and HTTP headers](references/http-and-subscriptions.md#post-bodies-and-http-headers), [session handling](references/http-and-subscriptions.md#session-handling), [SSE routing, resumption, and subscriptions](references/http-and-subscriptions.md#sse-routing-resumption-and-subscriptions), and [legacy transport compatibility](references/http-and-subscriptions.md#legacy-transport-compatibility).
- Request user input or sampling using [form elicitation and mode negotiation](references/interaction-patterns.md#form-elicitation-and-mode-negotiation), [URL elicitation](references/interaction-patterns.md#url-elicitation), and [sampling](references/interaction-patterns.md#sampling).
- Implement tools and tasks using [tools and resource results](references/interaction-patterns.md#tools-and-resource-results), [tasks](references/interaction-patterns.md#tasks), and [result caching](references/protocol-core.md#result-caching).
- Define [schemas and display metadata](references/protocol-core.md#schemas-and-display-metadata), handle [progress and logging](references/protocol-core.md#progress-logging-and-metadata), and provide [argument completion](references/protocol-core.md#argument-completion).
