# Prompt Caching

## Cache fields and reusable boundaries

### Cache fields in shared request builders

Source batches: `gpt-5.6-update-2`.

Scope `prompt_cache_options` and `prompt_cache_breakpoint` to the upgraded routes when the same builder also serves older models. Carry forward any existing `prompt_cache_key` on the upgraded routes.

### Explicit cache breakpoints

Source batches: `gpt-5.6`.

Use `prompt_cache_options.ttl` in place of `prompt_cache_retention`, and put `prompt_cache_breakpoint` on the content block that ends the reusable prefix. Set `prompt_cache_options.mode` to `explicit` to use only marked boundaries, or keep the default `implicit` mode for automatic caching alongside any marked boundaries.

```python
stable_block = {
    "type": "input_text",
    "text": "Reusable project instructions. " * 2048,
    "prompt_cache_breakpoint": {"mode": "explicit"},
}
request_fields = {
    "input": [{"role": "developer", "content": [stable_block]}],
    "prompt_cache_options": {"mode": "explicit", "ttl": "30m"},
}
```

### Implicit cache boundaries and write charges

Source batches: `gpt-5.6`.

Implicit caching places a managed breakpoint near the latest user or tool message, and the previous 128-token rounding no longer applies. A changing suffix can therefore reduce hits on a stable prefix, so track both `cached_tokens` and `cache_write_tokens` when migrating, as writes cost 1.25× the uncached input rate.

### Cache keys for exact matching

Source batches: `prompt-caching`.

On generation 5.6 and later, set `prompt_cache_key` to enable matching on the key and exact prefix at both implicit and explicit breakpoints. Requests can still get automatic hits without a key. Partition high-volume workloads across stable keys to keep each key at roughly 15 requests per minute across all prefixes using it.

### Supported breakpoint blocks

Source batches: `prompt-caching`.

Responses accepts markers on `input_text`, `input_image`, and `input_file`, and Chat Completions accepts them on `text`, `image_url`, `input_audio`, `file`, and `refusal`. A cacheable rendered prefix needs at least 1,024 tokens through the marked block, and a marker on an unsupported or non-cacheable block returns `400 invalid_request_error`.

```python
chat_request_fields = {
    "messages": [
        {
            "role": "system",
            "content": [
                {
                    "type": "text",
                    "text": "Reusable support instructions. " * 1024,
                    "prompt_cache_breakpoint": {"mode": "explicit"},
                }
            ],
        },
        {"role": "user", "content": "How do I reset my password?"},
    ],
}
```

### Breakpoint placement in Responses

Source batches: `prompt-caching-update-2`.

Put reusable top-level `instructions` in a developer message's `input_text` block if they need an explicit breakpoint. A tool result can also end a reusable prefix by marking a content block inside `function_call_output.output`, as in this continuation item.

```json
{
  "type": "function_call_output",
  "call_id": "call_123",
  "output": [
    {
      "type": "input_text",
      "text": "Inventory check complete.",
      "prompt_cache_breakpoint": {"mode": "explicit"}
    }
  ]
}
```

### Breakpoint read and write limits

Source batches: `prompt-caching`.

A request can create up to four new writes, covering up to the latest three explicit breakpoints in implicit mode or the latest four in explicit mode. Earlier-turn breakpoints are read-only, and cache lookup considers up to the latest 50 breakpoints and reads the longest matching prefix.

### Disabling prompt caching

Source batches: `prompt-caching`.

To skip cache reads and avoid cache-write charges, select explicit mode and keep the conversation free of explicit breakpoints.

### Visible token minimum and legacy boundaries

Source batches: `prompt-caching-update-2`.

Only visible input tokens count toward the minimum cacheable length. On releases earlier than generation 5.6, plan for 2,048 visible tokens, and on the 5.5 base and Pro variants expect implicit breakpoints at 2,048-token intervals measured from the start of the hidden system message.

## Retention and regional reuse

### Default minimum cache lifetime

Source batches: `prompt-caching`.

The only supported `prompt_cache_options.ttl` value is `"30m"`, which is also the default. It sets a minimum lifetime for every breakpoint written by the request, and the cache may retain prefixes longer.

### 12-hour prompt-cache retention

Source batches: `changelog-2026-10`.

Responses requests can opt into 12-hour prompt caching. Writes at this retention cost 2.5× the input token price.

### Cache lifetime after reuse

Source batches: `prompt-caching-update-2`.

A cache hit refreshes retention without another write charge, so the 30-minute minimum on generation 5.6 and later runs from the latest write or hit. On earlier releases, `"24h"` retention typically keeps a prefix available for around 30 minutes and can retain it for up to 24 hours.

### Legacy retention compatibility

Source batches: `prompt-caching`.

The base and Pro variants of generation 5.5 accept only `prompt_cache_retention: "24h"`. On older models that offer both retention policies, omitting the field for an organization with Zero Data Retention selects `"in_memory"`.

### Default caching outside Zero Data Retention

Source batches: `api-changelog`.

For organizations without Zero Data Retention, `prompt_cache_retention` defaults to `24h` in Responses, Chat Completions, and Batch as of May 29, 2026.

### Cache reuse across processing regions

Source batches: `prompt-caching-update-2`.

Send requests that need to share a cached prefix to the same processing region. Cache entries are scoped to the region that wrote them, even for requests from the same organization.

## Preserving a rendered prefix

### Settings that affect the cached prefix

Source batches: `prompt-caching-update-2`.

Keep `parallel_tool_calls` and `text.verbosity` stable between requests that need to reuse a prefix. Changing either can alter the instructions included in the rendered prefix.

### Tool availability and cache reuse

Source batches: `prompt-caching-update-2`.

Keep the `tools` list stable and set `tool_choice` to `"none"` to disable tool calls or use `allowed_tools` to restrict the callable subset. To introduce tools during a conversation, use deferred tool search so definitions append when discovered, or add a developer-role `additional_tools` input item at the desired turn.

### Persistent effort updates without losing the cached prefix

Source batches: `api-changelog`, `latest-model`.

Responses can change reasoning effort between turns while retaining the cached prompt prefix.

In standard, single-agent Responses requests, add a `configuration_update` input item to change effort and keep the request-level `reasoning.effort` unchanged to preserve the cached prefix. The new effort applies until another `configuration_update` overrides it.

## Usage, billing, and diagnostics

### Cache-write usage fields

Source batches: `prompt-caching`.

Read `cache_write_tokens` alongside `cached_tokens` in `usage.input_tokens_details` for Responses or `usage.prompt_tokens_details` for Chat Completions.

### Input cost from usage

Source batches: `prompt-caching-update-2`, `changelog-2026-09`.

Subtract both cached and cache-write tokens from total input tokens to get the tokens billed at the ordinary input rate. The general generation 5.6-and-later cache-read rate is 0.1× the ordinary input rate; for `gpt-6.1-sol`, use its model-specific Standard rates of $0.10 per million cached input tokens and $2 per million input tokens for prompts of up to 272K input tokens.

### Prompt Caching dashboard

Source batches: `api-changelog`.

The dashboard reports cache hit rate, reads per write, and cache-read, cache-write, and uncached token counts. Filter by model and service tier.

### Prompt Cache Diagnostics

Source batches: `changelog-2026-09`.

Prompt Cache Diagnostics is generally available in Responses on supported models from generation 5.6 onward. Compare cache reuse with a previous response to identify cache misses and see suggested fixes.
