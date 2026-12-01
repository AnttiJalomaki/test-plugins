# Async Reactivity and State

## Async computation and value lifetime

### Async computed signals (v2 beta.38–41)

Use `useComputed$` or `createComputed$` for async computations. Beta.41 removes `useAsync$` and `createAsync$`, and the v2 beta line deprecates `useResource$` and `<Resource>`. The compute context provides `track()`, `clientOnly: true` skips SSR computation, and a synchronous compute error populates `.error` and rethrows on `.value` reads.

```tsx
const result = useComputed$(async ({ track }) => {
  const url = track(() => endpoint.value);
  return (await fetch(url)).json();
}, { clientOnly: true });
```

### Async computed functions (v1.10)

Async callbacks in `useComputed$` are deprecated in v1 because reads after the first `await` escape dependency tracking. Use `useResource$` for async data or `useTask$` with explicit tracking to update a signal.

### Explicit signal clearing and polling (v2 beta.39)

Replace `allowStale: false` with an explicit `.clear()` when you need to discard the current value. Move computed signal scheduling out of `expires`, `poll`, or `interval` and into `usePoll` from `@qwik.dev/utils`.

### Computed signal notifications (v1.18)

A computed signal notifies its subscribers only when the computed value changes. A dependency can change and cause a recomputation that leaves subscribers untouched.

## Reactive reads, notifications, and stores

### Direct signal reads and notifications (v2 beta.24)

`signal.untrackedValue` reads without subscribing and lets you assign a value without immediately notifying subscribers. Call `signal.trigger()` to notify them after that assignment or after mutating an object in place without changing its identity.

### Untracked store and signal reads (v1.19)

`untrack` accepts signals and stores directly, as in `untrack(count)` or `untrack(store)`. In the callable form it also forwards arguments, as in `untrack((state) => state.count, store)`.

### Reactive store membership (v1.12)

A check such as `'selected' in store` subscribes to the property when read in a reactive context, so rendering can respond when the property is added or deleted.

### Cloning a reactive store (v1.10)

Unwrap a `useStore()` proxy first when cloning it or writing it to IndexedDB, for example `structuredClone(unwrapStore(store))`.

## Task timing, cleanup, and worker execution

### Task cleanup and visible task timing (v2 beta.18–36)

`useTask$` and `useVisibleTask$` await a promise returned by cleanup before starting their next invocation. `render()` resolves independently of `useVisibleTask$`, which runs after the flush. On resume, visibility-triggered tasks wait for visibility. During client-only rendering, they run without waiting for visibility.

### Task eagerness (v1.13)

The `eagerness` option on `useTask$` is deprecated for the v2 migration.

### Render disposal (v1.18)

Calling `cleanup()` on the result of `render()` runs cleanup callbacks throughout the rendered component tree.

### Web Worker execution (v2 beta.35)

Use `worker$` to run CPU-heavy work in a Web Worker.

## Custom serialization

### Serialization extensions (v2)

`useSerializer$` and `createSerializer$` create signals for values requiring custom serialization. Objects marked with `NoSerializeSymbol` are omitted, and a `SerializerSymbol` hook can return a serializable object literal for an object. `SerializationWeakRef` wraps values that can be omitted from serialized state, and Qwik supports serializing `Temporal` values starting in beta.32.
