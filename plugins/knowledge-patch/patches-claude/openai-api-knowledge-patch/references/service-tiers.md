# Service Tiers

## Fast mode configuration, limits, and billing

### Priority requests move to Fast mode

Source batches: `api-changelog`.

Fast mode replaces Priority Processing. Existing requests with `"service_tier": "priority"` automatically use Fast mode.

### Project default and rollout

Source batches: `priority-processing`.

In **Settings → Project → General**, set **Project Service Tier** to **Fast** to make it the default for requests that omit `service_tier`. The change rolls out gradually, so use the response's `service_tier` to see which tier processed each request.

### Effective tier and usage labels

Source batches: `priority-processing`.

For the 5.6 generation and earlier, Fast mode processing appears as `priority` in Responses and Chat Completions response objects and in the usage dashboard, even when requests specify `"service_tier": "fast"`. Select Responses or Chat Completions in the dashboard and group by service tier to find this usage.

### Shared limits and ramp downgrades

Source batches: `priority-processing`.

Fast mode shares the Standard rate limit for each model, and the ramp-rate limit aggregates traffic across projects and organizations. When traffic grows too quickly, some Fast requests can run at Standard speeds and rates and return `"service_tier": "default"`. Once traffic reaches 1 million input tokens per minute, aim for increases of at most 50% every 15 minutes, with the actual threshold varying by model and traffic conditions.

### Scale Tier spillover

Source batches: `priority-processing`.

Fast mode is billed separately from purchased Scale Tier token-per-minute bundles, and Scale Tier spillover requires a separate Fast mode opt-in.

### Cached-input billing and cost reporting

Source batches: `priority-processing`.

Eligible cached input retains the Standard processing discount in Fast mode, and Fast mode charges count toward the annual Enterprise spend commitment. Group dashboard costs by line item.

### Supported models and inputs

Source batches: `priority-processing`.

On eligible models, Fast mode supports the same multimodal inputs as Standard, including images. Fine-tuned models and embeddings are ineligible.

### Fast mode for long-context requests

Source batches: `2026-08-04-2026-08-13`.

Fast mode accepts prompts over 272K tokens on `gpt-5.6-sol`, `gpt-5.6-terra`, and `gpt-5.6-luna`.

### Latency commitments for the 5.6 generation and earlier

Source batches: `priority-processing`.

Fast mode receives the same service-level agreement treatment as Scale Tier for these releases. Eligible Enterprise agreements can provide credits when latency targets are missed.

### Fast restrictions in the latest-model migration

Source batches: `latest-model`.

For `gpt-6-astra` with EU data residency, use Standard processing. The Fast and Priority tiers are unavailable for that combination. Fast mode for `gpt-6-astra` carries no latency SLA.

## Residency and tier eligibility

### Data residency and retention eligibility

Source batches: `priority-processing`.

Fast mode can be used with data residency, Zero Data Retention, and Business Associate Agreements subject to model availability and the applicable endpoint, tool, eligibility, and contractual requirements.

### Current model residency

Source batches: `latest-model-current`.

`gpt-6.2-astra` and `gpt-6.2-sol` support US and EU data residency with Standard, Fast, and Batch processing. Use US data residency for Ultrafast.

### Allowed service tiers

Source batches: `changelog-2026-10`.

In Platform settings, choose which service tiers a project can use. Organization settings can restrict the tiers available across all projects.

## Flex and discounted background processing

### Flex support for `gpt-6-astra`

Source batches: `flex-processing`.

Use `service_tier: "flex"` with `gpt-6-astra` on both `POST /v1/responses` and `POST /v1/chat/completions`.

### Flex request timeouts

Source batches: `service-tiers`.

The SDK request timeout defaults to 10 minutes, and the SDKs retry HTTP `408 Request Timeout` twice by default. For long-running Flex requests, increase the client or per-request `timeout`, using seconds in Python and milliseconds in JavaScript.

```python
response = client.with_options(timeout=900.0).responses.create(
    model=model,
    input="Summarize this report:\n" + report,
    service_tier="flex",
)
```

### Flex capacity errors

Source batches: `service-tiers`.

A Flex request that returns HTTP `429 Resource Unavailable` is unbilled. Retry with Flex and exponential backoff if the workload can wait, or retry with `service_tier: "auto"` or omit the field to inherit the project default.

### Discounted background completion windows

Source batches: `changelog-2026-11`.

In the Responses public beta, `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6.1-terra`, and `gpt-6-luna` offer a two-hour window at 30% below Standard model token rates or an eight-hour window at 40% below Standard. Flex is winding down and is limited to models that already support it.

### Current model migration from Flex

Source batches: `latest-model-current`.

When migrating requests that use `service_tier: "flex"` to either model, switch tiers. For discounted long-running requests, select a Responses background completion window with Standard processing.

## Ultrafast selection and availability

### Ultrafast service tier preview

Source batches: `2026-08-04-2026-08-13`.

