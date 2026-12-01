# Stores, Actions, and Submissions

## Store representation and mutation

### Frozen values in stores (`2026-11-solid-js-release-notes`)

From 2.0.1, a store wraps and tracks frozen plain objects and arrays at the same granularity as unfrozen values. Use `createStore(value, { shallow: true })` to keep nested values plain.

### Keeping class instances out of store wrapping (`2026-11-solid-js-release-notes`)

From 2.0.3, `markRaw(MyClass)` from `solid-js` keeps instances of the class and its subclasses out of store wrapping. Use it for objects with private fields or their own subscriptions.

```ts
import { markRaw } from "solid-js";

class Counter {
  #value = 0;

  increment() {
    return ++this.#value;
  }
}

markRaw(Counter);
```

### Batched modifiers for mutable stores

In Solid 1.4, pass a mutable store or nested mutable node to `modifyMutable` to apply a modifier such as `reconcile` in one batch.

```ts
import { createMutable, modifyMutable, reconcile } from "solid-js/store";

const state = createMutable({ user: { name: "Ada" } });
modifyMutable(state.user, reconcile({ name: "Grace" }));
```

## Async stores, hydration, and transitions

### Seeds for client-sourced stores

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

Client-sourced stores stay pending during hydration until their first client result. Use `seedLoadingValue` to expose the seed as the initial committed value.

### Reads from server projections

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

Pending server projections suspend on ordinary and symbol reads, membership checks, enumeration, and property descriptor reads. Once a projection rejects, ordinary property reads throw the original error.

### Store reads during held transitions

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

`deep()` and `snapshot()` read the committed store view while a transition holds an async update, just like per-key reads. They can still see ordinary staged writes synchronously.

### Pending stores returned by server derives (`2026-11-solid-js-release-notes`)

In 2.0.4, a `createProjection` or derived `createOptimisticStore` callback can return a pending async store directly. SSR waits for that store, so `<Loading>` can show its fallback and stream the result once ready.

### Synchronous derives after hydration (`2026-11-solid-js-release-notes`)

Starting in 2.0.4, synchronous `createProjection` and `createOptimisticStore` derives that waited on a pending async source during SSR recompute against the hydrated source and follow later writes to it.

## Optimistic actions and transactions

### Optimistic writes expire when the action settles (`2026-11-solid-js-release-notes`)

Writes through `createOptimistic` or `createOptimisticStore` revert when the action settles, including on success. Refresh or write the source of truth to retain the result.

### Optimistic store transactions

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

An async optimistic-store update holds its transaction open until the result settles, including when there are no readers. Bare optimistic writes and the arriving result join that transaction.

## Router actions and submissions

### Action completion and pending submissions

Actions gained an `onComplete` hook in 0.15. From 0.15.2, navigation clears completed submissions while preserving pending ones. To follow an action bound with `.with(...)`, pass the bound action to `useSubmission`.

### Form action body types

Router forms default to URL encoding. An action can accept `URLSearchParams` for that encoding as of 0.15.4. Use `enctype="multipart/form-data"` when the action needs a `FormData` body, such as for a file upload.

### Single-flight mutations (`solidstart-1.0.0`)

After a mutation, Solid Router can start loading data for the redirect destination on the server and stream it in the mutation response while the client follows the redirect.

## Revalidation

### Revalidation before a same-tick refetch

From 0.16.2, `revalidate(key)` forces a cache miss synchronously. A `refetch()` called immediately afterward can fetch fresh data without awaiting the revalidation transition.

### Skipping response-driven revalidation

The `json` response helper forwards its `revalidate` option. From 0.14.9, an empty array or empty string opts out of revalidation.

```ts
return json({ saved: true }, { revalidate: [] });
```
