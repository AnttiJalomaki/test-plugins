# Models, Migrations, and Lifecycle

## Migrate request parameters

### Adaptive thinking and effort

Attribution: `claude-5-migration`.

Omitting `thinking` enables adaptive thinking on `claude-opus-5` and `claude-sonnet-5`. Replace legacy `thinking: {"type":"enabled","budget_tokens":N}` requests, which return HTTP 400 on these targets and on `claude-opus-4-7`, `claude-opus-4-8`, `claude-fable-5`, and `claude-mythos-5`, with adaptive thinking and optionally `output_config.effort`, which defaults to `high` on `claude-opus-5`, `claude-sonnet-5`, `claude-fable-5`, and `claude-mythos-5`. Revisit `max_tokens` for routes that previously ran without thinking because thinking draws from the same limit as the response text.

### Disable thinking only on supported targets and efforts

Attribution: `claude-5-migration`.

`thinking: {"type":"disabled"}` works at any supported effort on `claude-sonnet-5` and at `high` or below on `claude-opus-5`, which returns HTTP 400 for `xhigh` or `max` on each request. The same setting returns HTTP 400 at every effort on `claude-fable-5` and `claude-mythos-5`.

```json
{"thinking": {"type": "disabled"}, "output_config": {"effort": "high"}}
```

With thinking disabled on `claude-opus-5`, visible text may include tool calls or internal XML tags. Use lower effort with adaptive thinking if your integration depends on structured tool calls.

### Thinking controls on Opus and Sonnet 5.5

Attribution: `2026-09-anthropic-api-release-notes`.

On `claude-opus-5-5`, omit `thinking` for always-on adaptive thinking and control its depth with `output_config.effort`. Both `"type": "disabled"` and `"type": "enabled"` return HTTP 400. On `claude-sonnet-5-5`, use `between_tools` at `high` effort or below to skip up-front thinking.

```json
{"thinking": {"type": "between_tools"}, "output_config": {"effort": "high"}}
```

### Sampling removal in requests and Python

Attribution: `claude-5-migration`; `model-deprecations`.

Omit `temperature`, `top_p`, and `top_k` when switching to `claude-opus-5`, `claude-sonnet-5`, `claude-fable-5`, and `claude-mythos-5`. Non-default values return HTTP 400, including on the earlier `claude-opus-4-7`, even if the SDK types accept the fields.

The Python SDK v1.0 and later raises `TypeError` if you pass `temperature`, `top_p`, or `top_k`. The API’s HTTP 400 response to non-default sampling values also applies to `claude-opus-4-8`, `claude-fable-5-1`, and `claude-mythos-preview`.

### Sampling defaults on older Messages targets

Attribution: `release-lifecycle`.

The Messages default for `top_p` changed from `0.999` to `0.99`. On targets that still accept sampling controls, use `0.999` explicitly to keep the previous behavior. With extended thinking, the supported `top_p` range is `0.95` to `1` on targets that accept the parameter.

### Assistant prefill

Attribution: `claude-5-migration`.

Assistant-message prefills return HTTP 400 starting with `claude-opus-4-6` and `claude-sonnet-4-6` and on `claude-opus-5`, `claude-sonnet-5`, `claude-fable-5`, and `claude-mythos-5`. Move formatting instructions to `system` or set `output_config.format` for structured output.

### Shared requests with a 4.5 target

Attribution: `claude-5-migration`.

If you keep a `claude-haiku-4-5` route, it accepts manual thinking with `budget_tokens` and rejects adaptive thinking. It accepts either `temperature` or `top_p` individually and returns HTTP 400 when both are set.

### Migration to `claude-haiku-5-5`

Attribution: `2026-10-anthropic-api-release-notes`.

Remove manual thinking budgets, `temperature`, `top_p`, `top_k`, and assistant prefill to avoid HTTP 400, and avoid replaying thinking blocks after editing `system`, `tools`, or earlier turns. Adaptive thinking is enabled by default, so handle leading thinking blocks, set `thinking.display` to `"summarized"` if you need their text, and allow for higher token counts from the new tokenizer.

### Retired beta headers

Attribution: `claude-5-migration`.

