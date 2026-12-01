# Models, Providers, and Protocol Bridges

## Model definitions and provider credentials

### Environment references in stored models

Source batch: `1.93.0`.

Database-backed model definitions resolve `os.environ/` references across their configuration fields. For example, use `os.environ/UPSTREAM_API_KEY` to read credentials from the proxy environment.

### Environment references in team model writes

Source batch: `2026-11-litellm-release-notes-1`.

Starting in v1.108.11, only proxy administrators can set `os.environ/` references when creating or updating team models. Team administrators receive HTTP `403` for those writes.

### API keys for JSON-configured deployments

Source batch: `2026-11-litellm-release-notes-1`.

In v1.108.15, keyless JSON-configured deployments affected by the new credential check return HTTP `401`. Supply `api_key` in the deployment or set its provider's API key environment variable.

### Credentials for `azure` deployments on `/openai/v1`

Source batch: `2026-11-litellm-release-notes-2`.

Starting in v1.108.16, affected `azure` deployments with a `/openai/v1` base need a deployment `api_key` or the `AZURE_API_KEY` environment variable. Update deployments that previously inherited `OPENAI_API_KEY`.

### Reusable named credentials

Define shared connection settings in top-level `credential_list` and reference them from each deployment's `litellm_params.litellm_credential_name`. Values accept `os.environ/` references, and the `credential_info` mapping is required even when empty.

```yaml
credential_list:
  - credential_name: shared
    credential_values:
      api_base: os.environ/UPSTREAM_API_BASE
      api_key: os.environ/UPSTREAM_API_KEY
      api_version: os.environ/UPSTREAM_API_VERSION
    credential_info: {}
model_list:
  - model_name: chat
    litellm_params:
      model: azure/chat-deployment
      litellm_credential_name: shared
```

### Environment-scoped model exposure

Set the proxy process's `LITELLM_ENVIRONMENT` to `production`, `staging`, or `development`. Set `model_info.supported_environments` on a deployment to list the environments where the proxy should expose it.

```yaml
model_info:
  supported_environments: [staging, production]
```

### Embedding targets for inference servers

Set `litellm_params.model` to `sagemaker/<endpoint-name>` for a deployed embedding endpoint or `huggingface/<org>/<repo>` for a feature-extraction model, with `api_base` for a dedicated inference endpoint. For `xinference/` models, use the server's `/v1` URL.

```yaml
model_list:
  - model_name: embeddings
    litellm_params:
      model: xinference/embedding-model
      api_base: http://localhost:9997/v1
```

### Per-model prompt templates

Set prompt framing in a deployment's `litellm_params` to customize how messages become a prompt. `roles` wraps each message according to its role, `initial_prompt_value` and `final_prompt_value` frame the whole prompt, and `bos_token` and `eos_token` configure boundary tokens.

```yaml
litellm_params:
  model: huggingface/org/chat-model
  api_base: os.environ/CHAT_MODEL_API_BASE
  initial_prompt_value: ""
  final_prompt_value: "Assistant: "
  roles:
    system: {pre_message: "System: ", post_message: "\n"}
    user: {pre_message: "User: ", post_message: "\n"}
    assistant: {pre_message: "Assistant: ", post_message: "\n"}
```

### Model list token limits

Source batch: `1.93.0`.

`/v1/models` uses the model cost map for token limits and treats malformed configured limits as absent.

### Tokenizer for the proxy token counter

Set `model_info.custom_tokenizer` to use a custom tokenizer from a model repository for that model in `/utils/token_counter`. Supply the tokenizer repository's `identifier` and `revision`, plus `auth_token` if access requires it.

```yaml
model_info:
  custom_tokenizer:
    identifier: org/tokenizer-repo
    revision: main
    auth_token: os.environ/TOKENIZER_API_KEY
```

### Region for Bedrock SDK calls

Set `AWS_REGION_NAME` alongside your credentials to select the region for SDK calls to `bedrock/` models.

```sh
export AWS_REGION_NAME=us-east-1
```

### Runtime endpoint precedence

Source batch: `2026-11-litellm-release-notes-2`.

In v1.108.16, when both `aws_bedrock_runtime_endpoint` and `api_base` are set, native chat and `/v1/responses` on `bedrock/` use `aws_bedrock_runtime_endpoint`.

