# Apollo Client and React

## Migration, construction, and build configuration

### Migration codemod

*Apollo Client; source batch: client-v4-migration.*

The codemod requires a Node.js release that can load ES modules through `require()`. Run the TypeScript and TSX parsers separately, and repeat `--codemod` to select individual passes. Imports redirected to `@apollo/client/v4-migration` carry migration instructions in their type declarations and throw if used at runtime.

```sh
npx @apollo/client-codemod-migrate-3-to-4 --parser ts --extensions ts src
npx @apollo/client-codemod-migrate-3-to-4 --parser tsx --extensions tsx src
npx @apollo/client-codemod-migrate-3-to-4 --codemod imports --codemod links src
```

### Constructor options

*Apollo Client; source batch: client-v4-migration.*

Move the top-level `name` and `version` to `clientAwareness: { name, version }`, and replace `connectToDevTools: true` with `devtools: { enabled: true }`. A custom transport needs a `ClientAwarenessLink` paired with a compatible terminating link to send the client name and version.

### Type parameters on clients and caches

*Apollo Client; source batch: client-v4-migration.*

Drop `TCacheShape` from `ApolloClient` and `TSerialized` from `ApolloCache`. APIs that used those parameters now use `unknown`.

### Build targets and development mode

*Apollo Client; source batch: client-v4-migration.*

The build targets `since 2023, node >= 20, not dead` and ships no polyfills. Build tools select development code via the `development` export condition, with the global `__DEV__` flag as a fallback for tools without export-condition support.

### Codemod templates for TypeScript augmentation

*Apollo Client; source batch: client-v4-migration-update-2.*

The `clientSetup` pass emits commented `TypeOverrides` templates for incremental response types and, when `dataMasking: true` is present, masking types. Copy the applicable declarations into a project `.d.ts` file to activate them.

### GraphQL 17 peer dependency

*Apollo Client; source batch: 4.2.0.*

Starting in 4.2.3, `graphql` v17 is a supported peer dependency.

## Errors, observables, and result contracts

### Error classes and result fields

*Apollo Client; source batch: client-v4-migration.*

Operation results use one `error` field, and `ApolloError` is removed. Use `CombinedGraphQLErrors.is(error)` or `CombinedProtocolErrors.is(error)` before reading the matching class's `error.errors` array, and read ordinary network errors directly. `ServerError` and `ServerParseError` also provide static `.is()` guards.

### Normalization of thrown values

*Apollo Client; source batch: client-v4-migration.*

Error-like values with `name` and `message` pass through, strings become `Error` messages, and other thrown values become `UnconventionalError` instances carrying the original value in `cause`.

### Error policy and watched query recovery

*Apollo Client; source batch: client-v4-migration.*

Network failures now follow `errorPolicy` for promise APIs, and `useLazyQuery` execution applies the same policy to GraphQL and network failures. `"none"` rejects, `"all"` resolves with `result.error`, and `"ignore"` resolves with the error suppressed. Network failures yield `data: undefined` when the promise resolves. A watched query delivers errors through `next(result)` and stays subscribed so it can recover on refetch.

### Network status with `errorPolicy: "all"`

*Apollo Client; source batch: 3.13.0.*

Starting in 3.13.3, a result containing errors has `networkStatus: NetworkStatus.error` under `errorPolicy: "all"`. This applies to `ObservableQuery.getCurrentResult()`, `useQuery`, and `useLazyQuery`, including when the result also has data.

### Promise-based query results

*Apollo Client; source batch: 4.0.0.*

Read `loading`, `networkStatus`, and `partial` from the watched query result. Promise results from `client.query`, `refetch`, `reobserve`, `fetchMore`, and `useLazyQuery` execution no longer include those fields.

### ObservableQuery and RxJS

*Apollo Client; source batch: client-v4-migration.*

`ObservableQuery` supports `subscribe` and `pipe` but no longer extends `Observable`. Adapt it with `from(observableQuery)` from `rxjs` for helpers that require an RxJS observable, such as `firstValueFrom`.

### Removed observable helpers

*Apollo Client; source batch: client-v4-migration-update-2.*

Replace the old `fromError(err)`, `fromPromise(promise)`, and `toPromise(observable)` utilities with `throwError(() => err)`, `from(promise)`, and `firstValueFrom(observable)` from `rxjs`, respectively.

### Parsing the response from `ServerError`

*Apollo Client; source batch: client-v4-migration-update-2.*

Replace reads of the removed `ServerError.result` with `JSON.parse(error.bodyText)` when you need the response JSON. Handle parse failures because the response can contain non-JSON text.

### Result properties deprecated for 4.0

*Apollo Client; source batch: 3.14.0.*

Check TypeScript's `@deprecated` annotations on properties returned by query APIs such as `client.query` and `ObservableQuery.refetch`, as well as by `client.mutate` and `client.subscribe`. The annotations identify result properties removed in 4.0.

