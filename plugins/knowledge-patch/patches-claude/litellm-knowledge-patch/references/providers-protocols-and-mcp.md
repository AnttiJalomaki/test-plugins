# Providers, protocol bridges, and MCP

## Protocol bridges and request compatibility

### Protocol bridge direction

For the `openai/` adapter, set `litellm_settings.use_chat_completions_url_for_anthropic_messages: true` to select Chat Completions as the upstream format for `/v1/messages`, or set `litellm_settings.route_all_chat_openai_to_responses: true` to route Chat Completions through the Responses bridge for that adapter. The corresponding environment switches are `LITELLM_USE_CHAT_COMPLETIONS_URL_FOR_ANTHROPIC_MESSAGES` and `LITELLM_ROUTE_ALL_CHAT_OPENAI_TO_RESPONSES`.

### Chat and Responses translation

(1.93.0) Chat Completions forwards `verbosity` to compatible providers. The Responses bridge preserves custom-tool round trips and allowlists, and carries `reasoning_tokens` through chat-to-Responses usage translation.

### Parameters on translated routes

On v1.108.7 and v1.109.0, `/v1/responses` returns HTTP `400` for Responses-only fields such as `max_tool_calls` when the deployment uses the Chat Completions bridge. Remove those fields or enable `drop_params: true`. Since v1.108.2, the same choices apply to hosted MCP tools that a translated route cannot run.

### Sampling parameters on restricted deployments

Starting in v1.109.0, requests to newer deployments that have retired sampling controls must omit `temperature`, `top_p`, and `top_k` or use `drop_params: true` to strip them.

### Responses request headers

(1.97.0) The proxy forwards client headers upstream on `/v1/responses`.

### Unknown response IDs on the Chat Completions bridge

In v1.108.18, chat-bridged `/v1/responses` calls with an unknown `previous_response_id` return HTTP `400`. Earlier LTS patches could bill a successful response without restoring the previous turn's history.

### Messages text block validation

In v1.108.18, `/v1/messages` returns HTTP `400` for text blocks whose text is null or numeric. With `drop_params: true`, the proxy can still discard those blocks.

### Explicit effort on bridged Messages requests

Starting in v1.108.19, an explicit `output_config.effort` takes effect alongside a thinking budget when a `/v1/messages` request is translated for a non-native backend.

### Deferred tools on Messages deployments

Version v1.108.18 adds per-deployment `deferred_tools` handling for `/v1/messages`. This preserves prompt caching across tool loads on deployments that bridge the Messages API.

### Signed thinking across turns

Versions 1.105.2 and 1.106.1 preserve signed thinking blocks and `thinking.block_binding` on multi-turn requests that use signed thinking.

### Invoke context management

(1.93.0) Invoke requests preserve the `clear_tool_uses_20250919` edit and send the `context-management-2025-06-27` beta header when using context management. The `supports_mid_conversation_system` capability identifies models for which Invoke can keep mid-conversation system messages in place.

### Provider-specific response fields

A non-streaming chat response can expose `provider_specific_fields` on both a choice and its message. Message metadata can include `refusal` when the adapter supplies it.

```python
choice = response.choices[0]
choice_metadata = getattr(choice, "provider_specific_fields", None) or {}
message_metadata = getattr(choice.message, "provider_specific_fields", None) or {}
```

### SDK tool calls without proxy extras

(1.93.0) SDK callers can use `completion(tools=...)` without installing the proxy extras.

## Streaming and background Responses

### Responses stream errors

(1.93.0) The Responses API raises `APIError` on in-stream error events. `ErrorEventError.param` can now contain a dictionary.

### Finish-reason normalization

(1.97.0) A generic upstream `finish_reason` of `error` is normalized to `stop`.

### Finish reason on intermediate chat chunks

In v1.108.19, streamed Chat Completions choices carry an explicit `finish_reason: null` before their final chunk.

### Non-SSE pass-through streaming

(1.93.0) Clients can consume non-SSE pass-through responses as they arrive. The gateway streams the response body as it receives it.

