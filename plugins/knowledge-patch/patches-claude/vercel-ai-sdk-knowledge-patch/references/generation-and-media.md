# Generation, Structured Output, and Media

## Reasoning controls

### Provider-agnostic reasoning (2026-07)

Set `reasoning: 'high'` on `generateText` or `streamText` to request higher reasoning effort through the provider's native settings. Provider options remain available for model-specific controls.

### Portable maximum reasoning effort (2026-10-ai-release-notes)

Pass `reasoning: 'max'` to request the highest portable reasoning level. Providers may use a native effort or budget or coerce the value with a compatibility warning, and exhaustive `ReasoningLevel` maps and switches must now handle `max`.

### Custom reasoning delimiters (2026-10-ai-release-notes)

`extractReasoningMiddleware` accepts custom delimiters for models that mark reasoning with a different syntax.

## Structured output schemas and results

### Structured-output schemas (2026-07)

Array output mode now preserves schema transforms, coercions, defaults, and pipes. Structured outputs and tool calls can use malformed JSON extraction and repair, with stricter JSON Schema post-processing for Zod and Standard Schema inputs.

### Array output schema references (2026-08)

Array output wrapping preserves root-level JSON Schema definitions so item references to those definitions still resolve.

### Structured array size limits (2026-09)

In `ai@7.0.93`, pass `minItems` and `maxItems` to `Output.array` to bound the size of a structured array. Use the resulting specification as `output` in `generateText` or `streamText`.

```ts
import { Output } from 'ai';
import { z } from 'zod';

const output = Output.array({ element: z.string(), minItems: 2, maxItems: 4 });
```

### Structured output with union-typed schemas (2026-11-ai-release-notes)

`Output.object` and `Output.array` infer the union of output types when passed a value whose type is a union of schemas, such as one selected from a schema map.

### Streaming structured output after tools (2026-09-ai-release-notes)

`streamText` emits structured output from the final tool-loop step. Partial JSON output can include `null` and the empty string.

### Structured output across response messages (2026-10-ai-release-notes)

Non-streaming Responses calls can parse the last `final_answer` for structured output while preserving earlier generated content and annotations.

### Structured-output failure details (4.1.0)

When `generateObject` fails to produce a valid object, `NoObjectGeneratedError` exposes the raw output in `text`, response metadata in `response`, token counts in `usage`, and the underlying failure in `cause`.

### Structured outputs with tools (4.1.0)

Pass `experimental_output` and `tools` together to `generateText` or `streamText`, and set `maxSteps` above 1 so the model can use tool results in its answer. The 4.1 implementation is limited to a single provider and uses a compatible model configured with `structuredOutputs: true`.

```js
import { generateText, Output } from 'ai';

const result = await generateText({
  model,
  prompt,
  tools,
  maxSteps: 5,
  experimental_output: Output.object({ schema }),
});
```

## Decision questions and extraction

### Decision calls and reasoning settings (2026-10-ai-release-notes)

Use `experimental_decide` in place of `experimental_evaluate`. Pass `maxOutputTokens` and `reasoning` to control language-model-backed decisions, which default to disabled reasoning when omitted, while native decision providers warn about unsupported settings.

### Decision refusals and image bounds (2026-10-ai-release-notes)

Account for refusal answers when consuming decision results. The `box` question type for image bounds is provider-specific.

### Multipart decision state (2026-10-ai-release-notes)

Use ordered text, file, and JSON parts to pass mixed state to `experimental_decide`, checking that the decision provider accepts file parts before sending images. A top-level array now represents parts, so wrap a JSON array in an object such as `state: { rows: ['north', 'south'] }` or in a JSON part.

### Typed evaluation questions (2026-09-ai-release-notes)

`experimental_evaluate` asks Choice, Score, and Boolean questions against shared state, returning typed answers with optional Choice or Score distributions and required Boolean probabilities. It supports cancellation, retries, and telemetry, and reports unsupported question types through `Experimental_EvaluationUnsupportedQuestionTypeError`.

### Evaluation model resolution (2026-09-ai-release-notes)

Register aliases through `customProvider({ evaluationModels: { judge: evaluationModel } })` and resolve registry entries with `registry.evaluationModel(id)`. As of `ai@7.0.105`, string IDs passed to `experimental_evaluate` and string aliases in a custom provider can resolve through the gateway when there is no configured default provider.

### Experimental extraction (2026-11-ai-release-notes)

Use `experimental_extract` with an extraction model or a string model ID resolved through a compatible provider. Extraction models can be registered through provider registries and custom providers, and calls support runtime context, lifecycle callbacks, and telemetry.

## Batch generation

### Batch APIs (2026-08)

Batch requests are supported starting in 7.0.55.

### Batch models, image requests, and job control (2026-09-ai-release-notes)

Batch requests can select models per request, and the batch API supports listing and cancelling jobs. As of `ai@7.0.98`, compatible batches accept image generation requests and reject unsupported request types.

### Structured batch results (2026-11-ai-release-notes)

Supply an `output` specification to `startBatch` and read the parsed structured output from `getBatchResults`.

## Files, uploads, URLs, and downloads

### Uploaded file references (2026-07)

Use the provider's file API with `uploadFile({ api: provider.files(), data, filename })`. In later calls to a compatible model, reuse the returned `providerReference` as the `data` of a message part such as `{ type: 'file', mediaType: 'application/pdf', data: providerReference }`.

### Streaming file uploads and file management (2026-09-ai-release-notes)

`FilesV4` supports upload data tagged with `type: 'stream'`, plus optional `getFileMetadata`, streaming `downloadFile`, and `deleteFile` operations. `uploadFile` forwards `abortSignal` and `headers` and exposes `byteSize`, `createdAt`, and `expiresAt` when returned by the provider.