Use `client.messages.create` for adaptive thinking and effort, and drop `effort-2025-11-24` and `interleaved-thinking-2025-05-14` when moving to adaptive thinking. Remove `token-efficient-tools-2025-02-19` and `output-128k-2025-02-19` from requests to 4.x and 5.x targets.

## Thinking budgets, display, and replay

### Extended thinking token budget on 3.7

Attribution: `3.7`.

The API lets you set a token budget for extended thinking within the model’s output limit, which can reach 128K tokens. Thinking tokens share that limit with the answer and are billed as output tokens.

### Version 4 interleaved tools and thinking summaries

Attribution: `4`.

Both version 4 models support a beta that lets them alternate between reasoning and tool calls, including web search, during extended thinking.

Version 4 may return a summary for a lengthy chain of thought. If you need the raw chain of thought for prompt engineering, contact sales about Developer Mode.

### Adaptive thinking display and same-model replay

Attribution: `5`; `claude-5-migration`.

`claude-fable-5` and `claude-mythos-5` always use adaptive thinking. Adjust reasoning depth with the effort setting. Their `thinking.display` defaults to `"omitted"`, returning blocks with an empty `thinking` field. Set it to `"summarized"` for readable summaries, and pass returned thinking blocks back unchanged on later turns with the same model.

`claude-opus-4-6` defaults to summarized thinking, while `claude-opus-4-7` and later Opus targets and `claude-sonnet-5` default to `omitted`. Set the following to restore visible summaries:

```json
{
  "thinking": {"type": "adaptive", "display": "summarized"}
}
```

### Cross-model history replay and accepted exceptions

Attribution: `claude-5-migration`; `5.1`; `2026-11-anthropic-api-release-notes`.

For ordinary cross-model replay, strip `thinking` and `redacted_thinking` blocks from previous assistant turns. The following targets accept cross-model thinking as described below.

`claude-fable-5-1` can reuse thinking blocks from earlier targets, and the API drops blocks from `claude-fable-5-1` when replayed to an earlier target, including during fallback. Dropped blocks are excluded from `input_tokens` and billing, and sending `anthropic-beta: thinking-binding-controls-2026-08-01` reports the drops in the top-level `input_transformations` array.

`claude-fable-5-2` and `claude-mythos-5-2` accept thinking blocks from other models, including all three 5.5 releases, on the direct API and the Google-managed service on Google Cloud. Requests that switch from either 5.2 target to a model outside the pair still succeed, and the API drops the 5.2 thinking blocks.

### Fable 5.1 prefix binding, mismatch handling, and safe edits

Attribution: `5.1`; `2026-09-anthropic-api-release-notes`.

On `claude-fable-5-1`, editing, reordering, or removing earlier messages, changing top-level `system` or `tools`, or changing the bytes served by an earlier attachment URL invalidates later thinking blocks. The prefix check applies only to that 5.1 target and is enforced by default for accounts created on or after August 31, 2026, with older accounts acting on mismatches only when `thinking.block_binding.prefix_mismatch_behavior` is set.

When the check is enforced, replaying an invalidated block returns HTTP 400 with `The block is bound to a different conversation`. To continue with the block dropped, send `anthropic-beta: thinking-binding-controls-2026-08-01` and set the following request option, then check `input_transformations` for `reason: "prefix_binding_mismatch"`.

```json
{"thinking": {"type": "adaptive", "block_binding": {"prefix_mismatch_behavior": "drop_block"}}}
```

Append mid-conversation system messages or tool changes, use server-side compaction or context editing, and keep the bytes behind attachment URLs identical when renewing links. Moving `cache_control` markers, changing effort, or removing a leading run of thinking blocks oldest-first also preserves subsequent blocks, while removing a thinking block from the middle invalidates every later block.

With `anthropic-beta: thinking-binding-controls-2026-08-01`, log `thinking_mismatch_allowed` entries in `input_transformations` to find history edits before turning on prefix enforcement. Each entry identifies a block that failed the check and still reached the model intact, as can happen on `claude-fable-5-1` for accounts created before August 31, 2026, with `prefix_mismatch_behavior` unset.

### Sonnet 5.5 thinking-block replay

Attribution: `2026-09-anthropic-api-release-notes`.

Thinking blocks produced by `claude-sonnet-5-5` bind to their model and conversation and can be replayed within the originating account or a linked account. When an unrelated account replays one of these blocks, the API drops it before inference and the request succeeds.

