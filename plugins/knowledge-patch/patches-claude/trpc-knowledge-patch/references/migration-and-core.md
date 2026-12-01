# Migration and Core APIs

The lazy-load retry and merged-router updates below come from batch `2026-11-trpc-server-release-notes`; their individual release versions are retained.

## Client calls and type helpers

### In-process client calls with `unstable_localLink`

`unstable_localLink` terminates a client link chain with in-process queries, mutations, and subscriptions, including abort signal support. Its zero-argument `createContext` returns a promise for each procedure call, and the link also accepts `transformer` and `onError` options. [Local Link](https://trpc.io/docs/client/links/localLink)

```ts
import { createTRPCClient, unstable_localLink } from '@trpc/client';
import { appRouter } from './server';

const client = createTRPCClient<typeof appRouter>({
  links: [
    unstable_localLink({
      router: appRouter,
      createContext: async () => ({}),
      onError({ error, path }) {
        console.error(path, error);
      },
    }),
  ],
});
```

### Client resolver type exports (11.11.0)

`@trpc/client` now exports `SubscriptionResolver` and `ResolverDef`, so client-side helpers can use the library's resolver types directly.

```ts
import type { ResolverDef, SubscriptionResolver } from '@trpc/client';
```

### Subscription inference helpers (11.17.0)

tRPC adds TypeScript helpers for deriving subscription types from procedure definitions. [#7303](https://github.com/trpc/trpc/pull/7303)

### React 19 proxy coercion (11.17.0)

React 19 can coerce tRPC proxy values created by `createInnerProxy` without triggering a proxy error. [#7336](https://github.com/trpc/trpc/pull/7336)

## Router loading and composition

### Lazy router imports

A child router can use `lazy` from `@trpc/server` to load its module on demand while keeping the usual procedure paths. Return the import directly when the module exports exactly one router, or select the desired export when it exports several. [Dynamically load routers](https://trpc.io/docs/server/merging-routers#lazy-load)

```ts
import { lazy } from '@trpc/server';
import { router } from '../trpc';

export const appRouter = router({
  greeting: lazy(() => import('./greeting.js')),
  user: lazy(() => import('./user.js').then((mod) => mod.userRouter)),
});
```

### Retry a failed lazy router load

Starting in 11.29.8, a rejected `lazy()` router load can be retried when another request needs that router. [#8150](https://github.com/trpc/trpc/pull/8150)

### Root options for merged routers

As of 11.28.6, `mergeRouters` keeps the first router's root options. Put the router whose root options you want to use first. [#8068](https://github.com/trpc/trpc/pull/8068)

## Standalone adapters

### Standalone adapter base paths

The standalone adapter's `basePath` defaults to `'/'` and strips the configured prefix from the request pathname before procedure lookup, so `'/trpc/'` maps `/trpc/post.list` to `post.list`. When sharing a Node server, check the prefix before forwarding requests to the tRPC handler. [Custom base path](https://trpc.io/docs/server/adapters/standalone#custom-basePath)

```ts
import { createServer } from 'node:http';
import { createHTTPHandler } from '@trpc/server/adapters/standalone';
import { appRouter } from './appRouter';

const basePath = '/trpc/';
const handler = createHTTPHandler({ router: appRouter, basePath });

createServer((req, res) => {
  if (req.url?.startsWith(basePath)) {
    return handler(req, res);
  }
  res.statusCode = 404;
  res.end('Not Found');
}).listen(3001);
```

### Standalone HTTP/2 handler and context

Pass the handler returned by `createHTTP2Handler` to Node's HTTP/2 server. The adapter's `CreateHTTP2ContextOptions` provides the HTTP/2 `req` and `res` objects and tRPC request metadata in `info`. [HTTP/2](https://trpc.io/docs/server/adapters/standalone#http2)

```ts
import { readFileSync } from 'node:fs';
import { createSecureServer } from 'node:http2';
import {
  createHTTP2Handler,
  type CreateHTTP2ContextOptions,
} from '@trpc/server/adapters/standalone';
import { appRouter } from './appRouter';

const handler = createHTTP2Handler({
  router: appRouter,
  createContext({ req }: CreateHTTP2ContextOptions) {
    return { headers: req.headers };
  },
});

createSecureServer(
  { key: readFileSync('key.pem'), cert: readFileSync('cert.pem') },
  handler,
).listen(3001);
```
