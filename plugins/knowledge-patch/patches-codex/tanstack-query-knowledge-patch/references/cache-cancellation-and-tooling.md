# Cache Persistence, Cancellation, and Tooling

## Persistence migration

### Synchronous storage persister deprecation

*Source batch: `5.66-5.90`.*

`createSyncStoragePersister` is deprecated as of 5.81.4.

### Fine-grained persister restoration

*Source batch: `5.66-5.90`.*

Use the returned `persisterFn` for the query's `persister` option. In 5.80.5, `restoreQueries` replaces `persisterRestoreAll` and accepts filters to restore selected queries.

```ts
import { QueryClient } from '@tanstack/query-core'
import { experimental_createQueryPersister } from '@tanstack/query-persist-client-core'

const { persisterFn, restoreQueries } = experimental_createQueryPersister({
  storage: localStorage,
})
const client = new QueryClient({ defaultOptions: { queries: { persister: persisterFn } } })
await restoreQueries(client, { queryKey: ['todos'] })
```

## Cancellation and replacement fetches

### Cancellation rollback

*Source batch: `5.66-5.90`.*

Query cancellation with rollback now reverts state synchronously, incorporates manual cache writes made during the fetch, and preserves defined data when the rollback state has no data.

### Query cancellation

*Source batch: `5.101.4`.*

Read `context.signal` inside the streamed query's `streamFn` to opt into signal-based cancellation. Infinite-query functions receive the original abort reason in `signal.reason`, and a paused initial fetch is canceled when its last observer unsubscribes.

### Cancelling a paused refetch with `throwOnError`

*Source batch: `2026-11-tanstack-query-core-release-notes`.*

From 5.105.2, `queryClient.refetchQueries` handles cancellation of a paused refetch started with `throwOnError: true`, preventing an unhandled `CancelledError` when you cancel it later.

### Awaiting a fetch replaced by invalidation

*Source batch: `2026-11-tanstack-query-core-release-notes`.*

From 5.105.2, when invalidation cancels and replaces an in-flight fetch, callers already awaiting that query follow the replacement fetch. This also applies when repeated invalidations replace the fetch more than once.

## Cache entry removal

### Removing a query instance that has left the cache

*Source batch: `2026-09-tanstack-query-core-release-notes`.*

In `@tanstack/query-core` 5.103.2, `queryCache.remove(query)` ignores calls for a `Query` instance that has already left the cache. A replacement instance with the same query hash stays cached.

### Garbage collection timers after cache removal

*Source batch: `2026-12-tanstack-query-documentation`.*

From 5.108.4, removing a cache entry clears its garbage collection timer. Later fetch or observer cleanup leaves the removed entry without a timer.

## Mutation callbacks and scheduling

### Mutation context and success callback typing

*Source batch: `5.66-5.90`.*

From 5.89.0, mutation functions and lifecycle callbacks receive a final context argument with access to the `QueryClient`. In 5.90.2, `onSuccess` takes the inferred `onMutate` result type without adding `undefined`.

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

### Synchronous mutation callback invocation

*Source batch: `5.101.4`.*

A mutation's `onMutate` starts synchronously when the `MutationCache` has no global `onMutate` callback. A synchronous optimistic cache write in that callback therefore runs before `mutate` returns.

### Queued scoped mutations in unfocused windows

*Source batch: `2026-10-tanstack-query-core-release-notes`.*

In `@tanstack/query-core` 5.104.2, a queued mutation can start when its turn in the scope arrives while the window is unfocused.

## Lint rules

### Spread expressions in the query lint rule

*Source batch: `5.66-5.90`.*

`@tanstack/query/no-rest-destructuring` now also detects object spreads such as `{ ...result }` on a query result. Read the fields you need directly to preserve selective property tracking.

### Mutation callback order lint rule

*Source batch: `5.66-5.90`.*

Enable `@tanstack/query/mutation-property-order` to keep `onMutate` ahead of callbacks that consume its result, so TypeScript can infer the result type.

### Query function return lint rule

*Source batch: `5.66-5.90`.*

`@tanstack/query/no-void-query-fn` flags query functions that return no value.