### 5.2 thinking prefix enforcement

Attribution: `2026-11-anthropic-api-release-notes`.

`claude-fable-5-2` and `claude-mythos-5-2` return HTTP 400 for every account if you replay one of their thinking blocks after editing its preceding system prompt, tools, or messages. Their thinking blocks can be replayed within the originating account or a linked account.

### Per-message effort (beta)

Attribution: `5.1`.

`claude-fable-5-1`, `claude-mythos-5-1`, and `claude-opus-5` accept effort-only system messages with `anthropic-beta: mid-conversation-output-config-2026-07-01`. Insert the message before the user turn where the new effort should take effect to preserve the cached prefix.

```json
{"role": "system", "content": [], "output_config": {"effort": "low"}}
```

### Turn-scoped system messages (beta)

Attribution: `5.1`.

With `anthropic-beta: mid-conversation-system-clear-at-2026-08-21`, set `clear_at: "next_user_message"` on a mid-conversation system message so it stops rendering and counting toward input tokens once a later user message exists. Keep replaying the expired message verbatim to preserve cache matches and subsequent thinking blocks.

```json
{"role": "system", "clear_at": "next_user_message", "content": "Check for new results before calling another tool."}
```

### Progress updates between tool calls (beta)

Attribution: `5.1`.

With `anthropic-beta: thinking-display-updates-2026-08-18`, set `thinking.display` to `"updates"` to get user-facing status text in `thinking` blocks immediately before tool calls. In this mode, render non-empty thinking text as progress updates while reasoning stays hidden.

```json
{"thinking": {"type": "adaptive", "display": "updates"}}
```

### Mid-conversation system instructions

Attribution: `claude-5-migration`; `platform-release-notes`.

On `claude-opus-5`, insert a `system` message immediately after a `user` message in `messages` to update instructions while preserving the cacheable prefix. Use the top-level `system` field for initial instructions and for `claude-sonnet-5`.

```json
{
  "messages": [
    {"role": "user", "content": "Summarize the report."},
    {"role": "system", "content": "Keep the summary under 100 words."}
  ]
}
```

`claude-fable-5`, `claude-mythos-5`, and `claude-opus-4-8` accept mid-conversation system messages without a beta header on the direct API, Bedrock, and Vertex AI. They also support the beta for mid-conversation tool changes.

## Context maintenance and stop reasons

### Automatic context compaction (beta)

Attribution: `4.6`.

The API can summarize and replace older conversation context as it approaches a configurable threshold. This lets long conversations continue within the context window.

### On-demand conversation compaction

Attribution: `2026-09-anthropic-api-release-notes`.

On the direct Messages API, send `anthropic-beta: compact-2026-09-04` and the top-level `compaction` parameter to obtain a signed `compaction` summary block. Replay it first in place of the compacted messages, followed by any recent turns kept verbatim, whose preserved thinking can stay valid. You can trigger compaction in the background.

### Context editing for thinking and tool results

Attribution: `release-lifecycle`; `5`.

Use the `clear_thinking_20251015` context-editing strategy to clear prior thinking blocks automatically.

To clear tool results through context editing with `claude-fable-5` or `claude-mythos-5`, send `anthropic-beta: context-management-2025-06-27`.

### Context-window stop reason

Attribution: `claude-5-migration`.

Starting with 4.5, handle `stop_reason: "model_context_window_exceeded"` when generation runs out of context space. Handle it separately from `stop_reason: "max_tokens"`, which signals exhaustion of the requested output limit.

### Server-side Messages threads

Attribution: `2026-11-anthropic-api-release-notes`.