### Pass-through credentials

Source batch: `1.97.0`.

Pass-through requests resolve credentials from router deployments at request time, so credential updates there apply to later requests.

## Request translation and validation

### Protocol bridge direction

For the `openai/` adapter, set `litellm_settings.use_chat_completions_url_for_anthropic_messages: true` to select Chat Completions as the upstream format for `/v1/messages`, or set `litellm_settings.route_all_chat_openai_to_responses: true` to route Chat Completions through the Responses bridge for that adapter. The corresponding environment switches are `LITELLM_USE_CHAT_COMPLETIONS_URL_FOR_ANTHROPIC_MESSAGES` and `LITELLM_ROUTE_ALL_CHAT_OPENAI_TO_RESPONSES`.

### Parameters on translated routes

Source batch: `2026-11-litellm-release-notes-1`.

On v1.108.7 and v1.109.0, `/v1/responses` returns HTTP `400` for Responses-only fields such as `max_tool_calls` when the deployment uses the Chat Completions bridge. Remove those fields or enable `drop_params: true`. Since v1.108.2, the same choices apply to hosted MCP tools that a translated route cannot run.

### Sampling parameters on restricted deployments

Source batch: `2026-11-litellm-release-notes-1`.

Starting in v1.109.0, requests to newer deployments that have retired sampling controls must omit `temperature`, `top_p`, and `top_k` or use `drop_params: true` to strip them.

### Chat and Responses translation

Source batch: `1.93.0`.

Chat Completions forwards `verbosity` to compatible providers. The Responses bridge preserves custom-tool round trips and allowlists, and carries `reasoning_tokens` through chat-to-Responses usage translation.

### Responses request headers

Source batch: `1.97.0`.

The proxy forwards client headers upstream on `/v1/responses`.

### Unknown response IDs on the Chat Completions bridge

Source batch: `2026-11-litellm-release-notes-2`.

In v1.108.18, chat-bridged `/v1/responses` calls with an unknown `previous_response_id` return HTTP `400`. Earlier LTS patches could bill a successful response without restoring the previous turn's history.

### Messages text block validation

Source batch: `2026-11-litellm-release-notes-2`.

In v1.108.18, `/v1/messages` returns HTTP `400` for text blocks whose text is null or numeric. With `drop_params: true`, the proxy can still discard those blocks.

### Explicit effort on bridged Messages requests

Source batch: `2026-11-litellm-release-notes-2`.

Starting in v1.108.19, an explicit `output_config.effort` takes effect alongside a thinking budget when a `/v1/messages` request is translated for a non-native backend.

### Deferred tools on Messages deployments

Source batch: `2026-11-litellm-release-notes-2`.

Version v1.108.18 adds per-deployment `deferred_tools` handling for `/v1/messages`. This preserves prompt caching across tool loads on deployments that bridge the Messages API.

### Invoke context management

Source batch: `1.93.0`.

Invoke requests preserve the `clear_tool_uses_20250919` edit and send the `context-management-2025-06-27` beta header when using context management. The `supports_mid_conversation_system` capability identifies models for which Invoke can keep mid-conversation system messages in place.

### Converse tool payloads

Source batch: `1.97.0`.

Converse requests omit `toolSpec.strict`. The adapter drops a conflicting `tool_choice.type` when `toolConfig.toolChoice` is set.

### Signed thinking across turns

Source batch: `2026-10-litellm-release-notes`.

Versions 1.105.2 and 1.106.1 preserve signed thinking blocks and `thinking.block_binding` on multi-turn requests that use signed thinking.

### Web search tool translation

Source batch: `1.97.0`.

The `groq` adapter translates `web_search_options` to the upstream `browser_search` tool.

### Provider request inspection

Use the proxy's `/utils/transform_request` endpoint to inspect the request it builds for a provider, including prompt formatting, headers, and provider-specific parameters.

## Response fields and streaming

### Responses stream errors

Source batch: `1.93.0`.

The Responses API raises `APIError` on in-stream error events. `ErrorEventError.param` can now contain a dictionary.

### Incomplete and stalled streams

Source batch: `2026-11-litellm-release-notes-1`.

