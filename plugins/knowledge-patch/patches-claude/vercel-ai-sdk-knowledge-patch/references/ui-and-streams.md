# UI Messages, Chat, and Streams

## Chat transports and request bodies

### Direct and reactive chat (2026-07)

Pass `transport: new DirectChatTransport({ agent })` to React `useChat` to call an `Agent` directly. React callbacks use current props and state, and `sendAutomaticallyWhen` accepts async conditions. The Vue `useChat` composable replaces the deprecated `Chat` class.

### Persistent WebSocket chat transport (2026-10-ai-release-notes)

The persistent WebSocket transport correlates streamed responses with their requests. It supports cancellation and sequence-based resumption.

### Typed completion bodies (2026-08)

The Completion APIs support typed custom request bodies.

## Chat edits, persistence, and queues

### Message IDs on chat edits (2026-09)

Starting in `ai@7.0.93`, a message replaced through `sendMessage` gets a new ID. Use the replacement's ID when persisting the edited message.

### Chat regeneration, resumption, and status (2026-08)

Regeneration preserves preceding assistant messages. Cancelling a chat stops pending and active resumed streams, and overlapping resumptions discard stale updates.

Chat stays in `submitted` until response content starts streaming. Errors thrown by its `onFinish` callback propagate to the initiating request.

### Chat message queuing (2026-11-ai-release-notes)

Use the `experimental_queue` option on `useChat` to queue messages sent during an active response. The queue waits for asynchronous `sendAutomaticallyWhen` decisions and retains request options when sending a tool approval first.

### Chat persistence (4.1.0)

Clients can forward the `useChat` chat ID to the server, and the server can send response message IDs back so both sides use the same IDs. Use `appendResponseMessages` to combine the conversation and the generated response messages before saving.

## Resumption and reconnects

### Chat resumption on visibility changes (2026-10-ai-release-notes)

With `useChat({ resume: true })`, interrupted streams can resume when the page becomes visible again. Remounting with a shared chat that is already submitted or streaming leaves its active request in place.

### UI stream reconnects (2026-09-ai-release-notes)

Reconnecting continues active UI parts and preserves query parameters in the default reconnect URL. The default URL builder encodes chat IDs as path segments and rejects standalone `.` and `..` before fetching.

## Message validation and part identity

### UI message validation errors (2026-11-ai-release-notes)

When a message or part is invalid, `validateUIMessages`, `safeValidateUIMessages`, and the agent stream helpers now stop at the first invalid message or part. Validation checks the schemas for the part's declared type.

### Parsed values in validated UI messages (2026-09-ai-release-notes)

`validateUIMessages` accepts inferred tool definitions and preserves parsed metadata and data values, including values transformed by their schemas.

### UI message compatibility (2026-08)

Validation accepts empty assistant `parts` arrays, including persisted error responses. Terminal `output-available` tool parts skip revalidation of their inputs, and UI message streams accept extra chunk fields from newer servers.

### Persisted tool schemas (2026-08-2)

In `ai@6.0.271`, validation checks persisted typed tool parts against the tool's current input and output schemas. Parts with schema-incompatible empty or error inputs, and terminal parts for tools that are no longer available, load as `dynamic-tool` parts.

### Tool titles in validated UI messages (2026-09)

UI-message validation in `ai@7.0.93` preserves the titles on tool parts, so a rendered message can still use its tool titles after validation.

### UI part identity (2026-08)

Tool parts survive repeated tool-call IDs across steps. Reasoning UI parts retain the reasoning block IDs from the stream.

### Streamed data-part validation (2026-11-ai-release-notes)

Register validators under the bare data-part name, such as `weather` in `dataPartSchemas` for a `data-weather` chunk. Invalid streamed data parts now raise `TypeValidationError`.

## Tool error content and raw input

### Tool output errors in UI messages (2026-09-ai-release-notes)

The SDK exposes a stable UI message type and type guard for tool output errors. Read static tool input errors from `input` as of `ai@7.0.119`, following the deprecation of `rawInput` on `output-error` parts.

### Tool error text in UI streams (2026-11-ai-release-notes)

