---
name: tanstack-query-knowledge-patch
description: TanStack Query
version: "5.101.4"
license: MIT
metadata:
  author: Nevaberry
---


# TanStack Query Knowledge Patch

Load this skill when updating TanStack Query APIs or checking query, mutation,
persistence, streaming, hydration, and observer behavior. The references contain
the complete topic guidance, source attributions, and examples.

## Reference index

| Reference | Topics |
| --- | --- |
| [API migrations and types](references/api-migrations-and-types.md) | Type migrations, infinite-query options, key matching, persister inference, activity count filters, React and Angular dependencies |
| [Cache, cancellation, and tooling](references/cache-cancellation-and-tooling.md) | Persister migration, cancellation and replacement fetches, cache removal, mutation callbacks and scheduling, lint rules |
| [Runtime and observers](references/runtime-and-observers.md) | Server detection, timers, retries, staleness, subscriptions, Suspense, mutation hooks, pagination, placeholder data and selection |
| [Streaming and hydration](references/streaming-and-hydration.md) | Experimental streams, stream cancellation, hydration and dehydration, experimental render-prefetch promises |

## Breaking changes and deprecations

### Streamed-query options

In 5.86.0, `experimental_streamedQuery` takes `streamFn` instead of its former
inner `queryFn` option. Replace `maxChunks` with a custom `reducer` and supply
an explicit `initialValue`. Use `refetchMode: 'replace'` to keep the cached
result visible during a refetch and swap it out when the new stream finishes.

```ts
import { experimental_streamedQuery as streamedQuery } from '@tanstack/query-core'

const queryFn = streamedQuery({
  streamFn: async function* () {
    yield 'ready'
  },
  initialValue: [] as string[],
  reducer: (chunks, chunk) => [...chunks, chunk].slice(-10),
  refetchMode: 'replace',
})
```

### Server detection and hydration helper imports

The direct `isServer` export is deprecated in favor of
`environmentManager.isServer()`. Pass a `() => boolean` callback to
`environmentManager.setIsServer` to override detection globally. Restore the
default with `environmentManager.setIsServer(() => isServer)`.

In 5.71.3, the core export `defaultshouldRedactErrors` was renamed to
`defaultShouldRedactErrors`; update imports that still use the old spelling.

### Persistence APIs

Use the returned `persisterFn` from `experimental_createQueryPersister` for
the query's `persister` option. In 5.80.5, `restoreQueries` replaces
`persisterRestoreAll` and accepts filters to restore selected queries.
`createSyncStoragePersister` is deprecated as of 5.81.4.

### Type contracts

From 5.100.13, remove `NoInfer` imports from `@tanstack/query-core` and use
the global type available in TypeScript 5.4 and later. In generic code,
`NoInfer<X[K]>` stays assignable to `X[K]`.

In 5.80.0, `InfiniteQueryObserverOptions` dropped `TQueryData`. Remove that
argument from explicit annotations so the query key and page parameter occupy
the correct positions.

From 5.108.1, the types for `queryClient.infiniteQuery`, the deprecated
infinite-query client methods, and React's `usePrefetchInfiniteQuery` require
`getNextPageParam` even when `pages` is omitted. Reuse options from
`useInfiniteQuery` so a stale refetch can compute parameters for all cached pages.

### React prefetch and activity count filters

React's prefetch hooks reject `skipToken` as a `queryFn` from 5.81.5. For
conditional prefetching, mount the component that calls the hook once its
inputs are available.

From 5.105.1, omit `fetchStatus` from filters passed to `queryClient.isFetching`
and React's `useIsFetching`; both count only `fetchStatus: 'fetching'` queries.
For Angular's `injectIsFetching`, omit `fetchStatus` as of the 5.105.1 core release.

From 5.105.2, omit `status` from filters passed to `queryClient.isMutating`
and React's `useIsMutating`; both count only `status: 'pending'` mutations.
For Angular's `injectIsMutating`, omit `status` as of 5.105.2.

## Query and mutation options

### Retry decisions on mount

Since 5.100.0, `retryOnMount` accepts a `(query) => boolean` callback, allowing
the current error to determine whether to retry on mount. In React, mount
retries are available when `throwOnError` is a function.

From `@tanstack/react-query` 5.104.4, a query with a falsy error value can
retry on mount when its `throwOnError` callback returns `false`.

### Mutation context, inference, and invocation