### SSE keepalive pings

Set `general_settings.sse_keepalive_ping_interval_seconds: 15` to send `: ping` comments during upstream silence, including before the first upstream response and on pass-through streams. A deployment can set its own `keepalive_seconds` with positive intervals clamped to 1–300 seconds, and `allow_client_keepalive_override: true` lets request bodies override it, including with `0` to disable pings. A deployment value of `0` disables pings even when client overrides are enabled.

### First-token and stream stall timeouts

Set `ttft_timeout` and `stream_idle_timeout` under `router_settings` or per deployment to bound time to the first token and gaps between tokens, respectively. A first-token timeout makes upstream calls stream internally even for non-streaming clients, who still receive a regular response.

### Process-wide streaming deadlines

`LITELLM_STREAM_INACTIVITY_TIMEOUT_SECONDS` limits the wait for another async stream chunk despite transport keepalives, and `LITELLM_MAX_STREAMING_DURATION_SECONDS` caps total stream time. Both are off by default.

### Incomplete and stalled streams

Version v1.109.0 treats streams that end without a finish reason as errors. A stalled stream read on Chat Completions, Messages, or Responses raises `litellm.Timeout` with HTTP status `408`.

### Empty or truncated agent streams

In v1.108.16, empty or truncated SageMaker and Bedrock agent streams fail with HTTP `502`, allowing configured retries and fallbacks to run.

### Resume a background Responses stream

In v1.109.0, retrieve a background response with `stream=true` and `starting_after` set to the last received event's sequence number, for example `GET /v1/responses/resp_123?stream=true&starting_after=12`.

### Background response options

Starting in v1.108.17, `/v1/responses` forwards `background_options` to the upstream for deployments on the `openai/` adapter.

### Responses session lookup retries

When a follow-up with `previous_response_id` arrives before the preceding turn's spend log is committed, `/v1/responses` retries the session lookup. Set `RESPONSES_SESSION_LOOKUP_MAX_ATTEMPTS` and `RESPONSES_SESSION_LOOKUP_RETRY_INTERVAL` to tune it from the defaults of three attempts and 0.2 seconds between attempts.

## Provider adapters and native endpoints

### Cursor agent mode and model variants

(1.97.0) `/cursor/chat/completions` supports agent mode and resolves thinking and fast model-name suffixes. Per-model budgets apply to the resolved model variants.

### Converse tool payloads

(1.97.0) Converse requests omit `toolSpec.strict`. The adapter drops a conflicting `tool_choice.type` when `toolConfig.toolChoice` is set.

### Web search tool translation

(1.97.0) The `groq` adapter translates `web_search_options` to the upstream `browser_search` tool.

### Region for Bedrock SDK calls

Set `AWS_REGION_NAME` alongside your credentials to select the region for SDK calls to `bedrock/` models.

```sh
export AWS_REGION_NAME=us-east-1
```

### Runtime endpoint precedence

In v1.108.16, when both `aws_bedrock_runtime_endpoint` and `api_base` are set, native chat and `/v1/responses` on `bedrock/` use `aws_bedrock_runtime_endpoint`.

### Embedding targets for inference servers

Set `litellm_params.model` to `sagemaker/<endpoint-name>` for a deployed embedding endpoint or `huggingface/<org>/<repo>` for a feature-extraction model, with `api_base` for a dedicated inference endpoint. For `xinference/` models, use the server's `/v1` URL.

```yaml
model_list:
  - model_name: embeddings
    litellm_params:
      model: xinference/embedding-model
      api_base: http://localhost:9997/v1
```

### Orchestrator adapter

In v1.108.16, select the Orchestrator adapter with the `perplexity_orchestrator/` model prefix. Calls through the adapter include cost tracking.

### File page and sheet ranges

In v1.108.17, Chat Completions requests to the Gemini API can limit file inputs to page or sheet ranges. The provider reads and bills only the selected portion.

### Document OCR options

