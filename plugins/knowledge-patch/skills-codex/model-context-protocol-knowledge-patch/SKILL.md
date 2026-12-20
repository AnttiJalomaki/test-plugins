---
name: model-context-protocol-knowledge-patch
description: "Model Context Protocol (MCP)"
---

# Model Context Protocol

## References

- [Authorization](references/authorization.md)
- [Interactive Operations](references/interactive-operations.md)
- [Protocol Revisions and Schemas](references/protocol-revisions-and-schemas.md)
- [Transport, Sessions, and Subscriptions](references/transport-sessions-and-subscriptions.md)

## Breaking changes

- Transport changes in 2026-07-28. [Subscription stream](references/transport-sessions-and-subscriptions.md#subscription-stream) · [Streamable HTTP response recovery](references/transport-sessions-and-subscriptions.md#streamable-http-response-recovery)
- Request and result changes in 2026-07-28. [Stateless request metadata](references/protocol-revisions-and-schemas.md#stateless-request-metadata) · [Multi Round-Trip Requests and result types](references/interactive-operations.md#multi-round-trip-requests-and-result-types) · [JSON-RPC error-code allocation](references/protocol-revisions-and-schemas.md#json-rpc-error-code-allocation)
- Operation changes in 2026-07-28. [Tasks extension](references/interactive-operations.md#tasks-extension) · [URL elicitation completion](references/interactive-operations.md#url-elicitation-completion) · [Removed methods and request-scoped logging](references/protocol-revisions-and-schemas.md#removed-methods-and-request-scoped-logging)
- POST batching in 2025-06-18. [Removal of batched Streamable HTTP POSTs](references/transport-sessions-and-subscriptions.md#removal-of-batched-streamable-http-posts)

### Streamable HTTP sessions
Version boundary: Removed in 2026-07-28

Streamable HTTP removes protocol-level sessions and the `Mcp-Session-Id` header, and `tools/list`, `resources/list`, and `prompts/list` no longer vary by connection. Servers that need state across calls issue explicit handles that clients pass as ordinary tool arguments.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

## Deprecations

- Other deprecations in 2026-07-28. [HTTP+SSE transport](references/transport-sessions-and-subscriptions.md#httpsse-transport) · [Sampling context values](references/interactive-operations.md#sampling-context-values) · [Dynamic Client Registration](references/authorization.md#dynamic-client-registration)
- Documented as of 2025-11-25. [Sampling context soft-deprecation](references/interactive-operations.md#sampling-context-soft-deprecation)

### Roots, Sampling, and Logging
Version boundary: Deprecated in 2026-07-28

Roots, Sampling, and Logging remain functional during deprecation, but new implementations should not add support for them. Pass files and directories through tool parameters, resource URIs, or server configuration in place of Roots, call LLM provider APIs directly in place of Sampling, and use `stderr` for stdio logging or OpenTelemetry in place of Logging.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

## Common workflows

- Discover servers and select a protocol version. [Discovery, lifecycle, and capabilities](references/protocol-revisions-and-schemas.md#discovery-lifecycle-and-capabilities)
- Discover OAuth metadata, register clients, and select scopes. [Authorization](references/authorization.md)
- Send Streamable HTTP requests and handle SSE streams. [HTTP request headers](references/transport-sessions-and-subscriptions.md#http-request-headers) · [SSE streams and response recovery](references/transport-sessions-and-subscriptions.md#sse-streams-and-response-recovery)
- Define tool schemas and return structured results. [Tools and resources](references/interactive-operations.md#tools-and-resources)
- Request user input and track tasks. [Elicitation forms](references/interactive-operations.md#elicitation-forms) · [URL elicitation](references/interactive-operations.md#url-elicitation) · [Tasks](references/interactive-operations.md#tasks)