From 5.89.0, mutation functions and lifecycle callbacks receive a final context
argument with access to the `QueryClient`. In 5.90.2, `onSuccess` takes the
inferred `onMutate` result type without adding `undefined`.

```ts
import { useMutation } from '@tanstack/react-query'

useMutation({
  mutationFn: async (id: string) => ({ id }),
  onMutate: (id) => ({ key: ['todo', id] }),
  onSuccess: (todo, _id, { key }, { client }) => {
    client.setQueryData(key, todo)
  },
})
```

A mutation's `onMutate` starts synchronously when `MutationCache` has no global
`onMutate` callback. A synchronous optimistic cache write in that callback
therefore runs before `mutate` returns.

### Typed query filters and persisters

Query filters support typed query keys. From 5.74.3, a filter's `predicate`
receives a general `Query`; narrow its key before accessing key-specific fields.
`QueryFilters` accepts tuple prefixes, including readonly prefixes of key unions
whose members have different lengths.

A typed `persister` can supply inference for `TQueryFnData`, including when the
query function declares a context parameter. As of 5.100.9, the persister's key
type is wrapped in `NoInfer`, keeping a specific query key from widening to
the registered `Register.queryKey` type.

From 5.108.3, partial key matching distinguishes an array from a plain object
at the same position. Use a shorter prefix such as `['todos']` to match either
shape in the next position.

### Timer and notification overrides

From 5.87.0, `timeoutManager.setTimeoutProvider(provider)` replaces the timers
used by Query. The provider supplies `setTimeout`, `clearTimeout`, `setInterval`,
and `clearInterval`.

Query core exports `defaultScheduler` from 5.70.0. Pass it to
`notifyManager.setScheduler(defaultScheduler)` to restore the scheduler after
an override.

## Cache, cancellation, and pagination

Cancellation with rollback reverts state synchronously, incorporates manual
cache writes made during the fetch, and preserves defined data when the
rollback state has no data.

From 5.105.2, callers already awaiting a query follow the replacement fetch
when invalidation cancels and replaces an in-flight fetch. This also applies
when repeated invalidations replace the fetch more than once.

From 5.105.2, `queryClient.refetchQueries` handles cancellation of a paused
refetch started with `throwOnError: true`, preventing an unhandled
`CancelledError` when it is canceled later.

A failed refetch makes existing data stale even while it remains cached.
From 5.105.3, `staleTime: 'static'` makes a query static only once it has data;
without data, it can fetch after reset, invalidation, or explicit refetch.

From 5.104.4, an infinite query refetch uses `pageParam: null` for the first
page when cached `pageParams[0]` is `null`, even if `initialPageParam` differs.
From 5.105.2, after lowering `maxPages`, fetching the next or previous page
trims cached pages to the new limit.

## Streaming, hydration, and rendering

Read `context.signal` inside a streamed query's `streamFn` to opt into
signal-based cancellation. From 5.105.2, canceling a streamed query blocks
further stream writes to the cache and prevents a delayed stream from starting,
even when `streamFn` leaves the abort signal unread.

A fresh `experimental_streamedQuery` stream that yields no chunks resolves to
its `initialValue`. Reset-mode refetches preserve the error state when the
query has `initialData`.

From 5.77.1, hydration skips an incoming query promise when that query is
already fetching in the client cache; the existing fetch continues. Hydrating
a query whose promise has already resolved avoids a transient pending or
fetching state. Streamed queries that resolve before hydration retain their
`dataUpdatedAt`, and server-rendered infinite queries retain pagination behavior.

With `experimental_prefetchInRender`, the query result's `promise` rejects on a
fetch error only when there is no data. Reading `promise` also tracks `data` changes.

With `subscribed: false`, React Query reflects cached fetch state without
reporting an optimistic fetch on mount. React's `useSuspenseQueries` defers
`combine` until the queries can render without suspending.

From 5.108.3, `placeholderData: keepPreviousData` retains a memoized `undefined`
result from `select`, preventing disabled or still-loading queries from cycling
between `pending` and `success` for that result. A `placeholderData` callback
or `select` function producing a fresh result every render no longer triggers
a render loop on its own.

## Lint rules

- `@tanstack/query/no-rest-destructuring` also detects object spreads such as
  `{ ...result }` on query results. Read needed fields directly to preserve
  selective property tracking.
- Enable `@tanstack/query/mutation-property-order` to keep `onMutate` ahead of
  callbacks that consume its result, so TypeScript can infer the result type.
- `@tanstack/query/no-void-query-fn` flags query functions that return no value.
