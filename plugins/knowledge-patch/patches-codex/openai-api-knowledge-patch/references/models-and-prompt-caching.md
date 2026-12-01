# Models, Reasoning, Media, and Prompt Caching

Release-specific advice retains its source attribution: `gpt-6`, `latest-model`, and `latest-model-current` describe their respective release guidance.

## Release-specific request migration

### September 3 request restrictions (api-changelog)

For the September 3 model release, use Responses for tool calls and select a reasoning effort above `none`. Omit custom `temperature` and `top_p` settings and requests for `logprobs`.

### April 24 model migration (api-changelog)

Use extended cache retention for the April 24 release and Responses for its Pro variant. The base variant defaults to `medium` reasoning and uses original image detail when it is set to `auto` or omitted.

### Legacy reasoning defaults (gpt-5.6-update-2)

Generation 5.4 and mini or nano routes commonly defaulted to `none`. If a migrated request relied on that default, set its effort to `none` explicitly to preserve its behavior.

### Reasoning effort migration (latest-model)

If an existing request uses `none` or `minimal`, start with `{"reasoning":{"effort":"low"}}` in Responses or `{"reasoning_effort":"low"}` in Chat Completions.

### Log probability request fields (latest-model)

Remove `top_logprobs` from migrated requests and remove `message.output_text.logprobs` from the Responses `include` array.

### Sampling and log probability fields (latest-model-current)

For this release, omit `temperature` and `top_p` in both Responses and Chat Completions. In Chat Completions, also omit the `logprobs` request field.

## Model routing, reasoning, and pricing

### Model routing and context limits (gpt-5.6)

The `gpt-5.6` alias routes to `gpt-5.6-sol`, which shares an approximately 1.05M-token context limit with `gpt-5.6-terra`, while `gpt-5.6-luna` has a 400K-token context limit. All three cap output at 128K tokens, and requests to the first two tiers above 272K input tokens can change the pricing of the full request.

### Reasoning effort and Chat Completions function tools (gpt-5.6)

The supported efforts are `none`, `low`, `medium`, `high`, `xhigh`, and `max`, with `medium` as the default. Chat Completions requires `reasoning_effort: "none"` for function tools, so use Responses with `reasoning.effort` when function tools need a higher effort.

```json
{"reasoning_effort": "none"}
```

### Pro mode in Responses (gpt-5.6)

Enable Pro on the selected family model with `reasoning.mode: "pro"` and select effort independently from `medium`, `high`, `xhigh`, or `max`. The response reports aggregate usage for the work behind its single final answer, billed at the selected model's standard token rates.

```json
{"reasoning": {"mode": "pro", "effort": "medium"}}
```

### Rolling chat alias update (2026-08-04-2026-08-13)

The August 6 snapshot update makes `chat-latest` track the latest model available to Plus and Pro chat users, with regular updates to the backing snapshot. The recommended model ID for production API requests is `gpt-5.6-sol`.

### Fast mode and API pricing (gpt-6)

Standard API pricing is $10 per million input tokens and $50 per million output tokens, with separate rates for cache reads and writes. Fast mode is available at twice the Standard price.

### Sol promotional token rates (changelog-2026-08)

The August 21 price update set `gpt-5.6-sol` at $4 per million input tokens and $20 per million output tokens. The announced rates applied through at least November 21, 2026.

### September 29 text model and token rates (changelog-2026-09)

Use `gpt-6.1-sol` in Responses or Chat Completions, with Responses required for tool calling and beta multi-agent delegation. For prompts of up to 272K input tokens, Standard rates per million tokens are $2 for input, $0.10 for cached input, $2.50 for cache writes, and $10 for output.

### September 22 text models and token rates (changelog-2026-09)

Use `gpt-6-sol` or `gpt-6-luna` with text and image inputs and text output in Responses or Chat Completions. For prompts of up to 272K input tokens, Standard rates per million tokens are $2 input, $0.20 cached input, and $10 output for `gpt-6-sol`, and $0.10 input, $0.01 cached input, and $0.50 output for `gpt-6-luna`.

### October 26 Responses and Chat Completions model ID (changelog-2026-10)

Set `model` to `"gpt-6.1-terra"` in either `/v1/responses` or `/v1/chat/completions`.

### November chat snapshot refresh (changelog-2026-11)

The November 24 refresh of `chat-latest` also tracks the latest chat model available to Business and Enterprise subscribers. For production API requests, the recommendation is to use `gpt-6.2-astra` or `gpt-6.2-sol`.

### November Responses and Chat Completions models (changelog-2026-11)

Use `gpt-6.2-astra` or `gpt-6.2-sol` on `/v1/responses` or `/v1/chat/completions`. Both models require Responses for tool calling.

