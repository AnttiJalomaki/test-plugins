# Service Tiers and Realtime

## Flex and background completion windows

### Flex support for `gpt-6-astra` (flex-processing)

Use `service_tier: "flex"` with `gpt-6-astra` on both `POST /v1/responses` and `POST /v1/chat/completions`.

### Discounted background completion windows (changelog-2026-11)

In the Responses public beta, `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6.1-terra`, and `gpt-6-luna` offer a two-hour window at 30% below Standard model token rates or an eight-hour window at 40% below Standard. Flex is winding down and is limited to models that already support it.

### Migration from Flex processing (latest-model-current)

When migrating requests that use `service_tier: "flex"` to either model, switch tiers. For discounted long-running requests, select a Responses background completion window with Standard processing.

## Fast mode and Ultrafast

### Ultrafast service tier preview (2026-08-04-2026-08-13)

Ultrafast is a new API service tier for `gpt-5.6-sol`, available in limited preview to selected customers.

### Fast mode for long-context requests (2026-08-04-2026-08-13)

Fast mode accepts prompts over 272K tokens on `gpt-5.6-sol`, `gpt-5.6-terra`, and `gpt-5.6-luna`.

### Priority requests move to Fast mode (api-changelog)

Fast mode replaces Priority Processing. Existing requests with `"service_tier": "priority"` automatically use Fast mode.

### Fast mode restrictions (latest-model)

For `gpt-6-astra`, use Standard processing with EU data residency. The Fast and Priority tiers are unavailable for that combination. Fast mode for `gpt-6-astra` carries no latency SLA.

### Project default and rollout (priority-processing)

In **Settings → Project → General**, set **Project Service Tier** to **Fast** to make it the default for requests that omit `service_tier`. The change rolls out gradually, so use the response's `service_tier` to see which tier processed each request.

### Effective tier and usage labels (priority-processing)

For the 5.6 generation and earlier, Fast mode processing appears as `priority` in Responses and Chat Completions response objects and in the usage dashboard, even when requests specify `"service_tier": "fast"`. Select Responses or Chat Completions in the dashboard and group by service tier to find this usage.

### Shared limits and ramp downgrades (priority-processing)

Fast mode shares the Standard rate limit for each model, and the ramp-rate limit aggregates traffic across projects and organizations. When traffic grows too quickly, some Fast requests can run at Standard speeds and rates and return `"service_tier": "default"`. Once traffic reaches 1 million input tokens per minute, aim for increases of at most 50% every 15 minutes, with the actual threshold varying by model and traffic conditions.

### Scale Tier spillover (priority-processing)

Fast mode is billed separately from purchased Scale Tier token-per-minute bundles, and Scale Tier spillover requires a separate Fast mode opt-in.

### Cached-input billing and cost reporting (priority-processing)

Eligible cached input retains the Standard processing discount in Fast mode, and Fast mode charges count toward the annual Enterprise spend commitment. Group dashboard costs by line item.

### Supported models and inputs (priority-processing)

On eligible models, Fast mode supports the same multimodal inputs as Standard, including images. Fine-tuned models and embeddings are ineligible.

### Data residency and retention eligibility (priority-processing)

Fast mode can be used with data residency, Zero Data Retention, and Business Associate Agreements subject to model availability and the applicable endpoint, tool, eligibility, and contractual requirements.

### Latency commitments for the 5.6 generation and earlier (priority-processing)

Fast mode receives the same service-level agreement treatment as Scale Tier for these releases. Eligible Enterprise agreements can provide credits when latency targets are missed.

### Ultrafast in Responses (changelog-2026-09)

Select Ultrafast on `POST /v1/responses` as shown below. Availability is subject to rate limits and limited to global processing and US data residency.

```json
{"model":"gpt-6-astra","input":"Explain how a solar eclipse occurs.","service_tier":"ultrafast"}
```

### Expanded Ultrafast availability in Responses (changelog-2026-10)

Responses now accepts `service_tier: "ultrafast"` with `gpt-6.1-sol` for all API users subject to rate limits. This combination supports global processing and US and EU data residency.

### Service tiers by data residency (latest-model-current)

`gpt-6.2-astra` and `gpt-6.2-sol` support US and EU data residency with Standard, Fast, and Batch processing. Use US data residency for Ultrafast.

## Errors and retries

### Traffic ramp-up and overload retries (api-changelog)

A rapid increase in traffic can produce HTTP `429` with code `slow_down`, while temporary model overload returns HTTP `503` with code `server_is_overloaded`. For either error, wait at least the interval specified by `Retry-After` when present and use exponential backoff when it is absent.

