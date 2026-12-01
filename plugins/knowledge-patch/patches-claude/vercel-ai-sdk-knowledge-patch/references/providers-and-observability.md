# Providers, Telemetry, and Observability

## Telemetry setup and tracing channels

### Global telemetry and selective context recording (2026-07)

Register `new OpenTelemetry()` from `@ai-sdk/otel` at startup with `registerTelemetry` from `ai`. Move custom tracers into the integration constructor. Set `telemetry: { functionId: 'draft', includeRuntimeContext: { feature: true } }` on a call to record a selected context field.

### Node.js tracing channel (2026-07)

Subscribe to `tracingChannel(AI_SDK_TELEMETRY_TRACING_CHANNEL)` using `node:diagnostics_channel` and the constant exported by `ai` for structured generation, tool, embedding, and reranking events. Handlers such as `start` and `asyncEnd` receive a `TelemetryTracingChannelMessage`.

### Durable workflow tracing (2026-11-ai-release-notes)

Use the same `OpenTelemetryIdGenerator` instance for the tracer provider's `idGenerator` and `sampler` and for the integration's `durable` option in `new OpenTelemetry({ durable })`. This carries parent context and sampling across workflow steps and assembles the agent trace from recorded events using their original timestamps.

## Recorded content, metadata, and package versions

### Telemetry content recording (2026-11-ai-release-notes)

`recordInputs` and `recordOutputs` now govern nested content and raw span results sent to telemetry integrations and the `ai:telemetry` channel. Transcription word timings are treated as recorded output, and extraction telemetry omits provider options from text and file parts while retaining JSON state.

### Provider metadata (2026-08)

Language-model-call end callbacks and telemetry spans expose provider metadata. `streamText` also preserves metadata carried by empty text deltas.

### Speech and transcription telemetry (2026-09-ai-release-notes)

Speech generation and transcription support telemetry with provider usage propagation and experimental streaming lifecycle callbacks.

### Telemetry package version (2026-10-ai-release-notes)

Read `aiVersion` from telemetry events to identify the emitting package version when multiple versions share a telemetry collector.

## Lifecycle observers, warnings, and errors

### Typed agent model-call callbacks (2026-09)

`ToolLoopAgentSettings` in `ai@7.0.93` declares `onLanguageModelCallStart` and `onLanguageModelCallEnd`. Pass these callbacks in the `ToolLoopAgent` constructor to observe individual model calls with TypeScript checking.

### Constructor and per-call lifecycle callbacks

When the `ToolLoopAgent` constructor and a `generate()` or `stream()` call both supply a handler for the same lifecycle event, the constructor handler runs first and the per-call handler runs next.

### Step and agent error callbacks (2026-10-ai-release-notes)

Register `onStepError` with `generateText`, `streamText`, `ToolLoopAgent`, or a telemetry integration to observe step failures. `ToolLoopAgent` also accepts `onError` and `onAbort`.

### Experimental lifecycle callback errors

In AI SDK 6, `generateText` and `streamText` catch exceptions from `experimental_onStart`, `experimental_onStepStart`, `experimental_onToolCallStart`, and `experimental_onToolCallFinish`, so generation continues if an observer fails.

### Per-call warnings (2026-11-ai-release-notes)

Use `onWarning` to handle generation warnings for an individual call. Step warnings now include warnings from prompt conversion.

## Provider-specific results and typing

### Responses web-search results (2026-08-2)

Responses API tool results preserve `web_search` action data, including `query`, `sources`, and `open_page` where present, in `@ai-sdk/xai` versions `2.0.91`, `3.0.129`, and `4.0.48`.

### Provider metadata on failed tool calls (2026-09)

In `ai@7.0.93`, conversion preserves the provider metadata attached to failed tool calls.

### Provider typing (2026-08)

A provider without a reranking model can satisfy the `Provider` type.
