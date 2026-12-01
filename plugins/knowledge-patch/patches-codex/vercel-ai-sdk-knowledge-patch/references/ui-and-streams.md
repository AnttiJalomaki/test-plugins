# UI Messages, Chat, and Streams

## Chat transport, persistence, and request state

### Direct and reactive chat (2026-07)

Pass `transport: new DirectChatTransport({ agent })` to React `useChat` to call an `Agent` directly. React callbacks use current props and state, and `sendAutomaticallyWhen` accepts async conditions. The Vue `useChat` composable replaces the deprecated `Chat` class.

### Persistent WebSocket chat transport (2026-10-ai-release-notes)

The persistent WebSocket transport correlates streamed responses with their requests. It supports cancellation and sequence-based resumption.

### Chat persistence (4.1.0)

Clients can forward the `useChat` chat ID to the server, and the server can send response message IDs back so both sides use the same IDs. Use `appendResponseMessages` to combine the conversation and the generated response messages before saving.

### Message IDs on chat edits (2026-09)

Starting in `ai@7.0.93`, a message replaced through `sendMessage` gets a new ID. Use the replacement's ID when persisting the edited message.

### Typed completion bodies (2026-08)

The Completion APIs support typed custom request bodies.

### Chat regeneration, resumption, and status (2026-08)

Regeneration preserves preceding assistant messages. Cancelling a chat stops pending and active resumed streams, and overlapping resumptions discard stale updates.

Chat stays in `submitted` until response content starts streaming. Errors thrown by its `onFinish` callback propagate to the initiating request.

### Chat resumption on visibility changes (2026-10-ai-release-notes)

With `useChat({ resume: true })`, interrupted streams can resume when the page becomes visible again. Remounting with a shared chat that is already submitted or streaming leaves its active request in place.

### Chat message queuing (2026-11-ai-release-notes)

Use the `experimental_queue` option on `useChat` to queue messages sent during an active response. The queue waits for asynchronous `sendAutomaticallyWhen` decisions and retains request options when sending a tool approval first.

## UI message validation and tool parts

### UI message compatibility (2026-08)

Validation accepts empty assistant `parts` arrays, including persisted error responses. Terminal `output-available` tool parts skip revalidation of their inputs, and UI message streams accept extra chunk fields from newer servers.

### UI part identity (2026-08)

Tool parts survive repeated tool-call IDs across steps. Reasoning UI parts retain the reasoning block IDs from the stream.

### Persisted tool schemas (2026-08-2)

In `ai@6.0.271`, validation checks persisted typed tool parts against the tool's current input and output schemas. Parts with schema-incompatible empty or error inputs, and terminal parts for tools that are no longer available, load as `dynamic-tool` parts.

### Tool titles in validated UI messages (2026-09)

UI-message validation in `ai@7.0.93` preserves the titles on tool parts, so a rendered message can still use its tool titles after validation.

### Parsed values in validated UI messages (2026-09-ai-release-notes)

`validateUIMessages` accepts inferred tool definitions and preserves parsed metadata and data values, including values transformed by their schemas.

### UI message validation errors (2026-11-ai-release-notes)

When a message or part is invalid, `validateUIMessages`, `safeValidateUIMessages`, and the agent stream helpers now stop at the first invalid message or part. Validation checks the schemas for the part's declared type.

### Streamed data-part validation (2026-11-ai-release-notes)

Register validators under the bare data-part name, such as `weather` in `dataPartSchemas` for a `data-weather` chunk. Invalid streamed data parts now raise `TypeValidationError`.

### Tool output errors in UI messages (2026-09-ai-release-notes)

The SDK exposes a stable UI message type and type guard for tool output errors. Read static tool input errors from `input` as of `ai@7.0.119`, following the deprecation of `rawInput` on `output-error` parts.

### Tool error text in UI streams (2026-11-ai-release-notes)

UI streams now send the same error text the model received for failed and invalid tool calls, so persisted messages can be replayed with matching history. Set `redactToolErrors: true` to restore masking, or `redactToolErrors: false` to preserve the model's text even if an `onError` callback is set.

### Raw custom-tool input deltas (2026-10-ai-release-notes)

Streamed custom-tool parts with `inputEncoding: 'text'` carry raw text deltas that can be displayed directly, and saved partial UI messages retain the encoding on resume. Final provider tool-call inputs stay JSON-encoded.

### Text citations (2026-10-ai-release-notes)

Read optional `citations` on generated text content, `text-end` events, and UI message text parts. Citations stay attached to the text through validation and persistence.

## Transforms, custom data, and stream consumption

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

### Early termination in stream transforms (text-generation-and-tools)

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

### Node.js response piping (2026-08)

Await the response piping promise to catch stream read and write errors. Compressed UI-message and text responses now flush incrementally as they are piped.

### Single-consumer text streaming (2026-10-ai-release-notes)

Use `experimental_streamTextLowMemory(options)` from 7.0.144 onward in place of the earlier `streamText({ ...options, experimental_lowMemory: true })`. Consume the stream once because it keeps neither a replay buffer nor retained final-content results.