In v1.108.19, Document Intelligence OCR forwards `pages` and `outputContentFormat` from `extra_body`, so callers can select the pages to process and the output format.

### Realtime transcription

Version v1.108.18 supports the `scribe_v2_realtime` transcription model on `/v1/realtime` and records its spend.

### Content filter metadata in chat streams

In v1.108.18, streamed chat responses from the `azure/` adapter preserve `prompt_filter_results` and include `content_filter_results` in the finish chunk.

### Token-count errors

In v1.104.6, `/v1/messages/count_tokens` returns HTTP `400` for requests that previously produced a known-wrong local token estimate.

### Token count fallback for Mantle

Mantle token-count requests can fall back on HTTP `404` in v1.103.7, v1.104.5, v1.105.3, and v1.106.2.

### Decisions endpoints

Version 1.104.2 exposes `/v1/systemone` and `/v1/decisions` through the proxy and adds an upstream Decisions provider adapter.

### A2A agent gateway

Add and invoke A2A agents through the same gateway that serves model requests and MCP tools.

### Custom providers on native routes

Providers registered in `custom_provider_map` can handle `/v1/videos` in v1.106.7 and native `generateContent` in v1.108.11.

### Explicit model for image generation

In v1.109.0, `/v1/images/generations` requires a `model`. Requests that omit it receive HTTP `400`.

### Batch deployment routing

In v1.109.0, `POST /v1/batches` can route to batch deployments. Use `supported_endpoints` from `/model_group/info` to inspect the endpoints a group supports.

### Team key access to batches

Team keys can retrieve, cancel, and download their own batches in v1.104.4, v1.105.2, and v1.106.1. Earlier patches could return HTTP `403` for these operations.

### Pass-through credentials

(1.97.0) Pass-through requests resolve credentials from router deployments at request time, so credential updates there apply to later requests.

### Sovereign cloud storage endpoints

(1.97.0) Set `AZURE_STORAGE_ENDPOINT_SUFFIX` to select the storage endpoint suffix for a sovereign cloud.

## MCP credentials, OAuth, and client registration

### Client-held MCP credentials

(1.93.0) Use `true_passthrough` or `oauth_delegate` when the client holds the upstream MCP credentials. OAuth discovery is bound to the individual server, client-forwarded pass-through calls relay upstream 401 responses, and `dcr_bridge` lets delegated clients use a single sealed bearer envelope with PKCE S256 required on both authorization paths.

### Gateway-owned MCP client registration

Gateway-owned dynamic client registration is opt-in for new clientless MCP DCR bridges in v1.108.16, v1.109.4, and v1.110.3. Set `LITELLM_MCP_DCR_GATEWAY_CLIENT=true` to keep automatic gateway-owned registration.

### MCP on-behalf-of token exchange

(1.93.0) Select the `oauth2_token_exchange` auth type through the REST API or dashboard and use the `entra_obo` profile for on-behalf-of exchange. These tool calls honor the outbound concurrency limit, which you can set through `max_concurrent_requests` in the server create and edit forms.

### MCP gateway token grant

In v1.109.0, redeem an ID-JAG at the gateway's token endpoint with `grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer` and the ID-JAG in `assertion`.

### MCP OAuth public origin

Set `PROXY_BASE_URL=https://proxy.example.com` to the browser-visible origin, using only the scheme, host, and any non-default port. When the base URL is unset, MCP OAuth derives the origin from forwarded headers only if `general_settings.use_x_forwarded_for: true` and the immediate peer is in `mcp_trusted_proxy_ranges`.

### MCP OAuth redirect origins

Set `MCP_TRUSTED_REDIRECT_ORIGINS` to a comma-separated list of additional HTTPS redirect hosts as `host` or `host:port` entries. A `*.suffix` entry matches strictly deeper subdomains.

### MCP OAuth discovery at startup

By default, the proxy fetches remote MCP OAuth metadata in the background, and the first request that needs it joins that task. Set `LITELLM_MCP_OAUTH_DISCOVERY_ON_STARTUP=true` to fetch it during server registration, which can delay readiness when the upstream OAuth server is unreachable.