## Watched queries, refetching, and pagination

### Type-safe previous data in `ObservableQuery.updateQuery`

*Apollo Client; source batch: 3.13.0.*

Read `previousData` and `complete` from the callback’s second argument. `complete` narrows `previousData` to `TData` when true and to `DeepPartial<TData> | undefined` when false. The deprecated first argument can contain partial data despite its type, and returning `undefined` now type-checks as a way to skip the update.

```ts
observableQuery.updateQuery((_previous, { complete, previousData }) => {
  if (!complete) return;
  return { ...previousData, todos: [] };
});
```

### Refetch fetch policy

*Apollo Client; source batch: 3.13.0.*

Starting in 3.13.1, `ObservableQuery.refetch()` uses `network-only` for queries configured with `cache-and-network`.

### Active queries before subscription

*Apollo Client; source batch: 3.13.0.*

Starting in 3.13.6, an `ObservableQuery` created by `useQuery` becomes eligible for active-query operations only after its first subscription.

### `standby` with `client.query`

*Apollo Client; source batch: 3.14.0.*

`client.query` now warns when called with `fetchPolicy: "standby"`. Use a different fetch policy for one-shot queries.

### Rerendering with changed `useQuery` options

*Apollo Client; source batch: 4.0.0.*

Only a change to `query`, `variables`, `skip`, or a transition into or out of `fetchPolicy: "standby"` triggers `reobserve` on rerender. Other option changes take effect on the next cache update or fetch.

### Refetch eligibility for watched queries

*Apollo Client; source batch: 4.0.0.*

Subscribed queries that are skipped or in `standby` are classified as inactive, and a query with an in-flight request initiated through `reobserve` is temporarily tracked even without subscribers. Starting in 4.0.11, `client.refetchQueries` excludes queries initialized with `skipToken` or `useLazyQuery` until they first execute, with that exclusion also applying when `defaultOptions.watchQuery` is configured starting in 4.0.13.

### Refetching a query created with `skip: true`

*Apollo Client; source batch: client-v4-migration-update-2.*

A query created with `skip: true` already has its options, so `client.refetchQueries({ include: [GET_ITEM] })` can fetch it by document before its first hook execution. Supply any required variables in the hook options if you intend to use this behavior.

### Cache-only watched queries

*Apollo Client; source batch: 4.0.0.*

A `cache-only` cache miss starts at `loading: false` and `NetworkStatus.ready`. Cache-only queries cannot poll, are skipped by automatic refetches, and throw if you call `fetchMore` on them.

### Pagination options passed to `fetchMore`

*Apollo Client; source batch: 4.0.0.*

`fetchMore` inherits the watched query's options even when you supply a different `query`, with variables shallowly merged only when you omit `query`. Its `errorPolicy` defaults independently to `"none"`, so pass `errorPolicy: "all"` to `fetchMore` itself if it should accept partial data alongside errors.

### Variables set to `undefined`

*Apollo Client; source batch: 4.0.0.*

A variable whose value is `undefined` now uses its GraphQL document default if one is declared. Pass `variables: undefined` to `reobserve` to clear the previous variable values and return to the document defaults.

### Watched query loading notifications

*Apollo Client; source batch: client-v4-migration.*

`notifyOnNetworkStatusChange` now defaults to `true`, and `watchQuery` can emit an initial `loading: true` result when the cache cannot fulfill the query. Set `defaultOptions: { watchQuery: { notifyOnNetworkStatusChange: false } }` on the client to restore the previous notification default.

### Explicit refetches of standby queries

*Apollo Client; source batch: client-v4-migration.*

`client.refetchQueries({ include: ["GetTodos"] })` can now refetch a subscribed standby query. To skip it, pass `onQueryUpdated: (query) => query.options.fetchPolicy !== "standby"`.

### Masked data identity on refetch

*Apollo Client; source batch: 4.2.0.*

Starting in 4.2.2, refetching preserves the masked data reference when the new result is deeply equal to the previous one.

## Lazy queries and retained requests

### Keeping a lazy query running

*Apollo Client; source batch: 4.0.0.*

Starting another execution of the same `useLazyQuery` rejects the earlier execution with `AbortError` unless it was retained. `ObservableQuery.refetch` and `reobserve` also return promises with `.retain()` to keep their requests running when the observable stops needing them.

```ts
const pending = execute({ variables: { id } }).retain();
const result = await pending;
```

### Lazy query execution options

*Apollo Client; source batch: client-v4-migration.*

Pass `variables` and `context` only to `execute({ variables, context })`, and pass options such as `fetchPolicy` to `useLazyQuery`. Rerendering with new options takes effect on the next execution, and a policy applied by `nextFetchPolicy` carries over to subsequent executions. Calling `execute()` during render throws, so use `useQuery` for queries that run during render or SSR.

### Lazy query unmounts and retained results

