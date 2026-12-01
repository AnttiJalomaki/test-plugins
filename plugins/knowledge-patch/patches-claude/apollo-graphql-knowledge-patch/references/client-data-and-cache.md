# Apollo Client Data, Cache, and Refetch Behavior

## Fragment reads and watches

### Suspense-aware fragment reads — 3.13.0

Use `useSuspenseFragment` in place of `useFragment` to let a React `<Suspense>` boundary handle incomplete fragment data. The hook suspends until all requested fragment fields are available in the cache. The `UseSuspenseFragmentOptions` type is publicly exported starting in 3.13.1.

```tsx
import { gql, useSuspenseFragment } from "@apollo/client";
import { Suspense } from "react";

const todoTitle = gql`
  fragment TodoTitle on Todo {
    title
  }
`;

function TodoTitle({ id }: { id: string }) {
  const { data } = useSuspenseFragment({
    fragment: todoTitle,
    from: { __typename: "Todo", id },
  });
  return <span>{data.title}</span>;
}

function TodoRow({ id }: { id: string }) {
  return (
    <Suspense fallback={<span>Loading…</span>}>
      <TodoTitle id={id} />
    </Suspense>
  );
}
```

### Required variables in `useFragment` (4.3.5) — 2026-10-apollo-client-release-notes

Pass `variables` to `useFragment` when the fragment has required variables. The hook now enforces the same requirement as `useSuspenseFragment`.

### Fragment sources — 4.1.0

Use `from` to select the source entity in `readFragment`, `watchFragment`, and `updateFragment`. Pass an array as `from` to `useFragment`, `useSuspenseFragment`, or `client.watchFragment` to apply the same fragment to several entities. The resulting `data` array follows the input order.

```ts
const { data } = useFragment({ fragment: ITEM_DETAILS, from: [item1, item2] });
```

### Nullable fragment watches — 4.1.0

With `from: null`, `client.watchFragment` and `cache.watchFragment` emit `{ data: null, dataState: "complete", complete: true }`.

### Synchronous fragment watch results — 4.1.0

Call `getCurrentResult()` on the observable from `client.watchFragment` or `cache.watchFragment` to read the current fragment result synchronously.

## Query results, loading, and fetch policies

### Watched query loading notifications — client-v4-migration

`notifyOnNetworkStatusChange` now defaults to `true`, and `watchQuery` can emit an initial `loading: true` result when the cache cannot fulfill the query. Set `defaultOptions: { watchQuery: { notifyOnNetworkStatusChange: false } }` on the client to restore the previous notification default.

### Rerendering with changed `useQuery` options — 4.0.0

Only a change to `query`, `variables`, `skip`, or a transition into or out of `fetchPolicy: "standby"` triggers `reobserve` on rerender. Other option changes take effect on the next cache update or fetch.

### Cache-only watched queries — 4.0.0

A `cache-only` cache miss starts at `loading: false` and `NetworkStatus.ready`. Cache-only queries cannot poll, are skipped by automatic refetches, and throw if you call `fetchMore` on them.

### Variables set to `undefined` — 4.0.0

A variable whose value is `undefined` now uses its GraphQL document default if one is declared. Pass `variables: undefined` to `reobserve` to clear the previous variable values and return to the document defaults.

### Promise-based query results — 4.0.0

Read `loading`, `networkStatus`, and `partial` from the watched query result. Promise results from `client.query`, `refetch`, `reobserve`, `fetchMore`, and `useLazyQuery` execution no longer include those fields.

### Network status with `errorPolicy: "all"` — 3.13.0

Starting in 3.13.3, a result containing errors has `networkStatus: NetworkStatus.error` under `errorPolicy: "all"`. This applies to `ObservableQuery.getCurrentResult()`, `useQuery`, and `useLazyQuery`, including when the result also has data.

### Queries with all fields skipped — 4.1.0

When directives skip every field, the query returns `{}` in place of `null`. `useSuspenseQuery` can now complete in this case.

## Refetch eligibility and event policies

### Active queries before subscription — 3.13.0

Starting in 3.13.6, an `ObservableQuery` created by `useQuery` becomes eligible for active-query operations only after its first subscription.

### Refetch eligibility for watched queries — 4.0.0