Version v1.109.0 treats streams that end without a finish reason as errors. A stalled stream read on Chat Completions, Messages, or Responses raises `litellm.Timeout` with HTTP status `408`.

### Non-SSE pass-through streaming

Source batch: `1.93.0`.

Clients can consume non-SSE pass-through responses as they arrive. The gateway streams the response body as it receives it.

### Resume a background Responses stream

Source batch: `2026-11-litellm-release-notes-1`.

In v1.109.0, retrieve a background response with `stream=true` and `starting_after` set to the last received event's sequence number, for example `GET /v1/responses/resp_123?stream=true&starting_after=12`.

### Background response options

Source batch: `2026-11-litellm-release-notes-2`.

Starting in v1.108.17, `/v1/responses` forwards `background_options` to the upstream for deployments on the `openai/` adapter.

### Provider-specific response fields

A non-streaming chat response can expose `provider_specific_fields` on both a choice and its message. Message metadata can include `refusal` when the adapter supplies it.

```python
choice = response.choices[0]
choice_metadata = getattr(choice, "provider_specific_fields", None) or {}
message_metadata = getattr(choice.message, "provider_specific_fields", None) or {}
```

### Content filter metadata in chat streams

Source batch: `2026-11-litellm-release-notes-2`.

In v1.108.18, streamed chat responses from the `azure/` adapter preserve `prompt_filter_results` and include `content_filter_results` in the finish chunk.

### Finish reason on intermediate chat chunks

Source batch: `2026-11-litellm-release-notes-2`.

In v1.108.19, streamed Chat Completions choices carry an explicit `finish_reason: null` before their final chunk.

### Finish-reason normalization

Source batch: `1.97.0`.

A generic upstream `finish_reason` of `error` is normalized to `stop`.

## Additional endpoints and adapters

### Cursor agent mode and model variants

Source batch: `1.97.0`.

`/cursor/chat/completions` supports agent mode and resolves thinking and fast model-name suffixes. Per-model budgets apply to the resolved model variants.

### SDK tool calls without proxy extras

Source batch: `1.93.0`.

SDK callers can use `completion(tools=...)` without installing the proxy extras.

### Decisions endpoints

Source batch: `2026-10-litellm-release-notes`.

Version 1.104.2 exposes `/v1/systemone` and `/v1/decisions` through the proxy and adds an upstream Decisions provider adapter.

### Batch deployment routing

Source batch: `2026-11-litellm-release-notes-1`.

In v1.109.0, `POST /v1/batches` can route to batch deployments. Use `supported_endpoints` from `/model_group/info` to inspect the endpoints a group supports.

### Custom providers on native routes

Source batch: `2026-11-litellm-release-notes-1`.

Providers registered in `custom_provider_map` can handle `/v1/videos` in v1.106.7 and native `generateContent` in v1.108.11.

### Explicit model for image generation

Source batch: `2026-11-litellm-release-notes-1`.

In v1.109.0, `/v1/images/generations` requires a `model`. Requests that omit it receive HTTP `400`.

### Orchestrator adapter

Source batch: `2026-11-litellm-release-notes-2`.

In v1.108.16, select the Orchestrator adapter with the `perplexity_orchestrator/` model prefix. Calls through the adapter include cost tracking.

### File page and sheet ranges

Source batch: `2026-11-litellm-release-notes-2`.

In v1.108.17, Chat Completions requests to the Gemini API can limit file inputs to page or sheet ranges. The provider reads and bills only the selected portion.

### Realtime transcription

Source batch: `2026-11-litellm-release-notes-2`.

Version v1.108.18 supports the `scribe_v2_realtime` transcription model on `/v1/realtime` and records its spend.

### Document OCR options

Source batch: `2026-11-litellm-release-notes-2`.

In v1.108.19, Document Intelligence OCR forwards `pages` and `outputContentFormat` from `extra_body`, so callers can select the pages to process and the output format.

### Token-count errors

Source batch: `2026-10-litellm-release-notes`.

In v1.104.6, `/v1/messages/count_tokens` returns HTTP `400` for requests that previously produced a known-wrong local token estimate.

### Token count fallback for Mantle

Source batch: `2026-10-litellm-release-notes`.

Mantle token-count requests can fall back on HTTP `404` in v1.103.7, v1.104.5, v1.105.3, and v1.106.2.