*Apollo Client; source batch: client-v4-migration.*

Unmounting the component aborts an in-flight execution with `AbortError` unless its promise was retained. The hook result reflects only the most recent execution, even if an earlier retained promise later resolves.

### Updated lazy-query polling

*Apollo Client; source batch: 4.2.0.*

Starting in 4.2.1, `useLazyQuery` applies changes to `pollInterval` between renders.

### Updated variables during an in-flight lazy query

*Apollo Client; source batch: 2026-09-apollo-client-release-notes.*

Starting in 4.3.1, if you call `execute({ variables })` with different variables while a `useLazyQuery` request is in flight, the hook rerenders with the new `variables` before the new request completes.

## Fragments, Suspense, and preloading

### Suspense-aware fragment reads

*Apollo Client; source batch: 3.13.0.*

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

### Waiting for a preloaded query

*Apollo Client; source batch: 3.14.0.*

Use `preloadQuery.toPromise(queryRef)` to wait for a preloaded query. The instance method `queryRef.toPromise()` is deprecated in 3.14.0 and removed in 4.0.

```ts
const queryRef = preloadQuery(GET_TODOS);
await preloadQuery.toPromise(queryRef);
```

### Fragment sources

*Apollo Client; source batch: 4.1.0.*

Use `from` to select the source entity in `readFragment`, `watchFragment`, and `updateFragment`. Pass an array as `from` to `useFragment`, `useSuspenseFragment`, or `client.watchFragment` to apply the same fragment to several entities. The resulting `data` array follows the input order.

```ts
const { data } = useFragment({ fragment: ITEM_DETAILS, from: [item1, item2] });
```

### Nullable fragment watches

*Apollo Client; source batch: 4.1.0.*

With `from: null`, `client.watchFragment` and `cache.watchFragment` emit `{ data: null, dataState: "complete", complete: true }`.

### Synchronous fragment watch results

*Apollo Client; source batch: 4.1.0.*

Call `getCurrentResult()` on the observable from `client.watchFragment` or `cache.watchFragment` to read the current fragment result synchronously.

### Queries with all fields skipped

*Apollo Client; source batch: 4.1.0.*

When directives skip every field, the query returns `{}` in place of `null`. `useSuspenseQuery` can now complete in this case.

### Required variables in `useFragment` (4.3.5)

*Apollo Client; source batch: 2026-10-apollo-client-release-notes.*

Pass `variables` to `useFragment` when the fragment has required variables. The hook now enforces the same requirement as `useSuspenseFragment`.

### Remounting a reader for a skipped background query (4.3.7)

*Apollo Client; source batch: 2026-11-apollo-client-release-notes.*

When a skipped `useBackgroundQuery` is re-enabled in the same render that remounts its `useReadQuery` consumer, the reader resumes normally. This sequence previously could throw `AbortError`.

### Chained pagination in React transitions (4.3.7)

*Apollo Client; source batch: 2026-11-apollo-client-release-notes.*

With `useSuspenseQuery`, chain `fetchMore()` from the promise returned by `refetch()` or another `fetchMore()` inside a React transition. The transition's `isPending` stays true until the next page is available.

## Mutations and custom scalars

### Exceptions in mutation completion callbacks

*Apollo Client; source batch: 3.13.0.*

Exceptions thrown by `useMutation`’s `onCompleted` reject the promise returned by the mutate function and bypass the hook’s `onError`. Handle them where you await the mutation.

### `useMutation` result tracking without `ignoreResults`

*Apollo Client; source batch: 3.13.0.*

The `ignoreResults` option is deprecated. To trigger a mutation without synchronizing its result with component state, get the client from `useApolloClient()` and call `client.mutate({ mutation, variables })` directly.

### Per-call mutation context

*Apollo Client; source batch: 4.1.0.*

The mutate function from `useMutation` accepts a `context` callback that receives the hook's configured context and returns the context for that call.

```ts
function useSaveItem() {
  const [mutate] = useMutation(SAVE_ITEM, { context: { source: "editor" } });
  return () => mutate({ context: (context) => ({ ...context, audit: true }) });
}
```

### Custom scalars in variables and cache keys (4.3.5)

*Apollo Client; source batch: 2026-10-apollo-client-release-notes.*

Custom scalar values that need serialization before they can be represented as JSON work in operation `variables` and cache key fields. The client handles serialization for cache writes and `cache.identify`.

### Custom scalars in mutation callbacks (4.3.6)

*Apollo Client; source batch: 2026-11-apollo-client-release-notes.*

Mutation callbacks supplied as `refetchQueries`, `updateQueries`, and `update` receive mutation results with custom scalar values already coerced.

### Custom scalars in uncached mutations (4.3.6)

*Apollo Client; source batch: 2026-11-apollo-client-release-notes.*

Mutations with `fetchPolicy: "no-cache"` coerce custom scalar fields in their results.

