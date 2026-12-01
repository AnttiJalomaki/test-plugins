# Cache Persistence, Cancellation, and Tooling

## Persistence

### Synchronous storage persister deprecation

`createSyncStoragePersister` is deprecated as of 5.81.4.

*Source batch: 5.66-5.90.*

### Fine-grained persister restoration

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

*Source batch: 5.66-5.90.*

## Cancellation and replacement fetches

### Cancellation rollback

Query cancellation with rollback now reverts state synchronously, incorporates manual cache writes made during the fetch, and preserves defined data when the rollback state has no data.

*Source batch: 5.66-5.90.*

### Query cancellation

Read `context.signal` inside the streamed query's `streamFn` to opt into signal-based cancellation. Infinite-query functions receive the original abort reason in `signal.reason`, and a paused initial fetch is canceled when its last observer unsubscribes.

*Source batch: 5.101.4.*

### Cancelling a paused refetch with `throwOnError`

From 5.105.2, `queryClient.refetchQueries` handles cancellation of a paused refetch started with `throwOnError: true`, preventing an unhandled `CancelledError` when you cancel it later.

*Source batch: 2026-11-tanstack-query-core-release-notes.*

### Awaiting a fetch replaced by invalidation

From 5.105.2, when invalidation cancels and replaces an in-flight fetch, callers already awaiting that query follow the replacement fetch. This also applies when repeated invalidations replace the fetch more than once.

*Source batch: 2026-11-tanstack-query-core-release-notes.*

## Cache matching and removal

### Arrays in partial query-key matches

From 5.108.3, partial query-key matching distinguishes an array from a plain object at the same key position. Use a shorter prefix such as `['todos']` when you want to match keys with either shape in the next position.

*Source batch: 2026-11-tanstack-query-core-release-notes.*

### Removing a query instance that has left the cache

In `@tanstack/query-core` 5.103.2, `queryCache.remove(query)` ignores calls for a `Query` instance that has already left the cache. A replacement instance with the same query hash stays cached.

*Source batch: 2026-09-tanstack-query-core-release-notes.*

### Garbage collection timers after cache removal

From 5.108.4, removing a cache entry clears its garbage collection timer. Later fetch or observer cleanup leaves the removed entry without a timer.

*Source batch: 2026-12-tanstack-query-documentation.*

### Mutation state after clearing the client

From 5.104.4, React's `useMutationState` and `useIsMutating` reflect the cleared mutation cache after `queryClient.clear()`. Mutation-cache subscribers read the cache after it has been emptied.

*Source batch: 2026-10-tanstack-query-core-release-notes.*

## Lint rules and notification scheduling

### Spread expressions in the query lint rule

`@tanstack/query/no-rest-destructuring` now also detects object spreads such as `{ ...result }` on a query result. Read the fields you need directly to preserve selective property tracking.

*Source batch: 5.66-5.90.*

### Mutation callback order lint rule

Enable `@tanstack/query/mutation-property-order` to keep `onMutate` ahead of callbacks that consume its result, so TypeScript can infer the result type.

*Source batch: 5.66-5.90.*

### Query function return lint rule

`@tanstack/query/no-void-query-fn` flags query functions that return no value.

*Source batch: 5.66-5.90.*

### Resetting the notification scheduler

Query core exports `defaultScheduler` from 5.70.0. Pass it to `notifyManager.setScheduler(defaultScheduler)` to restore the scheduler after an override.

*Source batch: 5.66-5.90.*
