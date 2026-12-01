# Platforms, Discovery, and Limits

## Discover model capabilities and request limits

### Model metadata and capability fields

Attribution: `platform-release-notes`; `2026-10-anthropic-api-release-notes`.

Read `max_input_tokens`, `max_tokens`, and `capabilities` from `GET /v1/models` or `GET /v1/models/{model_id}` to choose request limits and features dynamically.

Use `line` from `GET /v1/models` or `GET /v1/models/{model_id}` to group models by family, such as `opus`, and handle `null` for models without a line. Check `capabilities.thinking.types.disabled` and `capabilities.thinking.types.between_tools` before setting the corresponding `thinking.type` values.

Read `capabilities.server_tools` for web search and code execution availability, including `capabilities.server_tools.code_execution` for the code execution tool. Use `capabilities.code_execution` to check whether executed code can call the request's other tools.

### Long context: launch behavior and current limits

Attribution: `4.6`; `platform-release-notes`; `release-lifecycle`.

The 1M-token context window for `claude-opus-4-6` was available at launch only on the direct API. Prompts over 200k tokens cost $10 per million input tokens and $37.50 per million output tokens.

Current cutover behavior: both 4.6 targets accept more than 200K input tokens at standard pricing without a beta header, and the 1M window allows up to 600 images or PDF pages per request under standard account quotas. The mid-tier 4 and 4.5 targets reject requests over 200K even with the retired `context-1m-2025-08-07` header.

Requests using the 1M-token context window draw from the standard account rate limits following the retirement of the dedicated long-context limits.

### Extended batch output

Attribution: `platform-release-notes`.

Set `max_tokens` up to 300,000 on Message Batches requests with either 4.6 target and send `anthropic-beta: output-300k-2026-03-24`.

### Larger Messages and token-counting requests

Attribution: `2026-10-anthropic-api-release-notes`.

The direct API now accepts up to 128 MB per request for Messages and Token Counting, up from 32 MB.

## Reasoning effort and task budgets

### Extra-high effort

Attribution: `4.7`.

The effort parameter accepts `xhigh`, between `high` and `max`, for finer control over reasoning and latency.

### Task budgets (public beta)

Attribution: `4.7`; `5`; `release-lifecycle`; `claude-5-migration`.

Use task budgets to give the API a token-spend target and let it prioritize work across a longer run.

To use task budgets with `claude-opus-4-7`, `claude-fable-5`, or `claude-mythos-5`, send `anthropic-beta: task-budgets-2026-03-13`.

Set `output_config.task_budget` to an object with `type: "tokens"` and a `total` of at least 20,000. The advisory total covers thinking, tool calls, tool results, and final output across the task.

```json
{"output_config": {"task_budget": {"type": "tokens", "total": 128000}}}
```

## Hosted APIs and billing

### IAM-authenticated hosted platform API

Attribution: `platform-release-notes`.

The hosted platform supports Files, Batches, Skills, and Managed Agents alongside Messages under IAM authentication and AWS billing. Grant `ListComplianceActivities` for `GET /v1/compliance/activities` and `GetEnvironment` for `GET /v1/environments/{id}/work`, and use the `AnthropicSelfHostedEnvironmentAccess` managed policy for self-hosted workers.

### Bedrock Messages endpoint

Attribution: `platform-release-notes`.

Use `/anthropic/v1/messages` on Bedrock with the direct Messages request shape. The endpoint is open to Bedrock customers and offers both global and regional endpoints.

### First-party-managed API access on GCP

Attribution: `2026-10-anthropic-api-release-notes`.

Call the first-party-operated API through your GCP project. Cloud IAM controls access and Marketplace handles billing.

### US-only inference

Attribution: `4.6`.

Pinning inference to the United States adds a 1.1× multiplier to token prices.

### Priority Tier

Attribution: `claude-5-migration`.

When moving Priority Tier traffic from `claude-opus-4-8`, choose `claude-fable-5` to keep that tier. Plan for standard capacity on `claude-opus-5` and `claude-mythos-5`.

### Linked billing per request

Attribution: `2026-11-anthropic-api-release-notes`.