Ultrafast is a new API service tier for `gpt-5.6-sol`, available in limited preview to selected customers.

### Ultrafast in Responses

Source batches: `changelog-2026-09`.

Select Ultrafast on `POST /v1/responses` as shown below. Availability is subject to rate limits and limited to global processing and US data residency.

```json
{"model":"gpt-6-astra","input":"Explain how a solar eclipse occurs.","service_tier":"ultrafast"}
```

### Expanded Ultrafast availability in Responses

Source batches: `changelog-2026-10`.

Responses now accepts `service_tier: "ultrafast"` with `gpt-6.1-sol` for all API users subject to rate limits. This combination supports global processing and US and EU data residency.

## Traffic errors and retries

### Traffic ramp-up and overload retries

Source batches: `api-changelog`.

A rapid increase in traffic can produce HTTP `429` with code `slow_down`, while temporary model overload returns HTTP `503` with code `server_is_overloaded`. For either error, wait at least the interval specified by `Retry-After` when present and use exponential backoff when it is absent.

## Administration, Connectivity, and Safety

## Access, identity, and networking

### Federated workload identity and mTLS

Source batches: `api-changelog`.

Trusted workloads can exchange externally issued identity tokens for short-lived API access tokens. Mutual TLS and X.509 workload identity federation are generally available, with certificate and identity-provider configuration in the platform console governed by organization permissions.

### API key creation policies

Source batches: `changelog-2026-09`.

Organization and project administrators can restrict new API keys to service accounts, restrict them to user-owned project keys, or disable key creation. Organization restrictions take precedence over project settings and apply only at key creation.

### Project API key expiration

Source batches: `changelog-2026-09`.

Set an expiration date when creating a project API key. Administrators can configure a maximum lifetime in organization or project Platform settings, which requires new keys to expire within that limit.

### Project and organization IP allowlists

Source batches: `api-changelog`.

Create multiple IP allowlists and assign each one at project or organization scope in the platform security settings.

### IPv6 API connections

Source batches: `api-changelog`.

The public API hostname accepts IPv6 connections.

### Per-request processing region

Source batches: `api-changelog`.

Use a region-prefixed API domain with a key from a project whose geography is Global. The selected region's eligibility, data retention, endpoint, and model requirements still apply.

### Responses through Bedrock

Source batches: `api-changelog`.

Bedrock exposes a Responses-compatible endpoint. Model and feature availability vary by region.

## Administration, spend, and reporting

### Terraform administration

Source batches: `api-changelog`.

The Terraform provider manages projects, users, groups, roles, access assignments, service accounts, certificates, invitations, and project rate limits. Import existing resources to bring them under Terraform management.

### Admin API controls

Source batches: `api-changelog`.

The Admin APIs manage spend alerts, model allowlists, data retention settings, and hosted tool permissions, and expose granular billing line items. SDK support covers Node.js, Python, Go, Ruby, and Java.

### Hard monthly spend limits

Source batches: `api-changelog`.

Set a hard monthly cap at organization or project scope to make affected requests return HTTP `429` once tracked spend reaches the limit. Spend alerts can notify before traffic stops.

### API-key reporting

Source batches: `2026-08-04-2026-08-13`.

Filter and group data by API key in the Usage and Costs dashboards. The Usage API and Costs API also expose the API key dimension for programmatic reporting.

### API usage tiers

Source batches: `changelog-2026-10`.

The five API usage tiers are replaced by Build, Launch, and Grow. Organizations advance automatically when total credit purchases reach the applicable minimum.

### API Business Associate Agreement setup

Source batches: `changelog-2026-10`.

Admins of eligible organizations can accept the standard Business Associate Agreement and enable API HIPAA compliance support in **Organization settings → General**.

## Moderation and safety monitoring

### Moderation in generation requests and streamed output

Source batches: `api-changelog`, `responses-api`.

Send a `moderation` object in Responses or Chat Completions to get moderation results for both the input and the generated output in the same response.

When moderation scores are requested with a streamed generation, they arrive after the full output is available. A client that gates display on those scores must buffer the generated text.

### Safety Usage Dashboard

Source batches: `api-changelog`.

The Safety Usage Dashboard shows blocked Responses requests using the `safety_identifier` values sent on those requests.

### Asynchronous misalignment monitoring

Source batches: `api-changelog`.

Supported Responses requests may be checked asynchronously during agent work. Checks can trigger safety alerts or stop a conversation for review.

### Mid-stream safety checks

Source batches: `gpt-5.6`.

Synchronous safety checks during generation can block or refuse some cyber and biology requests or pause the stream for several seconds. Allow for these gaps when setting stream timeouts.

### Image moderation for review queues

Source batches: `changelog-2026-11`.

Approved organizations can use `omni-moderation-csam-latest` on `POST /v1/moderations` at no charge to prioritize images for human review. The classifier returns separate signals for potential child sexual abuse material and potential AI-generated child sexual abuse material.