Send `anthropic-beta: message-threads-2026-08-12` to keep conversation history on the server and send only new messages on later requests. Threads expire 5 minutes after the last request and are deleted within 1 hour of their last use on the direct API, the IAM-authenticated API on AWS, the first-party-managed API on Google Cloud, and Foundry. [Message threads](https://platform.claude.com/docs/en/build-with-claude/message-threads)

## Model IDs, access, limits, and prices

### Pinned dateless release IDs and serving behavior

Attribution: `claude-4.6-model-ids`.

Starting with 4.6, the canonical dateless ID pins a release’s weights and model configuration. An updated snapshot gets a new ID with its own deprecation and retirement schedule.

Set `model` to `claude-sonnet-4-6` to pin that release. A major release ID omits the minor segment, as in `claude-sonnet-5`.

Updates to request routing, safety classifiers, or sampling can cause small differences in responses for the same pinned ID.

### Snapshot aliases before 4.6

Attribution: `model-ids-and-versioning`.

Before retirement, a short direct-API ID such as `claude-sonnet-4-5` resolved to the most recent dated snapshot for that minor version, and `claude-sonnet-4-5-20250929` pinned that snapshot. The direct API now rejects the `claude-sonnet-4-5` alias; see the retirement guidance below.

### Hosted model ID formats

Attribution: `claude-4.6-model-ids`.

Use `anthropic.claude-sonnet-4-6` without a version suffix, and follow that format for later releases. The final ID with the `-v1` suffix is `anthropic.claude-opus-4-6-v1`.

From 4.6 onward, the hosted API that used `@YYYYMMDD` for older snapshots uses the same IDs as the direct API.

### Opus 4.7 availability and pricing

Attribution: `4.7`.

The direct API serves `claude-opus-4-7` at $5 per million input tokens and $25 per million output tokens. The release is also available on Bedrock, Vertex AI, and Foundry.

### Fable 5 and Mythos 5 access, limits, pricing, and retention

Attribution: `5`.

Set `model` to `claude-fable-5` on the direct API. This release is also available on Bedrock, the hosted platform API, Vertex AI, and Foundry. The request ID `claude-mythos-5` requires approval through Project Glasswing.

Both targets default to a 1M-token context window and allow up to 128K output tokens per request. Prices are $10 per million input tokens and $50 per million output tokens.

Both targets require 30-day data retention, so integrations that require zero data retention need a different target.

### Retention configuration errors

Attribution: `claude-5-migration`.

A direct `claude-fable-5` request from an organization with an ineligible retention configuration returns HTTP 400 `invalid_request_error`. You can configure retention per workspace.

### Opus 5 and Sonnet 5 context and output limits

Attribution: `claude-5-migration`.

`claude-opus-5` defaults to a 1M-token context window at standard pricing and requires no context-window beta header. `claude-sonnet-5` also defaults to 1M context and supports up to 128K output tokens.

### Sonnet 5 standard pricing

Attribution: `claude-5-migration`; `2026-08-01-2026-08-19`.

The launch rates of $2 per million input tokens and $10 per million output tokens are now the standard rates for `claude-sonnet-5` and continue past September 1, 2026.

### Opus 4.8 limits and effort default

Attribution: `platform-release-notes`.

4.8 defaults to `high` effort and supports a 1M-token context and up to 128K output tokens, with long context enabled by default on the direct API, Bedrock, Vertex AI, and Foundry.

### Fable 5.1 and Mythos 5.1 access and retention

Attribution: `5.1`.

Use `claude-fable-5-1` on the direct API, the hosted platform API, and Vertex AI, or `anthropic.claude-fable-5-1` on Bedrock. This release is also available through Foundry, and `claude-mythos-5-1` requires Project Glasswing approval.

Both 5.1 targets use 30-day data retention. Zero data retention requires explicit authorization.

### Opus 5.5 and Sonnet 5.5 request targets

Attribution: `2026-09-anthropic-api-release-notes`.

The direct API IDs are `claude-opus-5-5` and `claude-sonnet-5-5`, with both targets also available on Bedrock, the hosted platform API on AWS, Google-managed Cloud, and Foundry. `claude-opus-5-5` defaults to a 1M-token context, supports up to 128K output tokens, and costs $4 per million input tokens and $20 per million output tokens. Its fast-mode research preview is available on the direct API.

### Haiku 5.5 request target

Attribution: `2026-10-anthropic-api-release-notes`.

Use `claude-haiku-5-5` on the direct API for a 1M-token context, up to 128K output tokens, and adaptive thinking with effort. The target is also available on Bedrock, the hosted platform API on AWS, the GCP-managed service, and Foundry.

### Fable 5.2 and Mythos 5.2 access, limits, prices, and retention

Attribution: `2026-11-anthropic-api-release-notes`.

Use `claude-fable-5-2` or, for verified organizations, `claude-mythos-5-2` for a 1M-token context, up to 128K output tokens, and always-on adaptive thinking at $8 per million input tokens and $40 per million output tokens. Fable 5.2 is available on the direct API, Bedrock Runtime, the IAM-authenticated API on AWS, both managed Google Cloud offerings, and Foundry.

Both 5.2 targets require 30-day data retention by default. Zero data retention requires explicit authorization.

## Tokenizer migration and images

### Token counts when migrating models

Attribution: `4.7`; `claude-5-migration`.

When migrating from 4.6 to `claude-opus-4-7`, the updated tokenizer can count the same input at 1.0–1.35× as many tokens, depending on the content. Higher effort can also consume more output tokens, particularly on later turns of agentic runs.

Replacing `claude-mythos-preview` with `claude-mythos-5` or `claude-fable-5` keeps token counts roughly unchanged because all three share the tokenizer introduced with `claude-opus-4-7`, also used by `claude-opus-5`. Recount for `claude-sonnet-5`, where the same text can take about 30% more tokens than on `claude-sonnet-4-6`.

### Image resolution, token accounting, and coordinates

Attribution: `4.7`; `claude-5-migration`.

On `claude-opus-4-7`, images are automatically processed at up to 2,576 pixels on the long edge (about 3.75 megapixels). Downsample images before sending them if you want to reduce image token usage.

On `claude-opus-4-7` and its successors, a full-resolution image can consume up to 4,784 input tokens. Use the returned pointing and bounding-box coordinates directly as image pixels.

## Refusals and fallback

### Automatic request blocking

Attribution: `4.7`.

Requests classified as prohibited or high-risk cybersecurity use can be blocked automatically. Security professionals with legitimate use cases can apply to the Cyber Verification Program.

### Refusal status, categories, and diagnostics

Attribution: `5`; `claude-5-migration`; `platform-release-notes`; `release-lifecycle`.

A classifier refusal on `claude-fable-5` returns HTTP 200 with `stop_reason: "refusal"`. The response also identifies the classifier that declined the request.

Handle `stop_reason: "refusal"` on `claude-opus-5` and `claude-sonnet-5` as well. Read `stop_details.category`, which can be `null` and is available without a beta header starting with `claude-opus-4-7`.

Read `stop_details.explanation` for a human-readable explanation accompanying the category. `claude-fable-5` can also return `reasoning_extraction` as a category without a beta header.

The `stop_details.category` values `cyber` and `bio` identify the type of classifier refusal. The beta `"fallbacks": "default"` setting selects a recommended fallback based on the refusal category.

### Server-side and client-side fallback

Attribution: `5`; `claude-5-migration`; `platform-release-notes`.

On the direct API, the beta `fallbacks` parameter lets the server retry a refused request using `"default"` or models you specify. Pair `"fallbacks": "default"` with `anthropic-beta: server-side-fallback-2026-07-01` on direct Messages requests. The IAM-authenticated hosted platform API also supports the beta `fallbacks` parameter for Messages requests. Use client-side handling for Message Batches and hosted providers where the server-side parameter is unavailable. On any supported platform, the SDK middleware or your own client code can handle the retry.

### Permitted fallback targets

Attribution: `5.1`.

The server-side fallback targets for `claude-fable-5-1` are `claude-opus-4-8` and `claude-opus-5`.

### Refusal and fallback billing

Attribution: `5`; `claude-5-migration`; `2026-09-anthropic-api-release-notes`.

Across all platforms, refusals before any output are billed at the serving model's normal rates when `stop_details.category` is `"bio"`, `"frontier_llm"`, or `"reasoning_extraction"`. Other pre-output refusals are free, and mid-stream refusals are billed.

If a classifier stops a `claude-fable-5` stream after generation begins, discard the partial output and count both input and already-streamed output as billable.

When you retry on another model, fallback credit refunds the prompt-cache cost of switching models.

## Fast mode and retirement transitions

### Fast-mode retirement for 4.6

Attribution: `platform-release-notes`.

Requests with `speed: "fast"` on the former 4.6 fast-mode target now run and bill at standard speed. Check `usage.speed` for the effective speed.

### Fast-mode headers and migration

Attribution: `claude-5-migration`; `release-lifecycle`; `2026-10-anthropic-api-release-notes`.

At release, the `claude-opus-5` fast-mode research preview uses `"speed":"fast"` in the request with `anthropic-beta: fast-mode-2026-02-01`. `claude-opus-4-7` returns an error for that speed setting.

Fast mode for 4.7 ended on July 24, 2026. Use standard speed on 4.7.

`claude-opus-5-5` fast mode no longer requires access approval or the `fast-mode-2026-02-01` beta header, still accepts the header, and has default fast-mode limits in the Start, Build, and Scale tiers. It is also available on Azure-hosted Foundry and the first-party-managed GCP service.

Keep the beta header for `claude-opus-5` and for `claude-opus-4-8` until the latter loses fast-mode support on November 30, 2026. Requests to `claude-opus-4-8` with `speed: "fast"` return an error after removal, so move that traffic to `claude-opus-5-5`.

### Fable 5.2 fast mode

Attribution: `2026-11-anthropic-api-release-notes`.

Set `speed: "fast"` in direct Messages requests to `claude-fable-5-2` without a beta header. Fast mode costs $16 per million input tokens and $80 per million output tokens.

### Retirement schedules, notices, and usage audits

Attribution: `model-deprecations`.

The published dates apply to the direct API, its hosted AWS API, and Foundry. Check Bedrock and Vertex AI separately because those platforms set their own retirement schedules.

Customers with active deployments receive at least 60 days’ notice before a publicly released target retires.

In the console, open **Usage** and select **Export**. Use the CSV’s breakdown by API key and model to find deployments that still call a deprecated target.

### Earliest retirement dates for active request targets

Attribution: `model-deprecations`.

The status page lists these dates as lower bounds on retirement.

- 2027-02-05 for `claude-opus-4-6` and 2027-02-17 for `claude-sonnet-4-6`.
- 2027-04-16 for `claude-opus-4-7` and 2027-05-28 for `claude-opus-4-8`.
- 2027-06-09 for `claude-fable-5` and 2027-06-30 for `claude-sonnet-5`.
- 2027-07-24 for `claude-opus-5` and 2027-09-01 for `claude-fable-5-1`.

The status page still lists `claude-haiku-4-5-20251001` as active after its published lower bound passed in 2026. For Sonnet 4.5 and Opus 4.5, use the specific retirement notices below.

### Retired targets and recommended replacements

Attribution: `model-deprecations`; `2026-08-01-2026-08-19`.

Use the following replacements in `model` for other retired targets.

- `claude-opus-4-8` replaces `claude-opus-4-20250514` (retired 2026-06-15), `claude-3-opus-20240229` (2026-01-05), and `claude-2.0` and `claude-2.1` (2025-07-21).
- `claude-sonnet-4-6` replaces `claude-sonnet-4-20250514` (2026-06-15), `claude-3-7-sonnet-20250219` (2026-02-19), `claude-3-5-sonnet-20240620` and `claude-3-5-sonnet-20241022` (2025-10-28), and `claude-3-sonnet-20240229` (2025-07-21).
- `claude-haiku-4-5-20251001` replaces `claude-3-haiku-20240307` (2026-04-20) and `claude-3-5-haiku-20241022` (2026-02-19). It also replaces `claude-1.0`, `claude-1.1`, `claude-1.2`, `claude-1.3`, `claude-instant-1.0`, `claude-instant-1.1`, and `claude-instant-1.2` (2024-11-06).

The direct API retired `claude-opus-4-1-20250805` on August 5, 2026. Its retirement notice recommends `claude-opus-5`. Researchers can request continued access through the External Researcher Access Program.

### Sonnet 4.5 snapshot and alias retirement

Attribution: `2026-09-anthropic-api-release-notes`; `2026-11-anthropic-api-release-notes`.

The direct API deprecated `claude-sonnet-4-5-20250929` on September 30, 2026. On November 30 it retired the snapshot and the `claude-sonnet-4-5` alias. Migrate to `claude-sonnet-5-5`.

### Opus 4.5 retirement schedule

Attribution: `2026-11-anthropic-api-release-notes`.

The direct API deprecated `claude-opus-4-5-20251101` and its alias `claude-opus-4-5`, with retirement scheduled for January 22, 2027. Migrate to `claude-opus-5-5`.

### Preview model deprecation

Attribution: `release-lifecycle`.

The model lifecycle page lists `claude-mythos-preview` as deprecated.
