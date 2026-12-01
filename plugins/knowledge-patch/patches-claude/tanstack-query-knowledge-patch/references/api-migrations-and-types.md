# API Migrations and Type Contracts

## Type and dependency migrations

### Infinite-query observer type arguments

In 5.80.0, `InfiniteQueryObserverOptions` dropped the `TQueryData` type parameter. Remove that argument from explicit annotations so the query key and page parameter occupy the correct positions.

*Source batch: 5.66-5.90.*

### Built-in `NoInfer`

From 5.100.13, remove `NoInfer` imports from `@tanstack/query-core` and use the global type available in TypeScript 5.4 and later. In generic code, `NoInfer<X[K]>` stays assignable to `X[K]`.

*Source batch: 5.101.4.*

### Type-checking without the DOM lib

From 5.105.2, the published `addConsumeAwareSignal` declaration uses `() => void` for the callback, so it type-checks in projects that omit the TypeScript DOM lib.

*Source batch: 2026-11-tanstack-query-core-release-notes.*

### Optional React types peer dependency

In 5.104.4, `@tanstack/react-query` declares `@types/react` as an optional peer dependency.

*Source batch: 2026-10-tanstack-react-query-release-notes.*

### Angular adapter release versions

Starting with 5.108.0, the Angular adapter packages ship in the same fixed release group as `@tanstack/query-core` and use the same version number.

*Source batch: 2026-11-tanstack-query-core-release-notes.*

## Query keys and inference

### Filter keys and predicates

Query filters now support typed query keys. From 5.74.3, a filter's `predicate` receives a general `Query`, so narrow its key in the predicate when accessing key-specific fields.

*Source batch: 5.66-5.90.*

### Partial query-filter types

`QueryFilters` accepts tuple prefixes, including readonly prefixes of key unions whose members have different lengths.

```ts
import type { QueryFilters } from '@tanstack/query-core'

type AppKey = readonly ['todos', string] | readonly ['users', string, 'profile']
const filters: QueryFilters<AppKey> = { queryKey: ['todos'] as const }
```

*Source batch: 5.101.4.*

### Typed query persisters

A typed `persister` can supply inference for `TQueryFnData`, including when the query function declares a context parameter. As of 5.100.9, the persister's key type is wrapped in `NoInfer`, which keeps a specific query key from widening to the registered `Register.queryKey` type.

*Source batch: 5.101.4.*

### Discriminated unions in cache updaters

From 5.104.3, TypeScript preserves discriminated union narrowing inside `queryClient.setQueryData` updaters, so checking the discriminant lets you access the fields of the corresponding variant.

*Source batch: 2026-10-tanstack-query-core-release-notes.*

## Mutation callback contracts

### Mutation context and success callback typing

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

*Source batch: 5.66-5.90.*

## Prefetch and infinite-query options

### React prefetch typing

React's prefetch hooks reject `skipToken` as a `queryFn` from 5.81.5. For conditional prefetching, mount the component that calls the hook once its inputs are available.

*Source batch: 5.66-5.90.*

### Required `getNextPageParam` for imperative infinite queries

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

*Source batch: 2026-11-tanstack-query-core-release-notes.*

### Infinite-query options with possibly undefined initial data

From `@tanstack/react-query` 5.105.1, `infiniteQueryOptions` selects the overload that allows absent initial data when `initialData` may be `undefined`.

*Source batch: 2026-11-tanstack-react-query-release-notes.*

## Activity count filters

### Filters for counting fetching queries

From 5.105.1, omit `fetchStatus` from filters passed to `queryClient.isFetching` and React's `useIsFetching`. Both APIs count only queries with `fetchStatus: 'fetching'`.

*Source batch: 2026-11-tanstack-react-query-release-notes.*

### Filters for counting pending mutations

From 5.105.2, omit `status` from filters passed to `queryClient.isMutating` and React's `useIsMutating`. Both APIs count only mutations with `status: 'pending'`.

*Source batch: 2026-11-tanstack-react-query-release-notes.*

### Angular activity count filters

For Angular's `injectIsFetching`, omit `fetchStatus` from the filters as of the 5.105.1 core release. For `injectIsMutating`, omit `status` as of 5.105.2. The injectors count fetching queries and pending mutations, respectively.

*Source batch: 2026-11-tanstack-query-core-release-notes.*
