# Security, Observability, and CSP

Load this reference for security, observability, and csp. Version labels distinguish migration steps and behavior changes; unstable and experimental labels are retained where applicable.

## Validating action origins and reverse proxy hosts

### Cross-origin action submissions

*Source: `7.12.0`.*

React Router checks the origin of submissions to UI routes to protect against CSRF. Use the `allowedActionOrigins` field in `react-router.config.ts` to permit submissions from trusted external origins. [Action-origin checks](https://github.com/remix-run/react-router/pull/14708) · [CSRF advisory](https://github.com/remix-run/react-router/security/advisories/GHSA-h5cw-625j-3rxh)

### Action-origin rejection and wildcard matching

*Source: `7.13.0`.*

Failed action-origin checks now return HTTP 400, and `**` in `allowedActionOrigins` matches every domain. Starting in 7.13.1, failed RSC origin checks also return HTTP 400 and render the corresponding error UI. [HTTP status](https://github.com/remix-run/react-router/pull/14737) · [Wildcard matching](https://github.com/remix-run/react-router/pull/14722) · [RSC origin checks](https://github.com/remix-run/react-router/pull/14755)

### Action origins behind reverse proxies

*Source: `7.18.0`.*

Action-origin validation now uses the `host` in the `Request` URL constructed by the server adapter. If legitimate mutations fail behind a reverse proxy, check whether the adapter supplies an internal host and review `allowedActionOrigins` in `react-router.config.ts`. [Action-origin validation](https://github.com/remix-run/react-router/pull/15185)

### Runtime action-origin configuration

To configure allowed action origins at runtime, pass a build factory to your custom server's request handler and set `allowedActionOrigins` on the returned build. [Allowed action origins](https://reactrouter.com/api/framework-conventions/react-router.config.ts#allowedactionorigins)

```ts
import express from "express";
import { createRequestHandler } from "@react-router/express";

export const app = express();

app.use(
  createRequestHandler({
    build: async () => {
      const build = await import("virtual:react-router/server-build");
      const host = process.env.ACTION_ORIGIN_HOST;
      return host ? { ...build, allowedActionOrigins: [host] } : build;
    },
  }),
);
```

## Cookies and session storage

### Cookie and session factories

*Source: `7.0.0`.*

Cookie and session APIs now require the global Web Crypto `crypto` API. Import `createCookie`, `createSessionStorage`, `createCookieSessionStorage`, and `createMemorySessionStorage` from `react-router` when migrating code that used the corresponding platform-specific `*Factory` exports, which have been removed.

### In-memory session IDs (8.3.0)

`createMemorySessionStorage()` generates UUIDs for new sessions. Treat the ID as an opaque string in development tools and test fixtures. [Session ID change](https://github.com/remix-run/react-router/pull/15302)

### Removing flashed session values

*Source: `2026-11-react-router-release-notes`.*

`session.unset(key)` clears both the regular and flashed values for that key. In typed sessions, `key` can be a flash-only key. [Session unset](https://github.com/remix-run/react-router/pull/15811)

### Invalid session cookie payloads

*Source: `2026-11-react-router-release-notes`.*

An invalid cookie payload produces an empty session. Storage adapters receive only nonempty string session IDs, and cookie-backed sessions accept only non-array objects as session data. [Session cookie validation](https://github.com/remix-run/react-router/pull/15809)

## CSP nonces and link attributes

### Default CSP nonce during server rendering

*Source: `7.18.0`.*

Set `nonce` on `<ServerRouter>` in the server entry to supply a default CSP nonce to nonce-aware SSR components. A component's explicit `nonce` takes precedence. [ServerRouter nonce propagation](https://github.com/remix-run/react-router/pull/15170)

### CSP nonces on framework links

*Source: `7.8.0`.*

Pass a CSP nonce to `<Links nonce={nonce} />` or `<PrefetchPageLinks page="/settings" nonce={nonce} />`.

### CSP nonces on inline critical CSS

*Source: `7.13.0`.*

In 7.13.0, `<Links nonce={nonce} />` also applies the nonce to the inline `<style>` element for critical CSS. [Critical CSS nonce](https://github.com/remix-run/react-router/pull/14691)

### CSP nonces on script module preloads

*Source: `7.15.0`.*

`<Scripts nonce={nonce} />` also applies the nonce to the `<link rel="modulepreload">` elements it generates. [Module preload nonce](https://github.com/remix-run/react-router/commit/af5d49b)

### Cross-origin attributes on framework links

*Source: `7.13.0`.*

Pass `crossOrigin` to `<Links>` to set the CORS mode for the link elements it renders. [Links `crossOrigin` prop](https://github.com/remix-run/react-router/pull/14687)

```tsx
<Links crossOrigin="anonymous" />
```

### CSP nonce on the SRI import map (unstable)

*Source: `7.12.0`.*

With `future.unstable_subResourceIntegrity` enabled, `<Scripts nonce={nonce} />` applies the nonce to the generated `<script type="importmap">` as well. [Import-map nonce](https://github.com/remix-run/react-router/pull/14675)

## Subresource integrity configuration

### Top-level subresource integrity setting

*Source: `7.15.0`.*

Move `future.unstable_subResourceIntegrity` to the top-level `subResourceIntegrity` option in `react-router.config.ts`. The old flag is also removed from the runtime `FutureConfig` type. [SRI configuration](https://github.com/remix-run/react-router/pull/14999)

```ts
// react-router.config.ts
export default { subResourceIntegrity: true };
```

### Subresource integrity for browser scripts (unstable)

*Source: `7.5.0`.*

Enable `future.unstable_subResourceIntegrity` in `react-router.config.ts` to generate an import map with `integrity` entries for scripts loaded by the browser.

```ts
export default {
  future: { unstable_subResourceIntegrity: true },
};
```

## Client and server error reporting

### Stable client error reporting

*Source: `7.11.0`.*

Rename `unstable_onError` to `onError` on both `<RouterProvider>` and `<HydratedRouter>`. [Error reporting](https://reactrouter.com/7.11.0/how-to/error-reporting#client-errors)

```tsx
<HydratedRouter onError={reportError} />
```

### Client error reporting in 7.8.2 (unstable)

*Source: `7.8.0`.*

Pass `unstable_onError={reportError}` to `<RouterProvider>` or `<HydratedRouter>` to report client-side errors.

### Client error callback arguments (unstable)

*Source: `7.9.0`.*

In 7.9.6, the second argument to `unstable_onError` on `<RouterProvider>` and `<HydratedRouter>` becomes an object with `location`, `params`, and optional React `errorInfo`. Move code that reads the component stack to `info.errorInfo?.componentStack`.

### Route patterns in client error reports (unstable)

*Source: `7.10.0`.*

Read `info.unstable_pattern` from the second argument to `unstable_onError` on `<RouterProvider>` or `<HydratedRouter>` to group client errors by route pattern.

### Initial SPA loader errors in 7.15.1

*Source: `7.15.0`.*

`<RouterProvider onError={reportError} />` now reports synchronous errors from loaders during initial SPA startup. [Initial error reporting](https://github.com/remix-run/react-router/pull/15039)

### Error reporting parameters on Single Fetch requests (7.6.0)

When a route ends in a dynamic segment, the Framework Mode server's `handleError` gets the correct route parameter value in `params` for a Single Fetch `.data` request. [Error handler parameters](https://github.com/remix-run/react-router/pull/13481)

## Instrumentation and route patterns

### Stable instrumentation APIs

*Source: `7.15.0`.*

Rename `unstable_instrumentations` to `instrumentations` and read `pattern` in place of `unstable_pattern` in loader, action, middleware, and instrumentation arguments. Drop the `unstable_` prefix from the types `ServerInstrumentation`, `ClientInstrumentation`, `InstrumentRequestHandlerFunction`, `InstrumentRouterFunction`, `InstrumentRouteFunction`, and `InstrumentationHandlerResult`. [Instrumentation API changes](https://github.com/remix-run/react-router/pull/14999)

### Runtime instrumentation (unstable)

*Source: `7.9.0`.*

Starting in 7.9.5, pass an `unstable_instrumentations` array to `createBrowserRouter` in Data Mode. In Framework Mode, export the array from `entry.server.tsx` or pass it as a prop to `<HydratedRouter>` in `entry.client.tsx` to instrument server requests, client navigations and fetches, loaders, actions, middleware, and lazy routes. [Instrumentation guide](https://reactrouter.com/7.9.5/how-to/instrumentation)

### Uninterpolated route patterns (unstable)

*Source: `7.9.0`.*

Starting in 7.9.5, read `unstable_pattern` from the arguments to a loader, action, or middleware to group logs by a route pattern such as `/blog/:slug`.

### Route metadata in instrumentation results

*Source: `8.1.0`.*

After awaiting a server request, client navigation, or client fetcher instrumentation callback, read the normalized URL, matched route pattern, and route params from `result.meta?.url`, `result.meta?.pattern`, and `result.meta?.params`. Server request instrumentation also exposes the HTTP response status as `result.statusCode` when known.

```ts
export const instrumentations = [
  {
    handler(handler) {
      handler.instrument({
        async request(handleRequest) {
          const result = await handleRequest();
          console.log(result.meta?.pattern, result.statusCode);
        },
      });
    },
  },
];
```

## Security fixes and dependency updates

### Redirect and scroll restoration security update

*Source: `7.12.0`.*

Upgrade to 7.12.0 for redirect-location validation and HTML escaping of server-rendered `ScrollRestoration` keys. [Open redirect XSS advisory](https://github.com/remix-run/react-router/security/advisories/GHSA-2w69-qvjg-hvjx) · [Scroll restoration XSS advisory](https://github.com/remix-run/react-router/security/advisories/GHSA-8v8x-cx79-35w7)

### Security updates

*Source: `7.9.0`.*

Upgrade to 7.9.6 for the cumulative 7.9 security fixes. Version 7.9.0 escapes HTML in `meta()` JSON-LD, 7.9.4 validates file-session IDs in `@react-router/node`, and 7.9.6 fixes unexpected external redirects from untrusted paths. [JSON-LD advisory](https://github.com/remix-run/react-router/security/advisories/GHSA-3cgp-3xvw-98x8) · [File-session advisory](https://github.com/remix-run/react-router/security/advisories/GHSA-9583-h5hc-x8cw) · [Redirect advisory](https://github.com/remix-run/react-router/security/advisories/GHSA-9jcx-v3wj-wh4m)

### Prerendering and SPA Mode security update in 7.5.2

*Source: `7.5.0`.*

Upgrade to 7.5.2 for the fixes to cache poisoning involving SPA Mode and prerendering. [GHSA-f46r-rw29-r322](https://github.com/remix-run/react-router/security/advisories/GHSA-f46r-rw29-r322), [GHSA-cpj6-fhp6-mr6j](https://github.com/remix-run/react-router/security/advisories/GHSA-cpj6-fhp6-mr6j)

### Host-header security update in 7.4.1

*Source: `7.4.0`.*

Upgrade to 7.4.1 for the host-header validation fix. [CVE-2025-31137](https://github.com/remix-run/react-router/security/advisories/GHSA-4q56-crqp-v477)

### Valibot security update in 7.10.1

*Source: `7.10.0`.*

Upgrade `@react-router/dev` to 7.10.1 to get its Valibot dependency update to `^1.2.0`. [GHSA-vqpr-j7v3-hqw9](https://github.com/advisories/GHSA-vqpr-j7v3-hqw9)

### Serve dependency security update

*Source: `7.11.0`.*

Upgrade `@react-router/serve` to 7.11.0 for the `compression` and `morgan` dependency updates addressing the `on-headers` advisory. [GHSA-76c9-3jph-rj3q](https://github.com/advisories/GHSA-76c9-3jph-rj3q)
