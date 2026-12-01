# Migration and Compatibility

## Runtime and upgrade commands

### v7 runtime and upgrade (2026-07)

v7 requires Node.js 22+ and ESM imports. Set `"type": "module"` or use `.mjs` for migrated entry points. Run `npx @ai-sdk/codemod v7` for mechanical changes and review message handling, context, and result shapes separately.

### Upgrade codemods (4.0.0)

Use the 4.0 codemods to update usages of removed deprecated APIs, then check the migration guide for manual steps. [Migration guide](https://sdk.vercel.ai/docs/migration-guides/migration-guide-4-0)

## Generation names, events, and result shapes

### Instructions and API renames (2026-07)

Replace the generation option `system` with `instructions`. System messages embedded in `prompt` or `messages` require `allowSystemInMessages: true`. The unprefixed exports are `customProvider` and `generateImage`, and the option names are `output`, `prepareStep`, and `telemetry`.

### Lifecycle callbacks and stream responses (2026-07)

Use `onEnd` in place of `onFinish` in core generation and read the complete event stream from `result.stream` in place of `result.fullStream`. Replace the deprecated result response methods with top-level `createUIMessageStreamResponse` and `createTextStreamResponse`. A provider stream that closes before its finish chunk is treated as an error.

### Full-run results and body retention (2026-07)

Top-level `content`, `toolCalls`, `toolResults`, `files`, `sources`, `warnings`, and `usage` now aggregate across steps. Use `(await result.finalStep).usage` for final-step usage in a streamed run. Retaining request and response bodies in generation results now requires opting in.

## Stable APIs and deprecated aliases

### Stable repair options (2026-08)

Use `repairToolCall` for text generation and `repairText` with `generateObject` and `streamObject`. The previous `experimental_repairToolCall` and `experimental_repairText` names still work as deprecated aliases.

### Speech, transcription, and file parts (2026-07)

Import `generateSpeech`, `transcribe`, `SpeechResult`, and `TranscriptionResult` without experimental prefixes. For media migration, use `file` parts with `mediaType` where supported. Tool outputs support a unified file shape for inline data, URLs, provider references, and text-backed content.

### Generated image type (2026-08)

Use `GeneratedFile` in place of the deprecated `Experimental_GeneratedImage` type.

### Stable stream and tool exports (2026-10-ai-release-notes)

Import `LanguageModelStreamPart` and `filterActiveTools` in place of the deprecated `Experimental_LanguageModelStreamPart` and `experimental_filterActiveTools`.

## Input validation and runtime compatibility

### Runtime input validation (2026-10-ai-release-notes)

Validate untrusted messages before passing them to `generateText`, `streamText`, `generateObject`, or `streamObject`, which now trust the caller's `ModelMessage` shape. Other inputs such as call settings and decision state rely on their declared types for shape checks, with value constraints such as integer ranges and finite decision JSON numbers still validated.

### Abort signals in runtimes with a non-constructor global (2026-09)

In `ai@7.0.93`, a caller can pass a signal for cancellation even when the runtime's global `AbortSignal` is not a constructor.

## Packaged SDK guidance

### Packaged agent skill (2026-11-ai-release-notes)

The `ai` package includes its SDK skill at `skills/ai-sdk` for pnpm agent skill discovery.
