# Reactivity and Async Computations

Source batches: `core-changelog`, `v1.8-1.13`, `v1.14-1.19`.

## Computed values, clearing, and polling

### Async computed signals (v2 beta.38–41)

Use `useComputed$` or `createComputed$` for async computations. Beta.41 removes `useAsync$` and `createAsync$`, and the v2 beta line deprecates `useResource$` and `<Resource>`. The compute context provides `track()`, `clientOnly: true` skips SSR computation, and a synchronous compute error populates `.error` and rethrows on `.value` reads.

```tsx
const result = useComputed$(async ({ track }) => {
  const url = track(() => endpoint.value);
  return (await fetch(url)).json();
}, { clientOnly: true });
```

### Explicit signal clearing and polling (v2 beta.39)

Replace `allowStale: false` with an explicit `.clear()` when you need to discard the current value. Move computed signal scheduling out of `expires`, `poll`, or `interval` and into `usePoll` from `@qwik.dev/utils`.

### Async computed functions (v1.10)

Async callbacks in `useComputed$` are deprecated in v1 because reads after the first `await` escape dependency tracking. Use `useResource$` for async data or `useTask$` with explicit tracking to update a signal.

### Computed signal notifications (v1.18)

A computed signal notifies its subscribers only when the computed value changes. A dependency can change and cause a recomputation that leaves subscribers untouched.

## Suspense and conditional rendering

### Suspense fallbacks and streaming (v2 beta.35–39)

Enable `<Suspense>` with `qwikVite({ experimental: ['suspense'] })`. Client rendering applies the configured fallback delay. As of beta.39, the fallback appears only during initial loading and `showStale` is removed. Out-of-order Suspense streaming is experimental as of beta.36.

```tsx
<Suspense fallback={<p>Loading…</p>}>
  <Results />
</Suspense>
```

### Coordinated Suspense boundaries (v2 beta.35)

Experimental `Reveal` coordinates sibling `Suspense` boundaries with `parallel`, `sequential`, `reverse`, or `together` ordering. Use `collapsed` to hide pending boundaries that are waiting for their turn.

### Conditional rendering with Show (v2 beta.38)

The experimental `<Show>` component evaluates a `when$` callback and renders the `then$` branch or an optional `else$` branch.

```tsx
<Show when$={() => signedIn.value} then$={() => <Dashboard />} else$={() => <Login />} />
```

## Error boundaries

### Core error boundaries (v2 beta.42)

Enable `experimental: ['errorBoundary']` in `qwikVite` and import `ErrorBoundary` from `@qwik.dev/core` to replace the removed `useErrorBoundary()` hook. `fallback$` receives `(error, reset)` and `onError$` reports catches. Production replaces server-origin errors with a generic message and digest, including when serializing errored async signals. Client-origin errors render as thrown.

```tsx
<ErrorBoundary fallback$={(error) => <p>{String(error)}</p>}>
  <Account />
</ErrorBoundary>
```

### Error boundaries (v1.13)

Use `<ErrorBoundary>` to wrap a subtree that needs its own error fallback. This release also fixes the `useErrorBoundary()` hook for custom boundaries.

## Task lifecycle and disposal

### Task eagerness (v1.13)

The `eagerness` option on `useTask$` is deprecated for the v2 migration.

### Task cleanup and visible task timing (v2 beta.18–36)

`useTask$` and `useVisibleTask$` await a promise returned by cleanup before starting their next invocation. `render()` resolves independently of `useVisibleTask$`, which runs after the flush. On resume, visibility-triggered tasks wait for visibility. During client-only rendering, they run without waiting for visibility.

### Render disposal (v1.18)

Calling `cleanup()` on the result of `render()` runs cleanup callbacks throughout the rendered component tree.

## Signals and stores

### Direct signal reads and notifications (v2 beta.24)

`signal.untrackedValue` reads without subscribing and lets you assign a value without immediately notifying subscribers. Call `signal.trigger()` to notify them after that assignment or after mutating an object in place without changing its identity.

### Untracked store and signal reads (v1.19)

`untrack` accepts signals and stores directly, as in `untrack(count)` or `untrack(store)`. In the callable form it also forwards arguments, as in `untrack((state) => state.count, store)`.

### Cloning a reactive store (v1.10)

Unwrap a `useStore()` proxy first when cloning it or writing it to IndexedDB, for example `structuredClone(unwrapStore(store))`.

### Reactive store membership (v1.12)

A check such as `'selected' in store` subscribes to the property when read in a reactive context, so rendering can respond when the property is added or deleted.

## Worker execution

### Web Worker execution (v2 beta.35)

Use `worker$` to run CPU-heavy work in a Web Worker.
