# Non-JSON Inputs and HTTP Transport

## Link transformers and request parsing

### Non-JSON inputs with a server transformer

When the server has a transformer, TypeScript requires one on both HTTP links. Route `isNonJsonSerializable(op.input)` to `httpLink` with passthrough request serialization and the server's response deserializer, and use the full transformer on the `httpBatchLink` or `httpBatchStreamLink` branch. [Client setup](https://trpc.io/docs/server/non-json-content-types#client-setup)

```ts
import { createTRPCClient, httpBatchLink, httpLink, isNonJsonSerializable, splitLink } from '@trpc/client';
import superjson from 'superjson';
import type { AppRouter } from './server';

const url = 'http://localhost:3000/trpc';
const client = createTRPCClient<AppRouter>({
  links: [
    splitLink({
      condition: (op) => isNonJsonSerializable(op.input),
      true: httpLink({
        url,
        transformer: { serialize: (data) => data, deserialize: superjson.deserialize },
      }),
      false: httpBatchLink({ url, transformer: superjson }),
    }),
  ],
});
```

### Request body parsing in adapters

tRPC parses the request body according to `Content-Type` and needs access to it before host middleware consumes it. In Express, scope `express.json()` to other routes with `app.use('/rest', express.json())` when the tRPC handler is mounted at `/trpc`. [Server setup](https://trpc.io/docs/server/non-json-content-types#server-setup)

### Empty POST bodies

Starting in 11.25.2, tRPC treats an empty POST body as `undefined` input. As of 11.29.7, the Node HTTP adapter also treats an empty pre-parsed body as no input. [#7964](https://github.com/trpc/trpc/pull/7964) [#8139](https://github.com/trpc/trpc/pull/8139)

## Binary inputs

### Binary procedure inputs

Use `octetInputParser` from `@trpc/server/http` for mutations that accept `Blob`, `Uint8Array`, or `File` as the raw input. The resolver receives a `ReadableStream`. [Binary inputs](https://trpc.io/docs/server/non-json-content-types#file-and-other-binary-type-inputs)

```ts
import { initTRPC } from '@trpc/server';
import { octetInputParser } from '@trpc/server/http';

const t = initTRPC.create();
export const appRouter = t.router({
  upload: t.procedure.input(octetInputParser).mutation(async ({ input }) => {
    const bytes = await new Response(input).arrayBuffer();
    return { byteLength: bytes.byteLength };
  }),
});
```

### Binary input in Node HTTP and Fastify

Starting in 11.28.5, the Node HTTP adapter passes a pre-populated `Buffer` in `req.body` through as bytes. The Fastify plugin accepts binary inputs starting in 11.31.6. [#8061](https://github.com/trpc/trpc/pull/8061) [#8203](https://github.com/trpc/trpc/pull/8203)

## HTTP request and response behavior

### Server-side batch size limit (11.15.0)

The server can cap the number of procedure calls in a single incoming batch request.

### Preserve middleware response headers

Starting in 11.32.1, tRPC preserves `Set-Cookie` headers already set before `responseMeta` and retains `Vary` set by middleware. [#8217](https://github.com/trpc/trpc/pull/8217) [#8216](https://github.com/trpc/trpc/pull/8216)

### Trailing slashes in Express

The Express adapter accepts request paths with a trailing slash as of 11.35.1. [#8240](https://github.com/trpc/trpc/pull/8240)
