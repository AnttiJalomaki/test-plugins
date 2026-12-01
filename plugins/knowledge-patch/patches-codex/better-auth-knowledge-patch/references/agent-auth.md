# Agent Auth Protocol

[Return to the skill index](../SKILL.md).

## Server setup and agent lifecycle

### Server plugin and schema

Install `@better-auth/agent-auth`, register `agentAuth()` in the auth configuration, and run migrations for `agentHost`, `agent`, `agentCapabilityGrant`, and `approvalRequest`. Set `providerName` and `providerDescription` for discovery, and use `schema` to override the database mapping.

### Host enrollment and linking

The plugin defaults `allowDynamicHostRegistration` to `false`, and it accepts a Boolean or policy function to control whether unknown hosts can start registration in `pending`. Delegated approval can link a host to one user, and an active linked host can auto-approve registrations within its default grants.

### Agent modes

Choose an immutable mode at registration, either `delegated` (the default) for a specific user or `autonomous` for access governed by server policy or admin approval. The plugin enables both through `modes` by default.

### Autonomous agent claiming

Linking a previously unlinked host claims its active autonomous agents, revokes their grants, attributes their activity to the linked user, and transfers their resources to that user. A `claimed` agent is terminal, so continuing requires registering a new delegated agent.

### Agent lifetime clocks

The plugin measures `agentSessionTTL` from last use (default 3,600 seconds), `agentMaxLifetime` from activation (86,400), and `absoluteLifetime` from creation (0), with 0 disabling a clock. Absolute expiry permanently revokes the agent.

### Reactivation, key rotation, and revocation

Use `POST /agent/reactivate` for an expired agent to reset its session and activation clocks and restore host defaults, which drops escalated grants. The host can rotate an agent key with `POST /agent/rotate-key` or its own key with `POST /host/rotate-key`, revoke an individual agent with `POST /agent/revoke`, or revoke the host and all its agents with `POST /host/revoke`.

## Discovery, JWT identity, audiences, and replay protection

### Provider discovery

Fetch `GET /.well-known/agent-configuration` without authentication and resolve the advertised endpoint paths against `issuer`. The response advertises `algorithms`, `modes`, and `approval_methods` and includes `version` (for example, `1.0-draft`), whose major version the client must support.

### Host JWTs

Use Ed25519 for JWTs with header `typ: "host+jwt"`, a signing-key thumbprint (`iss`, RFC 7638), the discovery issuer (`aud`), `iat`, `exp`, a unique `jti`, and either `host_public_key` or `host_jwks_url`. For registration, also send `agent_public_key` or `agent_jwks_url` in the JWT.

### JWKS host identity

For hosts using `host_jwks_url`, the URL identifies the host across rotations and `iss` follows the signing key. With an inline JWK, the server identifies the host by `iss`.

### Agent JWTs

Sign a fresh Ed25519 JWT per request with the agent's own key and header `typ: "agent+jwt"`, using the host identifier as `iss`, the agent ID as `sub`, and including `iat`, `exp`, and a unique `jti`. Verification intersects the optional `capabilities` claim with the agent's active grants.

### Execution audience

Use the capability's `location` or the provider's `default_location` for both the execution URL and `aud`, and use the discovery `issuer` for other requests such as capability listing. Behind a trusted proxy, `trustProxy: true` allows `X-Forwarded-Proto` to inform audience validation.

### Replay protection across replicas

The plugin defaults `jwtMaxAge` to 60 seconds and keeps seen token IDs and JWKS in process memory. To share replay protection and the key cache across replicas, configure `secondaryStorage` on the auth instance and select it for both caches.

```ts
agentAuth({
  jtiCacheStorage: "secondary-storage",
  jwksCacheStorage: "secondary-storage",
});
```

### Sender-bound Agent JWTs

The protocol defines optional DPoP (`cnf.jkt`) and mutual TLS (`cnf.x5t#S256`) profiles for sender-bound tokens.

### Agent JWTs for custom capability locations