## Specialized models and access

### Provisioned security model access (2026-08-04-2026-08-13)

These models require approval and provisioning for use with `/v1/responses`. Blue provides `daybreak-blue-latest` for general defensive security work, and Red requires separate approval for `daybreak-red-latest` and purpose-trained models such as `gpt-5.6-cyber`.

### Zero Data Retention eligibility (gpt-6)

Zero Data Retention is available for eligible API customers using this release.

### Cybersecurity safeguards at launch (gpt-6)

The launch configuration supports secure code review and patching and refuses requests to create proof-of-concept exploits. Safety checks can end an API task even during legitimate defensive work.

### Trusted access for life sciences research (changelog-2026-09)

The generally available `gpt-rosalind-research` requires trusted-access approval for internal life sciences research. Billing begins October 5, 2026, at Standard rates of $5 input, $0.50 cached input, and $25 output per million tokens.

### October research model ID (changelog-2026-10)

Organizations with trusted-access approval for Rosalind Research can use `gpt-6-rosalind` for internal research by authorized users.

### Healthcare configurations in Responses (changelog-2026-11)

Set `model` to `gpt-6.2-astra-healthcare`, `gpt-6.2-sol-healthcare`, `gpt-6-astra-healthcare`, or `gpt-6.1-sol-healthcare` on `POST /v1/responses` to use a configuration tailored to clinical questions. When the model uses web search, it searches a dedicated index of medical sources.

### Defensive security model setup (changelog-2026-11)

Complete the Daybreak setup before using `gpt-6-cyber` to investigate vulnerabilities defensively and verify fixes.

### Zero Data Retention eligibility (latest-model-current)

Approved organizations can use Zero Data Retention with either model on eligible endpoints and features.

## Prompt caching configuration

### Implicit cache boundaries and write charges (gpt-5.6)

Implicit caching places a managed breakpoint near the latest user or tool message, and the previous 128-token rounding no longer applies. A changing suffix can therefore reduce hits on a stable prefix, so track both `cached_tokens` and `cache_write_tokens` when migrating, as writes cost 1.25× the uncached input rate.

### Explicit cache breakpoints (gpt-5.6)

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

### Reasoning effort and cached prefixes (api-changelog; latest-model)

Responses can change reasoning effort between turns while retaining the cached prompt prefix.

In standard, single-agent Responses requests, add a `configuration_update` input item to change effort and keep the request-level `reasoning.effort` unchanged to preserve the cached prefix. The new effort applies until another `configuration_update` overrides it.

### Default caching outside Zero Data Retention (api-changelog)

For organizations without Zero Data Retention, `prompt_cache_retention` defaults to `24h` in Responses, Chat Completions, and Batch as of May 29, 2026.

### Cache fields in shared request builders (gpt-5.6-update-2)

Scope `prompt_cache_options` and `prompt_cache_breakpoint` to the upgraded routes when the same builder also serves older models. Carry forward any existing `prompt_cache_key` on the upgraded routes.

### Cache keys for exact matching (prompt-caching)

On generation 5.6 and later, set `prompt_cache_key` to enable matching on the key and exact prefix at both implicit and explicit breakpoints. Requests can still get automatic hits without a key. Partition high-volume workloads across stable keys to keep each key at roughly 15 requests per minute across all prefixes using it.

### Supported breakpoint blocks (prompt-caching)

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

### Breakpoint read and write limits (prompt-caching)

A request can create up to four new writes, covering up to the latest three explicit breakpoints in implicit mode or the latest four in explicit mode. Earlier-turn breakpoints are read-only, and cache lookup considers up to the latest 50 breakpoints and reads the longest matching prefix.

### Disabling prompt caching (prompt-caching)

To skip cache reads and avoid cache-write charges, select explicit mode and keep the conversation free of explicit breakpoints.

### Minimum cache lifetime (prompt-caching; prompt-caching-update-2)

The documented default for `prompt_cache_options.ttl` is `"30m"`. It sets a minimum lifetime for every breakpoint written by the request, and the cache may retain prefixes longer.

A cache hit refreshes retention without another write charge, so the 30-minute minimum on generation 5.6 and later runs from the latest write or hit. On earlier releases, `"24h"` retention typically keeps a prefix available for around 30 minutes and can retain it for up to 24 hours.

### Legacy retention compatibility (prompt-caching)

The base and Pro variants of generation 5.5 accept only `prompt_cache_retention: "24h"`. On older models that offer both retention policies, omitting the field for an organization with Zero Data Retention selects `"in_memory"`.

### Breakpoint placement in Responses (prompt-caching-update-2)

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

### Visible token minimum and legacy boundaries (prompt-caching-update-2)

