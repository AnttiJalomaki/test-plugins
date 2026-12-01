# TanStack Query and Next.js

## React Query migration and compatibility

### Classic React Query package deprecation

The 11.28.6 release marks every published version of `@trpc/react-query` deprecated on npm. [#8069](https://github.com/trpc/trpc/pull/8069)

### Incremental migration from classic hooks

The classic and TanStack-native integrations can coexist in one app, so you can migrate one component at a time. The classic proxy hooks cannot be linted correctly under the Rules of Hooks, and passing them as props can break under React Compiler. [Migration announcement](https://trpc.io/blog/introducing-tanstack-react-query-client#how-do-i-migrate) [React compatibility](https://trpc.io/blog/introducing-tanstack-react-query-client#why-the-change)

### Abort classic React Query calls on unmount

Starting in 11.28.2, setting `abortOnUnmount: true` in `createTRPCReact` also aborts `useQueries` and infinite queries on unmount. [#8049](https://github.com/trpc/trpc/pull/8049) [#8053](https://github.com/trpc/trpc/pull/8053)

### Next.js 16 type support

`@trpc/server` and `@trpc/next` support Next.js 16's types starting in 11.26.0. [#7998](https://github.com/trpc/trpc/pull/7998)

## Query and mutation options

### Query key prefixes

Enable Query Key Prefixing to namespace all generated query keys under a chosen key in a shared QueryClient. [Query Key Prefixing](https://trpc.io/docs/client/tanstack-react-query/usage#keyPrefix)

### Mutation key prefixes (11.18.0)

In `@trpc/tanstack-react-query`, generated mutation options now include the configured prefix in their `mutationKey`. This lets mutation filters scope matches to that prefix. [#7370](https://github.com/trpc/trpc/pull/7370)

### Skip individual `loadHandles` entries

Starting in 11.26.0, pass `skipToken` from `@tanstack/react-query` as an entry to skip in `@trpc/tanstack-react-query`'s `loadHandles`. [#8003](https://github.com/trpc/trpc/pull/8003)

## Server Components and caching

### Query options proxy for Server Components

Configure `createTRPCOptionsProxy` with a request-scoped QueryClient getter and the local `router` plus a `ctx` callback to run queries in process. For a router hosted separately, pass a tRPC `client` alongside `queryClient`. [App Router setup](https://trpc.io/docs/client/nextjs/app-router-setup#6-create-a-trpc-caller-for-server-components)

```ts
import 'server-only';
import { createTRPCOptionsProxy } from '@trpc/tanstack-react-query';
import { headers } from 'next/headers';
import { cache } from 'react';
import { createTRPCContext } from './init';
import { makeQueryClient } from './query-client';
import { appRouter } from './routers/_app';

export const getQueryClient = cache(makeQueryClient);
export const trpc = createTRPCOptionsProxy({
  router: appRouter,
  ctx: async () => createTRPCContext({ headers: await headers() }),
  queryClient: getQueryClient,
});
```

### Hydrate pending React Server Component queries

Start a tRPC query with the React Server Component prefetch helpers. The client can hydrate its React Query cache from the pending promise even if the procedure is still running when the server component renders. [v11 announcement](https://trpc.io/blog/announcing-trpc-11#react-server-components--nextjs-app-router)

### Shared prefetch helper for infinite queries

With unprefixed tRPC keys, the generated options carry `queryKey[1]?.type === 'infinite'` for infinite queries. Use that tag in a shared server prefetch helper to select TanStack Query's matching prefetch method. [Server Component prefetch helper](https://trpc.io/docs/client/tanstack-react-query/server-components#using-your-api)

```ts
import type { TRPCQueryOptions } from '@trpc/tanstack-react-query';
import { getQueryClient } from './server';

export function prefetch<T extends ReturnType<TRPCQueryOptions<any>>>(options: T) {
  const queryClient = getQueryClient();
  if (options.queryKey[1]?.type === 'infinite') {
    void queryClient.prefetchInfiniteQuery(options as any);
  } else {
    void queryClient.prefetchQuery(options);
  }
}
```

### Next.js cache scope

`experimental_nextCacheLink` can reuse results across requests. [#8155](https://github.com/trpc/trpc/pull/8155)

## Experimental Server Actions

### Experimental Server Action caller

Pair `.experimental_caller(...)` with `experimental_nextAppDirCaller` to export a mutation as a typed async function from a `'use server'` module, with support for the argument shift introduced by React's `useActionState`. Actions bypass the HTTP adapter, so load session context in `.use()` and map `.meta()` to an action path with `pathExtractor` for logging and tracing. [Server Actions](https://trpc.io/docs/client/nextjs/server-actions) [Adapter example](https://trpc.io/blog/trpc-actions#defining-server-actions-with-trpc)

```ts
// server/trpc.ts
import { initTRPC, TRPCError } from '@trpc/server';
import { experimental_nextAppDirCaller } from '@trpc/server/adapters/next-app-dir';
import { currentUser } from '../auth';

type ActionMeta = { span: string };
const t = initTRPC.meta<ActionMeta>().create();

export const protectedAction = t.procedure
  .experimental_caller(
    experimental_nextAppDirCaller({
      pathExtractor: ({ meta }) => (meta as ActionMeta | undefined)?.span ?? '',
    }),
  )
  .use(async ({ next }) => {
    const user = await currentUser();
    if (!user) throw new TRPCError({ code: 'UNAUTHORIZED' });
    return next({ ctx: { user } });
  });
```

```ts
// app/_actions.ts
'use server';

import { z } from 'zod';
import { protectedAction } from '../server/trpc';

export const previewPost = protectedAction
  .meta({ span: 'preview-post' })
  .input(z.object({ title: z.string() }))
  .mutation(async ({ ctx, input }) => ({ authorId: ctx.user.id, title: input.title }));
```

### Empty-string fallback for `pathExtractor` (11.15.0)

Return `''` from a custom `pathExtractor` when the request has no path to extract.

### Server Action input normalization

As of 11.29.11, the Next.js Server Action caller passes only validated input to procedures and converts indexed FormData fields to arrays only when the indices have no gaps. [Input validation](https://github.com/trpc/trpc/commit/811de989c45b15922f315815ed211dba33e415c6) [FormData arrays](https://github.com/trpc/trpc/commit/84adfefcd47cbc9c6cfb9ec1eaa75dc3d60ad82d)

### Server Action error reporting

The Next.js Server Action caller passes the submitted input to `onError` as of 11.28.2 and routes FormData normalization errors through the hook as of 11.29.9. Starting in 11.31.7, it also reports `createContext` errors to `onError` and rethrows Next.js errors. [#8051](https://github.com/trpc/trpc/pull/8051) [#8126](https://github.com/trpc/trpc/pull/8126) [#8209](https://github.com/trpc/trpc/pull/8209)

## Coding-agent setup

### Install tRPC coding-agent skills

The setup guide uses the TanStack Intent CLI to install tRPC skills for coding agents. [Installation](https://trpc.io/docs/client/tanstack-react-query/setup#1-install-dependencies)

```sh
npx @tanstack/intent@latest install
```