A JWT may use a capability's absolute `location` as `aud` only when its `capabilities` claim names that single capability. For a multi-capability token, use an accepted provider-level audience such as the issuer or default execute URL.

## Registration and approval

### Registration outcomes

Send `POST /agent/register` with a Host JWT and a body containing `name`, `capabilities`, and `mode` to receive `agent_id`, `host_id`, and either an active status or a pending status with an `approval` object. A repeat pending registration reuses the existing state, a duplicate public key under the same host for a non-pending agent returns `409 agent_exists`, and a rejected registration is terminal.

### Approval method negotiation

Device authorization is required for conformant servers, and the plugin advertises `ciba` and `device_authorization` in `approvalMethods` by default. Clients can hint via `preferred_method` and, for CIBA, `login_hint` and `binding_message`, while server policy such as `resolveApprovalMethod` makes the selection and defaults to preferring device authorization.

### Approval polling

Present `verification_uri` and `user_code` or use `verification_uri_complete`, then poll `GET /agent/status` using a fresh Host JWT at the approval object's `interval` until the status resolves or `expires_in` elapses. An optional `notification_url` can provide SSE updates with polling as the fallback.

### Approval page and session freshness

Set `deviceAuthorizationPage` (default `/device/capabilities`) to an approval UI that reads `agent_id` and `code` from the query, displays the host and requested grants, and calls `auth.api.approveCapability()` or the approval endpoint. `freshSessionWindow` controls how recent the user's authentication must be and defaults to 300 seconds.

## Capabilities, grants, and execution

### Capability definitions and approval strength

Define each capability with a stable `name`, a description, and optional `input` and `output` JSON Schemas. Set `approvalStrength` to `"none"` for auto-grant, `"session"` for session approval (default), or `"webauthn"` for proof of presence using the passkey plugin and `proofOfPresence.enabled`.

```ts
agentAuth({
  proofOfPresence: { enabled: true },
  capabilities: [{
    name: "delete_account",
    description: "Delete the approved account",
    approvalStrength: "webauthn",
  }],
});
```

### Grant policy and expiration

Configure `defaultHostCapabilities` as a list or function to define default grants and `blockedCapabilities` to deny grants by name. `resolveGrantTTL` sets per-capability expiry, and a grant must be active and unexpired to authorize an action.

### Capability escalation

A running agent requests elevated access with `POST /agent/request-capability`, which requires approval even for trusted hosts and returns `409 already_granted` for a request entirely covered by existing grants. The agent stays active while individual grants become active or denied.

### Scoped grants

Constraints are keyed by input field and take either an exact value or an object with `min`, `max`, `in`, or `not_in` operators, all of which must match when combined. The server may narrow the requested scope, and a wider scope requires new approval.

```json
{
  "capability": "list_documents",
  "constraints": {
    "workspace_id": "workspace_123",
    "limit": { "min": 1, "max": 50 },
    "format": { "in": ["json", "csv"] }
  }
}
```

### Capability visibility and schemas

Use `GET /capability/list` for summaries and `GET /capability/describe?name=...` for full input and output schemas. Public requests see public capabilities unless `requireAuthForCapabilities` is enabled, Host JWTs see capabilities available to the linked user, and Agent JWTs add `grant_status`.

### Capability search and pagination

Pass `query` to search capabilities and `limit` to set the page size. While `has_more` is true, use the previous page's `next_cursor` as `cursor`.

### Capability policy callbacks

Use `resolveCapabilities({ capabilities, agentSession, hostSession })` for context-dependent filtering and `resolveQuery` to supply search in place of the built-in search. Use `resolveAutonomousUser` to supply a virtual user for autonomous agents and the agent's `user_id` to identify the effective user for execution.

### Capability execution handler

Send an Agent JWT and a JSON body containing `capability` and `arguments` to the resolved execution location, normally `POST /capability/execute`. The plugin verifies the token, grant, and constraints before calling `onExecute({ capability, arguments, agentSession })` and wraps a plain return value in `{ data: result }`.

### Asynchronous results

