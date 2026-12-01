# Runtime and Observer Behavior

## Environment and timers

### Global server detection

The direct `isServer` export is deprecated in favor of `environmentManager.isServer()`. Pass a `() => boolean` callback to `setIsServer` to override detection globally, and restore the default with a callback that returns the original `isServer` value.

```ts
import { environmentManager, isServer } from '@tanstack/react-query'

// Treat extension workers with a chrome global as client-side.
environmentManager.setIsServer(
  () => typeof window === 'undefined' && !('chrome' in globalThis),
)

// Restore default detection.
environmentManager.setIsServer(() => isServer)
```

*Source batch: 5.101-environment-manager.*

### Timer providers

From 5.87.0, use `timeoutManager.setTimeoutProvider(provider)` to replace the timers used by Query. The provider supplies `setTimeout`, `clearTimeout`, `setInterval`, and `clearInterval`.

*Source batch: 5.66-5.90.*

## Mounting, retrying, and refetching

### Callback support for `retryOnMount`

Since 5.100.0, `retryOnMount` also accepts a `(query) => boolean` callback, so you can use the current error to decide whether to retry on mount. In React, mount retries are available when `throwOnError` is a function.

```ts
import { queryOptions } from '@tanstack/react-query'

const todos = queryOptions({
  queryKey: ['todos'],
  queryFn: async () => {
    const response = await fetch('/api/todos')
    if (!response.ok) throw new Error(String(response.status))
    return response.json()
  },
  retryOnMount: (query) => query.state.error?.message !== '404',
})
```

*Source batch: 5.101.4.*

### Mount retries for falsy errors

From `@tanstack/react-query` 5.104.4, a query with a falsy error value can retry on mount when its `throwOnError` callback returns `false`.

*Source batch: 2026-10-tanstack-react-query-release-notes.*

### Initial data for empty cached queries

From 5.87.1, mounting an observer with `initialData` can seed a query that already exists in the cache without data.

*Source batch: 5.66-5.90.*

### Staleness after refetch errors

A failed refetch makes the existing data stale even while it remains available in the cache.

*Source batch: 5.101.4.*

### Refetching static queries without data

From 5.105.3, `staleTime: 'static'` makes a query static only once it has data. A query with that setting and no data can fetch after reset, invalidation, or an explicit refetch.

*Source batch: 2026-11-tanstack-query-core-release-notes.*

## Infinite-query pages

### Null first-page parameters on refetch

From 5.104.4, an infinite query refetch passes `pageParam: null` to `queryFn` for the first page when the cached `pageParams[0]` is `null`, even if `initialPageParam` has a different value.

*Source batch: 2026-10-tanstack-query-core-release-notes.*

### Reducing the infinite-query page limit

From 5.105.2, after you lower an infinite query's `maxPages`, fetching the next or previous page trims the cached pages to the new limit.

*Source batch: 2026-11-tanstack-query-core-release-notes.*

## Mutation execution and observer inputs

### Synchronous mutation callback invocation

A mutation's `onMutate` starts synchronously when the `MutationCache` has no global `onMutate` callback. A synchronous optimistic cache write in that callback therefore runs before `mutate` returns.

*Source batch: 5.101.4.*

### Queued scoped mutations in unfocused windows

In `@tanstack/query-core` 5.104.2, a queued mutation can start when its turn in the scope arrives while the window is unfocused.

*Source batch: 2026-10-tanstack-query-core-release-notes.*

### Mutation hook updates when inputs change

From 5.104.5, `useMutationState` and `useIsMutating` recompute when their filters or query client change, independently of mutation cache updates. Changing `useMutationState`'s `select` callback also triggers recomputation.

*Source batch: 2026-10-tanstack-react-query-release-notes.*

## React rendering and combined results

### React queries without a subscription

With `subscribed: false`, React Query reflects the cached fetch state without reporting an optimistic fetch on mount.

*Source batch: 5.101.4.*

### Combining React Suspense queries

React's `useSuspenseQueries` defers `combine` until the queries can render without suspending.

*Source batch: 5.101.4.*

### Suspense fetches after cache entry recreation

From 5.104.5, the optimistic fetch uses the supplied query options, so a Suspense query can fetch even if its recreated cache entry has no query function.

*Source batch: 2026-10-tanstack-query-core-release-notes.*

### Query key changes in hidden React Activity trees

From 5.105.2, revealing a React `<Activity>` tree after its query key changed while hidden no longer starts a fetch for the previous key.

*Source batch: 2026-11-tanstack-react-query-release-notes.*

### Undefined selections from previous placeholder data

From 5.108.3, `placeholderData: keepPreviousData` retains a memoized `undefined` result from `select`, preventing disabled or still-loading queries from cycling between `pending` and `success` for that result.

*Source batch: 2026-11-tanstack-query-core-release-notes.*

### Combined results after switching queries

From `@tanstack/query-core` 5.108.3, `QueriesObserver` combines results from the new query list after `setQueries`, even if a query in the previous list updated just before the switch. This also applies to `useQueries` with `combine`.

*Source batch: 2026-12-tanstack-query-documentation.*

### Render loops with fresh placeholder or selected values

From 5.108.3, a `placeholderData` callback or a `select` function that produces a fresh result on every render no longer triggers a render loop on its own.

*Source batch: 2026-12-tanstack-query-documentation.*
