---
name: model-context-protocol-knowledge-patch
description: "Model Context Protocol (MCP) revision guidance from 2025-03-26 through 2026-07-28. Use when implementing or migrating MCP clients and servers."
---

# Model Context Protocol knowledge patch

## Reference index

- [Authorization, registration, and security](references/authorization.md)
- [Streamable HTTP, sessions, resumption, and subscriptions](references/http-and-subscriptions.md)
- [Elicitation, sampling, tools, and tasks](references/interaction-patterns.md)
- [Lifecycle, messages, metadata, and schemas](references/protocol-core.md)

## Breaking changes

### 2026-07-28

- [Streamable HTTP sessions](references/http-and-subscriptions.md#streamable-http-sessions), [Streamable HTTP response recovery](references/http-and-subscriptions.md#streamable-http-response-recovery), [Subscription stream](references/http-and-subscriptions.md#subscription-stream), [Streamable HTTP request headers](references/http-and-subscriptions.md#streamable-http-request-headers)
- [Stateless request metadata](references/protocol-core.md#stateless-request-metadata), [Server discovery](references/protocol-core.md#server-discovery), [Removed methods and request-scoped logging](references/protocol-core.md#removed-methods-and-request-scoped-logging)
- [Multi Round-Trip Requests and result types](references/interaction-patterns.md#multi-round-trip-requests-and-result-types), [Tasks extension](references/interaction-patterns.md#tasks-extension), [URL elicitation completion](references/interaction-patterns.md#url-elicitation-completion)
- [Cacheable results](references/interaction-patterns.md#cacheable-results), [Resource-not-found error](references/protocol-core.md#resource-not-found-error), [JSON-RPC error-code allocation](references/protocol-core.md#json-rpc-error-code-allocation)
- [OAuth issuer binding](references/authorization.md#oauth-issuer-binding), [Dynamic registration application type](references/authorization.md#dynamic-registration-application-type)

### 2025-11-25

- [Invalid Origin responses](references/http-and-subscriptions.md#invalid-origin-responses), [OAuth protected resource discovery fallback](references/authorization.md#oauth-protected-resource-discovery-fallback)
- [Tool input validation errors](references/interaction-patterns.md#tool-input-validation-errors), [Elicitation mode negotiation](references/interaction-patterns.md#elicitation-mode-negotiation), [Default JSON Schema dialect](references/protocol-core.md#default-json-schema-dialect)

### 2025-06-18

- [Removal of batched Streamable HTTP POSTs](references/http-and-subscriptions.md#removal-of-batched-streamable-http-posts), [Negotiated version on subsequent HTTP requests](references/http-and-subscriptions.md#negotiated-version-on-subsequent-http-requests)
- [Mandatory lifecycle support](references/protocol-core.md#mandatory-lifecycle-support), [OAuth discovery through protected resource metadata](references/authorization.md#oauth-discovery-through-protected-resource-metadata), [Access token audience and forwarding](references/authorization.md#access-token-audience-and-forwarding)

## Deprecations

### 2026-07-28

- [HTTP+SSE transport](references/http-and-subscriptions.md#httpsse-transport)
- [Roots, Sampling, and Logging](references/protocol-core.md#roots-sampling-and-logging)
- [Sampling context values](references/interaction-patterns.md#sampling-context-values)
- [Dynamic Client Registration](references/authorization.md#dynamic-client-registration)

### Documented as of 2025-11-25

- [Sampling context soft-deprecation](references/interaction-patterns.md#sampling-context-soft-deprecation)

## Common workflows

- [Discover authorization metadata](references/authorization.md#authorization-server-discovery), [register clients](references/authorization.md#client-registration), and [select OAuth scopes](references/authorization.md#oauth-scope-selection-and-step-up).
- [Send Streamable HTTP requests](references/http-and-subscriptions.md#post-requests-and-responses), [handle SSE routing and recovery](references/http-and-subscriptions.md#sse-routing-and-recovery), and [manage sessions and subscriptions](references/http-and-subscriptions.md#sessions-and-subscriptions).
- [Return structured tool results](references/interaction-patterns.md#tool-calls-and-results), [request user input](references/interaction-patterns.md#elicitation-capabilities-schemas-and-responses), and [work with tasks](references/interaction-patterns.md#tasks).
- [Negotiate protocol versions and capabilities](references/protocol-core.md#lifecycle-and-capabilities) and [report progress](references/protocol-core.md#descriptive-progress-updates).