Return `asyncResult(statusUrl, retryAfterSeconds)` for a `202` response with a `status_url`. Clients verify its origin against the issuer and poll with a fresh Agent JWT on each request until `completed` or `failed`, and the server checks that the polling agent started the job.

### Streaming results

Return `streamResult(readableStream)` for SSE using `data`, `error`, and `done` events. A stream can outlive its initiating JWT, so servers that allow long-running streams must periodically check revocation.

### OpenAPI-derived capabilities

Use `createFromOpenAPI(spec, { baseUrl })` from `@better-auth/agent-auth/openapi` and spread the returned provider fields, capabilities, and handler into `agentAuth()`. Each operation with an `operationId` becomes a capability, with upstream credentials supplied through `resolveHeaders({ agentSession })` and optional HTTP-method rules for `defaultHostCapabilities` and `approvalStrength`.

```ts
import { createFromOpenAPI } from "@better-auth/agent-auth/openapi";

agentAuth({
  ...createFromOpenAPI(spec, {
    baseUrl: "https://api.example.com",
    defaultHostCapabilities: ["GET", "HEAD"],
    approvalStrength: { POST: "webauthn", DELETE: "webauthn" },
  }),
  proofOfPresence: { enabled: true },
});
```

### OpenAPI capability filtering

Use `fromOpenAPI(spec)` and `createOpenAPIHandler(spec, opts)` separately to filter the definitions or combine them with hand-written capabilities.

## Custom routes and resource servers

### Agent sessions in custom routes

Call `auth.api.getAgentSession({ headers: request.headers })` inside the auth API or `verifyAgentRequest(request, auth)` in a custom route. Use the returned `agent`, `host`, and linked `user` to enforce the route's capability requirements before performing the action.

### Distributed verification

A separate resource server can validate an Agent JWT through `POST /agent/introspect` using server-to-server authentication. The response includes `active`, identity and expiry fields, and `agent_capability_grants` with only `capability` and `status`, so a resource server enforcing scoped grants also needs trusted constraint data.

### Resource server challenge

A resource server can send an `AgentAuth` challenge on unauthenticated requests to direct clients to the authorization server. Use `403 capability_not_granted` when an authenticated request lacks the grant.

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: AgentAuth discovery="https://auth.example.com/.well-known/agent-configuration"
```

## Limits, audit events, and remote input validation

### Agent limits and endpoint rate limits

The plugin defaults `maxAgentsPerUser` to 25 active agents (0 disables the cap). Override `rateLimit` by path to change the defaults, which per 60 seconds allow 10 registrations, 5 calls each to `/agent/rotate-key`, `/agent/cleanup`, and `/agent/approve-capability`, and 60 calls to each other agent or capability endpoint.

```ts
agentAuth({ rateLimit: { "/agent/register": { window: 120, max: 5 } } });
```

### Audit and claiming callbacks

Use `onEvent` to record lifecycle and grant changes such as `agent.key_rotated` and `capability.approved`, plus `capability.executed`, which includes the arguments, output, duration, and success or failure. Use `onHostClaimed` and `onAutonomousAgentClaimed` for host linking and autonomous agent claiming.

### Discovery and remote key validation

Apply TLS validation and an allowlist or user confirmation for direct discovery, and validate the approval URLs that providers return. For remote JWKS fetches, use HTTPS, check resolved IPs before connecting and on redirects, pin them against rebinding, cap redirects at three, and validate that the JWKS contains only asymmetric keys.

### Approval display fields

Render `name`, `reason`, `host_name`, and `binding_message` as untrusted text on approval screens.

## TypeScript SDK

### TypeScript client connection and execution

Install `@auth/agent` and use `AgentAuthClient`, which signs execution requests using the stored agent ID and keys. `connectAgent` ordinarily reuses eligible connections unless you set `forceNew: true`.

```ts
import { AgentAuthClient } from "@auth/agent";