Only visible input tokens count toward the minimum cacheable length. On releases earlier than generation 5.6, plan for 2,048 visible tokens, and on the 5.5 base and Pro variants expect implicit breakpoints at 2,048-token intervals measured from the start of the hidden system message.

### Cache reuse across processing regions (prompt-caching-update-2)

Send requests that need to share a cached prefix to the same processing region. Cache entries are scoped to the region that wrote them, even for requests from the same organization.

### Settings that affect the cached prefix (prompt-caching-update-2)

Keep `parallel_tool_calls` and `text.verbosity` stable between requests that need to reuse a prefix. Changing either can alter the instructions included in the rendered prefix.

### Tool availability and cache reuse (prompt-caching-update-2)

Keep the `tools` list stable and set `tool_choice` to `"none"` to disable tool calls or use `allowed_tools` to restrict the callable subset. To introduce tools during a conversation, use deferred tool search so definitions append when discovered, or add a developer-role `additional_tools` input item at the desired turn.

### 12-hour prompt-cache retention (changelog-2026-10)

Responses requests can opt into 12-hour prompt caching. Writes at this retention cost 2.5× the input token price.

## Cache usage and diagnostics

### Prompt Caching dashboard (api-changelog)

The dashboard reports cache hit rate, reads per write, and cache-read, cache-write, and uncached token counts. Filter by model and service tier.

### Cache-write usage fields (prompt-caching; prompt-caching-update-2)

Read `cache_write_tokens` alongside `cached_tokens` in `usage.input_tokens_details` for Responses or `usage.prompt_tokens_details` for Chat Completions.

Subtract both cached and cache-write tokens from total input tokens to get the tokens billed at the ordinary input rate. The general prompt-caching guide lists a 0.1× cache-read rate for generation 5.6 and later. Use model-specific prices where supplied. For `gpt-6.1-sol` on Standard with up to 272K input tokens, cached input costs $0.10 per million tokens and ordinary input costs $2 per million.

### Prompt Cache Diagnostics (changelog-2026-09)

Prompt Cache Diagnostics is generally available in Responses on supported models from generation 5.6 onward. Compare cache reuse with a previous response to identify cache misses and see suggested fixes.

## Image, file, and video workflows

### Image and PDF detail defaults (gpt-5.6; gpt-5.6-update-2)

Image inputs at `original` or `auto` detail retain their original dimensions, including when detail is omitted. PDF page-image detail is configurable through the Responses `input_file` block, where omitted or `auto` detail can use high page-image detail.

To control page-image detail for a PDF flow on Chat Completions, move the request to Responses and set `input_file.detail` on the file block.

### Transparent image backgrounds (api-changelog; changelog-2026-08)

The August 20 preview supports transparent output on Images generations and edits and in the Responses image generation tool. Set `"background": "transparent"` and select PNG or WebP output.

For the transparency preview, select `gpt-image-2` or pin the `gpt-image-2-2026-04-21` snapshot.

### Image generation through Batch (api-changelog)

Batch supports the image models in the February 10 release and the April 21 image model.

### Video character references and extensions (api-changelog)

Use `/v1/videos/characters` for reusable character references and `/v1/videos/extensions` to extend videos. Generations can run up to 20 seconds, the Pro variant supports 1080p, and Batch accepts `POST /v1/videos`.

### Video edits (api-changelog)

Use `POST /v1/videos/edits` to edit existing videos. Deprecation of `POST /v1/videos/{video_id}/remix` was announced for six months after March 12, 2026.

### Expanded file inputs (api-changelog)

Responses and Chat Completions accept additional document, presentation, spreadsheet, code, and text formats as file inputs.

### JSON image edits (api-changelog)

For supported image models, send `application/json` to `/v1/images/edits` with an `images` array and, optionally, a `mask`. Reference each input with a `file_id` or `image_url`, as in this request fragment.

```json
{"images":[{"file_id":"file_123"}],"mask":{"file_id":"file_456"}}
```

### Image model IDs and quality settings (changelog-2026-09)

Select `gpt-image-2.5-sunburst` or `gpt-image-2.5-flare` for generation or editing through the Images API or the Responses image generation tool. Both use `gpt-image-2` token rates and accept `quality` values of `xhigh` and `max`, as in this Images request body.

```json
{"model":"gpt-image-2.5-flare","prompt":"A red ceramic cup on a white table","quality":"xhigh"}
```

### Image output formats and markup-guided editing (changelog-2026-11)

Select `gpt-image-2.6-sunburst` or `gpt-image-2.6-flare` on `/v1/images/generations` or `/v1/images/edits` for adjustable complexity, SVG output, or animated GIF output. Markup-guided editing is available on supported 2.5 and 2.6 image models.
