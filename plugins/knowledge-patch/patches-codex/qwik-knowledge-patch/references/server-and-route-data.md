# Server and Route Data

## Route loader requests, signals, and caching

### Per-loader navigation requests (v2 beta.37)

Remove `q-data.json` cache rules when upgrading to v2 beta.37 or later. SPA navigation requests individual `q-loader-${hash}.${manifestHash}.json` resources, and a new build changes their URLs through the manifest hash.

### Navigation data caching (v1.14)

SPA navigation reads `q-data.json` using its HTTP cache headers and caches it for one hour by default. Set an appropriate `Cache-Control` wherever you serve route data.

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

## Page response caching and explicit cache headers

### SSR response caching (v2 beta.29–37)

Define a page `eTag` to return 304 on a match before rendering, or supply `cacheKey` to cache rendered HTML in memory and clear it with `clearSsrCache()` from the request-handler middleware. As of beta.37, with `cacheKey` alone, the router hashes the cached HTML to produce an ETag for subsequent requests.

### Redirect caching (v1.16)

Redirects default to `Cache-Control: no-store` and no longer inherit the enclosing layout’s cache policy.

### Explicit cache headers on request outcomes (v1.10)

Qwik City preserves an explicitly set `Cache-Control` header when a request handler calls `redirect()`, `error()`, or `fail()`.

## Validation, server functions, and test mocks

### Zod 4 in hoisted installs (v2 beta.41)

`zod$` recognizes schemas through `z.ZodType`, so action validation works when a hoisted install resolves Zod 4.

### Experimental Valibot validation (v1.9)

Enable the `valibot$` validator with `qwikVite({ experimental: ['valibot'] })`.

### Server function errors and middleware (v1.13 and v2 beta.12–39)

In v1.13, `@plugin` middleware can catch `server$` errors and `server$` calls throw 4xx errors on the client. Beta.12 logs thrown server-function errors on the server, with `ServerError` exempt, and beta.39 runs server-function requests outside route middleware.

### Route loader and action mocks (v1.19)

`QwikCityMockProvider` can supply mocked route loader and action results in component tests.

## Request events, limits, and responses

### Request event immutability (v1.19)

`RequestEvent` properties are readonly in TypeScript. The event object is no longer frozen at runtime.

### Request handler context (v1.17.2)

Qwik City restores the `RequestEvent` binding for handlers that read the event through `this`.

### Server request body limits (v2 beta.38)

Server request body size limits are configurable starting in beta.38.

### HTTP status 499 (v1.13)

Qwik City accepts `499` as a valid HTTP status code.

### Sending redirect responses (v1.13)

When a middleware handler passes a redirect `Response` to `RequestEvent.send()`, Qwik City writes that response to the client.

## Adapter setup and request origins

### Custom adapter setup (v2 beta.6–32)

Remove `qwikRouterConfig` from custom middleware setup and drop the `@qwik-router-not-found-paths` and `@qwik-router-static-paths` imports. In beta.32, remove reliance on the router factory’s `notFound` export and use the `router` export to handle misses.

### Request origin in Bun and Deno (v1.19)

Use the `getOrigin` option on `QwikCityBunOptions` or `QwikCityDenoOptions` to override how the adapter determines the request origin.

### Origin checks across protocols (v1.15–1.16.1)

Qwik City supports same-domain requests across HTTP and HTTPS as of v1.15. If your adapter sets `checkOrigin: 'lax-proto'` on `createQwikCity`, use v1.16.1 or later for the corrected behavior.

### Deno build compatibility (v1.17)

The Deno integration builds with Deno 2.4.3 and later.
