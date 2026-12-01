# Streaming and Hydration

## Stream options, results, and cancellation

### Streamed-query migration

In 5.86.0, `experimental_streamedQuery` takes `streamFn` instead of its former inner `queryFn` option. Replace `maxChunks` with a custom `reducer` and supply an explicit `initialValue`. Use `refetchMode: 'replace'` to keep the cached result visible during a refetch and swap it out when the new stream finishes.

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

*Source batch: 5.66-5.90.*

### Streamed-query empty results and errors

A fresh `experimental_streamedQuery` stream that yields no chunks resolves to its `initialValue`. Reset-mode refetches preserve the error state when the query has `initialData`.

*Source batch: 5.101.4.*

### Cache writes after cancelling a streamed query

From 5.105.2, cancelling a streamed query blocks further writes by the stream to the query cache and prevents a delayed stream from starting, even when `streamFn` leaves the abort signal unread.

*Source batch: 2026-11-tanstack-query-core-release-notes.*

## Hydration and dehydration

### Hydration error redaction helper

In 5.71.3, the core export `defaultshouldRedactErrors` was renamed to `defaultShouldRedactErrors`. Update imports that still use the old spelling.

*Source batch: 5.66-5.90.*

### Hydration during an active fetch

From 5.77.1, hydration skips an incoming query promise when that query is already fetching in the client cache. The existing fetch continues.

*Source batch: 5.66-5.90.*

### Hydration of resolved queries

Hydrating a query whose promise has already resolved avoids a transient pending or fetching state. Streamed queries that resolve before hydration retain their `dataUpdatedAt` timestamp, and server-rendered infinite queries retain their pagination behavior after hydration.

*Source batch: 5.101.4.*

### Dehydration after a paused mutation starts

From 5.105.2, if a paused mutation can run when its async `onMutate` resolves, its `isPaused` flag clears as the request starts. Default dehydration therefore skips that in-flight mutation, avoiding a second execution on resume.

*Source batch: 2026-11-tanstack-query-core-release-notes.*

## Render-prefetch promises

### Render-prefetch promises

With `experimental_prefetchInRender`, the query result's `promise` rejects on a fetch error only when there is no data. Reading `promise` also tracks changes to `data`.

*Source batch: 5.101.4.*
