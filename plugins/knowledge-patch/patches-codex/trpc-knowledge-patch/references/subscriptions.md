# Subscriptions

Release-note attribution: `2026-11-trpc-server-release-notes`; individual release versions are stated with the affected behavior.

## React subscription hooks

### Pause a React subscription with `skipToken`

Pass `skipToken` from `@tanstack/react-query` in the input position to pause `useSubscription`. The `enabled` option is deprecated for removal in v12. [Hook options](https://trpc.io/docs/client/react/useSubscription#options)

```ts
import { skipToken } from '@tanstack/react-query';

const subscription = trpc.onPostAdd.useSubscription(paused ? skipToken : undefined);
```

### React subscription state and completion

`useSubscription` returns a `status` union of `idle`, `connecting`, `pending` (connected), and `error` (unrecoverable), plus `reset()` to reconnect. `connecting` can carry the last connection error, and server completion calls `onComplete` and returns the hook to `idle` with `data: undefined`. [Hook signature](https://trpc.io/docs/client/react/useSubscription#signature)

## Consuming and validating subscription output

### Callback-free client subscriptions

Starting in 11.25.0, calling a tRPC client's `.subscribe()` without callbacks returns an async iterable. For a subscription procedure called `events` that takes no input, consume the iterable with `for await...of`. [#7865](https://github.com/trpc/trpc/pull/7865)

```ts
for await (const event of client.events.subscribe(undefined)) {
  console.log(event);
}
```

### Subscription output validation

Subscription procedures now support output validators so you can enforce an output schema at runtime. [v11 announcement](https://trpc.io/blog/announcing-trpc-11#subscriptions-server-sent-events-and-other-improvements)

### Validate tracked subscription payloads

A Zod 4 output schema can wrap the async iterable and validate each yield as it arrives. Use `isTrackedEnvelope` to validate the envelope, then rewrap the parsed payload with `tracked(id, payload)` to preserve its cursor. [Zod 4 example](https://trpc.io/docs/server/subscriptions#example-with-zod-v4)

```ts
import { initTRPC, isTrackedEnvelope, tracked, type TrackedEnvelope } from '@trpc/server';
import { z } from 'zod';

const t = initTRPC.create();
const payload = z.object({ count: z.number() });
const envelope = z.custom<TrackedEnvelope<unknown>>(isTrackedEnvelope);
const output = z
  .custom<AsyncIterable<TrackedEnvelope<z.input<typeof payload>>>>(
    (value) => typeof value === 'object' && value !== null && Symbol.asyncIterator in value,
  )
  .transform(async function* (events) {
    for await (const event of events) {
      const [id, data] = envelope.parse(event);
      yield tracked(id, await payload.parseAsync(data));
    }
  });

const updates = t.procedure.output(output).subscription(async function* () {
  yield tracked('1', { count: 1 });
});
```

### `undefined` values in SSE subscriptions

SSE subscriptions can yield `undefined` as of 11.29.9. [#8146](https://github.com/trpc/trpc/pull/8146)

## Cursors, errors, and WebSocket reconnection

### Cursor input for tracked subscriptions

For SSE and WebSockets, accept `lastEventId` in the procedure input, for example with `z.object({ lastEventId: z.string().nullish() }).optional()`. The client can supply the initial cursor, and on reconnect the resolver reads the last received ID from `input.lastEventId` to fetch missed events. [Tracked subscriptions](https://trpc.io/docs/server/subscriptions#tracked)

### Non-plain-object subscription inputs on resume

Starting in 11.31.5, resuming a subscription preserves its input when the input is a non-plain object. [#8202](https://github.com/trpc/trpc/pull/8202)

### Subscription procedure errors

A generator error reaches the server's `onError`, and 5xx procedure errors trigger automatic client reconnection. Other procedure errors end the subscription and reach the client's `onError`. [Error handling](https://trpc.io/docs/server/subscriptions#error-handling)

### WebSocket reconnect errors and backoff

As of 11.25.0, the WebSocket client surfaces reconnect errors and keeps reconnecting if `onClose`, `onError`, or `onConnectionStateChange` throws. As of 11.31.6, lazy WebSocket connections also back off when the server rejects the connection. [#7891](https://github.com/trpc/trpc/pull/7891) [#7896](https://github.com/trpc/trpc/pull/7896) [#8193](https://github.com/trpc/trpc/pull/8193)

### Reconnect WebSocket clients from Fastify

Starting in 11.31.0, the Fastify adapter exposes `broadcastReconnectNotification()` to tell connected tRPC WebSocket clients to reconnect. [#7608](https://github.com/trpc/trpc/pull/7608)

## SSE connection configuration

### Custom SSE request headers

Pass a header-capable constructor as `EventSource`. An async `eventSourceOptions({ op })` callback can compute its constructor options for each operation. [Custom headers](https://trpc.io/docs/client/links/httpSubscriptionLink#custom-headers-through-ponyfill)

```ts
import { httpSubscriptionLink } from '@trpc/client';
import { EventSourcePolyfill } from 'event-source-polyfill';
import { getToken } from './auth';

const link = httpSubscriptionLink({
  url: '/trpc',
  EventSource: EventSourcePolyfill,
  eventSourceOptions: async ({ op }) => ({
    headers: { authorization: `Bearer ${await getToken(op.path)}` },
  }),
});
```

### Refresh SSE connection settings on retry

Native `EventSource` reconnection reuses the original URL and options. A `retryLink` before `httpSubscriptionLink` can retry a procedure error such as `UNAUTHORIZED` with a fresh `EventSource`, rerunning the `url` and `eventSourceOptions` factories to pick up renewed credentials. [Updating connection settings](https://trpc.io/docs/client/links/httpSubscriptionLink#updatingConfig)

### SSE connection parameters in server context

`httpSubscriptionLink` accepts `connectionParams` as a string-to-string record, `null`, or a sync or async factory returning either. The link encodes it in the URL's `connectionParams` query parameter and exposes it to `createContext` as `info.connectionParams`. [Connection parameters](https://trpc.io/docs/client/links/httpSubscriptionLink#connectionParams)

```ts
import { httpSubscriptionLink } from '@trpc/client';
import type { CreateHTTPContextOptions } from '@trpc/server/adapters/standalone';

const link = httpSubscriptionLink({ url: '/trpc', connectionParams: { tenant: 'demo' } });
const createContext = ({ info }: CreateHTTPContextOptions) => ({
  tenant: info.connectionParams?.tenant,
});
```

### SSE reconnection after `maxDurationMs` (since 11.12.0)

SSE subscriptions reconnect automatically when the server closes the stream at the configured `maxDurationMs`.

### SSE inactivity timeout and keepalives

Set `sse.client.reconnectAfterInactivityMs` in `initTRPC.create()` to reconnect after silence. Pings count as activity, so set `sse.ping.intervalMs` below that timeout when enabling pings. [Timeout](https://trpc.io/docs/client/links/httpSubscriptionLink#timeout) [Server defaults](https://trpc.io/docs/client/links/httpSubscriptionLink#sse-options-on-the-server)

```ts
const t = initTRPC.create({
  sse: {
    client: { reconnectAfterInactivityMs: 3_000 },
    ping: { enabled: true, intervalMs: 2_000 },
  },
});
```

### SSE on runtimes without response streaming

Set `sse.emitAndEndImmediately: true` in `initTRPC.create()` to end the response after the first emitted data item on a serverless runtime that cannot stream responses. [Server SSE options](https://trpc.io/docs/client/links/httpSubscriptionLink#sse-options-on-the-server)

### SSE setup on React Native

Pass `RNEventSource` from `rn-eventsource-reborn` as the link's `EventSource` so it can reconnect after the app has been in the background. Before creating the link, install `@azure/core-asynciterator-polyfill` and fill missing `globalThis.ReadableStream` and `globalThis.TransformStream` from `web-streams-polyfill`. [React Native setup](https://trpc.io/docs/client/links/httpSubscriptionLink#compatibility-react-native)