## Type inference and data masking

### Allowed data states in query types

*Apollo Client; source batch: 4.0.0.*

Pass the original data type and specify allowed states separately. For example, `QueryRef<TData, TVariables, "complete" | "streaming" | "partial">` allows partial data, while the default `QueryRef` only allows complete and streaming data.

### GraphQL Codegen masking types

*Apollo Client; source batch: 4.0.0.*

Opt into GraphQL Codegen's masking types through `TypeOverrides`. Without this opt-in, masking type helpers default to identity types.

```ts
import { GraphQLCodegenDataMasking } from "@apollo/client/masking";

declare module "@apollo/client" {
  interface TypeOverrides extends GraphQLCodegenDataMasking.TypeOverrides {}
}
```

### Declared default options, constructors, and result types

*Apollo Client; source batches: client-v4-migration, client-v4-migration-update-2.*

Starting in 4.2, declare defaults for `errorPolicy` and `returnPartialData` when setting them in `defaultOptions`. Augment `ApolloClient.DeclareDefaultOptions.WatchQuery` for watched queries and React hooks, and use its `Query` and `Mutate` interfaces for the corresponding one-shot methods. A required declared property opts into modern signatures, which infer generics from the document.

```ts
import "@apollo/client";

declare module "@apollo/client" {
  namespace ApolloClient {
    namespace DeclareDefaultOptions {
      interface WatchQuery {
        errorPolicy: "all";
      }
    }
  }
}
```

In 4.2, a required property in `DeclareDefaultOptions` also requires the corresponding value in the constructor’s `defaultOptions`. If the declaration contains only optional properties, hooks and methods still use classic signatures by default.

### Signature style overrides

*Apollo Client; source batch: 4.2.0.*

Set `TypeOverrides.signatureStyle` to `"modern"` to opt in without declaring a required default. Modern signatures reject explicit type arguments, while forcing `"classic"` keeps those deprecated overloads available and leaves declared defaults out of result types.

```ts
import "@apollo/client";

declare module "@apollo/client" {
  export interface TypeOverrides {
    signatureStyle: "modern";
  }
}
```

### Default options across multiple clients

*Apollo Client; source batch: 4.2.0.*

Declare a union of the defaults your clients actually use. Make a property optional if some clients omit it, in which case modern result types also account for the built-in default (for example, `errorPolicy?: "all" | "ignore"` includes the `"none"` result case).

### Query data under `errorPolicy: "none"`

*Apollo Client; source batch: 4.2.0.*

A successful `client.query` result types `data` as `TData` when the effective error policy is `"none"`, removing the extra `undefined` case.

### Mutation results by error policy

*Apollo Client; source batch: 4.2.0.*

Modern `client.mutate` and `useMutation` account for the declared mutation default and explicit policy overrides in their result types. In the resolved `ApolloClient.MutateResult<TData, TErrorPolicy>`, `"none"` has `data: TData`, `"all"` allows `data: TData | undefined` and `error?: ErrorLike`, and `"ignore"` allows undefined data and suppresses the error, including in the hook result.

### Preloaded query data states

*Apollo Client; source batch: 4.2.0.*

`preloadQuery` from `createQueryPreloader` uses the declared watch-query defaults when inferring its `PreloadedQueryRef` data states. A declared `errorPolicy: "all"`, for example, allows `"empty"` alongside `"complete"` and `"streaming"`.

### Types from typed GraphQL documents

*Apollo Client; source batch: 4.1.0.*

Use `FragmentType<typeof ITEM_DETAILS>` to type a masked fragment value directly from its typed document. Use `QueryRef.ForQuery<typeof GET_ITEMS>` to derive a query reference type from its typed query document.

### Partial array element types

*Apollo Client; source batch: 4.1.0.*

`DeepPartial<T[]>` now evaluates to `DeepPartial<T>[]`, replacing the previous `DeepPartial<T | undefined>[]` element typing.

### Public cache policy types

*Apollo Client; source batch: 4.2.0.*

Starting in 4.2.5, `KeyArgsFunction` and `RelayFieldPolicy` are publicly exported types.

### Mutation return types with optimistic responses

*Apollo Client; source batch: 4.2.10.*

Passing `optimisticResponse` to `client.mutate` now preserves the return type inferred from the mutation and its effective `errorPolicy`.

### Query result inference with literal variable types

*Apollo Client; source batch: 4.2.10.*

A query typed as `TypedDocumentNode<Data, { type: "main" }>` now retains the literal values passed for `returnPartialData` and `errorPolicy` during inference, so `data` and `dataState` reflect those options.

### Unknown options in modern TypeScript signatures

*Apollo Client; source batch: 4.2.10.*

TypeScript now rejects an unrecognized option name in an options object passed to a modern signature, even when the object also contains a recognized option.

### Error policy in refetch, pagination, and lazy query promises

*Apollo Client; source batch: 4.2.10.*

