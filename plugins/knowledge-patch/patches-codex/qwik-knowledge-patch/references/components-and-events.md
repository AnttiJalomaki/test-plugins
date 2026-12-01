# Components and Events

## Error boundaries and SSR catches

### Core error boundaries (v2 beta.42)

Enable `experimental: ['errorBoundary']` in `qwikVite` and import `ErrorBoundary` from `@qwik.dev/core` to replace the removed `useErrorBoundary()` hook. `fallback$` receives `(error, reset)` and `onError$` reports catches. Production replaces server-origin errors with a generic message and digest, including when serializing errored async signals. Client-origin errors render as thrown.

```tsx
<ErrorBoundary fallback$={(error) => <p>{String(error)}</p>}>
  <Account />
</ErrorBoundary>
```

### Error boundaries (v1.13)

Use `<ErrorBoundary>` to wrap a subtree that needs its own error fallback. This release also fixes the `useErrorBoundary()` hook for custom boundaries.

### Error reporting before the first SSR flush (v2 beta.42)

`renderToStream` reports an error boundary catch via `onBeforeFirstFlush` if the catch happens before the first flush. The router sends `Cache-Control: no-store` for those pages and for error documents.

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

## JSX attributes and prop types

### Deferred attributes (v2 beta.9–14)

JSX attributes accept promises, for example `<div title={Promise.resolve('Ready')} />`. SSR can also backpatch signal-driven attributes during in-order streaming.

### JSX prop types (v2)

Use `PropsOf` for element or component props when migrating from older HTML-specific exports, for example `type ButtonProps = PropsOf<'button'>`. `HTMLElementAttrs` and `SVGProps` were exported again in alpha.10.

## Event listeners and runtime containers

### Capture and passive listeners (v2 beta.32)

Pair `capture:eventname` or `passive:eventname` with a matching JSX handler, including `document:on*$` and `window:on*$` handlers. For example, `<div capture:click onClick$={handleClick} />` listens in the capture phase and `<div passive:touchmove onTouchMove$={handleMove} />` registers a passive listener.

### Optimizer diagnostic suppression (v2 beta.32)

Use `// @qwik-disable-next-line preventdefault-passive-check` above the line with that diagnostic to suppress it locally.

### JSX custom event casing (v2 beta.12–20)

JSX listeners lowercase the event name and preserve internal hyphens. A leading `-` after `on` preserves the rest of the name as written, so `on-MyEvent$` listens for `MyEvent`. Use kebab case in the separate `preventdefault:*` and `stoppropagation:*` attributes.

### Loader compatibility and runtime containers (v2 beta.20)

Serve both loader versions on pages that mix v1 and v2 containers. The v2 loader dispatches `qinit`, `qidle`, and `qvisible` for containers added at runtime. A component’s `qinit` and `qidle` handlers can run again after a rerender.

### View transition event (v1.13)

A `qviewTransition` custom event fires when a view transition starts.

## MDX rendering

### MDX component overrides (v1.12.1)

Pass a `components` map when rendering imported MDX to replace the components it renders.

```tsx
<Content components={{ MyComponent }} />
```

### MDX layouts (v1.10)

Qwik City applies the layout component exported as `default` from an MDX file when it renders that file.
