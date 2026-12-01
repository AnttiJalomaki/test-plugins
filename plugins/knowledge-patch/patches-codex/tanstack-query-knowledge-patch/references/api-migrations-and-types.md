# API Migrations and Type Contracts

## Type and dependency migrations

### Built-in `NoInfer`

*Source batch: `5.101.4`.*

From 5.100.13, remove `NoInfer` imports from `@tanstack/query-core` and use the global type available in TypeScript 5.4 and later. In generic code, `NoInfer<X[K]>` stays assignable to `X[K]`.

### Infinite-query observer type arguments

*Source batch: `5.66-5.90`.*

In 5.80.0, `InfiniteQueryObserverOptions` dropped the `TQueryData` type parameter. Remove that argument from explicit annotations so the query key and page parameter occupy the correct positions.

### React prefetch typing

*Source batch: `5.66-5.90`.*

React's prefetch hooks reject `skipToken` as a `queryFn` from 5.81.5. For conditional prefetching, mount the component that calls the hook once its inputs are available.

### Optional React types peer dependency

*Source batch: `2026-10-tanstack-react-query-release-notes`.*

In 5.104.4, `@tanstack/react-query` declares `@types/react` as an optional peer dependency.

### Type-checking without the DOM lib

*Source batch: `2026-11-tanstack-query-core-release-notes`.*

From 5.105.2, the published `addConsumeAwareSignal` declaration uses `() => void` for the callback, so it type-checks in projects that omit the TypeScript DOM lib.

### Angular adapter release versions

*Source batch: `2026-11-tanstack-query-core-release-notes`.*

Starting with 5.108.0, the Angular adapter packages ship in the same fixed release group as `@tanstack/query-core` and use the same version number.

## Infinite-query option contracts

### Required `getNextPageParam` for imperative infinite queries

*Source batch: `2026-11-tanstack-query-core-release-notes`.*

From 5.108.1, the types for `queryClient.infiniteQuery`, the deprecated infinite-query client methods, and React's `usePrefetchInfiniteQuery` require `getNextPageParam` even when you omit `pages`. Reuse the options from `useInfiniteQuery` so a stale refetch can compute parameters for all cached pages.

```ts
import { QueryClient, infiniteQueryOptions } from '@tanstack/react-query'

const queryClient = new QueryClient()
const options = infiniteQueryOptions({
  queryKey: ['numbers'],
  initialPageParam: 0,
  queryFn: async ({ pageParam }) => ({
    items: [pageParam],
    nextPage: pageParam < 2 ? pageParam + 1 : undefined,
  }),
  getNextPageParam: (lastPage) => lastPage.nextPage,
})

await queryClient.infiniteQuery(options)
```

### Infinite-query options with possibly undefined initial data

*Source batch: `2026-11-tanstack-react-query-release-notes`.*

From `@tanstack/react-query` 5.105.1, `infiniteQueryOptions` selects the overload that allows absent initial data when `initialData` may be `undefined`.

## Query keys, filters, and inference

### Filter keys and predicates

*Source batch: `5.66-5.90`.*

Query filters now support typed query keys. From 5.74.3, a filter's `predicate` receives a general `Query`, so narrow its key in the predicate when accessing key-specific fields.

### Partial query-filter types

*Source batch: `5.101.4`.*

`QueryFilters` accepts tuple prefixes, including readonly prefixes of key unions whose members have different lengths.

```ts
import type { QueryFilters } from '@tanstack/query-core'

type AppKey = readonly ['todos', string] | readonly ['users', string, 'profile']
const filters: QueryFilters<AppKey> = { queryKey: ['todos'] as const }
```

### Arrays in partial query-key matches

*Source batch: `2026-11-tanstack-query-core-release-notes`.*

From 5.108.3, partial query-key matching distinguishes an array from a plain object at the same key position. Use a shorter prefix such as `['todos']` when you want to match keys with either shape in the next position.

### Typed query persisters

*Source batch: `5.101.4`.*

A typed `persister` can supply inference for `TQueryFnData`, including when the query function declares a context parameter. As of 5.100.9, the persister's key type is wrapped in `NoInfer`, which keeps a specific query key from widening to the registered `Register.queryKey` type.

### Discriminated unions in cache updaters

*Source batch: `2026-10-tanstack-query-core-release-notes`.*

From 5.104.3, TypeScript preserves discriminated union narrowing inside `queryClient.setQueryData` updaters, so checking the discriminant lets you access the fields of the corresponding variant.

## Activity count filters

### Filters for counting fetching queries

*Source batch: `2026-11-tanstack-react-query-release-notes`.*

From 5.105.1, omit `fetchStatus` from filters passed to `queryClient.isFetching` and React's `useIsFetching`. Both APIs count only queries with `fetchStatus: 'fetching'`.

### Filters for counting pending mutations

*Source batch: `2026-11-tanstack-react-query-release-notes`.*

From 5.105.2, omit `status` from filters passed to `queryClient.isMutating` and React's `useIsMutating`. Both APIs count only mutations with `status: 'pending'`.

### Angular activity count filters

*Source batch: `2026-11-tanstack-query-core-release-notes`.*

For Angular's `injectIsFetching`, omit `fetchStatus` from the filters as of the 5.105.1 core release. For `injectIsMutating`, omit `status` as of 5.105.2. The injectors count fetching queries and pending mutations, respectively.