The resolved `data` and `error` types of `refetch`, `fetchMore`, and `useLazyQuery`’s `execute` now reflect the applicable `errorPolicy`.

### Generated React hooks

*Apollo Client; source batch: client-v4-migration-update-2.*

Hooks generated by `@graphql-codegen/typescript-react-apollo` omit the overloads needed for v4’s more precise typing. Generate typed operation documents and pass them to the library hooks directly, for example `useQuery(GetItemDocument)` with `useQuery` imported from `@apollo/client/react`.

### Data state for uncached queries (4.3.6)

*Apollo Client; source batch: 2026-11-apollo-client-release-notes.*

With `fetchPolicy: "no-cache"`, the `dataState` type excludes `"partial"` even when `returnPartialData` is `true`. This applies to `useQuery`, `useLazyQuery`, `useSuspenseQuery`, `useBackgroundQuery`, `useLoadableQuery`, and `preloadQuery` from `createQueryPreloader`.

## Links and HTTP transport

### HTTP response media type

*Apollo Client; source batch: 4.0.0.*

`HttpLink` and `BatchHttpLink` default to `Accept: application/graphql-response+json,application/json;q=0.9`. For HTTP error statuses, `application/graphql-response+json` can still carry a GraphQL result, while `application/json` or an absent content type produces a `ServerError` whose `bodyText` holds the raw response.

### Client library identification on HTTP requests

*Apollo Client; source batch: 4.0.0.*

`HttpLink` and `BatchHttpLink` send `extensions.clientLibrary` with the library name and version by default, and `includeExtensions` now defaults to `true`. Pass `enhancedClientAwareness: { transport: false }` to the client or HTTP link to disable this metadata.

### Enhanced client awareness over HTTP headers

*Apollo Client; source batch: 4.1.0.*

Set `enhancedClientAwareness: { transport: "headers" }` in the client or HTTP link options to send enhanced client awareness metadata as HTTP headers.

### Multipart HTTP response bodies

*Apollo Client; source batch: 4.0.0.*

Custom `fetch` implementations must return a WHATWG `ReadableStream` as `Response.body` for multipart responses. A connection that closes before the final multipart boundary now produces an error.

### Direct link execution and operation context

*Apollo Client; source batch: 4.0.0.*

Pass the initiating client as the third argument to `ApolloLink.execute`. The operation derives `operationName` and `operationType` from the document, exposes the cache through `operation.client.cache`, and returns a frozen context from `getContext()` that you can update through `setContext()`.

```ts
ApolloLink.execute(link, { query, context }, { client });
```

### Typed context across links

*Apollo Client; source batch: 4.0.0.*

Replace `TContext` type arguments by augmenting `DefaultContext` for the application. Extend a link's `ContextOptions` to include the fields that link reads.

```ts
import { HttpLink } from "@apollo/client";

declare module "@apollo/client" {
  interface DefaultContext extends HttpLink.ContextOptions {
    requestId?: string;
  }
}
```

### Persisted query retry and disable callbacks

*Apollo Client; source batch: 4.0.0.*

`PersistedQueryLink` passes `error` and `result` to both `retry` and `disable`. Migrate checks for `graphQLErrors` and `networkError` to checks on `error`, and read the GraphQL response from `result`.

### Detecting link errors

*Apollo Client; source batch: 4.0.0.*

Use `LinkError.is(error)` from `@apollo/client` to detect errors that originated in the link chain, including custom errors.

### Link composition

*Apollo Client; source batch: client-v4-migration.*

`from`, `concat`, and `split` take `ApolloLink` instances, so wrap bare request handlers with `new ApolloLink(handler)`. Use `ApolloLink.from([firstLink, secondLink])` in place of the deprecated static `concat`; instance `firstLink.concat(secondLink, thirdLink)` accepts multiple links.

### Context link callback

*Apollo Client; source batch: client-v4-migration.*

When replacing `setContext` with `SetContextLink` from `@apollo/client/link/context`, swap the callback arguments to `new SetContextLink((prevContext, operation) => ({ /* context updates */ }))`. The codemod leaves this change to you.

### Error link callback

*Apollo Client; source batch: client-v4-migration.*

Construct `new ErrorLink(({ error, result }) => { /* handle error */ })` using `ErrorLink` from `@apollo/client/link/error`. The callback receives the unified `error` and the GraphQL response under `result`, formerly `response`.

### Link operation metadata

*Apollo Client; source batch: client-v4-migration.*

Anonymous operations now have `operation.operationName === undefined`. Replace the removed `operation.getContext().getCacheKey(object)` with `operation.client.cache.identify(object)`.

### UTF-8 across multipart response chunks (4.2.12)

*Apollo Client; source batch: 4.2.10.*

Multipart responses now preserve multibyte UTF-8 characters when a character’s bytes arrive in different chunks.