UI streams now send the same error text the model received for failed and invalid tool calls, so persisted messages can be replayed with matching history. Set `redactToolErrors: true` to restore masking, or `redactToolErrors: false` to preserve the model's text even if an `onError` callback is set.

### Raw custom-tool input deltas (2026-10-ai-release-notes)

Streamed custom-tool parts with `inputEncoding: 'text'` carry raw text deltas that can be displayed directly, and saved partial UI messages retain the encoding on resume. Final provider tool-call inputs stay JSON-encoded.

## Citations

### Text citations (2026-10-ai-release-notes)

Read optional `citations` on generated text content, `text-end` events, and UI message text parts. Citations stay attached to the text through validation and persistence.

## Stream transforms and custom data

### Server-side stream transforms (4.1.0)

`streamText` takes a transform or an array of transforms in `experimental_transform`. You can combine a custom transform with `smoothStream()` to rechunk the transformed text before delivery.

```js
import { smoothStream, streamText } from 'ai';

const result = streamText({
  model,
  prompt,
  experimental_transform: [customTransform, smoothStream()],
});
```

### Early termination in stream transforms

In AI SDK 6, `experimental_transform` runs before stream callbacks and result promises resolve, so both receive transformed output. When a custom transform calls `stopStream()`, it must enqueue `finish-step` and `finish` events to complete the stream and invoke its completion callbacks.

### Non-blocking data streams (4.1.0)

Return `createDataStreamResponse` immediately and write custom data from its async `execute` callback, then merge the `streamText` result into the same stream. The client reads custom values from `useChat().data` and message annotations from each message’s `annotations`.

```js
import { createDataStreamResponse, streamText } from 'ai';

const response = createDataStreamResponse({
  execute: async (dataStream) => {
    const sources = await getRelevantContent(prompt);
    for (const { url, title } of sources) {
      dataStream.writeData({ type: 'source', url, title });
    }
    streamText({
      model,
      prompt,
      onFinish: () => dataStream.writeMessageAnnotation({ sources }),
    }).mergeIntoDataStream(dataStream);
  },
});
```

## Retries, completion, and cancellation

### Retries after streaming begins (2026-09-ai-release-notes)

Set `streamRetries` on `streamText` to recover from provider errors after streaming starts. The retry-aware `onError` callback (`StreamTextOnErrorRetryCallback`) can direct one recovery even with `streamRetries: 0`, and recovered results and metadata come from the successful attempt.

```ts
import { streamText } from 'ai';

const result = streamText({ model, prompt, streamRetries: 2 });
```

### Stream abort callbacks (2026-09-ai-release-notes)

`streamText` passes the call ID and abort reason to `onAbort`. In a multi-step run, aborting skips the `onEnd` callback.

### Interrupted finish reason (2026-10-ai-release-notes)

Handle `finishReason === 'interrupted'` in incomplete-response checks and exhaustive finish-reason types. When providers begin emitting it for streams that end without a completion signal, the SDK returns partial output and stops tool execution, agent continuation, and automatic UI follow-ups.

### UI message stream outcomes (2026-08-2)

In `ai@5.0.249` and `ai@6.0.271`, UI message stream end callbacks receive an outcome for the overall stream operation.

### UI stream cancellation (2026-09-ai-release-notes)

UI message stream end callbacks report consumer cancellation. A client disconnect cancels response streams.

## Response piping, heartbeats, and memory

### Node.js response piping (2026-08)

Await the response piping promise to catch stream read and write errors. Compressed UI-message and text responses now flush incrementally as they are piped.

### SSE heartbeats (2026-09-ai-release-notes)

Enable optional SSE heartbeats to keep idle UI message streams open.

### Typed model stream heartbeats (2026-11-ai-release-notes)

Compatible providers emit typed heartbeats with `includePings: true`, which is off by default. Handle the new `ping` case in exhaustive core stream switches since pings pass through retries and are excluded from generated content and UI message streams.

### Single-consumer text streaming (2026-10-ai-release-notes)

Use `experimental_streamTextLowMemory(options)` from 7.0.144 onward in place of the earlier `streamText({ ...options, experimental_lowMemory: true })`. Consume the stream once because it keeps neither a replay buffer nor retained final-content results.
