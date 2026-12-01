# Router and Server Behavior

Source batches: `router-changelog`, `core-changelog`, `v1.14-1.19`, `v1.8-1.13`.

## Router initialization

### Router setup in the root (v2 beta.7)

Beta.7 introduced `useQwikRouter()` as a replacement for `QwikRouterProvider`. The hook initializes the router and makes its context available immediately.

## Loader requests, inputs, and state

### Per-loader navigation requests (v2 beta.37)

Remove `q-data.json` cache rules when upgrading to v2 beta.37 or later. SPA navigation requests individual `q-loader-${hash}.${manifestHash}.json` resources, and a new build changes their URLs through the manifest hash.

### Loader cache control (v2 beta.39)

Replace `expires` and `poll` on `routeLoader$` with the `cacheControl` option. Every navigation requests loader data through the browser cache, and unchanged responses leave the current render intact.

### Loader signal failures (v2 beta.37–38)

`routeLoader$` hooks now return async signals, so a thrown loader error is available on `.error` and a read of `.value` rethrows it. As of beta.38, returning `fail()` sets a loader value with a `failed` field.

### Loader and action state (v2 beta.37)

Move reads of action state out of `routeLoader$` in beta.37. Read the action signal in the component or have the action update URL state that the loader reads.

### Explicit loader search parameters (v2 beta.37)

Use `search` on `routeLoader$` to declare which query parameters the loader receives and re-runs for. If you omit `search`, the default `qwikRouter({ strictLoaders: true })` gives the loader no query parameters, while `strictLoaders: false` passes all of them through.

### Loader ETags and cache keys (v2 beta.37)

A `routeLoader$` can use `eTag` to skip fetching unchanged data and `cacheKey` to cache the result. Update both page and loader `cacheKey` callbacks to `(requestEv: RequestEvent, eTag: string)` and read the path or status from the request event as needed.

### Middleware and redirects for loader requests (v2 beta.37–39)

Use `RequestEvent.internalRequest` to identify framework JSON requests. Loader requests go through page middleware, with same-path `index.*` middleware applying only to loaders defined in that index module. Loader-originated redirects travel in the JSON response, and beta.39 enforces blocking loader guards on these requests.

### Background route loaders (v2 beta.38)

Enable the experimental `blockSSR` flag to allow individual loaders to run in the background. Set `blockSSR: false` on those loaders.

```ts
export const useSummary = routeLoader$(() => ({ ready: true }), { blockSSR: false });
```

### IDs for wrapped route loaders (v2 beta.38)

Give each `routeLoader$` created through the same shared wrapper a distinct `id`. The wrapper can yield the same optimizer-assigned ID for multiple loaders, and development warns when two distinct loaders have the same ID.

### Navigation data caching (v1.14)

SPA navigation reads `q-data.json` using its HTTP cache headers and caches it for one hour by default. Set an appropriate `Cache-Control` wherever you serve route data.

## Errors and static generation

### Static generation and caught errors (v2 beta.43)

Static generation marks a route as failed when `<ErrorBoundary>` catches during prerendering, even if the boundary renders a fallback.

### Error reporting before the first SSR flush (v2 beta.42)

`renderToStream` reports an error boundary catch via `onBeforeFirstFlush` if the catch happens before the first flush. The router sends `Cache-Control: no-store` for those pages and for error documents.

### Error pages and layouts (v2 beta.29–38)

`404.tsx` renders for a route miss in development, and `error.tsx` can use `useHttpStatus()` to handle other statuses. Starting in beta.38, a miss uses the nearest `404.tsx`, static builds prerender it, and both files inherit their layouts. Use `404!.tsx` to opt out of layout inheritance.

### Prerendered URLs and trailing slashes (v2 beta.43)

Prerendered routes redirect requests to the configured trailing-slash form. This applies both when the URL is missing a required slash and when it includes an unwanted one.

### Programmatic static generation (v2 beta.29–38)

Beta.29 adds `server/run-ssg.js` to rerun prerendering. Starting in beta.38, switch custom SSG builds from Vite’s `build()` to `createBuilder().buildApp()` to run the dedicated SSG environment.

### Prerendered routes in the server build (v2 beta.38)

Production SSR omits routes that are fully prerendered and require no server code. If a prerendered route has no static file for a loader request, that request falls through to SSR.

### SPA navigation on prerendered sites (v1.17.2)

The first SPA navigation uses the browser URL as its origin baseline. A prerendered site can use SPA navigation when served from a different origin than the one configured for static generation.

## Page configuration, heads, and response caching

### Unified page configuration (v2 beta.29)

A route can export `routeConfig` as an object or function. That export takes precedence over separate `head`, `eTag`, and `cacheKey` exports in the same module.

```ts
export const routeConfig = { head: { title: 'Catalog' } };
```

### SSR response caching (v2 beta.29–37)

Define a page `eTag` to return 304 on a match before rendering, or supply `cacheKey` to cache rendered HTML in memory and clear it with `clearSsrCache()` from the request-handler middleware. As of beta.37, with `cacheKey` alone, the router hashes the cached HTML to produce an ETag for subsequent requests.

### Server-supplied document heads (v2 beta.7–31)