### Batching persisted and non-persisted queries (4.3.8)

*Apollo Client; source batch: 2026-11-apollo-client-release-notes.*

Set `batchHybridRequests: true` on `BatchHttpLink` to send persisted and non-persisted queries in the same HTTP batch.

```ts
import { BatchHttpLink } from "@apollo/client/link/batch-http";

const link = new BatchHttpLink({ uri: "/graphql", batchHybridRequests: true });
```

## Incremental delivery and streaming

### Multipart query deduplication

*Apollo Client; source batch: 3.13.0.*

Identical queries remain eligible for in-flight deduplication until the final chunk of a multipart response arrives. That includes queries that start after the initial payload of a response using `@defer`.

### Incremental delivery setup

*Apollo Client; source batch: client-v4-migration.*

For the `@defer` wire format used in v3, import `Defer20220824Handler` from `@apollo/client/incremental` and configure `new ApolloClient({ cache, link, incrementalHandler: new Defer20220824Handler() })` to enable it at runtime.

### Loading during deferred delivery

*Apollo Client; source batch: 4.0.0.*

A query receiving `@defer` payloads reports `NetworkStatus.streaming` and keeps `loading: true` until delivery finishes. Use `dataState === "streaming"` to detect the phase in which some data is already available.

### Incremental payload types for links

*Apollo Client; source batch: 4.0.0.*

When using `Defer20220824Handler` (also exported as `GraphQL17Alpha2Handler`), opt in to its chunk types if your links need to type incremental payloads in `ApolloLink.Result`.

```ts
import { Defer20220824Handler } from "@apollo/client/incremental";

declare module "@apollo/client" {
  interface TypeOverrides extends Defer20220824Handler.TypeOverrides {}
}
```

### Incremental link type imports

*Apollo Client; source batch: client-v4-migration-update-2.*

Replace `ExecutionPatchInitialResult`, `ExecutionPatchIncrementalResult`, `ExecutionPatchResult`, and `IncrementalPayload` with `Defer20220824Handler.InitialResult`, `.SubsequentResult`, `.Chunk`, and `.IncrementalDeferPayload`, respectively. Import `Defer20220824Handler` and the replacement for `Path`, `Incremental.Path`, through `@apollo/client/incremental`.

### GraphQL.js alpha 9 client handler

*Apollo Client; source batch: 4.1.0.*

Use `GraphQL17Alpha9Handler` for `@defer` with a server that implements the GraphQL.js 17 alpha 9 wire format. Keep `Defer20220824Handler` for Router.

```ts
import { GraphQL17Alpha9Handler } from "@apollo/client/incremental";

const client = new ApolloClient({
  cache,
  link,
  incrementalHandler: new GraphQL17Alpha9Handler(),
});
```

### Stream support in legacy handlers

*Apollo Client; source batch: 4.1.0.*

`Defer20220824Handler` and its alias `GraphQL17Alpha2Handler` now handle `@stream`. A query that uses `@stream` throws if no incremental handler is configured. With the legacy handler, an error that bubbles to a streamed field's boundary stops subsequent chunks from updating that field.

### Incremental array replacement

*Apollo Client; source batch: 4.1.0.*

A shorter array from a deferred payload replaces the cached array without retaining trailing items. For `@stream`, the default merge truncates the array on the last chunk when stream metadata is available. The legacy handler truncates on the first chunk.

### Repeated list selections during deferred delivery (4.3.4)

*Apollo Client; source batch: 2026-10-apollo-client-release-notes.*

`GraphQL17Alpha9Handler` merges the results of repeated selections of the same list field while an unrelated `@defer` boundary is pending. This preserves fields requested by only one selection.

### Stream metadata on aliased paths (4.3.4)

*Apollo Client; source batch: 2026-10-apollo-client-release-notes.*

Custom field-policy `merge` functions receive `streamFieldInfo` for `@stream` payloads even when a field in the path has an alias.

### Missing-field diagnostics for deferred selections (4.3.4)

*Apollo Client; source batch: 2026-10-apollo-client-release-notes.*

When a parent field is selected both inside and outside a deferred fragment, cache writes suppress `Missing field` logs for fields whose `@defer` boundary is still pending.

### Data state after incremental errors (4.3.4)

*Apollo Client; source batch: 2026-10-apollo-client-release-notes.*

With `Defer20220824Handler`, `dataState` stays `"streaming"` when an incremental error arrives during ongoing delivery.

## Cache policies and local state

### Resetting document caches during garbage collection

*Apollo Client; source batch: 3.14.0.*

`cache.gc()` now clears the `addTypenameTransform` and fragment caches only when you opt into a result cache reset.

```ts
cache.gc({ resetResultCache: true });
```

### `addTypename` deprecation warnings

*Apollo Client; source batch: 3.14.0.*

The `InMemoryCache` option and `MockedProvider` prop named `addTypename` now have deprecation warnings.