Subscribed queries that are skipped or in `standby` are classified as inactive, and a query with an in-flight request initiated through `reobserve` is temporarily tracked even without subscribers. Starting in 4.0.11, `client.refetchQueries` excludes queries initialized with `skipToken` or `useLazyQuery` until they first execute, with that exclusion also applying when `defaultOptions.watchQuery` is configured starting in 4.0.13.

### Refetching a query created with `skip: true` — client-v4-migration-update-2

A query created with `skip: true` already has its options, so `client.refetchQueries({ include: [GET_ITEM] })` can fetch it by document before its first hook execution. Supply any required variables in the hook options if you intend to use this behavior.

### Explicit refetches of standby queries — client-v4-migration

`client.refetchQueries({ include: ["GetTodos"] })` can now refetch a subscribed standby query. To skip it, pass `onQueryUpdated: (query) => query.options.fetchPolicy !== "standby"`.

### Refetch fetch policy — 3.13.0

Starting in 3.13.1, `ObservableQuery.refetch()` uses `network-only` for queries configured with `cache-and-network`.

### Event-driven refetching — 4.2.0

Pass a `RefetchEventManager` with registered sources to the client to refetch active queries on events such as window focus or network reconnect.

```ts
import { ApolloClient, RefetchEventManager, onlineSource, windowFocusSource } from "@apollo/client";

const client = new ApolloClient({
  cache,
  link,
  refetchEventManager: new RefetchEventManager({
    sources: { windowFocus: windowFocusSource, online: onlineSource },
  }),
});
```

### Per-query refetch policies — 4.2.0

Set `refetchOn` to a boolean for all events, a predicate receiving `{ source, payload }`, or an event map of booleans and predicates. A per-query map inherits the watch-query default for omitted events, including when that default is a boolean or predicate.

```ts
// With defaultOptions.watchQuery.refetchOn set to false, opt in only to focus.
useQuery(QUERY, { refetchOn: { windowFocus: true } });
```

### Custom and manual refetch events — 4.2.0

Augment `RefetchEvents` with the event's payload type and register a source function that returns an Observable whose emissions supply the payload. For a manual event, register its source as `true` and call `emit(event, payload)`, omitting the payload for a `void` event.

```ts
declare module "@apollo/client" {
  interface RefetchEvents {
    refresh: void;
  }
}

const manager = new RefetchEventManager({ sources: { refresh: true } });
manager.emit("refresh"); // Call after configuring the client with this manager.
```

### Refetch event handlers — 4.2.0

Use `handlers[event]` for a source-specific handler, or pass `defaultHandler` (also settable via `setDefaultEventHandler`) for events without one. A handler can pass `matchesRefetchOn` as `onQueryUpdated` to preserve the query's event policy, or return `void` to skip refetching.

```ts
new RefetchEventManager({
  sources: { windowFocus: windowFocusSource },
  defaultHandler: ({ client, matchesRefetchOn }) =>
    client.refetchQueries({ include: "all", onQueryUpdated: matchesRefetchOn }),
});
```

## Lazy queries, cancellation, and polling

### Lazy query execution options — client-v4-migration

Pass `variables` and `context` only to `execute({ variables, context })`, and pass options such as `fetchPolicy` to `useLazyQuery`. Rerendering with new options takes effect on the next execution, and a policy applied by `nextFetchPolicy` carries over to subsequent executions. Calling `execute()` during render throws, so use `useQuery` for queries that run during render or SSR.

### Lazy-query cancellation and retained requests — 4.0.0, client-v4-migration

(4.0.0) Starting another execution of the same `useLazyQuery` rejects the earlier execution with `AbortError` unless it was retained. `ObservableQuery.refetch` and `reobserve` also return promises with `.retain()` to keep their requests running when the observable stops needing them.

```ts
const pending = execute({ variables: { id } }).retain();
const result = await pending;
```

(client-v4-migration) Unmounting the component aborts an in-flight execution with `AbortError` unless its promise was retained. The hook result reflects only the most recent execution, even if an earlier retained promise later resolves.

### Updated lazy-query polling — 4.2.0

Starting in 4.2.1, `useLazyQuery` applies changes to `pollInterval` between renders.

### Updated variables during an in-flight lazy query — 2026-09-apollo-client-release-notes

Starting in 4.3.1, if you call `execute({ variables })` with different variables while a `useLazyQuery` request is in flight, the hook rerenders with the new `variables` before the new request completes.

## Preloading, Suspense, and pagination

