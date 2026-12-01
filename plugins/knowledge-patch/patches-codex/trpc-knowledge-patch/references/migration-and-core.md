# Migration and Core APIs

Release-note attribution: `2026-11-trpc-server-release-notes`; individual release versions are stated with the affected behavior.

## Router composition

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

## In-process clients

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

## Type helpers and proxy compatibility

### Client resolver type exports (since 11.11.0)

`@trpc/client` now exports `SubscriptionResolver` and `ResolverDef`, so client-side helpers can use the library's resolver types directly.

```ts
import type { ResolverDef, SubscriptionResolver } from '@trpc/client';
```

### Subscription inference helpers (since 11.17.0)

tRPC adds TypeScript helpers for deriving subscription types from procedure definitions. [#7303](https://github.com/trpc/trpc/pull/7303)

### React 19 proxy coercion (since 11.17.0)

React 19 can coerce tRPC proxy values created by `createInnerProxy` without triggering a proxy error. [#7336](https://github.com/trpc/trpc/pull/7336)
