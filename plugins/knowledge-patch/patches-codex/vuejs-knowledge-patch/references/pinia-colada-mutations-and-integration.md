# Pinia Colada Mutations and Integration

## Shared definitions and mutations

### Shared query and mutation definitions

*Source: `pinia-colada`.*

`defineQuery(() => ...)` shares the setup refs along with the query, so a filter ref declared inside the callback has one value across callers. Store extra state in Pinia or Nuxt `useState()` if it must survive SSR hydration. `defineMutation(() => ...)` also shares setup state, and `defineMutation(options)` packages reusable mutation options.

### Mutation hooks and completion

*Source: `pinia-colada`.*

`mutate()` records failures in mutation state and runs the hooks. Use `mutateAsync()` to await the result and catch failures at the call site. The value returned by `onMutate` is available as context in `onError(error, variables, context)` and `onSettled(data, error, variables, context)`. Return the promise from `onSettled: () => queryCache.invalidateQueries({ key: ['todos'] })` to keep the mutation loading until the refetch completes. App-wide mutation hooks go in `mutationOptions`.

### Optimistic cache updates and cancellation

*Source: `pinia-colada`.*

`queryCache.cancelQueries({ key })` cancels matching in-flight queries without starting another fetch. When writing optimistic data, return the previous value and the optimistic value from `onMutate`. Roll back only if `queryCache.getQueryData(key) === optimisticValue` so a newer write survives. Use `setQueryData()` with a replacement object or array because cached data is held in shallow refs.

### Reading mutation state from another component

*Source: `pinia-colada`.*

Give the mutation a `key` and look it up through `useMutationCache()` in the other component. Entries returned by `mutationCache.getEntries({ key: ['createTodo'] })` expose the submitted variables as `entry.vars` and the request status as `entry.asyncStatus.value`, which can drive a pending row while the request runs.

## Nuxt and server rendering

### Nuxt integration

*Source: `pinia-colada`.*

Add `@pinia/colada-nuxt` to Nuxt's `modules` alongside the Pinia module and export plugin options from `colada.options.ts` at the project root. For `useRoute()` inside `defineQuery()` in Nuxt, import it from `vue-router` so the shared query follows the current route during navigation.

### Server prefetch and custom hydration

*Source: `pinia-colada`.*

Enabled `useQuery()` calls participate in SSR automatically via `onServerPrefetch`. For a client-only query, use `enabled: typeof document !== 'undefined'`. The Nuxt module handles cache serialization and hydration. In a custom SSR setup, encode the result of `serializeQueryCache(useQueryCache(pinia))` on the server, then call `hydrateQueryCache(useQueryCache(pinia), revivedCache)` on the client after installing Pinia and Pinia Colada.

## Devtools and component tests

### Devtools installation

*Source: `pinia-colada`.*

Install `@pinia/colada-devtools` as a dev dependency and mount its component in the root app template. The standard component is stripped from production builds.

### Component tests need real cache actions

*Source: `pinia-colada`.*

Mount with `createPinia()` followed by `PiniaColada` so the cache store actions execute. `createTestingPinia()` stubs those actions and breaks query and mutation execution. Call `flushPromises()` after triggering asynchronous query or mutation work.

## Query plugins and persistence

### Auto-refetch plugin

*Source: `pinia-colada`.*

Register `PiniaColadaAutoRefetch()` from `@pinia/colada-plugin-auto-refetch` to schedule client-side refetches. The plugin and per-query option `autoRefetch` accepts `false`, `true` to schedule using `staleTime`, a fixed interval in milliseconds, or a function of query state returning one of those values. Set `staleTime` when using `autoRefetch: true`.

### Retry plugin

*Source: `pinia-colada`.*

Register `PiniaColadaRetry({ retry: 3 })` from `@pinia/colada-plugin-retry` for automatic query retries. Override `retry` per query with `false`, a count, or `(failureCount, error) => boolean | number`. From that callback, return `true` for an immediate retry, milliseconds for a delayed retry, or `false` to stop. Retries stop when the query becomes inactive or disabled.

### Loading indicator delay

*Source: `pinia-colada`.*

Register `PiniaColadaDelay({ delay: 200 })` from `@pinia/colada-plugin-delay` to defer the switch of `asyncStatus` to `'loading'` by 200 ms. Fast fetches leave `asyncStatus` at `'idle'`. Set `delay: false` on a query to disable the delay for that query.

### Query cache persistence

*Source: `pinia-colada`.*

`PiniaColadaCachePersister()` from `@pinia/colada-plugin-cache-persister` restores successful queries from `localStorage` by default under `pinia-colada-cache` and debounces writes by 1000 ms. Configure `filter: { key: ['todos'] }` or `filter: { predicate: ... }` to limit what is stored. Garbage collection also removes persisted entries. With asynchronous storage, `await isCacheReady()` from the plugin package after installation and before mounting.

### TanStack compatibility plugin

*Source: `pinia-colada`.*

Register `PiniaColadaTanStackCompat()` from `@pinia/colada-plugin-tanstack-compat` for query properties such as `isRefetchError`, `fetchStatus`, and `dataUpdatedAt`. Read mutation compatibility properties through `mutationCache.getEntries({ key })[0]?.ext`. For a current staleness check, read `queryCache.get(key)?.stale` directly because the plugin's `isStale` computed only re-evaluates when query state changes.

## Writing plugins

### Plugin cache actions and extensions

*Source: `pinia-colada`.*

A `PiniaColadaPlugin` receives `{ queryCache, pinia, scope }`. Subscribe to `$onAction()` on `queryCache` or `useMutationCache(pinia)`. Attach fields to `entry.ext` during `extend`, create reactive fields inside `scope.run()`, and use `setEntryState` to observe cache writes as well as request results. Augment `UseQueryEntryExtensions` or `UseMutationEntryExtensions` to type the fields.

```ts
import type { PiniaColadaPlugin } from '@pinia/colada'

export const logQueryErrors: PiniaColadaPlugin = ({ queryCache }) => {
  queryCache.$onAction(({ name, onError }) => {
    if (name === 'fetch') onError((error) => console.error(error))
  })
}
```
