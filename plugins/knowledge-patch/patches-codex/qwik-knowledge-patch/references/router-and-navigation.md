# Router and Navigation

## Router initialization and navigation behavior

### Router setup in the root (v2 beta.7)

Beta.7 introduced `useQwikRouter()` as a replacement for `QwikRouterProvider`. The hook initializes the router and makes its context available immediately.

### Experimental navigation guard (v1.9)

Enable `usePreventNavigate$` to guard unsaved changes. It can decide asynchronously during SPA navigation and uses the browser's built-in confirmation dialog for full-page exits.

```ts
qwikVite({ experimental: ['preventNavigate'] })
```

### Stable navigation guards and rewrites (v2 beta.36)

Remove the experimental opt-ins for `usePreventNavigate$` and `request.rewrite()`. Both APIs are enabled by default.

### Experimental multipage mode (v1.9.1)

For an app that uses full page navigation without `Link`, set `qwikVite({ experimental: ['noSPA'] })` to disable history patching.

### Previous URL on first render (v1.12)

`useLocation().prevUrl` is `undefined` on the first render. Handle that case when using it to derive a navigation destination.

### SPA view transitions (v2 beta.38)

SPA view transitions are opt-in. Set `viewTransition={true}` on `QwikRouterProvider` to enable them.

### Link prefetch configuration (v2 beta.33–38)

`Link` supports configurable data prefetch strategies starting in beta.33. In beta.38, rename the separate `prefetchBundle` prop to `prefetchBundles`.

### SPA navigation on prerendered sites (v1.17.2)

The first SPA navigation uses the browser URL as its origin baseline. A prerendered site can use SPA navigation when served from a different origin than the one configured for static generation.

## Rewrites, redirects, and localized route generation

### Internal request rewrites (v1.15)

Throw `rewrite()` from a request handler to serve another route at the original browser URL.

```ts
export const onGet: RequestHandler = ({ url, rewrite }) => {
  if (url.pathname === '/featured') throw rewrite('/articles/42');
};
```

### Returning request control flow (v2 beta.38)

In a request handler, loader, action, or server function, returning `ev.redirect()`, `ev.error()`, or `ev.rewrite()` has the same effect as throwing it. Passing an absolute URL to `rewrite()` produces HTTP 400 as of beta.26.

```ts
export const onGet: RequestHandler = (ev) => {
  if (ev.url.pathname === '/old') return ev.redirect(302, '/new');
};
```

### Excluding localized routes (v2 beta.38)

Use the `exclude` option of `rewriteRoutes` to skip generating localized routes for matching path patterns.

### Multiple rewrites to one route (v1.10)

Qwik City allows multiple configured route rewrites to point to the same route.

## Error pages and layout inheritance

### Error pages and layouts (v2 beta.29–38)

`404.tsx` renders for a route miss in development, and `error.tsx` can use `useHttpStatus()` to handle other statuses. Starting in beta.38, a miss uses the nearest `404.tsx`, static builds prerender it, and both files inherit their layouts. Use `404!.tsx` to opt out of layout inheritance.

## Route configuration and document heads

### Unified page configuration (v2 beta.29)

A route can export `routeConfig` as an object or function. That export takes precedence over separate `head`, `eTag`, and `cacheKey` exports in the same module.

```ts
export const routeConfig = { head: { title: 'Catalog' } };
```

### Server-supplied document heads (v2 beta.7–31)

Pass `serverData: { documentHead: { title: 'Catalog' } }` to rendering to make server-provided head values available to `useDocumentHead()`. In beta.31, `documentHead` also includes the build’s manifest hash for cache busting or ETag generation.

### Document head merge order (v2 beta.11)

Inner plain-object `head` exports override outer objects. `head` functions still run innermost first.