### Waiting for a preloaded query — 3.14.0

Use `preloadQuery.toPromise(queryRef)` to wait for a preloaded query. The instance method `queryRef.toPromise()` is deprecated in 3.14.0 and removed in 4.0.

```ts
const queryRef = preloadQuery(GET_TODOS);
await preloadQuery.toPromise(queryRef);
```

### Pagination options passed to `fetchMore` — 4.0.0

`fetchMore` inherits the watched query's options even when you supply a different `query`, with variables shallowly merged only when you omit `query`. Its `errorPolicy` defaults independently to `"none"`, so pass `errorPolicy: "all"` to `fetchMore` itself if it should accept partial data alongside errors.

### Remounting a reader for a skipped background query (4.3.7) — 2026-11-apollo-client-release-notes

When a skipped `useBackgroundQuery` is re-enabled in the same render that remounts its `useReadQuery` consumer, the reader resumes normally. This sequence previously could throw `AbortError`.

### Chained pagination in React transitions (4.3.7) — 2026-11-apollo-client-release-notes

With `useSuspenseQuery`, chain `fetchMore()` from the promise returned by `refetch()` or another `fetchMore()` inside a React transition. The transition's `isPending` stays true until the next page is available.

## Mutations and subscription lifecycle

### Exceptions in mutation completion callbacks — 3.13.0

Exceptions thrown by `useMutation`’s `onCompleted` reject the promise returned by the mutate function and bypass the hook’s `onError`. Handle them where you await the mutation.

### `useMutation` result tracking without `ignoreResults` — 3.13.0

The `ignoreResults` option is deprecated. To trigger a mutation without synchronizing its result with component state, get the client from `useApolloClient()` and call `client.mutate({ mutation, variables })` directly.

### Per-call mutation context — 4.1.0

The mutate function from `useMutation` accepts a `context` callback that receives the hook's configured context and returns the context for that call.

```ts
function useSaveItem() {
  const [mutate] = useMutation(SAVE_ITEM, { context: { source: "editor" } });
  return () => mutate({ context: (context) => ({ ...context, audit: true }) });
}
```

### `subscribeToMore` callback variable types — 3.13.0

In `subscribeToMore({ updateQuery })`, the `variables` property of the callback’s second argument is now typed as the variables of the watched query. The top-level `subscribeToMore` option `variables` still supplies the subscription variables.

### Core subscription lifecycle — 4.0.0

`client.subscribe()` starts the transport when you subscribe to its observable, and errors now arrive on `result.error` in `next`. A transport failure that ends the connection emits the error result before `complete`.

### Shared subscriptions, restarts, and initial values — 4.0.0, client-v4-migration

(4.0.0) Identical subscriptions can share a connection even after results have arrived. `observable.restart()` restarts that shared connection for all subscribers, and `context: { queryDeduplication: false }` requests a separate connection.

(client-v4-migration) A subscriber joining an existing deduplicated subscription waits for the next server emission. If the operation relies on the server sending an initial value upon connection, opt out of deduplication for that operation.

## Cache reads, writes, policies, and diagnostics

### Type-safe previous data in `ObservableQuery.updateQuery` — 3.13.0

Read `previousData` and `complete` from the callback’s second argument. `complete` narrows `previousData` to `TData` when true and to `DeepPartial<TData> | undefined` when false. The deprecated first argument can contain partial data despite its type, and returning `undefined` now type-checks as a way to skip the update.

```ts
observableQuery.updateQuery((_previous, { complete, previousData }) => {
  if (!complete) return;
  return { ...previousData, todos: [] };
});
```

### Resetting document caches during garbage collection — 3.14.0

`cache.gc()` now clears the `addTypenameTransform` and fragment caches only when you opt into a result cache reset.

```ts
cache.gc({ resetResultCache: true });
```

### Field policies inherited from supertypes — 3.14.0

A subtype's field policy override now leaves the supertype's field policy intact.

### Document transforms on cache reads — 4.0.0

`client.readQuery`, `client.readFragment`, `client.watchFragment`, `useFragment`, and `useSuspenseFragment` now apply document transforms. Use the corresponding `cache` methods to read the document directly.

### Empty results from `cache.diff` — 4.0.0

Check `diff.result` for `null` when the cache can fulfill none of the requested fields with `returnPartialData: true`, or when it cannot fulfill the entire document with `returnPartialData: false`. Custom cache implementations need to return `null` in these cases as well.

