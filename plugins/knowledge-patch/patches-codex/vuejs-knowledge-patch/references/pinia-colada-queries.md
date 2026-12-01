# Pinia Colada Queries

## Query setup and migration

### Query overload migration

*Source: `pinia-colada`.*

Pinia Colada 1.0 takes one getter for dynamic options. Replace `useQuery(todoQuery, () => id.value)` with `useQuery(() => todoQuery(id.value))`, and pass a getter for the key to `useQueryState(() => todoQuery(id.value).key)`. To migrate call sites in `src`, run the supplied codemod.

```sh
pnpm --package=@ast-grep/cli dlx ast-grep scan -r node_modules/@pinia/colada/codemods/rules/migration-0-21-to-1-0.yaml -i src
```

### Global query defaults

*Source: `pinia-colada`.*

Queries are fresh for 5 seconds by default (`staleTime: 5_000`), and inactive entries are eligible for garbage collection after 5 minutes (`gcTime: 300_000`). Install `PiniaColada` after Pinia and put app-wide query settings under `queryOptions`, for example `app.use(PiniaColada, { queryOptions: { staleTime: 30_000 } })`.

### Typed query options

*Source: `pinia-colada`.*

`defineQueryOptions()` tags the key with the query result type for `getQueryData()` and `setQueryData()`. For reactive inputs, define a function that returns concrete options, then call it inside the getter passed to `useQuery()`. Spread its result in that getter to override options at the call site.

```ts
import { ref } from 'vue'
import { defineQueryOptions, useQuery, useQueryCache } from '@pinia/colada'

const todoQuery = defineQueryOptions((id: number) => ({
  key: ['todos', id],
  query: async () => ({ id, text: `Todo ${id}` }),
}))

const id = ref(1)
useQuery(() => ({ ...todoQuery(id.value), enabled: id.value > 0 }))
const cachedTodo = useQueryCache().getQueryData(todoQuery(id.value).key)
```

## Keys and query lifetime

### Reactive query keys

*Source: `pinia-colada`.*

Use a getter, ref, or computed for the whole `key` and put resolved values inside the serializable array. For example, `key: () => ['todos', { page: page.value }]` tracks `page` and keeps each page in its own cache entry.

### Partial key filters

*Source: `pinia-colada`.*

Cache key filters match array prefixes, including nested array prefixes, and match objects by the supplied fields. For example, `queryCache.invalidateQueries({ key: ['docs', 42, {}] })` matches keys with an object in the third position, such as `['docs', 42, { comments: true }]`. Use `exact: true` for a single key. Object fields with `undefined` are omitted from keys, while `null` is retained.

### Query lifetime in stores

*Source: `pinia-colada`.*

A `useQuery()` called inside a long-lived Pinia store keeps watching its key and can keep refetching after the page unmounts. Gate automatic requests with a reactive option such as `enabled: () => Boolean(route.params.id)`, or read existing data through `useQueryCache()` when the store only needs cache access.

## Fetching, prefetching, and invalidation

### Manual fetching and errors

*Source: `pinia-colada`.*

`refresh()` reuses an in-flight request or fresh cached data. `refetch()` forces a new fetch. Both resolve to `{ status, data, error }` by default, including on failure. Pass `true` to either method to reject on failure. A failed refetch sets the error while preserving the previous data.

### Prefetching and seeding cache entries

*Source: `pinia-colada`.*

Use `await queryCache.refresh(queryCache.ensure(todoQuery(id.value)))` to prefetch. When seeding from data you already have, call `ensure(options)` before `setQueryData(options.key, data)` so the entry has the query function and options for staleness and refetching.

### Refetching inactive queries

*Source: `pinia-colada`.*

Invalidation marks matching active and inactive entries stale, and by default refetches only active entries. Pass `'all'` as the second argument to fetch inactive matches too, as in `queryCache.invalidateQueries({ key: ['todos'] }, 'all')`.

## Pagination

### Placeholder data for pagination

*Source: `pinia-colada`.*

Use `placeholderData` to keep the previous page visible while a new key loads. The composable reports `state.status === 'success'` for the placeholder and `asyncStatus === 'loading'` during the request. The placeholder stays local to the result, so the SSR payload serializes the underlying cache state.

### Infinite queries

*Source: `pinia-colada`.*

`useInfiniteQuery()` caches the loaded pages together as `data.value.pages` and `data.value.pageParams`. Put filters in the key and pass the cursor through `pageParam`. `getNextPageParam` can return `null` to stop pagination. A refetch reloads the loaded pages, and `maxPages` caps how many are retained.

```ts
import { useInfiniteQuery } from '@pinia/colada'

const { data, hasNextPage, loadNextPage } = useInfiniteQuery({
  key: ['feed'],
  initialPageParam: 1,
  query: async ({ pageParam }) => ({ items: [pageParam], next: pageParam < 3 ? pageParam + 1 : null }),
  getNextPageParam: (lastPage) => lastPage.next,
})
```

## Query hooks, metadata, and error types

### Global query hooks and metadata

*Source: `pinia-colada`.*

Install the built-in `PiniaColadaQueryHooksPlugin` in `PiniaColada`'s `plugins` array for `onSuccess`, `onError`, and `onSettled` effects. These hooks observe fetches. For component-local effects, watch the query's refs. Query hooks receive the resolved `entry.meta`, which is evaluated once per entry even if supplied as a getter or ref. Keep metadata serializable for SSR.

```ts
import { PiniaColadaQueryHooksPlugin } from '@pinia/colada'

const queryHooks = PiniaColadaQueryHooksPlugin({
  onError(error, entry) {
    console.error(entry.meta?.errorMessage ?? 'Query failed', error)
  },
})
```

### Error narrowing and app-wide types

*Source: `pinia-colada`.*

Check `state.value.status` to narrow `data` and `error` together in a query or mutation. Augment `TypesConfig` to type `queryMeta` app-wide or change the default error type from `Error` to `unknown` for explicit narrowing.

```ts
import '@pinia/colada'

declare module '@pinia/colada' {
  interface TypesConfig {
    queryMeta: { errorMessage?: string }
    defaultError: unknown
  }
}
```