### Canonicalized result deprecation and removal

*Apollo Client; source batches: 3.14.0, client-v4-migration-update-2.*

Apollo Client 3.14.0 adds a runtime deprecation warning for `canonizeResults`.

Drop `canonizeResults` from query and cache options when upgrading to 4.0. Equal result objects that were previously canonicalized can now have different references.

### Field policies inherited from supertypes

*Apollo Client; source batch: 3.14.0.*

A subtype's field policy override now leaves the supertype's field policy intact.

### Local resolver context

*Apollo Client; source batch: 4.0.0.*

Install `LocalState` to use `@client` fields, including fields backed by cache policies. Resolver context now contains `requestContext`, `client` for access to `client.cache`, and `phase` (`"exports"` or `"resolve"`).

```js
import { LocalState } from "@apollo/client/local-state";

const localState = new LocalState({
  resolvers: {
    Query: {
      viewerLabel: (_parent, _args, { requestContext }) => requestContext.viewerLabel,
    },
  },
});
const client = new ApolloClient({ cache, link, localState });
```

### Local schema declarations on the constructor

*Apollo Client; source batch: client-v4-migration-update-2.*

Remove `typeDefs` from the client constructor. The codemod’s `clientSetup` pass drops that option when migrating local state.

### Document transforms on cache reads

*Apollo Client; source batch: 4.0.0.*

`client.readQuery`, `client.readFragment`, `client.watchFragment`, `useFragment`, and `useSuspenseFragment` now apply document transforms. Use the corresponding `cache` methods to read the document directly.

### Empty results from `cache.diff`

*Apollo Client; source batch: 4.0.0.*

Check `diff.result` for `null` when the cache can fulfill none of the requested fields with `returnPartialData: true`, or when it cannot fulfill the entire document with `returnPartialData: false`. Custom cache implementations need to return `null` in these cases as well.

### Local resolver registration

*Apollo Client; source batch: client-v4-migration.*

Call `client.localState.addResolvers(resolvers)` to register resolvers after startup. The old client methods `getResolvers` and `setResolvers` are removed.

### Local resolver results

*Apollo Client; source batch: client-v4-migration.*

A thrown field resolver error sets the field to `null` and adds a GraphQL error whose `extensions.localState` contains the resolver name and original cause. Return `null` explicitly to avoid the warning for `undefined`, and include `__typename` in objects returned for non-scalar selections, including objects in arrays.

### Local exports

*Apollo Client; source batch: client-v4-migration.*

Each `@export(as: "...")` must name a variable declared in the operation. In the resolver's `"exports"` phase, returning `undefined` omits an optional variable, while a nullish value for a required variable or a thrown resolver error causes a `LocalStateError`. Use `LocalStateError.is(error)` to narrow the error and inspect its `path`.

### Fragment matching for local fields

*Apollo Client; source batch: client-v4-migration.*

Replace client-side `fragmentMatcher` and `setLocalStateFragmentMatcher` with cache fragment matching. Configure `possibleTypes` for `InMemoryCache` and implement `fragmentMatches` on custom caches.

### Cache merge extensions

*Apollo Client; source batch: 4.1.0.*

Field policy `merge` functions receive GraphQL response extensions through their third argument's `extensions` field. Pass `extensions` to `cache.write`, `cache.writeQuery`, or `client.writeQuery` to supply that metadata for a manual write.

### Stream metadata for custom caches

*Apollo Client; source batch: 4.1.0.*

Custom caches can use the exposed `ExtensionsWithStreamInfo` type for the extensions on `Cache.writeQuery`, `Cache.write`, and `Cache.update`. Stream metadata is carried as a `WeakRef`, so dereference it before use.

### Cache-backed local fields

*Apollo Client; source batch: 4.1.0.*

A field policy's `read` function receives `undefined` for an uncached `@client` field, so it can supply a default argument. Custom caches can return `true` from `resolvesClientField` to let the cache supply the field value. Without a local resolver or a cache that can resolve the field, `LocalState` warns and falls back to `null`.

### Local fields with `no-cache`

*Apollo Client; source batch: 4.1.0.*

Use a local resolver for `@client` fields in queries with `fetchPolicy: "no-cache"`. `LocalState` skips cache reads for these queries and warns when the field has no local resolver.

### Partial array field reads

*Apollo Client; source batch: 4.1.0.*

`InMemoryCache` preserves explicit `undefined` entries returned by an array field's `read` function. Return those entries to mark missing items as partial data and allow a fetch for the full list.

### Optimistic client cache reads

*Apollo Client; source batch: 4.2.0.*

Starting in 4.2.4, `client.readQuery` and `client.readFragment` honor `optimistic: true` in the options object.

### Partial cache readback warning (4.2.11)

*Apollo Client; source batch: 4.2.10.*

