# MCP, Agents, and Guardrails

## MCP credentials and OAuth

### Client-held MCP credentials

Source batch: `1.93.0`.

Use `true_passthrough` or `oauth_delegate` when the client holds the upstream MCP credentials. OAuth discovery is bound to the individual server, client-forwarded pass-through calls relay upstream 401 responses, and `dcr_bridge` lets delegated clients use a single sealed bearer envelope with PKCE S256 required on both authorization paths.

### Gateway-owned MCP client registration

Source batch: `2026-11-litellm-release-notes-2`.

Gateway-owned dynamic client registration is opt-in for new clientless MCP DCR bridges in v1.108.16, v1.109.4, and v1.110.3. Set `LITELLM_MCP_DCR_GATEWAY_CLIENT=true` to keep automatic gateway-owned registration.

### MCP on-behalf-of token exchange

Source batch: `1.93.0`.

Select the `oauth2_token_exchange` auth type through the REST API or dashboard and use the `entra_obo` profile for on-behalf-of exchange. These tool calls honor the outbound concurrency limit, which you can set through `max_concurrent_requests` in the server create and edit forms.

### MCP gateway token grant

Source batch: `2026-11-litellm-release-notes-1`.

In v1.109.0, redeem an ID-JAG at the gateway's token endpoint with `grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer` and the ID-JAG in `assertion`.

### MCP OAuth public origin

Set `PROXY_BASE_URL=https://proxy.example.com` to the browser-visible origin, using only the scheme, host, and any non-default port. When the base URL is unset, MCP OAuth derives the origin from forwarded headers only if `general_settings.use_x_forwarded_for: true` and the immediate peer is in `mcp_trusted_proxy_ranges`.

### MCP OAuth redirect origins

Set `MCP_TRUSTED_REDIRECT_ORIGINS` to a comma-separated list of additional HTTPS redirect hosts as `host` or `host:port` entries. A `*.suffix` entry matches strictly deeper subdomains.

### MCP OAuth discovery at startup

By default, the proxy fetches remote MCP OAuth metadata in the background, and the first request that needs it joins that task. Set `LITELLM_MCP_OAUTH_DISCOVERY_ON_STARTUP=true` to fetch it during server registration, which can delay readiness when the upstream OAuth server is unreachable.

## MCP permissions and tool discovery

### MCP access for virtual keys

Configure `mcp_servers`, `mcp_access_groups`, or `mcp_tool_permissions` under `object_permission` within the owner's MCP entitlement. An empty server list inherits the team's servers unless `require_key_mcp_access_defined` is enabled, and `no-mcp-servers` opts out explicitly.

```json
{"object_permission": {"mcp_servers": ["no-mcp-servers"]}}
```

### Team key scope for MCP

Source batch: `2026-11-litellm-release-notes-1`.

In v1.109.0, an admin-owned team key can access only its team's MCP servers and toolsets. A tool listed under both `allowed_tools` and `disallowed_tools` is denied.

### MCP access and dashboard discovery

`general_settings.require_end_user_mcp_access_defined: true` requires explicit MCP permissions for end users. For non-admins, `general_settings.user_mcp_management_mode` defaults to `restricted`, showing servers explicitly granted to their teams, while `view_all` lists all servers and still enforces per-key permissions on tool listing and calls.

### Tool discovery with per-user MCP authentication

Source batch: `2026-10-litellm-release-notes`.

Version 1.105.3 supports listing tools on MCP servers that use per-user authentication.

### Bare tool names on server-specific MCP routes

Source batch: `2026-10-litellm-release-notes`.

In v1.106.1, call tools by their bare name on `/{server}/mcp`. A regression starting in v1.103.0 could return `Tool not found` for those calls.

### MCP semantic filtering

Source batch: `1.93.0`.

Semantic filtering now covers expanded `litellm_proxy` tools, reports the filtered-out count, and preserves whole tool names in the filter response header. If filtering exceeds its context window, the gateway returns the error and withholds the unfiltered tool list.

### MCP tool rounds in streamed Responses

Source batch: `2026-11-litellm-release-notes-1`.

In v1.109.0, use `max_agentic_loops` to raise the cap of five auto-executed MCP tool rounds on a streamed Responses request.

## Guardrail configuration and coverage

### Guardrails for MCP tool calls

Source batch: `1.93.0`.

Model Armor supports `pre_mcp_call` and `during_mcp_call` for MCP tool calls. Content Filter also supports `pre_mcp_call`.

### Reference-only guardrail attachments

Source batch: `1.93.0`.

Set `skip_unscannable_attachments` in Model Armor to pass through reference-only attachments. The integration also removes its attachment-count cap.

### Guardrail input scope

Set `litellm_settings.skip_system_message_in_guardrail: true` to omit `role: system` from unified guardrail scans on Chat Completions and `/v1/messages` while sending the full messages upstream. A guardrail can override the default with its own `litellm_params.skip_system_message_in_guardrail`.

### Tool messages in guardrail scans

Set `litellm_settings.skip_tool_message_in_guardrail: true` to omit `role: tool` from unified guardrail scans for Chat Completions and `/v1/messages` while sending the full message list upstream. An individual guardrail can override this with `litellm_params.skip_tool_message_in_guardrail`.

### Responses output guardrails

Source batch: `1.97.0`.

Output guardrails also scan responses served through the `/openai/v1/responses` alias.

### Prompt and response moderation

Source batch: `1.97.0`.

The `rubrik` guardrail moderates prompts and buffers streamed response text for blocking. It logs failures and attributes blocked requests to the caller.

### Decision model guardrail

Source batch: `2026-10-litellm-release-notes`.

Version 1.104.3 supports using a decision model as a guardrail.

### Native guardrails on pass-through calls

Source batch: `2026-11-litellm-release-notes-1`.

In v1.108.4 and v1.109.0, `/bedrock` pass-through routes enforce the deployment's `guardrailConfig` over the caller's configuration. Version v1.109.0 returns HTTP `400` if the upstream cannot apply it and includes native guardrail usage charges in spend and `x-litellm-response-cost`.

### Messages guardrail coverage

Source batch: `2026-11-litellm-release-notes-2`.

In v1.108.18, Bedrock `during_call` guardrails on `/v1/messages` scan the system prompt and `tool_result` blocks.

## Agents and registered skills

### A2A agent gateway

Add and invoke A2A agents through the same gateway that serves model requests and MCP tools.

### Skill registration and updates

Source batch: `1.97.0`.

Skill registration is create-only. Use the `PUT` update route to change a registered skill.
