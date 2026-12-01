# React Server Components

Load this reference for react server components. Version labels distinguish migration steps and behavior changes; unstable and experimental labels are retained where applicable.

## Experimental APIs and imports

### Experimental React Server Components in Data Mode

*Source: `7.7.0`.*

Data Mode adds experimental RSC support through `unstable_RSCHydratedRouter`, `unstable_RSCStaticRouter`, `unstable_createCallServer`, `unstable_getRSCStream`, `unstable_matchRSCServerRequest`, and `unstable_routeRSCServerRequest`. [RSC guide](https://reactrouter.com/how-to/react-server-components)

### React Server Component APIs (unstable)

*Source: `7.9.0`.*

`Await` and `href` are available in the `react-server` environment. Version 7.9.2 adds experimental RSC support in Framework Mode, and 7.9.5 moves the browser-side `unstable_RSCHydratedRouter` and its utilities to `react-router/dom`. [RSC Framework Mode](https://reactrouter.com/how-to/react-server-components#rsc-framework-mode)

### RSC Data Mode route exports in 7.8.1 (unstable)

*Source: `7.8.0`.*

RSC Data Mode handles route `meta` and `links` exports. You can also import `isRouteErrorResponse` in the `react-server` environment.

## Framework build configuration

### Prerendering and SPA Mode in RSC Framework Mode (unstable)

*Source: `7.14.0`.*

RSC Framework Mode can prerender routes via `prerender` and can build for SPA Mode with `ssr: false`. [RSC build support](https://github.com/remix-run/react-router/pull/14907)

### Required Vite React plugin in 7.14.2 (unstable)

*Source: `7.14.0`.*

If your Vite config uses `unstable_reactRouterRSC`, install `@vitejs/plugin-react` and add its `react()` plugin to the Vite `plugins` array. [RSC Vite plugin requirement](https://github.com/remix-run/react-router/pull/14965)

### Client dependency optimization for RSC routes (unstable)

*Source: `7.17.0`.*

With `future.unstable_optimizeDeps` enabled, the client dependency optimizer skips server exports in RSC route modules. [RSC dependency optimization](https://github.com/remix-run/react-router/pull/15005)

### Compression in RSC Framework Mode (7.9.2, unstable)

The built-in `@react-router/serve` server skips its `compression()` middleware for RSC Framework Mode builds. [RSC serve behavior](https://github.com/remix-run/react-router/pull/14381)

## Route exports and prefetching

### Explicit client and server route exports in RSC Framework Mode (unstable)

*Source: `7.14.0`.*

For each route component, choose one export from its client/server pair: `default` or `ServerComponent`, `ErrorBoundary` or `ServerErrorBoundary`, `Layout` or `ServerLayout`, and `HydrateFallback` or `ServerHydrateFallback`. If a route already exports `ServerComponent`, rename any other exports in those pairs that you want to keep as Server Components. Client implementations can now go directly in the route module under their unprefixed names. [RSC route export migration](https://github.com/remix-run/react-router/pull/14901)

```tsx
export function ServerComponent() {
  return <h1>Products</h1>;
}

export function ServerHydrateFallback() {
  return <p>Loading products…</p>;
}

export function ErrorBoundary() {
  return <p>Could not load products.</p>;
}
```

### Link prefetching in RSC Framework Mode (unstable)

*Source: `7.14.0`.*

`<Link prefetch>` now works in RSC Framework Mode. [RSC prefetch support](https://github.com/remix-run/react-router/pull/14902)

## Custom entries and server request APIs

### Revealing RSC Framework Mode entry files (unstable)

*Source: `7.14.0`.*

Use `react-router reveal` with `entry.client`, `entry.rsc`, or `entry.ssr` to copy a default entry into your app for customization. [RSC reveal support](https://github.com/remix-run/react-router/pull/14904)

```sh
npx react-router reveal entry.rsc
```

### Custom RSC Framework Mode entrypoints (unstable)

*Source: `7.11.0`.*

`@react-router/dev` and `@react-router/serve` now support custom entrypoints for RSC Framework Mode apps. [Custom entrypoints](https://github.com/remix-run/react-router/pull/14643)

### RSC server request API change (unstable)

*Source: `7.11.0`.*

In custom integrations using `unstable_routeRSCServerRequest`, migrate from `fetchServer` to `serverResponse`. [API change](https://github.com/remix-run/react-router/pull/14597)

### Client build versions in custom RSC entries (8.3.0, unstable)

In a custom `entry.rsc.tsx`, pass the generated `clientVersion` to `unstable_matchRSCServerRequest`. This lets lazy route discovery detect clients from an older deployment and reload the destination document. [Client version migration](https://github.com/remix-run/react-router/pull/15318)

```ts
import { unstable_matchRSCServerRequest } from "react-router";
import clientVersion from "virtual:react-router/unstable_rsc/client-version";

// Add clientVersion to the existing request-matching options.
return unstable_matchRSCServerRequest({ ...options, clientVersion });
```

## Custom document CSP and integrity

### CSP nonces in custom RSC document rendering (8.3.0, unstable)

In `entry.ssr.tsx`, generate a fresh nonce per request and pass it to `unstable_routeRSCServerRequest`. Forward the `renderHTML` options to React's HTML renderer, pass `options.nonce` to `unstable_RSCStaticRouter`, and use the same nonce in the CSP header so the browser permits the injected RSC scripts. [RSC nonce API](https://github.com/remix-run/react-router/pull/15320)

```tsx
const nonce = crypto.randomUUID();
const response = await unstable_routeRSCServerRequest({
  request,
  serverResponse,
  createFromReadableStream,
  nonce,
  async renderHTML(getPayload, options) {
    return renderHTMLToReadableStream(
      <RSCStaticRouter getPayload={getPayload} nonce={options.nonce} />,
      {
        ...options,
        bootstrapScriptContent,
        formState: await getPayload().formState,
        signal: request.signal,
      },
    );
  },
});
response.headers.set("Content-Security-Policy", `script-src 'self' 'nonce-${nonce}'`);
```

### Subresource integrity in RSC Framework Mode (8.3.0, unstable)

Set `subResourceIntegrity: true` in `react-router.config.ts` to enable integrity hashes in RSC Framework Mode. In a custom `entry.ssr.tsx`, import the generated hashes and pass them to React's HTML renderer as `importMap.integrity`. [RSC integrity migration](https://github.com/remix-run/react-router/pull/15321)

```tsx
import integrity from "virtual:react-router/unstable_rsc/subresource-integrity";

// In the existing renderHTML callback:
return renderToReadableStream(<RSCStaticRouter getPayload={getPayload} />, {
  ...options,
  bootstrapScriptContent,
  formState,
  importMap: integrity ? { integrity } : undefined,
  signal: request.signal,
});
```

## Server actions, rendering errors, and revalidation

### RSC server-action redirects and revalidation (unstable)

*Source: `7.8.0`.*

RSC forwards redirects produced as server-action side effects on document and `callServer` requests. Starting in 7.8.2, include a hidden input named `$SKIP_REVALIDATION` in a server-action form to opt out of revalidation.

### External redirects from RSC server actions (7.9.4, unstable)

RSC server actions can redirect the browser to a different origin starting in 7.9.4. [External server-action redirects](https://github.com/remix-run/react-router/pull/14400)

### Responses thrown while rendering Server Components (unstable)

*Source: `7.11.0`.*

A Server Component can throw `data()`, a `Response`, or `redirect()` during rendering. The router omits the body of a thrown `Response`, so throw `data()` when the route error boundary needs a payload. [Render-phase responses](https://github.com/remix-run/react-router/pull/14632) · [Render-phase redirects](https://github.com/remix-run/react-router/pull/14596)

### Redirect protocol checks during RSC rendering (7.18.0, unstable)

React Router validates the URL protocol when a Server Component throws a redirect during rendering. [RSC render redirect validation](https://github.com/remix-run/react-router/pull/15177)

### RSC Data Mode revalidation after errors in 7.7.1

*Source: `7.7.0`.*

Starting in 7.7.1, RSC Data Mode forces routes with errors to revalidate even if their `shouldRevalidate` callback returns `false`.

### Server requests on RSC client-loader navigation (8.3.0, unstable)

A route with a `clientLoader` can skip the server request after its components have rendered. The router still fetches any missing server-rendered elements. [RSC client-loader behavior](https://github.com/remix-run/react-router/pull/15323)

## Request scope and error reporting

### Current request in React Server Components (unstable)

*Source: `7.13.0`.*

Starting in 7.13.1, RSC server code can use `unstable_getRequest` to access the current request. [RSC request API](https://github.com/remix-run/react-router/pull/14758)

### Request scope in React Server Components

Wrap `next` in `storage.run(value, next)` from server middleware to expose request-scoped values through `AsyncLocalStorage.getStore()` in Server Components and Server Actions. [Context and AsyncLocalStorage](https://reactrouter.com/how-to/middleware#context-and-asynclocalstorage)

### RSC request error reporting (unstable)

*Source: `2026-11-react-router-release-notes`.*

`unstable_matchRSCServerRequest` passes loader, action, and middleware errors to `onError`, including middleware errors after a form action has consumed the request body. The default handler logs these errors with `console.error` unless the request was aborted. [RSC request errors](https://github.com/remix-run/react-router/pull/15598)