After a customer links an organization that pays directly for API usage, send `anthropic-beta: user-profiles-billing-2026-10-01` and set `billing_policy` on each `/v1/messages` or `/v1/chat/completions` request to select the payer. [Linked billing](https://platform.claude.com/docs/en/manage-claude/oauth-apps/linked-billing)

### Zero data retention with customer-owned storage

Attribution: `2026-11-anthropic-api-release-notes`.

Eligible organizations can use the Enterprise Frontier Safeguards beta for zero data retention on the direct platform, its IAM-authenticated AWS offering, and its first-party-managed Google Cloud offering. The service sends encrypted copies of prompts and responses as Sealed Safety Data to a bucket in your cloud account, so the workspace must use customer-owned storage. [Setup guide](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-console)

## Rate limits, spend caps, and retries

### Tier configuration and initial limits

Attribution: `platform-release-notes`; `rate-limits`.

The Rate Limits API exposes organization and workspace limits. The June tier consolidation uses Start, Build, and Scale, with matching rate limits across model families at each tier.

New organizations and those with limited usage history can start below the published rate limits for their tier. Those limits increase automatically as the organization builds usage history.

### Monthly spend caps and enforced-cap errors

Attribution: `rate-limits`; `rate-limits-update-2`.

Start, Build, and Scale cap calendar-month spend at $500, $1,000, and $200,000 respectively. Reaching the cap pauses API usage until the next month or until the cap is raised, while the Custom tier has individually arranged limits and uncapped monthly spend.

Hitting the monthly tier cap returns HTTP 429 `rate_limit_error` without `retry-after`. On the Messages API, check for `enforced_spend_limit_reached` in `error.details.error_code` and suspend retries until 00:00 UTC on the first day of the next month or until access is restored.

### Hosted platform tier placement

Attribution: `rate-limits`.

Organizations on the IAM-authenticated hosted platform start on the Start tier and stay there as usage grows. Contact your account representative to request higher limits.

### Workspace caps and user-configured spend errors

Attribution: `rate-limits`; `rate-limits-update-2`.

Configure spend and per-limiter rate caps for individual workspaces. The Default Workspace and any unset caps use the organization's limits, and traffic across all workspaces still draws from the organization's shared quota.

A user-configured spend limit returns HTTP 400 `invalid_request_error` with a message that states when access resumes and starts with `You have reached your specified API usage limits` for an organization or `You have reached your specified workspace API usage limits` for a workspace. Requests from the coding CLI that exceed its dedicated workspace's spend limit can instead return HTTP 429 with `retry-after`.

### Input and output token accounting

Attribution: `rate-limits`.

For most targets, the input rate limiter estimates usage at request start and adjusts it during the request to match `input_tokens + cache_creation_input_tokens`. The output limiter counts tokens as they are generated, independent of the requested `max_tokens`.

### Shared Messages quota pools

Attribution: `rate-limits`; `rate-limits-update-2`.

The highest-priced 4.x family shares one pool across 4.5, 4.6, 4.7, and 4.8, and the mid-tier 4.x family shares one across 4.5 and 4.6, with a separate pool for each family's 5 release. Both `inference_geo: "us"` and `inference_geo: "global"` draw from the selected target's same pool.

Each of `claude-fable-5-1` and `claude-mythos-5-1` shares a Messages rate-limit pool with its corresponding 5 predecessor. The two pairs have independent pools.

### Message Batches quotas

Attribution: `rate-limits`.

Message Batches has an RPM limit covering all batch endpoints and a processing queue limit shared across models. Each individual request inside a batch counts against the queue limit until it is successfully processed.

### Managed Agents endpoint quotas

Attribution: `rate-limits`.

Managed Agents has its own organization-wide limits of 300 RPM for creates such as agents, sessions, and environments, and 1,200 RPM for reads including retrieve, list, and stream operations.

### Fast-mode quotas

Attribution: `rate-limits`.

Before the November 30, 2026 removal of fast mode on 4.8, fast mode on 4.8 and its direct 5 successor used dedicated quota. Fast mode on `claude-opus-5` uses dedicated quota. Inspect `anthropic-fast-*` for quota status and honor `retry-after` on HTTP 429.

### Files API quota

Attribution: `rate-limits-update-2`.

Uploads, lists, metadata retrievals, downloads, and deletions all draw from one organization-wide Files API rate limit. Messages traffic draws from its own rate limits.

### Rate-limit response headers

Attribution: `rate-limits`.

`anthropic-ratelimit-tokens-*` reports the tightest applicable token constraint, such as a binding workspace cap, and uses combined input and output tokens when workspace limits do not apply. The `anthropic-ratelimit-{input,output}-tokens-*` headers give separate input and output limits, and `anthropic-priority-{input,output}-tokens-*` gives Priority Tier limits, with remaining token counts rounded to the nearest thousand and RFC 3339 reset times indicating full replenishment.

## SDK and API migrations

### Python SDK v1 transport and client migration

Attribution: `platform-release-notes`.

Python SDK v1 requires Python 3.10 or later and uses `httpx2` for custom HTTP clients, timeouts, and transports. Call `httpx2.alias_httpx()` at startup if tracing or mocking libraries patch `httpx`.

Move legacy Text Completions calls to Messages and remove `compaction_control` from Python tool runner calls. For async `.with_raw_response` results use `await response.parse()`, and configure an AWS region explicitly for the Bedrock client, which now errors when none is configured.

### API version and SDK defaults

Attribution: `2026-10-anthropic-api-release-notes`.

Python 2.0.0, TypeScript 1.0.0, C# 13.0.0, Go 2.0.0, Java 3.0.0, PHP 1.0.0, Ruby 2.0.0, and `ant` 2.0.0 send API version `2026-10-21` by default. These releases use Apache 2.0 and have breaking changes independent of the API version. [Migration guide](https://platform.claude.com/docs/en/api/migration-2026-10-21#sdk-changes)

### SDK errors by API error code

Attribution: `2026-11-anthropic-api-release-notes`.

Upgrade the SDK to handle errors by the API's error code without parsing the response body. API errors expose their code, message, and details, and each code has its own exception class or, in Go, a constant. [Handle errors](https://platform.claude.com/docs/en/api/handle-errors)

### Swift Foundation Models integration

Attribution: `platform-release-notes`.

Install the beta Swift package to use the server-side model via `LanguageModelSession` on iOS 27, macOS 27, visionOS 27, and watchOS 27 betas.

## Observability and generated-content provenance

### Resolved workspace response header

Attribution: `2026-08-01-2026-08-19`.

Read `anthropic-workspace-id` to identify the workspace that the API key or access token resolved to. The value is a `wrkspc_`-prefixed ID, including when the request uses the organization's Default Workspace.

### Thinking-token usage

Attribution: `platform-release-notes`.

Read `usage.output_tokens_details.thinking_tokens` for the thinking portion of billed output tokens. In streaming responses the breakdown appears only on the final `message_delta`.

### OpenTelemetry export

Attribution: `2026-10-anthropic-api-release-notes`.

In beta, add an OpenTelemetry destination in the console to receive API spans for Messages requests and Managed Agents sessions. Python, TypeScript, C#, Go, Java, PHP, and Ruby SDKs also emit spans.

### Watermarks and Content Credentials

Attribution: `5.1`; `2026-11-anthropic-api-release-notes`.

Text generated by `claude-fable-5-1` or `claude-mythos-5-1` carries a statistical watermark across serving platforms. Supported generated images, video, and audio carry signed C2PA Content Credentials when retrieved through the direct Files API.

On supported platforms, generated text carries a watermark on Mythos 5, Opus 4.7 and 4.6, Sonnet 4.6, and the Opus, Sonnet, and Haiku 4.5 releases. On Sonnet 4.6, Opus 4.6, and the three 4.5 releases, non-default `temperature`, `top_p`, or `top_k` can result in text without the watermark. [Supported platforms](https://support.claude.com/en/articles/16266773-how-claude-marks-ai-generated-content)

## CLI integrations and prompt tooling

### IDE and pull-request integrations (beta)

Attribution: `4`.

Run `claude` in the integrated terminal in VS Code or a JetBrains IDE to install the beta extension. You can review proposed edits inline in your files.

Run `/install-github-app` inside the coding CLI to install the beta integration. Tag the coding assistant on a pull request to address review feedback, fix CI errors, or make code changes.

### Playground and experimental prompt endpoint cutovers

Attribution: `platform-release-notes`.

Playground supports every Messages API parameter and displays the full SDK request and API response. The legacy Workbench closed August 17, 2026, and Playground omits its saved prompts, variables, and evals.

Remove calls to `/v1/experimental/generate_prompt`, `/v1/experimental/improve_prompt`, and `/v1/experimental/templatize_prompt`. These endpoints return errors following their August 17, 2026 retirement.