### Cache merge extensions — 4.1.0

Field policy `merge` functions receive GraphQL response extensions through their third argument's `extensions` field. Pass `extensions` to `cache.write`, `cache.writeQuery`, or `client.writeQuery` to supply that metadata for a manual write.

### Stream metadata for custom caches — 4.1.0

Custom caches can use the exposed `ExtensionsWithStreamInfo` type for the extensions on `Cache.writeQuery`, `Cache.write`, and `Cache.update`. Stream metadata is carried as a `WeakRef`, so dereference it before use.

### Partial array field reads — 4.1.0

`InMemoryCache` preserves explicit `undefined` entries returned by an array field's `read` function. Return those entries to mark missing items as partial data and allow a fetch for the full list.

### Optimistic client cache reads — 4.2.0

Starting in 4.2.4, `client.readQuery` and `client.readFragment` honor `optimistic: true` in the options object.

### Masked data identity on refetch — 4.2.0

Starting in 4.2.2, refetching preserves the masked data reference when the new result is deeply equal to the previous one.

### Partial cache readback warning (4.2.11) — 4.2.10

In development, the client warns when it writes a network result to the cache and reads back a partial result. Check field-policy `merge` and `read` functions for missing fields, since a partial readback prevents the client from applying the cache result to the network data.

### Cache watch cleanup after an immediate broadcast error (4.3.4) — 2026-10-apollo-client-release-notes

If the first broadcast from `cache.watch` with `immediate: true` throws, the cache unregisters the watch. Later broadcasts skip the failed registration.

### Missing possible types warning (4.3.6) — 2026-11-apollo-client-release-notes

The cache warns when missing `possibleTypes` configuration could cause data loss.

## Incremental delivery and merging

### Multipart query deduplication — 3.13.0

Identical queries remain eligible for in-flight deduplication until the final chunk of a multipart response arrives. That includes queries that start after the initial payload of a response using `@defer`.

### Loading during deferred delivery — 4.0.0

A query receiving `@defer` payloads reports `NetworkStatus.streaming` and keeps `loading: true` until delivery finishes. Use `dataState === "streaming"` to detect the phase in which some data is already available.

### Incremental array replacement — 4.1.0

A shorter array from a deferred payload replaces the cached array without retaining trailing items. For `@stream`, the default merge truncates the array on the last chunk when stream metadata is available. The legacy handler truncates on the first chunk.

### Repeated list selections during deferred delivery (4.3.4) — 2026-10-apollo-client-release-notes

`GraphQL17Alpha9Handler` merges the results of repeated selections of the same list field while an unrelated `@defer` boundary is pending. This preserves fields requested by only one selection.

### Stream metadata on aliased paths (4.3.4) — 2026-10-apollo-client-release-notes

Custom field-policy `merge` functions receive `streamFieldInfo` for `@stream` payloads even when a field in the path has an alias.

### Missing-field diagnostics for deferred selections (4.3.4) — 2026-10-apollo-client-release-notes

When a parent field is selected both inside and outside a deferred fragment, cache writes suppress `Missing field` logs for fields whose `@defer` boundary is still pending.

### Data state after incremental errors (4.3.4) — 2026-10-apollo-client-release-notes

With `Defer20220824Handler`, `dataState` stays `"streaming"` when an incremental error arrives during ongoing delivery.

## Custom scalar serialization and coercion

### Custom scalars in variables and cache keys (4.3.5) — 2026-10-apollo-client-release-notes

Custom scalar values that need serialization before they can be represented as JSON work in operation `variables` and cache key fields. The client handles serialization for cache writes and `cache.identify`.

### Custom scalars in uncached subscriptions (4.3.5) — 2026-10-apollo-client-release-notes

Subscription results parse custom scalar fields even with `fetchPolicy: "no-cache"`, so subscribers receive the parsed values when bypassing the cache.

### Custom scalars in mutation callbacks (4.3.6) — 2026-11-apollo-client-release-notes

Mutation callbacks supplied as `refetchQueries`, `updateQueries`, and `update` receive mutation results with custom scalar values already coerced.

### Custom scalars in uncached mutations (4.3.6) — 2026-11-apollo-client-release-notes

Mutations with `fetchPolicy: "no-cache"` coerce custom scalar fields in their results.
