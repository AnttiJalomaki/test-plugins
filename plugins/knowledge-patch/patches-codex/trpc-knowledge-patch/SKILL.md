---
name: trpc-knowledge-patch
description: tRPC
version: "11.35.1"
license: MIT
metadata:
  author: Nevaberry
---


# tRPC knowledge patch

Load this skill for tRPC integration, migration, and compatibility work involving
routers, HTTP transport, streaming, subscriptions, OpenAPI, React Query, or Next.js.
Use the topic references for complete guidance, version-specific behavior, and examples.

## Reference index

| Reference | Topics |
| --- | --- |
| [Migration and Core APIs](references/migration-and-core.md) | Lazy routers, merged root options, local client calls, resolver types, React proxy coercion |
| [Non-JSON Inputs and HTTP Transport](references/non-json-and-http.md) | Transformers, body parsing, binary inputs, standalone adapters, paths, response headers, batch limits |
| [OpenAPI](references/openapi.md) | Static generation, schema support, procedure mapping, Hey API clients, transformer-aware types |
| [Streaming and Retry Links](references/streaming-and-retry.md) | Streamed batches, error handling, async generators, keepalives, runtime setup, retry policies |
| [Subscriptions](references/subscriptions.md) | React hooks, async iterables, output validation, cursors, errors, SSE, WebSockets |
| [TanStack Query and Next.js](references/tanstack-and-nextjs.md) | React integration migration, key prefixes, load handles, Server Components, Server Actions, caching |

## Deprecations and migration

### Classic React Query integration

The 11.28.6 release marks every published version of `@trpc/react-query` deprecated
on npm. The classic and TanStack-native integrations can coexist in one app,
allowing migration one component at a time.

The classic proxy hooks cannot be linted correctly under the Rules of Hooks,
and passing them as props can break under React Compiler.

### Pausing React subscriptions

Pass `skipToken` from `@tanstack/react-query` in the input position to pause
`useSubscription`. Its `enabled` option is deprecated for removal in v12.

```ts
import { skipToken } from '@tanstack/react-query';

const subscription = trpc.onPostAdd.useSubscription(paused ? skipToken : undefined);
```

## HTTP inputs and response headers

### Non-JSON inputs with a transformer

When the server has a transformer, TypeScript requires one on both HTTP links.
Route `isNonJsonSerializable(op.input)` to `httpLink` with passthrough request
serialization and the server's response deserializer. Use the full transformer
on the `httpBatchLink` or `httpBatchStreamLink` branch.

tRPC parses bodies according to `Content-Type` and needs access before host
middleware consumes them. With tRPC mounted at `/trpc`, scope Express JSON parsing
to other routes, for example `app.use('/rest', express.json())`.

### Binary mutations

Use `octetInputParser` from `@trpc/server/http` for mutations accepting `Blob`,
`Uint8Array`, or `File` as raw input. The resolver receives a `ReadableStream`.
The HTTP reference covers pre-populated Node `Buffer` bodies and Fastify support.

### Headers on streamed batches

With `httpBatchStreamLink`, the server sends headers before result data is available, so
`responseMeta` receives no procedure results in `data`. Use `httpBatchLink`
for procedures that set response headers such as `Set-Cookie`.

The server can cap the number of procedure calls in a single incoming batch.
Set `streamHeader` on `httpBatchStreamLink` to choose which request header
signals that the client accepts a streamed batch response.

## Router composition and local calls

### Lazy routers and merged root options

Use `lazy` from `@trpc/server` to load a child router module on demand while
keeping its usual procedure paths. Return the import directly for a module
exporting exactly one router; select the desired export if it exports several.

Starting in 11.29.8, a rejected `lazy()` load can be retried when another request
needs that router. As of 11.28.6, `mergeRouters` keeps the first router's root
options; put the router whose root options you want to use first.

### In-process client link

`unstable_localLink` terminates a client link chain with in-process queries,
mutations, and subscriptions, including abort signal support. Its zero-argument
`createContext` returns a promise for each procedure call. The link also accepts
`transformer` and `onError` options.

### Standalone adapter paths

The standalone adapter's `basePath` defaults to `'/'` and strips the configured
prefix before procedure lookup: `'/trpc/'` maps `/trpc/post.list` to `post.list`.
When sharing a Node server, check the prefix before forwarding to the handler.
Return `''` from a custom `pathExtractor` when the request has no path to extract.

## Streaming and retries

### Streamed values and keepalives

A query can return an async generator through `httpBatchStreamLink`. Await the
query to get the iterable, then consume values as they arrive. Already-buffered
result chunks remain readable after the response stream closes.