Pass `serverData: { documentHead: { title: 'Catalog' } }` to rendering to make server-provided head values available to `useDocumentHead()`. In beta.31, `documentHead` also includes the build’s manifest hash for cache busting or ETag generation.

### Document head merge order (v2 beta.11)

Inner plain-object `head` exports override outer objects. `head` functions still run innermost first.

### Redirect caching (v1.16)

Redirects default to `Cache-Control: no-store` and no longer inherit the enclosing layout’s cache policy.

### Explicit cache headers on request outcomes (v1.10)

Qwik City preserves an explicitly set `Cache-Control` header when a request handler calls `redirect()`, `error()`, or `fail()`.

## Navigation, rewrites, and request control flow

### Stable navigation guards and rewrites (v2 beta.36)

Remove the experimental opt-ins for `usePreventNavigate$` and `request.rewrite()`. Both APIs are enabled by default.

### Experimental navigation guard (v1.9)

Enable `usePreventNavigate$` to guard unsaved changes. It can decide asynchronously during SPA navigation and uses the browser's built-in confirmation dialog for full-page exits.

```ts
qwikVite({ experimental: ['preventNavigate'] })
```

### SPA view transitions (v2 beta.38)

SPA view transitions are opt-in. Set `viewTransition={true}` on `QwikRouterProvider` to enable them.

### Link prefetch configuration (v2 beta.33–38)

`Link` supports configurable data prefetch strategies starting in beta.33. In beta.38, rename the separate `prefetchBundle` prop to `prefetchBundles`.

### Returning request control flow (v2 beta.38)

In a request handler, loader, action, or server function, returning `ev.redirect()`, `ev.error()`, or `ev.rewrite()` has the same effect as throwing it. Passing an absolute URL to `rewrite()` produces HTTP 400 as of beta.26.

```ts
export const onGet: RequestHandler = (ev) => {
  if (ev.url.pathname === '/old') return ev.redirect(302, '/new');
};
```

### Internal request rewrites (v1.15)

Throw `rewrite()` from a request handler to serve another route at the original browser URL.

```ts
export const onGet: RequestHandler = ({ url, rewrite }) => {
  if (url.pathname === '/featured') throw rewrite('/articles/42');
};
```

### Excluding localized routes (v2 beta.38)

Use the `exclude` option of `rewriteRoutes` to skip generating localized routes for matching path patterns.

### Multiple rewrites to one route (v1.10)

Qwik City allows multiple configured route rewrites to point to the same route.

### Previous URL on first render (v1.12)

`useLocation().prevUrl` is `undefined` on the first render. Handle that case when using it to derive a navigation destination.

### Experimental multipage mode (v1.9.1)

For an app that uses full page navigation without `Link`, set `qwikVite({ experimental: ['noSPA'] })` to disable history patching.

### HTTP status 499 (v1.13)

Qwik City accepts `499` as a valid HTTP status code.

### Sending redirect responses (v1.13)

When a middleware handler passes a redirect `Response` to `RequestEvent.send()`, Qwik City writes that response to the client.

## Server functions and request limits

### Server function errors and middleware (v1.13 and v2 beta.12–39)

In v1.13, `@plugin` middleware can catch `server$` errors and `server$` calls throw 4xx errors on the client. Beta.12 logs thrown server-function errors on the server, with `ServerError` exempt, and beta.39 runs server-function requests outside route middleware.

### Server request body limits (v2 beta.38)

Server request body size limits are configurable starting in beta.38.

## Adapters and request context

### Custom adapter setup (v2 beta.6–32)

Remove `qwikRouterConfig` from custom middleware setup and drop the `@qwik-router-not-found-paths` and `@qwik-router-static-paths` imports. In beta.32, remove reliance on the router factory’s `notFound` export and use the `router` export to handle misses.

### Request origin in Bun and Deno (v1.19)

Use the `getOrigin` option on `QwikCityBunOptions` or `QwikCityDenoOptions` to override how the adapter determines the request origin.

### Origin checks across protocols (v1.15–1.16.1)

Qwik City supports same-domain requests across HTTP and HTTPS as of v1.15. If your adapter sets `checkOrigin: 'lax-proto'` on `createQwikCity`, use v1.16.1 or later for the corrected behavior.

### Deno build compatibility (v1.17)

The Deno integration builds with Deno 2.4.3 and later.

### Request event immutability (v1.19)

`RequestEvent` properties are readonly in TypeScript. The event object is no longer frozen at runtime.

### Request handler context (v1.17.2)

Qwik City restores the `RequestEvent` binding for handlers that read the event through `this`.

### SSR nonces with strict CSP (v1.16)

SSR applies the nonce in the additional places needed to support a Content Security Policy that uses `strict-dynamic`.

## Validation and component tests

### Zod 4 in hoisted installs (v2 beta.41)

`zod$` recognizes schemas through `z.ZodType`, so action validation works when a hoisted install resolves Zod 4.

### Experimental Valibot validation (v1.9)

Enable the `valibot$` validator with `qwikVite({ experimental: ['valibot'] })`.

### Route loader and action mocks (v1.19)

`QwikCityMockProvider` can supply mocked route loader and action results in component tests.
