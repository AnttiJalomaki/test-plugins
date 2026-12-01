# Loaders, Server Rendering, Hydration, and Runtime Assets

## Loader revalidation, caching, and recovery

### Blocking stale loader reloads

When a match already has successful but stale data, the default `'background'` mode keeps rendering it during revalidation. Set `staleReloadMode: 'blocking'` in the loader object to wait for fresh data, or set `defaultStaleReloadMode: 'blocking'` in `createRouter` to make that the router default.

```tsx
export const Route = createFileRoute('/posts')({
  loader: {
    handler: () => fetchPosts(),
    staleReloadMode: 'blocking',
  },
})
```

### Preloads with zero loader cache time

Set `gcTime: 0` with `shouldReload: false` to discard unloaded loader data and load again on re-entry or a loader-key change. Preloaded matches still use `preloadGcTime`, so the first navigation can reuse the preload without reloading.

### Retrying a failed loader

Use `onError` for route-loading errors and `onCatch` for errors caught by the router's `CatchBoundary`. In `errorComponent`, call `router.invalidate()` to rerun loaders and reset the boundary after a load failure. The `reset()` prop retries rendering the boundary's children.

## Server and client rendering

### Router SSR entries

Share a router factory between the server and client. `createRequestHandler` takes a Web `Request` and prepares a handler that returns a promise for a Web `Response`. The SSR setup uses server memory history and transfers resolved loader data to `RouterClient` automatically.

```tsx
// entry-server.tsx
import { createRequestHandler, defaultRenderHandler } from '@tanstack/react-router/ssr/server'
import { createRouter } from './router'

export function render({ request }: { request: Request }) {
  return createRequestHandler({ request, createRouter })(defaultRenderHandler)
}
```

```tsx
// entry-client.tsx
import { RouterClient } from '@tanstack/react-router/ssr/client'
import { hydrateRoot } from 'react-dom/client'
import { createRouter } from './router'

hydrateRoot(document, <RouterClient router={createRouter()} />)
```

Use `defaultStreamHandler` from the same server module to stream HTML and deferred loader data. Solid uses the corresponding `@tanstack/solid-router/ssr/server` and `@tanstack/solid-router/ssr/client` modules with `hydrate` from `solid-js/web`.

### Custom SSR rendering

To add server-side providers, pass your wrapped `RouterServer` as `children` to `renderRouterToStream` or `renderRouterToString`. The request handler supplies the current `request`, `responseHeaders`, and `router`.

```tsx
// entry-server.tsx
import { createRequestHandler, renderRouterToStream, RouterServer } from '@tanstack/react-router/ssr/server'
import { createRouter } from './router'

export function render({ request }: { request: Request }) {
  return createRequestHandler({ request, createRouter })(({ request, responseHeaders, router }) =>
    renderRouterToStream({
      request,
      responseHeaders,
      router,
      children: <RouterServer router={router} />,
    }),
  )
}
```

### SSR serialization

SSR payload serialization supports `undefined`, `Date`, `Error`, and `FormData` by default. Values such as `Map`, `Set`, and `BigInt` may require a custom serializer.

### Suspense around the root document

Source batch: `1.170.28`.

During server rendering and hydration, React Router omits its Suspense wrapper around root components that may render the HTML document.

## Hydration and runtime assets

### Router hydration before initial matching

The router runs its custom `hydrate` callback before computing the initial client route match. Use it to install request-specific URL rewrites before the client compares its matches with the server's.

### Deferred hydration in Start builds

The Start compiler can code-split deferred `Hydrate` boundaries on Vite and Rsbuild. The boundaries can preload their client chunks, preserve server-rendered fallback HTML, and replay interaction-triggered events after hydration.

### Runtime SSR asset transformation

Start can inline route CSS in the SSR response and hydrate it without inserting duplicate stylesheet links. Inline CSS is configurable at runtime, and `transformAssets` supports opt-in CSS URL templates.

### Rsbuild client script formats

Start emits module scripts by default on Rsbuild and supports IIFE output for environments that require classic scripts. Preloads follow the script format, cross-origin settings use the `script` key, and the script callback for `transformAssets` receives `{ kind: 'script', url }`.

## React Server Components

### React Server Component imports

Import `notFound` and `redirect` from `@tanstack/react-router` in React Server Component code. The package's `react-server` condition supplies server-safe implementations for use in server functions.