### URL-backed generated files (2026-09-ai-release-notes)

URL-backed language-model files are downloaded into generated files with byte and base64 content, and UI streams expose them as data URLs. Cancellation propagates to batch file downloads.

### Opaque file URIs (2026-09-ai-release-notes)

Tagged file URLs preserve the original opaque URI string when passed to providers, and explicit MIME types must match provider URL support exactly.

### Shared download transport (2026-11-ai-release-notes)

Set `experimental_download: createDownload({ fetch })` on `generateText` or `streamText` to route prompt assets and generated file URLs through the same custom transport with cancellation. On Node.js, supply a guarded fetch to opt into DNS validation.

### Text data URLs on Node.js (2026-09)

On Node.js, `ai@7.0.93` decodes text `data:` URLs where the SDK accepts URL input.

### PDF inputs on Vertex AI (4.0.0)

Compatible models on Vertex AI accept PDFs in user messages. Put the PDF bytes in `data` on a `file` content part with `mimeType: 'application/pdf'`.

## Embeddings and reranking

### Embedding dimensions (2026-10-ai-release-notes)

Pass `dimensions` at the top level, for example `embedMany({ model, values, dimensions: 256 })` with a model that supports the requested size.

### Embedding response counts (2026-09)

`ai@7.0.93` rejects a provider response when the number of embeddings differs from the number of input values.

### Runtime context for embedding and reranking (2026-09-ai-release-notes)

Pass `runtimeContext` to `embed`, `embedMany`, or `rerank` to attribute the call to application context.

### Vertex AI text embeddings (4.0.0)

The Vertex AI provider supports text embeddings in addition to generation.

## Image generation

### Image inputs and retry behavior (2026-09-ai-release-notes)

Image models can advertise file and mask input capabilities, including asynchronous capability lookups and middleware overrides that return an unknown capability. Empty results of unclassified retryability are retried, and prompt blocks classified as terminal end the attempt sequence.

### Diagnostics for missing images (2026-09)

In `ai@7.0.93`, image generation preserves call diagnostics when a call produces no image.

## Video generation

### Video generation and reference inputs (2026-07)

Use `experimental_generateVideo({ model: videoModel, prompt, aspectRatio: '16:9' })` with a video model or a video model ID resolved by the default provider. With `ai@7.0.19` or `ai@6.0.222` and a compatible provider release, `inputReferences` also accepts videos for reference-to-video generation.

### Asynchronous video generation (2026-08)

Pass `poll` or `webhook` to `experimental_generateVideo` with a compatible async model, and supply a custom polling delay when running in a durable workflow. `VideoModelV4` implementations can provide `doStart`, `doStatus`, and `handleWebhookOption` as an alternative or addition to `doGenerate`.

Retries of an async start reuse the same `idempotency-key` header for the logical request, so providers that support deduplication can avoid duplicate jobs.

### Adaptive video aspect ratio (2026-08)

Pass `aspectRatio: 'adaptive'` to `experimental_generateVideo` when the selected model derives the output ratio from the input. Support depends on the model and task.

### Videos delivered to storage (2026-11-ai-release-notes)

Video generation returns `uploadedVideos` for outputs delivered directly to caller-managed storage. Read `video` only when `videos` contains an in-memory result.

## Speech, transcription, and translation

### Audio provider support (2026-08)

The audio provider added in 7.0.22 offers speech generation, batch transcription, and realtime transcription through separate models.

### Speech output formats and styling (2026-09-ai-release-notes)

Compatible speech models accept structured per-turn speaker and style controls for prebuilt voices. Speech generation preserves native WAV and can return explicit raw PCM, mu-law, or A-law with format metadata.

### Streaming speech (2026-10-ai-release-notes)

`experimental_streamSpeech` accepts a string or streamed text deltas and parts with optional `voice` and `providerOptions`, using a model that implements `Experimental_StreamingSpeechModelV4`. Choose one of `audioStream` and `fullStream` to consume, handle nonfatal provider errors with `onError`, and expect pending result promises such as `usage` and `providerMetadata` to reject on abort or cancellation.

### Streaming transcription (2026-08)

`experimental_streamTranscribe` accepts compatible string model IDs. Awaiting a result promise such as `result.text` consumes the stream internally, so read the single-consumer `fullStream` first when you need both live parts and the final transcript. Cancelling `fullStream` also cancels pending model setup.

```ts
for await (const part of result.fullStream) {
  handlePart(part);
}
const text = await result.text;
```

### Streaming speech translation (2026-08)

Use `experimental_streamTranslate` for live speech-to-speech translation with a model that implements `Experimental_SpeechTranslationModelV4`.

### Silence and audio format errors (2026-10-ai-release-notes)

Transcription of silent audio can succeed with an empty transcript. Catch `InvalidResponseDataError` when speech output has a media type whose audio format cannot be determined.

### Native URL transcription (2026-11-ai-release-notes)

Compatible transcription providers can fetch HTTP(S) audio directly, and a custom `download` function keeps fetching local. With a native URL input, `TranscriptionEndEvent.audio.byteLength` and `audio.mediaType` can be undefined.

### Transcription timestamp granularity (2026-11-ai-release-notes)

Set the shared `timestampGranularities` option to request timing data and read optional word timings separately from segments. Explicit provider timing settings take precedence.

## Long text continuation

### Long text continuation (4.0.0)

With `experimental_continueSteps` enabled, `generateText` and `streamText` can resume after a `length` finish reason within `maxSteps`, combining output and token usage across calls. `streamText` emits complete words in this mode, and either API may trim trailing tokens at step boundaries.

```js
import { streamText } from 'ai';

const result = streamText({
  model,
  prompt: 'Write a detailed field guide to urban birds.',
  maxSteps: 5,
  experimental_continueSteps: true,
});
```