## Retries, timeouts, cancellation, and reconnects

### Retries after streaming begins (2026-09-ai-release-notes)

Set `streamRetries` on `streamText` to recover from provider errors after streaming starts. The retry-aware `onError` callback (`StreamTextOnErrorRetryCallback`) can direct one recovery even with `streamRetries: 0`, and recovered results and metadata come from the successful attempt.

```ts
import { streamText } from 'ai';

const result = streamText({ model, prompt, streamRetries: 2 });
```

### Run, step, chunk, and tool timeouts (2026-07)

Configure `timeout: { totalMs: 60_000, stepMs: 10_000, chunkMs: 2_000, toolMs: 5_000 }` to bound the run, each step, the gap between chunks, and each tool by default. Use `timeout.tools` for per-tool limits. Abort reasons propagate to stream and UI consumers as `TimeoutError`.

### Streaming first-content timeout (2026-08)

Set `timeout.firstChunkMs` to cap the wait for the first content of each streaming step. Non-streaming `generateText` warns when it receives `firstChunkMs` or `chunkMs`.

```ts
const result = streamText({ model, prompt, timeout: { firstChunkMs: 2_000 } });
```

### Streaming output timeouts (2026-10-ai-release-notes)

`firstChunkMs` and `chunkMs` stop at the end of each model response and get fresh budgets on retry. Use `stepMs` to bound the complete step, including local tool execution.

### Agent timeouts and cancellation (2026-08)

`ToolLoopAgent` honors timeouts configured in its settings. Cancelling generation during tool execution preserves the abort reason.

### Abort signals in runtimes with a non-constructor global (2026-09)

In `ai@7.0.93`, a caller can pass a signal for cancellation even when the runtime's global `AbortSignal` is not a constructor.

### Stream abort callbacks (2026-09-ai-release-notes)

`streamText` passes the call ID and abort reason to `onAbort`. In a multi-step run, aborting skips the `onEnd` callback.

### Interrupted finish reason (2026-10-ai-release-notes)

Handle `finishReason === 'interrupted'` in incomplete-response checks and exhaustive finish-reason types. When providers begin emitting it for streams that end without a completion signal, the SDK returns partial output and stops tool execution, agent continuation, and automatic UI follow-ups.

### UI message stream outcomes (2026-08-2)

In `ai@5.0.249` and `ai@6.0.271`, UI message stream end callbacks receive an outcome for the overall stream operation.

### UI stream cancellation (2026-09-ai-release-notes)

UI message stream end callbacks report consumer cancellation. A client disconnect cancels response streams.

### UI stream reconnects (2026-09-ai-release-notes)

Reconnecting continues active UI parts and preserves query parameters in the default reconnect URL. The default URL builder encodes chat IDs as path segments and rejects standalone `.` and `..` before fetching.

### SSE heartbeats (2026-09-ai-release-notes)

Enable optional SSE heartbeats to keep idle UI message streams open.

### Typed model stream heartbeats (2026-11-ai-release-notes)

Compatible providers emit typed heartbeats with `includePings: true`, which is off by default. Handle the new `ping` case in exhaustive core stream switches since pings pass through retries and are excluded from generated content and UI message streams.

## Realtime sessions and transport ownership

### Realtime browser sessions (2026-07)

Use `experimental_useRealtime({ model: realtimeModel, api: { token: '/api/realtime/setup' }, onToolCall })` from `@ai-sdk/react` with an endpoint that issues ephemeral credentials. The hook returns UI messages for a browser WebSocket session and supports client-side handling of tool calls.

### Continuous realtime sessions (2026-09-ai-release-notes)

Compatible `experimental_realtime` factories support Live models over server WebSockets with client delegation. The application handles continuous audio and transcripts, runs its own agent and tools, and sends context back through the session.

### Continuous session controls (2026-09-ai-release-notes)

Continuous sessions reject `sendTextMessage`, `addToolOutput`, Responses delegation, and Live session updates, and the `autoContinueTools` option was removed. Use explicit relay transport mode for app-relayed WebSockets, and use `maxPlaybackBufferSeconds` only with continuous PCM playback.

### Browser-direct WebRTC (2026-09-ai-release-notes)

Experimental client-delegated Live sessions can use WebRTC by exchanging SDP through the application endpoint configured in `api.session`. The server sets data-channel permissions, and microphone tracks supplied by the caller remain caller-owned.

### Provider-owned realtime transports (2026-11-ai-release-notes)

Realtime providers can implement `createTransport` and declare the `provider` connection capability. Import `Experimental_RealtimeServerConnection`, `Experimental_RealtimeSessionIntent`, and `Experimental_RealtimeUsage` from `ai` for the server-side contract.

### Direct WebSocket Live sessions (2026-11-ai-release-notes)

Select the Live route with `gateway.experimental_realtime(modelId, { api: 'live' })` for IDs that need explicit routing and use `gateway.experimental_realtime.getToken` for a Live-bound client secret. Pass the token endpoint as `api.token` to `experimental_useRealtime` when the model declares the `client-secret-websocket` connection.
