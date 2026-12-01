# Streaming and Retry Links

Release-note attribution: `2026-11-trpc-server-release-notes`; individual release versions are stated with the affected behavior.

## Streamed batch headers, results, and errors

### Response headers for streamed batches

With `httpBatchStreamLink`, the server sends headers before result data is available, so `responseMeta` receives no procedure results in `data`. Use `httpBatchLink` for procedures that set response headers such as `Set-Cookie`. [Streaming mode](https://trpc.io/docs/client/links/httpBatchStreamLink#streaming-mode)

### Streaming batch request header (since 11.13.2)

Set `streamHeader` on `httpBatchStreamLink` to choose which request header signals that the client accepts a streamed batch response.

### Buffered chunks after stream closure (since 11.14.0)

With `httpBatchStreamLink`, callers can still read already-buffered result chunks after the response stream closes.

### Streamed batch error attribution (since 11.14.0)

Server-side error handling for a streamed batch uses the failing call's original index in the batch.

### Underlying errors in streaming `onError` (since 11.17.0)

For streaming responses, the server unwraps the underlying error from `cause` when reporting it to `onError`, so the hook can inspect the original failure. [#7286](https://github.com/trpc/trpc/pull/7286)

### Streamed batch failure isolation

As of 11.30.1, a throwing `errorFormatter` leaves the rest of the streamed batch running. Starting in 11.30.3, a JSONL value that fails serialization fails only the call that produced it. [#7936](https://github.com/trpc/trpc/pull/7936) [#7937](https://github.com/trpc/trpc/pull/7937)

## Async values and keepalives

### Async generator query results

A query can return an async generator through `httpBatchStreamLink`. Await the query to get the iterable, then consume values as they arrive. [Async generators](https://trpc.io/docs/client/links/httpBatchStreamLink#generators)

```ts
const updates = await trpc.examples.iterable.query();
for await (const update of updates) {
  console.log(update);
}
```

### JSONL keepalive pings

Set `jsonl.pingMs` in the root server configuration to keep streamed batch responses alive while waiting for results. [Keepalive configuration](https://trpc.io/docs/client/links/httpBatchStreamLink#configure-a-ping-option-to-keep-the-connection-alive)

```ts
import { initTRPC } from '@trpc/server';

const t = initTRPC.create({ jsonl: { pingMs: 1_000 } });
```

## Streaming runtime setup

### React Native streaming fetch

Pass a streaming-capable implementation to the link's `fetch` option and polyfill `TextDecoder` and `TextDecoderStream`. Also polyfill `ReadableStream` and `WritableStream` if the decoder polyfill leaves them unavailable. [React Native setup](https://trpc.io/docs/client/links/httpBatchStreamLink#react-native)

### Server runtime requirements for streaming

AWS Lambda needs response streaming enabled in its infrastructure. Otherwise, the link behaves like `httpBatchLink`. Cloudflare Workers need `ReadableStream` constructors enabled through the `streams_enable_constructors` compatibility flag. [Server compatibility](https://trpc.io/docs/client/links/httpBatchStreamLink#compatibility-server-side)

## Retry policies and tracked events

### Retry policy and attempt counting

Place `retryLink` before the terminating link and supply `retry({ op, error, attempts })`. The initial failed call counts as attempt 1, so `attempts <= 3` allows three retries. The optional `retryDelayMs(attempt)` callback sets the delay in milliseconds, which defaults to zero. [Retry options](https://trpc.io/docs/client/links/retryLink#options)

```ts
import { createTRPCClient, httpBatchLink, retryLink } from '@trpc/client';
import type { AppRouter } from './server';

const client = createTRPCClient<AppRouter>({
  links: [
    retryLink({
      retry: ({ op, error, attempts }) =>
        op.type === 'query' &&
        attempts <= 3 &&
        (!error.data || error.data.code === 'INTERNAL_SERVER_ERROR'),
      retryDelayMs: () => 1_000,
    }),
    httpBatchLink({ url: 'http://localhost:3000/trpc' }),
  ],
});
```

### Resume tracked subscriptions on retry

When the retry policy approves another attempt for an SSE subscription using `tracked()`, `retryLink` carries the last received event ID into the new request through `httpSubscriptionLink`, allowing the procedure to resume from that ID. [Tracked event retries](https://trpc.io/docs/client/links/retryLink#handling-tracked-events)