const client = new AgentAuthClient({
  onApprovalRequired: (approval) => console.log(approval),
});
const { agentId } = await client.connectAgent({
  provider: "https://api.example.com",
  capabilities: [{ name: "list_documents", constraints: { limit: { max: 50 } } }],
});
const documents = await client.executeCapability({
  agentId,
  capability: "list_documents",
  arguments: { workspace_id: "workspace_123", limit: 20 },
});
```

### Client discovery and approval settings

`directoryUrl` enables `searchProviders(intent)`, and `allowDirectDiscovery` defaults to true when no directory is set. Use `onApprovalRequired` and `onApprovalStatusChange` to present and track approval, with a default `approvalTimeoutMs` of 300,000 and `jwtExpirySeconds` of 60.

### SDK capability queries

Pass `provider`, `query`, `agentId`, `cursor`, and `limit` as options to `listCapabilities` to search and page through capabilities with agent-specific grants. Use `describeCapability({ provider, name })` to retrieve the schemas.

### SDK enrollment and grant requests

For provider-issued enrollment tokens, pass `{ provider, enrollmentToken, name }` to `enrollHost`. Pass `{ agentId, capabilities, reason }` to `requestCapability` and inspect the `granted`, `pending`, and `denied` arrays.

### SDK manual signing

For direct calls, `signJwt({ agentId, capabilities, audience })` returns `token`, `expiresAt`, and `expires_in`.

### SDK persistence

The SDK's default `MemoryStorage` loses credentials and connections on exit. For persistence, supply a `Storage` implementation with `getHostIdentity`, `setHostIdentity`, `deleteHostIdentity`, `getAgentConnection`, `setAgentConnection`, `deleteAgentConnection`, `listAgentConnections`, `getProviderConfig`, `setProviderConfig`, and `listProviderConfigs`.

### Protocol and SDK errors

Handle `AgentAuthSDKError` by `code` and HTTP `status`, and use the machine-readable `error` field for direct HTTP integrations. Unknown constraint operators return `400 unknown_constraint_operator`, and `403 constraint_violated` can include a `violations` array with `field`, `constraint`, and `actual`.

### SDK tool exposure

Use `getAgentAuthTools(client)` to obtain the SDK's tool set. Select the operations available to the agent with `filterTools` and an `only` or `exclude` list before passing tools to an integration.

```ts
const tools = filterTools(getAgentAuthTools(client), {
  only: ["list_capabilities", "describe_capability", "agent_status"],
});
```

## CLI and MCP server

### CLI connection and execution

Install `@auth/agent-cli` for the `auth-agent` binary or use `npx @auth/agent-cli`. Pass `--provider` to `connect` and map capability names to their constraints in `--constraints`, then call `execute` with the returned agent ID, the capability name, and JSON `--args`.

```sh
auth-agent connect --provider https://api.example.com --capabilities list_documents \
  --constraints '{"list_documents":{"limit":{"max":50}}}'
auth-agent execute agt_abc123 list_documents --args '{"workspace_id":"workspace_123","limit":20}'
```

### CLI enrollment and escalation

For one-time host enrollment, use `auth-agent enroll-host --provider <url> --token <token>`. To request another grant, use `auth-agent request <agent-id> --capabilities <name>` with optional `--reason`.

### CLI and MCP configuration

Start the stdio MCP server with `auth-agent mcp --url https://api.example.com`, repeating `--url` or setting comma-separated `AGENT_AUTH_URLS` for multiple providers. Use `--directory-url` or `AGENT_AUTH_DIRECTORY_URL` for search and `--no-browser` or `AGENT_AUTH_NO_BROWSER=1` for headless approval.

### CLI provider configuration

Load provider definitions through `AGENT_AUTH_PROVIDERS_FILE` or set the JSON directly in `AGENT_AUTH_PROVIDERS`.

### CLI key storage

The CLI and MCP server keep `host.json`, `agents/<agent-id>.json`, and `providers/<issuer>.json` under `~/.agent-auth` unless changed with `--storage-dir` or `AGENT_AUTH_STORAGE_DIR`. The CLI shares its host key across providers by default, and `AGENT_AUTH_ENCRYPTION_KEY` encrypts private keys at rest with AES-256-GCM.