In development, the client warns when it writes a network result to the cache and reads back a partial result. Check field-policy `merge` and `read` functions for missing fields, since a partial readback prevents the client from applying the cache result to the network data.

### Cache watch cleanup after an immediate broadcast error (4.3.4)

*Apollo Client; source batch: 2026-10-apollo-client-release-notes.*

If the first broadcast from `cache.watch` with `immediate: true` throws, the cache unregisters the watch. Later broadcasts skip the failed registration.

### Missing possible types warning (4.3.6)

*Apollo Client; source batch: 2026-11-apollo-client-release-notes.*

The cache warns when missing `possibleTypes` configuration could cause data loss.

## Subscriptions and shared connections

### `subscribeToMore` callback variable types

*Apollo Client; source batch: 3.13.0.*

In `subscribeToMore({ updateQuery })`, the `variables` property of the callback’s second argument is now typed as the variables of the watched query. The top-level `subscribeToMore` option `variables` still supplies the subscription variables.

### Core subscription lifecycle

*Apollo Client; source batch: 4.0.0.*

`client.subscribe()` starts the transport when you subscribe to its observable, and errors now arrive on `result.error` in `next`. A transport failure that ends the connection emits the error result before `complete`.

### Restarting a shared subscription

*Apollo Client; source batch: 4.0.0.*

Identical subscriptions can share a connection even after results have arrived. `observable.restart()` restarts that shared connection for all subscribers, and `context: { queryDeduplication: false }` requests a separate connection.

### Initial values on shared subscriptions

*Apollo Client; source batch: client-v4-migration.*

A subscriber joining an existing deduplicated subscription waits for the next server emission. If the operation relies on the server sending an initial value upon connection, opt out of deduplication for that operation.

### Custom scalars in uncached subscriptions (4.3.5)

*Apollo Client; source batch: 2026-10-apollo-client-release-notes.*

Subscription results parse custom scalar fields even with `fetchPolicy: "no-cache"`, so subscribers receive the parsed values when bypassing the cache.

## Event-driven refetching

### Event-driven refetching

*Apollo Client; source batch: 4.2.0.*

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

### Per-query refetch policies

*Apollo Client; source batch: 4.2.0.*

Set `refetchOn` to a boolean for all events, a predicate receiving `{ source, payload }`, or an event map of booleans and predicates. A per-query map inherits the watch-query default for omitted events, including when that default is a boolean or predicate.

```ts
// With defaultOptions.watchQuery.refetchOn set to false, opt in only to focus.
useQuery(QUERY, { refetchOn: { windowFocus: true } });
```

### Custom and manual refetch events

*Apollo Client; source batch: 4.2.0.*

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

### Refetch event handlers

*Apollo Client; source batch: 4.2.0.*

Use `handlers[event]` for a source-specific handler, or pass `defaultHandler` (also settable via `setDefaultEventHandler`) for events without one. A handler can pass `matchesRefetchOn` as `onQueryUpdated` to preserve the query's event policy, or return `void` to skip refetching.

```ts
new RefetchEventManager({
  sources: { windowFocus: windowFocusSource },
  defaultHandler: ({ client, matchesRefetchOn }) =>
    client.refetchQueries({ include: "all", onQueryUpdated: matchesRefetchOn }),
});
```

## Testing and server rendering

### Mock request variable matching

*Apollo Client; source batch: 4.0.0.*

Move `variableMatcher` to a predicate on `request.variables`.

```ts
const link = new MockLink([{
  request: { query: GET_USER, variables: ({ id }) => id === "1" },
  result: { data: { user: { __typename: "User", id: "1" } } },
}]);
```

### Mock response delays

*Apollo Client; source batch: 4.0.0.*

`MockLink` now uses a random delay of 20–50 ms by default. Override it globally with `MockLink.defaultOptions = { delay: 0 }`, per link with the constructor's `defaultOptions.delay`, or on a single mock with `delay`, which can also be a function of the operation.

### Removed mock-client helpers

*Apollo Client; source batch: client-v4-migration-update-2.*

Replace `createMockClient` and `mockSingleLink` with `new ApolloClient({ cache, link: new MockLink(mocks) })`. Import `MockLink` from `@apollo/client/testing`.

### Experimental schema testing imports

*Apollo Client; source batch: client-v4-migration-update-2.*

Move imports from `@apollo/client/testing/experimental` to the separate `@apollo/graphql-testing-library` package.

### SSR fetch policy overrides

*Apollo Client; source batch: 4.0.0.*

`ssrMode` and `ssrForceFetchDelay` temporarily apply `cache-first` to requests configured with `network-only` or `cache-and-network`. The watched query keeps its configured policy, and the client flag for this behavior is now `prioritizeCacheValues`.

### Resumable static prerendering

*Apollo Client; source batch: 4.1.0.*

`prerenderStatic` now exposes the return value of `renderFunction` and reports `aborted` correctly, enabling React 19.2's `resumeAndPrerender`.