### Flex request timeouts (service-tiers)

The SDK request timeout defaults to 10 minutes, and the SDKs retry HTTP `408 Request Timeout` twice by default. For long-running Flex requests, increase the client or per-request `timeout`, using seconds in Python and milliseconds in JavaScript.

```python
response = client.with_options(timeout=900.0).responses.create(
    model=model,
    input="Summarize this report:\n" + report,
    service_tier="flex",
)
```

### Flex capacity errors (service-tiers)

A Flex request that returns HTTP `429 Resource Unavailable` is unbilled. Retry with Flex and exponential backoff if the workload can wait, or retry with `service_tier: "auto"` or omit the field to inherit the project default.

## Realtime connections and session configuration

### Realtime reasoning and streaming speech (api-changelog)

Realtime speech-to-speech sessions can use configurable reasoning. Streaming speech translation uses `/v1/realtime/translations`, and streaming speech-to-text uses `/v1/realtime/transcription_sessions`.

### Realtime SIP routing (api-changelog)

Realtime SIP has dedicated IP ranges. The public SIP hostname uses GeoIP to direct traffic to the closest region.

### Realtime DTMF reception (api-changelog)

Realtime sideband connections receive keypad presses as `input_audio_buffer.dtmf_event_received` events.

### Voice-agent reasoning effort (realtime)

Start production voice-agent sessions that support reasoning with low effort and tune it for the application's latency budget and task complexity.

```json
{"reasoning": {"effort": "low"}}
```

### Realtime safety identifier header (realtime)

Send a stable, privacy-preserving per-user value in the `OpenAI-Safety-Identifier` header. With ephemeral credentials, set it on the server-side client-secret creation request. For trusted-server WebSocket or unified WebRTC connections, set it on the connection request. Send it for each session, reusing your Responses `safety_identifier` value where applicable.

### GA client credentials and WebRTC setup (realtime)

Remove the `OpenAI-Beta: realtime=v1` header. Mint ephemeral credentials for browser or mobile clients with `POST /v1/realtime/client_secrets` and establish WebRTC sessions through `/v1/realtime/calls`.

### GA session fields and response events (realtime)

Set `session.type` and move output audio settings under `session.audio.output`. Update stream handlers to listen for `response.output_text.delta`, `response.output_audio.delta`, and `response.output_audio_transcript.delta`.

## Streaming translation and transcription

### Continuous translation lifecycle (realtime)

Use `gpt-realtime-translate` to stream input audio and receive translated audio and transcript deltas continuously. The incoming audio starts translation, so omit `response.create` and user-turn commits. Use WebRTC for browser media or WebSockets for server media pipelines.

### Live transcription model (realtime-api; realtime)

Select `gpt-realtime-whisper` for a Realtime transcription session that streams transcript deltas with configurable delay.

Choose a lower delay setting to receive partial transcripts earlier, or a higher delay setting when transcript quality matters more than latency.

## Live voice and delegation

### Full-duplex voice sessions (changelog-2026-09)

Use `gpt-live-1` on `/v1/live/sessions` to keep voice interaction running while a backend model or agent handles reasoning and tools, using Responses delegation for a Responses model or client delegation for your own backend. Voice costs $0.05 per minute, billed per second, with separate charges for backend model and tool usage.

### Custom voices from text (changelog-2026-10)

All API customers can create a custom voice from a text description through `/v1/audio/voices` and reuse it in `/v1/live/sessions`. Voice creation is free, and speech generation uses regular Live session billing.

### Additional Live voice options (changelog-2026-10)

Live sessions add Nuri, Juni, and Flitz for German, Brise and Sillage for French, Nira for Hindi, Harema and Shida for Japanese, and Noeul for Korean.

### Decisions during Live sessions (changelog-2026-10)

Use native delegation to let a Live session call Decisions directly, or have your app invoke Decisions as input or output transcript deltas arrive.

### November Live model ID (changelog-2026-11)

Set `model` to `gpt-live-1.1` in your existing `/v1/live/sessions` configuration and describe in the session prompt when to delegate to your backend.

### Standby for Live WebRTC sessions (changelog-2026-11)

Configure standby for WebRTC sessions using `gpt-live-1` or `gpt-live-1.1` to pause inference during inactivity and resume it when someone speaks.

### Outbound SIP calls from Live (changelog-2026-11)

All organizations can place outbound SIP calls with `gpt-live-1` on `/v1/live/sessions` by connecting to a phone number through their SIP provider.
