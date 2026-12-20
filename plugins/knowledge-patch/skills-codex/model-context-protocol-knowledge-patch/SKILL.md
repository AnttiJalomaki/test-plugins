---
name: model-context-protocol-knowledge-patch
description: "Model Context Protocol (MCP)"
---

# Model Context Protocol knowledge patch

## References

- [Authorization](references/authorization.md)
- [Interactive Operations](references/interactive-operations.md)
- [Protocol Revisions and Schemas](references/protocol-revisions-and-schemas.md)
- [Transport, Sessions, and Subscriptions](references/transport-sessions-and-subscriptions.md)

## Breaking changes and compatibility

### 2026-07-28

- [Stateless request metadata](references/protocol-revisions-and-schemas.md#stateless-request-metadata)
- [Server discovery](references/protocol-revisions-and-schemas.md#server-discovery)
- [Streamable HTTP sessions](references/transport-sessions-and-subscriptions.md#streamable-http-sessions)
- [Subscription stream](references/transport-sessions-and-subscriptions.md#subscription-stream)
- [Streamable HTTP response recovery](references/transport-sessions-and-subscriptions.md#streamable-http-response-recovery)
- [Streamable HTTP request headers](references/transport-sessions-and-subscriptions.md#streamable-http-request-headers)
- [Removed methods and request-scoped logging](references/protocol-revisions-and-schemas.md#removed-methods-and-request-scoped-logging)
- [Multi Round-Trip Requests and result types](references/interactive-operations.md#multi-round-trip-requests-and-result-types)
- [Tasks extension](references/interactive-operations.md#tasks-extension)
- [URL elicitation completion](references/interactive-operations.md#url-elicitation-completion)
- [Resource-not-found error](references/protocol-revisions-and-schemas.md#resource-not-found-error)
- [JSON-RPC error-code allocation](references/protocol-revisions-and-schemas.md#json-rpc-error-code-allocation)

### 2025-11-25

- [Invalid Origin responses](references/transport-sessions-and-subscriptions.md#invalid-origin-responses)
- [OAuth protected resource discovery fallback](references/authorization.md#oauth-protected-resource-discovery-fallback)
- [Elicitation mode negotiation](references/interactive-operations.md#elicitation-mode-negotiation)
- [Tool input validation errors](references/protocol-revisions-and-schemas.md#tool-input-validation-errors)
- [Default JSON Schema dialect](references/protocol-revisions-and-schemas.md#default-json-schema-dialect)

### 2025-06-18

- [Mandatory lifecycle support](references/protocol-revisions-and-schemas.md#mandatory-lifecycle-support)
- [Removal of batched Streamable HTTP POSTs](references/transport-sessions-and-subscriptions.md#removal-of-batched-streamable-http-posts)
- [Negotiated version on subsequent HTTP requests](references/transport-sessions-and-subscriptions.md#negotiated-version-on-subsequent-http-requests)
- [OAuth discovery through protected resource metadata](references/authorization.md#oauth-discovery-through-protected-resource-metadata)
- [Access token audience and forwarding](references/authorization.md#access-token-audience-and-forwarding)

## Deprecations

### 2026-07-28

- [Roots, Sampling, and Logging](references/interactive-operations.md#roots-sampling-and-logging)
- [Sampling context values](references/interactive-operations.md#sampling-context-values)
- [HTTP+SSE transport](references/transport-sessions-and-subscriptions.md#httpsse-transport)
- [Dynamic Client Registration](references/authorization.md#dynamic-client-registration)

### Documented as of 2025-11-25

- [Sampling context soft-deprecation](references/interactive-operations.md#sampling-context-soft-deprecation)

## Common workflows

- [Discover protected resources and authorization servers](references/authorization.md#discover-protected-resources-and-authorization-servers)
- [Choose grants and register clients](references/authorization.md#choose-grants-and-register-clients)
- [Bind tokens, request scopes, and obtain consent](references/authorization.md#bind-tokens-request-scopes-and-obtain-consent)
- [HTTP requests and status codes](references/transport-sessions-and-subscriptions.md#http-requests-and-status-codes)
- [SSE streams and response recovery](references/transport-sessions-and-subscriptions.md#sse-streams-and-response-recovery)
- [Sessions and subscriptions](references/transport-sessions-and-subscriptions.md#sessions-and-subscriptions)
- [Lifecycle and server discovery](references/protocol-revisions-and-schemas.md#lifecycle-and-server-discovery)
- [Tool and resource results](references/protocol-revisions-and-schemas.md#tool-and-resource-results)
- [Elicitation and multi-round-trip requests](references/interactive-operations.md#elicitation-and-multi-round-trip-requests)
- [Sampling](references/interactive-operations.md#sampling)
- [Tasks](references/interactive-operations.md#tasks)