Set `jsonl.pingMs` in the root server configuration to keep streamed batch
responses alive while waiting for results.

### Retry policy

Place `retryLink` before the terminating link and supply
`retry({ op, error, attempts })`. The initial failed call counts as attempt 1,
so `attempts <= 3` allows three retries. The optional `retryDelayMs(attempt)`
callback sets the delay in milliseconds, which defaults to zero.

When the retry policy approves another attempt for an SSE subscription using
`tracked()`, `retryLink` carries the last received event ID into the new request
through `httpSubscriptionLink`, allowing the procedure to resume from that ID.

### Runtime setup

React Native needs a streaming-capable `fetch` plus `TextDecoder` and
`TextDecoderStream` polyfills. Also polyfill `ReadableStream` and `WritableStream`
if the decoder polyfill leaves them unavailable.

AWS Lambda needs response streaming enabled in its infrastructure; otherwise
the link behaves like `httpBatchLink`. Cloudflare Workers need `ReadableStream`
constructors enabled through `streams_enable_constructors`.

## Subscription cursors, validation, and reconnection

### Cursor input and procedure errors

For SSE and WebSockets, accept `lastEventId` in procedure input. The client can
supply an initial cursor; on reconnect, read `input.lastEventId` to fetch missed
events. A generator error reaches the server's `onError`. A 5xx procedure error
triggers automatic client reconnection; other procedure errors end the
subscription and reach the client's `onError`.

### Output validation and async iteration

Subscription procedures support output validators for runtime schemas.
A Zod 4 output schema can wrap the async iterable and validate each yield.
Use `isTrackedEnvelope` to validate the envelope, then rewrap the parsed payload
with `tracked(id, payload)` to preserve its cursor.

Starting in 11.25.0, calling a client's `.subscribe()` without callbacks returns
an async iterable that can be consumed with `for await...of`.

### SSE connection settings

Native `EventSource` reconnection reuses the original URL and options.
A `retryLink` before `httpSubscriptionLink` can retry a procedure error such as
`UNAUTHORIZED` with a fresh `EventSource`, rerunning `url` and
`eventSourceOptions` factories to pick up renewed credentials.

SSE subscriptions reconnect automatically when the server closes the stream at
the configured `maxDurationMs`. Set `sse.client.reconnectAfterInactivityMs` to
reconnect after silence. Pings count as activity, so set `sse.ping.intervalMs`
below that timeout when enabling pings.

## TanStack Query and Next.js

### Keys, prefetching, and hydration

Query Key Prefixing namespaces generated query keys under a chosen key in a
shared QueryClient. Generated mutation options include the configured prefix
in `mutationKey`, allowing mutation filters to scope matches to that prefix.

Configure `createTRPCOptionsProxy` with a request-scoped QueryClient getter,
the local `router`, and a `ctx` callback for in-process queries. For a separately
hosted router, pass a tRPC `client` alongside `queryClient`.

Start a query with the React Server Component prefetch helpers. The client can
hydrate its React Query cache from the pending promise even if the procedure
is still running when the server component renders. With unprefixed keys, use
`queryKey[1]?.type === 'infinite'` to select the matching prefetch method.

### Experimental Server Actions

Pair `.experimental_caller(...)` with `experimental_nextAppDirCaller` to export
a mutation as a typed async function from a `'use server'` module, including
support for the argument shift introduced by React's `useActionState`.

Actions bypass the HTTP adapter: load session context in `.use()` and map
`.meta()` to an action path with `pathExtractor` for logging and tracing.
The Next.js reference details input normalization and `onError` behavior.
`experimental_nextCacheLink` can reuse results across requests.

## OpenAPI documents and clients

### Static generation

The alpha `@trpc/openapi` package statically analyzes an exported TypeScript
router type to emit OpenAPI 3.1, inferring return types when `.output()` is omitted.
It carries Zod `.describe()` text and JSDoc on routers and procedures into the spec.

Queries map to `GET /procedure.path`, mutations to `POST /procedure.path`, and
subscriptions are omitted. For a custom client generator, encode GET input as
a single `input` query parameter containing JSON and use the server's transformer
for input and output when configured.

### Hey API setup

Call `configureTRPCHeyApiClient` for tRPC request serialization, response parsing,
and error deserialization even with plain JSON. Queries take `{ query: { input } }`
and mutations take `{ body }`. Pass the server's transformer in the runtime options.

For native types such as `Date` in the generated SDK, configure the TypeScript
plugin's `~resolvers` with `createTRPCHeyApiTypeResolvers()`.
