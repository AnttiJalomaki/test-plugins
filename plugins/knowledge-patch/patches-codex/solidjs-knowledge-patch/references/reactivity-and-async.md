# Reactivity and Async Data

## Reactive computations, effects, and external producers

### Async reactive computations

Source batch: `2026-11-solid-js-release-notes`.

A reactive computation can return a promise or an async iterator. Solid handles races and makes the async result available to downstream computations through the reactive graph.

### Fixing STRICT_READ_UNTRACKED

Move the tracked read to the JSX expression or reactive callback that uses the value. Reserve top-level `untrack` for intentional one-time snapshots of values with no async dependencies, since async-derived values can be pending or mid-transition.

### Two callbacks for createEffect

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

TypeScript now requires a separate effect callback. Move tracked reads into the first callback and the side effect into the second.

```ts
createEffect(() => count(), value => console.log(value));
```

### Synchronous top-level effects

In Solid 1.4, a `createEffect` registered directly at top level runs its first callback synchronously. An effect registered during rendering is still queued until the current render work finishes.

### Signals from external producers

Solid 1.1's `from` turns a subscribable into an accessor and ties subscription disposal to its owner. A custom producer receives a setter and returns cleanup. Equality checks are disabled, so repeated equal emissions can still notify dependents.

```ts
const tick = from(set => {
  const timer = setInterval(() => set(1), 1000);
  return () => clearInterval(timer);
});
```

### External reactivity adapter

Solid 1.3 experimentally supports third-party observables in JSX and computations via `enableExternalSource`. The adapter must track the supplied computation, return its result, call `trigger` on invalidation, and dispose its subscription when requested.

```js
import { Reaction } from "mobx";
import { enableExternalSource } from "solid-js";

enableExternalSource((compute, trigger) => {
  const reaction = new Reaction("Solid computation", trigger);
  return {
    track(input) {
      let result;
      reaction.track(() => { result = compute(input); });
      return result;
    },
    dispose: () => reaction.dispose(),
  };
});
```

### Interruptible transition scheduling

In Solid 1.1, call the experimental `enableScheduling()` once at startup to make transition rendering interruptible. The default runs rendering work synchronously even when a transition is coordinating asynchronous loading.

## Resources and async accessors

### Resource source values during refetch

Starting in Solid 1.4, `refetch()` uses the last tracked source value. Update a reactive source dependency to change the key used by the fetcher.

### Resources initialized with existing SSR data

In Solid 1.5, set `ssrLoadFrom: "initial"` to use your supplied `initialValue` during SSR and hydration, skipping the initial fetch and resource serialization. Supply that value on both sides so the resource can continue fetching on subsequent source changes.

```ts
const [user] = createResource(userId, fetchUser, {
  initialValue: initialUser,
  ssrLoadFrom: "initial",
});
```

### Resource hydration callbacks

Use `onHydrated` to seed a cache when Solid 1.3 restores a resource from server data. The resource's fetcher is skipped in that case.

```ts
const [user] = createResource(userId, fetchUser, {
  onHydrated(id, { value }) {
    if (id != null && value != null) userCache.set(id, value);
  },
});
```

### Resource storage adapters

Solid 1.5 added the experimental `storage` option to `createResource`. Pass a factory that receives the initial value and returns a signal-compatible getter and setter, such as a pair backed by a store for fine-grained updates.

```ts
const [user] = createResource(fetchUser, {
  storage: initial => createSignal(initial, { equals: false }),
});
```

### Previous values in async accessors

A `createAsync` callback can receive the previous resolved value. Read `data.latest` from the returned accessor to keep rendering that value while a new result is pending.

### Quiet refresh during held transitions

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

A quiet `refresh()` keeps the previous value visible without pulsing `isPending` when its result arrives and waits for the transition to commit.

## SSR, streaming, and hydration

### Hydration markers and compiler compatibility

Keep the Solid runtime and JSX compiler versions aligned when upgrading SSR to 1.8. The opening hydration comment now uses `$` because servers with Server Side Includes can interpret comments beginning with `#` as directives.

### Server-rendered attributes during hydration

Solid 1.8 preserves server-rendered DOM attributes and properties during initial hydration, even if a binding computes a different value in the browser. Account for that when a binding depends on browser-only state.

### Nested promises in streamed SSR data

Solid 1.8 can serialize nested promises in streamed SSR data. A serialized resource value can contain a field whose promise is still pending.

### Partial hydration and island context

In Solid 1.6, `<Hydration>` resumes hydration IDs inside a `<NoHydration>` region during SSR. Resources created in regions with hydration disabled stay on the server. Pass the parent `Owner` to `hydrate` to let a separately hydrated island read context from that owner.

```tsx
hydrate(() => <Island />, mount, { owner: parentOwner });
```

### Hydration IDs for independent roots

In Solid 1.3, give each independently rendered root a unique `renderId` and use the same ID when hydrating it. Include a single `<HydrationScript />` on the page.

```tsx
const html = renderToString(() => <Island />, { renderId: "island" });
hydrate(() => <Island />, mount, { renderId: "island" });
```

### Duplicate inline hydration scripts

Solid 1.8 guards the inline hydration script against duplicate initialization when independently rendered fragments each include it.

### Streaming SSR destinations and completion hooks

In Solid 1.3, use `renderToStream(() => <App />).pipe(response)` in place of `pipeToNodeWritable`, and `.pipeTo(writable)` in place of `pipeToWritable` for a Web writable stream. The `onCompleteShell` and `onCompleteAll` hooks run when the shell and full render finish, respectively.

### Hydration of async iterables

In 2.0.4, hydration claims the first value of an async iterable supplied through a settled promise, even if it has already yielded more than once. If a direct or promise-wrapped stream throws after its first yield, hydration claims that first value and then renders the `<Errored>` fallback.

## Errors and server-side cleanup

### Non-Error throws

Solid 1.7 wraps thrown strings and other non-`Error` values in an `Error`. Read `.cause` in a Solid error handler to recover the original value.

### Error boundaries after the stream has flushed

Solid 1.3 can render error boundaries for server rendering and resource failures. If an enclosing boundary has already been flushed when a nested Suspense branch fails, the error can be sent to the browser and handled by a client error boundary.

### Server-side branch cleanup

In Solid 1.5, `onCleanup` can run on the server when a rendered branch changes. Use it for branch disposal during rendering, since finishing an SSR render does not guarantee cleanup of every owner.

## Async development diagnostics

### Development attribution for async waterfalls

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

Enable `DEV.attribution.enable()` and inspect chains with `DEV.attribution.waterfalls()`. Preloaders and caches can call `DEV.attribution.markFlight(promise, startedAt)` to record when overlapping work began so it is counted as parallel.

`waterfalls.minFlightMs` defaults to 50 ms per link for the `ASYNC_WATERFALL` diagnostic. A two-flight chain emits structured `info` and a chain of three or more can warn in the console.