## MCP discovery, permissions, and tool execution

### MCP access for virtual keys

Configure `mcp_servers`, `mcp_access_groups`, or `mcp_tool_permissions` under `object_permission` within the owner's MCP entitlement. An empty server list inherits the team's servers unless `require_key_mcp_access_defined` is enabled, and `no-mcp-servers` opts out explicitly.

```json
{"object_permission": {"mcp_servers": ["no-mcp-servers"]}}
```

### MCP access and dashboard discovery

`general_settings.require_end_user_mcp_access_defined: true` requires explicit MCP permissions for end users. For non-admins, `general_settings.user_mcp_management_mode` defaults to `restricted`, showing servers explicitly granted to their teams, while `view_all` lists all servers and still enforces per-key permissions on tool listing and calls.

### Team key scope for MCP

In v1.109.0, an admin-owned team key can access only its team's MCP servers and toolsets. A tool listed under both `allowed_tools` and `disallowed_tools` is denied.

### Tool discovery with per-user MCP authentication

Version 1.105.3 supports listing tools on MCP servers that use per-user authentication.

### Bare tool names on server-specific MCP routes

In v1.106.1, call tools by their bare name on `/{server}/mcp`. A regression starting in v1.103.0 could return `Tool not found` for those calls.

### MCP semantic filtering

(1.93.0) Semantic filtering now covers expanded `litellm_proxy` tools, reports the filtered-out count, and preserves whole tool names in the filter response header. If filtering exceeds its context window, the gateway returns the error and withholds the unfiltered tool list.

### MCP tool rounds in streamed Responses

In v1.109.0, use `max_agentic_loops` to raise the cap of five auto-executed MCP tool rounds on a streamed Responses request.

## Guardrail execution and input coverage

### Guardrails for MCP tool calls

(1.93.0) Model Armor supports `pre_mcp_call` and `during_mcp_call` for MCP tool calls. Content Filter also supports `pre_mcp_call`.

### Reference-only guardrail attachments

(1.93.0) Set `skip_unscannable_attachments` in Model Armor to pass through reference-only attachments. The integration also removes its attachment-count cap.

### Responses output guardrails

(1.97.0) Output guardrails also scan responses served through the `/openai/v1/responses` alias.

### Prompt and response moderation

(1.97.0) The `rubrik` guardrail moderates prompts and buffers streamed response text for blocking. It logs failures and attributes blocked requests to the caller.

### Decision model guardrail

Version 1.104.3 supports using a decision model as a guardrail.

### Native guardrails on pass-through calls

In v1.108.4 and v1.109.0, `/bedrock` pass-through routes enforce the deployment's `guardrailConfig` over the caller's configuration. Version v1.109.0 returns HTTP `400` if the upstream cannot apply it and includes native guardrail usage charges in spend and `x-litellm-response-cost`.

### Messages guardrail coverage

In v1.108.18, Bedrock `during_call` guardrails on `/v1/messages` scan the system prompt and `tool_result` blocks.

### System and tool messages in unified guardrail scans

Set `litellm_settings.skip_system_message_in_guardrail: true` to omit `role: system` from unified guardrail scans on Chat Completions and `/v1/messages` while sending the full messages upstream. A guardrail can override the default with its own `litellm_params.skip_system_message_in_guardrail`.

Set `litellm_settings.skip_tool_message_in_guardrail: true` to omit `role: tool` from unified guardrail scans for Chat Completions and `/v1/messages` while sending the full message list upstream. An individual guardrail can override this with `litellm_params.skip_tool_message_in_guardrail`.

## Skill registration

### Skill registration and updates

(1.97.0) Skill registration is create-only. Use the `PUT` update route to change a registered skill.

## Source attribution

Versioned source batches represented here: `1.93.0`, `1.97.0`, `2026-10-litellm-release-notes`, `2026-11-litellm-release-notes-1`, `2026-11-litellm-release-notes-2`.
