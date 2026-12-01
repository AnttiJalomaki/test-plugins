# Prompt Caching

## Place and advance cache breakpoints

### Automatic prompt caching and breakpoint limits

Attribution: `platform-release-notes`; `prompt-caching`.

Set a top-level `cache_control` in the Messages request to cache the last cacheable block and advance the breakpoint as the conversation grows. Block-level controls can still be used for manual breakpoints.

```json
{"cache_control": {"type": "ephemeral"}}
```

The automatic breakpoint uses one of four slots and skips adding a breakpoint when its target already has an explicit control with the same TTL. A different TTL on that block or four explicit controls returns HTTP 400. An ineligible final block makes the API walk backward to the nearest eligible block, and caching is skipped if it finds none. The IAM-authenticated hosted platform API supports automatic caching. On Bedrock, use explicit breakpoints.

### Cache control placement for nested content

Attribution: `platform-release-notes`.

Place `cache_control` on the parent containing `tool_result.content` or `document.source.content`. For compatibility, a marker on the last nested block is promoted to the parent, while a marker on any earlier nested block returns a validation error.

### Lookback positions and shared prefixes

Attribution: `prompt-caching`; `prompt-caching-update-2`.

Each breakpoint checks up to 20 positions, including itself, for a prefix written by a previous request. A previous write 20 blocks back falls outside the window. Place an explicit breakpoint at the end of a shared prefix when later blocks vary between requests, or keep an earlier breakpoint in range of a previous write when a single turn adds many blocks.

On the direct API, each consecutive run of `tool_use` blocks occupies one lookback position, and each consecutive run of `tool_result` blocks occupies one position.

### Minimum cacheable prefixes

Attribution: `prompt-caching`; `claude-5-migration`; `prompt-caching-update-2`.

A marked prefix below the model’s minimum silently runs uncached, with both `usage.cache_creation_input_tokens` and `usage.cache_read_input_tokens` at zero. The highest-priced 4.5 and 4.6 targets and the lowest-priced 4.5 target require 4,096 tokens. The mid-tier 4.5, 4.6, and 5 targets require 1,024, and the 4.7 target requires 2,048. Use Bedrock’s own minimums, failure behavior, and usage fields on that platform.

The minimum cacheable prefix is 512 tokens on `claude-opus-5`, `claude-fable-5`, and `claude-mythos-5`, down from 1,024 on `claude-opus-4-8`.

`claude-fable-5-1` and `claude-mythos-5-1` require a cacheable prefix of at least 512 tokens. The limited-access preview that preceded release 5 requires 2,048 tokens.

## TTL, usage, pricing, and isolation

### Mixed TTLs, expiry, and first use

Attribution: `prompt-caching`; `prompt-caching-update-2`.

Put every 1-hour breakpoint (`{"type": "ephemeral", "ttl": "1h"}`) before any default 5-minute breakpoint, including one added by automatic caching. The response reports writes by TTL in `usage.cache_creation.ephemeral_1h_input_tokens` and `usage.cache_creation.ephemeral_5m_input_tokens`. Their sum is `usage.cache_creation_input_tokens`.

Each cache write or hit starts its TTL when the request starts, so response generation uses part of that window. A newly written entry becomes readable once the first response begins, so wait for that response to start before sending parallel requests that share the prefix.

### Automatic writes from server tools

Attribution: `prompt-caching-update-2`.

Server tools such as `web_search` can cache their results for five minutes. These writes can appear in `usage.cache_creation.ephemeral_5m_input_tokens` even when the request specifies no five-minute breakpoint.

### Cache-read pricing

Attribution: `5.1`; `2026-10-anthropic-api-release-notes`.

Cache hits and refreshes on `claude-fable-5-1` and `claude-mythos-5-1` cost $0.25 per million tokens, or 0.025× the base input price.

For `claude-sonnet-5-5`, prompt cache reads cost $0.10 per million tokens, down from $0.20, or 0.05× the base input price.

### Workspace isolation and retention

Attribution: `prompt-caching`.

The direct API, the IAM-authenticated hosted platform API, and Foundry isolate caches by workspace. Bedrock and Vertex AI isolate caches by organization. Both automatic and explicit caching are eligible for zero data retention.

## Cache matching and diagnostics

### Settings that invalidate cached prefixes

Attribution: `prompt-caching`.

Toggling web search or citations or changing `speed` invalidates system and message caches. Changing `tool_choice` or adding or removing images invalidates the message cache. Changing the thinking mode, its `budget_tokens`, or top-level `output_config.effort` always invalidates the message cache and can also invalidate tool and system caches, depending on the target. An explicit default effort matches an omitted effort. Keep serialized keys in replayed `tool_use` blocks in a stable order.

### Replayed and dropped thinking

Attribution: `prompt-caching`; `prompt-caching-update-2`.

Replayed thinking counts as input when read from cache and can be cached as part of the prefix up to a later eligible breakpoint. Tool-result-only user turns preserve cached thinking. An ordinary user turn strips prior thinking and invalidates later cached messages on the lowest-priced family and on releases before 4.5 in the highest-priced family or before 4.6 in the mid-tier family.

When the API drops a 5.1 thinking block, the cached message prefix changes from that block onward. Cache entries for tools and the system prompt remain valid.

### Cache-miss diagnostics without a required beta header

Attribution: `platform-release-notes`; `2026-09-anthropic-api-release-notes`.

On the direct API, opt in on every turn you want to compare by including `diagnostics` and setting `previous_message_id` to `null` on the first turn and the previous response ID thereafter. The old beta header is still accepted, but only the request object causes the API to store a fingerprint, and referencing a turn without one reports `previous_message_not_found`. Every `POST /v1/messages` response now includes `diagnostics`, with `null` for requests that skip the object.

```json
{"diagnostics": {"previous_message_id": null}}
```

The accepted legacy header is `anthropic-beta: cache-diagnosis-2026-04-07`. Read `cache_miss_reason` to locate the divergence in the cached prefix.

## Warm shared prefixes

### Zero-output cache pre-warming

Attribution: `prompt-caching`.

Send `max_tokens: 0` with an explicit breakpoint on the last block shared with real requests, a nonblank user placeholder, and the same thinking configuration and effort as the follow-up. The response has `content: []` and `stop_reason: "max_tokens"`, and `usage.cache_creation_input_tokens` reports any newly written tokens.

```python
response = client.messages.create(
    model=model,
    max_tokens=0,
    system=[
        {"type": "text", "text": shared_prompt, "cache_control": {"type": "ephemeral"}}
    ],
    messages=[{"role": "user", "content": "warmup"}],
)
```

A zero-output request returns `invalid_request_error` with `stream: true`, `thinking.type: "enabled"`, `output_config.format`, or `tool_choice.type` set to `"tool"` or `"any"`. Message Batches also reject `max_tokens: 0`.

### Warming a prefix for Message Batches

Attribution: `prompt-caching-update-2`.

Cache hits in Message Batches are best effort because requests can execute concurrently and in any order. Submit a single-request batch with a one-hour breakpoint on the shared prefix, then submit the remaining requests with that prefix as soon as the first batch completes.
