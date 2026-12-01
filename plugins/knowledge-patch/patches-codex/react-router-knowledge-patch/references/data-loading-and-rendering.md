# Data Loading and Rendering

Load this reference for data loading and rendering. Version labels distinguish migration steps and behavior changes; unstable and experimental labels are retained where applicable.

## Hydration and initial loading

### Initial partial hydration

*Source: `7.0.0`.*

Move `<RouterProvider fallbackElement>` to the root route's `HydrateFallback` or `hydrateFallbackElement`. During the initial load, `state.navigation.state` stays `"idle"`, so render the initial loading UI through the route fallback.

### Loader data in `HydrateFallback`

*Source: `7.2.0`.*

`Route.HydrateFallbackProps` includes optional `loaderData`, which lets the root fallback render build-time data in SPA Mode. The prop is available while child routes load and is `undefined` when the route's own `clientLoader` is hydrating.

### Client cache hydration without a fallback

When an SSR route sets `clientLoader.hydrate = true` and omits `HydrateFallback`, the initial client loader must return the same data as the server loader to avoid a hydration mismatch. To prime a client cache, store the result of `await serverLoader()` during hydration and return that same result. [Client-side caching](https://reactrouter.com/how-to/client-data#client-side-caching)

### Client loader redirects during hydration in 7.5.3

*Source: `7.5.0`.*

Redirects from a `clientLoader` now take effect when it runs during initial hydration.

### Interrupted client loader hydration in 7.15.1

*Source: `7.15.0`.*

If a client navigation aborts hydration before the hydration `clientLoader` resolves, `serverLoader()` no longer returns stale SSR data. [Hydration abort fix](https://github.com/remix-run/react-router/pull/15022)

### Initial redirects in SPA Mode

*Source: `7.4.0`.*

Root loader data is available after a redirect on the initial load in SPA Mode.

### Loader data keys in manual SSR in 7.5.1

*Source: `7.5.0`.*

The context returned by `createStaticHandler().query()` omits `loaderData` keys for routes without loaders. Code that decides whether to hydrate loader data can check `routeId in context.loaderData`, which also handles loaders that return `undefined`.

## SPA rendering and deployment fallbacks

### SPA fallback for prerendered sites

*Source: `7.2.0`.*

With `ssr: false`, serve prerendered files first, then rewrite other document requests to `__spa-fallback.html` if `/` was prerendered. When `/` is absent from the prerendered paths, `index.html` serves as the SPA fallback.

### Server route exports with SSR disabled

*Source: `7.2.0`.*

With `ssr: false`, routes cannot export `action` or `headers`. The root route can export a build-time `loader` in SPA Mode, and with prerendering configured a route can export a `loader` if a prerendered path matches it.

### Prerendered parents with SPA children

*Source: `7.2.0`.*

With `ssr: false`, a prerendered parent with a `loader` and children served by the SPA fallback causes a build error unless the parent also exports a `clientLoader`. Prerender the child paths or have the parent's `clientLoader` supply the data directly, since `serverLoader()` throws a 404 on SPA fallback paths.

### Browser-only imports in SPA Mode

*Source: `7.3.0`.*

The SPA Mode server build stubs every non-root route, so those routes and their dependencies can import browser-only modules. Keep the root route compatible with server rendering because it still renders at build time.

### SPA fallback in the development server (7.2.0)

With `ssr: false`, the dev server renders only through the root `HydrateFallback` for document requests to paths outside the prerender list, including apps with no `prerender` config. Direct `.data` requests to those paths return 404. [Development server behavior](https://github.com/remix-run/react-router/pull/12948)

### `NavLink` active state in the Framework SPA fallback

*Source: `2026-11-react-router-release-notes`.*

`NavLink` stays inactive in the prerendered SPA fallback. After hydration, React Router sets its active state from the browser URL. [SPA fallback active state](https://github.com/remix-run/react-router/pull/15818)

## Selecting and rendering static paths

### Static paths in a prerender callback

The `prerender` callback receives `getStaticPaths()`, which lets you keep the automatically discovered static URLs while adding concrete URLs for parameterized routes. [Prerender configuration](https://reactrouter.com/api/framework-conventions/react-router.config.ts#prerender)

```ts
import type { Config } from "@react-router/dev/config";

export default {
  prerender: async ({ getStaticPaths }) => [
    ...(await getStaticPaths()),
    "/products/sample",
  ],
} satisfies Config;
```

### Prerender paths without a leading slash (7.1.2)

A `prerender` entry such as `"about"` generates matching HTML and `.data` files for the same route. [Prerender path handling](https://github.com/remix-run/react-router/pull/12684)

### Unencoded prerender paths with SSR disabled

*Source: `7.7.0`.*

With `ssr: false`, `prerender` accepts literal UTF-8 paths, so you can list `/café` directly.

```ts
export default { ssr: false, prerender: ["/café"] };
```

### Prerendering resource routes

*Source: `7.0.0`.*

Resource routes can be prerendered. Include their URLs in the paths selected by `prerender` to generate their responses at build time (7.0.0).

In 7.2.0, `prerender: true` skips action-only resource routes. When React Router prerenders a resource route, its `.data` file contains data only for that route. [Resource route prerendering](https://github.com/remix-run/react-router/pull/13004)

In 7.2.0, prerendering can write a binary resource response, such as an image or PDF, as a static file. Return the binary `Response` from the resource loader and include the resource URL in `prerender`. [Binary prerendering](https://github.com/remix-run/react-router/pull/13039)

### Prerendering with a custom server (7.1.4)

React Router imports `virtual:react-router/server-build` directly to serve prerender requests. Initialize any dependencies that prerendered loaders need in code loaded by the server build. [Custom server prerendering](https://github.com/remix-run/react-router/pull/12759)

### Prerendered responses with trailing-slash-aware data requests

*Source: `7.18.0`.*

With `ssr: false` and `future.v8_trailingSlashAwareDataRequests: true`, the server handler now recognizes prerendered paths correctly and serves their prerendered responses. [Prerender response handling](https://github.com/remix-run/react-router/pull/15173)

## Prerender concurrency

### Stable prerender concurrency setting

*Source: `7.15.0`.*

In `react-router.config.ts`, rename `prerender.unstable_concurrency` to `prerender.concurrency`. [Prerender configuration](https://github.com/remix-run/react-router/pull/14999)

### Concurrent prerendering (unstable)

*Source: `7.9.0`.*

Starting in 7.9.5, set `prerender.unstable_concurrency` in `react-router.config.ts` to control how many paths prerender at once.

### Path selection for concurrent prerendering

The object form of `prerender` takes the path selection in `prerender.paths`. [Prerender concurrency](https://reactrouter.com/how-to/pre-rendering#concurrency-unstable)

```ts
// react-router.config.ts in v7.14
export default {
  prerender: {
    paths: ["/", "/blog"],
    unstable_concurrency: 4,
  },
};
```

## Loader revalidation

### Loader revalidation with SSR and SPA Mode

Framework Mode with SSR revalidates server loaders for routes that stay matched by default on navigations and form submissions, and a route can opt out by exporting `shouldRevalidate`. In SPA Mode, `shouldRevalidate` follows Data Mode defaults. [Route revalidation](https://reactrouter.com/start/framework/route-module#shouldrevalidate)

### Revalidation of build-time loader data

*Source: `7.2.0`.*

With `ssr: false`, a route that exports a `loader` and has no `clientLoader` skips revalidation by default. Use a `clientLoader` when the data needs to update after the build.

### Revalidation of client-only loaders with SSR

*Source: `7.4.0`.*

In an app with `ssr: true`, a route that exports `clientLoader` as its only loader can control its revalidation through `shouldRevalidate`.

### Revalidation of prerendered paths in 7.5.1

*Source: `7.5.0`.*

With `ssr: false` and `prerender`, navigating between prerendered paths with different route parameter values revalidates the route data.

### Default revalidation after failed actions

*Source: `7.10.0`.*

In Framework Mode, `defaultShouldRevalidate` passed to `shouldRevalidate` is now `false` after an action returns a 4xx or 5xx response.

### Stable revalidation overrides

*Source: `7.15.0`.*

Rename `unstable_defaultShouldRevalidate` to `defaultShouldRevalidate` on `<Link>` and `<Form>` and in options for `useLinkClickHandler`, `useSubmit`, `fetcher.submit`, and `setSearchParams`. When the option is `false`, the Single Fetch request for a new child route's data skips already matched parent loaders on routes without a `shouldRevalidate` export. [Option rename](https://github.com/remix-run/react-router/pull/14999) · [Parent loader behavior](https://github.com/remix-run/react-router/pull/15012)

### Per-call revalidation defaults (unstable)

*Source: `7.11.0`.*

Set `unstable_defaultShouldRevalidate: false` on a navigation or submission to opt out of revalidation by default. Routes with `shouldRevalidate` receive the supplied value as `defaultShouldRevalidate` and can override it.

Pass the flag as a prop on `<Form>`, `<fetcher.Form>`, or `<Link>`, or in the options to `submit`, `fetcher.submit`, `navigate`, or `setSearchParams`.

```tsx
<Link to="?analytics-param=1" unstable_defaultShouldRevalidate={false}>
  Add tracking parameter
</Link>
```

```ts
submit(formData, { method: "post", unstable_defaultShouldRevalidate: false });
```

### Stable revalidation callback

*Source: `7.6.0`.*

`useRevalidator().revalidate` keeps a stable reference across renders and can be used as an effect dependency.

### Scroll restoration during manual revalidation

*Source: `7.7.0`.*

Calling `useRevalidator().revalidate()` skips scroll restoration because it revalidates the current location.

### Navigation blockers during revalidation

*Source: `8.2.0`.*

Loader revalidation preserves `useBlocker()` state, so the app can still proceed with or reset a blocked navigation after revalidation.

## Submissions, fetchers, and action data

### Awaiting submissions, fetchers, and revalidation

*Source: `7.0.0`.*

The function returned by `useSubmit()`, the fetcher's `load()` and `submit()` methods, and `useRevalidator().revalidate()` now return promises you can await.

### Stable fetcher reset

*Source: `7.10.0`.*

Replace `fetcher.unstable_reset()` with `fetcher.reset()`.

### Fetcher reset (unstable)

*Source: `7.9.0`.*

Starting in 7.9.2, call `fetcher.unstable_reset()` on the result of `useFetcher()` to restore its initial `idle` state.

### Stable `useFetchers()` identity in 7.15.1

*Source: `7.15.0`.*

`useFetchers()` returns the same array reference until the fetchers change, so it can be used as a React dependency without triggering an effect on unrelated renders. [Fetcher result identity](https://github.com/remix-run/react-router/pull/15028)

### Relative submission actions (8.3.1)

`useSubmit()` and `fetcher.submit()` now honor the `relative` option when resolving a relative `action`. For example, `{ action: "..", relative: "path" }` resolves by URL segment even when one route contributes multiple segments. [Submission resolution change](https://github.com/remix-run/react-router/pull/15400)

### Case-insensitive form encodings

*Source: `2026-11-react-router-release-notes`.*

`<Form>` and `useSubmit()` handle `encType` and `formEncType` values case-insensitively. A value of `Multipart/Form-Data` submits as `multipart/form-data`. [Form encoding](https://github.com/remix-run/react-router/pull/15776)

### Action data during submissions to other routes

*Source: `2026-11-react-router-release-notes`.*

The current route keeps its `actionData` during the loading phase of a submission to another route. [Action data retention](https://github.com/remix-run/react-router/pull/15716)

### Undefined loader and action results

*Source: `7.0.0`.*

Loaders and actions may now return `undefined`, so handlers with no data result can omit an explicit `return null`.

## Single Fetch transport and resource responses

### Single Fetch stream timeout

*Source: `7.1.0`.*

Remove `abortDelay` from `<ServerRouter>` in a custom server entry. Export `streamTimeout` in milliseconds from `app/entry.server.tsx` to set how long Single Fetch waits for pending promises.

```ts
export const streamTimeout = 5_000;
```

### Direct resource route responses

*Source: `7.1.0`.*

Starting in 7.1.4, a direct request to a resource route serializes a returned string as `text/plain` and a returned object as `application/json`. Single Fetch requests to the route's `.data` URL encode those values with `turbo-stream`.

### Bodyless Single Fetch responses

*Source: `7.1.0`.*

Starting in 7.1.4, Single Fetch supports statuses that require an empty response body, such as `204 No Content`.

### Single Fetch response length

*Source: `7.7.0`.*

Single Fetch responses omit the `Content-Length` header, so consumers should treat the response size as unknown until they read the body.

### Invalid dates in Single Fetch data

*Source: `7.7.0`.*

Single Fetch can serialize invalid `Date` objects in loader and action data.

### CDN errors in Single Fetch

*Source: `7.9.0`.*

Starting in 7.9.3, a CDN error from a request that never reached the app server can reach the route `ErrorBoundary` directly. Previously, the boundary received a generic turbo-stream decoding error.

## Redirects, response headers, and route errors

### Single Fetch redirects in client loaders

*Source: `7.1.0`.*

When a server loader redirects, `await serverLoader()` inside a `clientLoader` throws the redirect `Response`. Let the response propagate if you catch loader errors.

### Single Fetch redirects from external middleware in 7.5.2

*Source: `7.5.0`.*

Middleware outside React Router can redirect a Single Fetch `.data` request by returning a bodyless 204 response with an `X-Remix-Redirect` header. The optional headers `X-Remix-Replace: true` and `X-Remix-Reload-Document: true` select history replacement and a document reload respectively. This protocol can change in a patch release. [Release note](https://github.com/remix-run/react-router/pull/13364)

```ts
return new Response(null, {
  status: 204,
  headers: { "X-Remix-Redirect": "/sign-in" },
});
```

### Headers from thrown data

*Source: `7.1.0`.*

Starting in 7.1.4, headers on a thrown `data()` result are available as `errorHeaders` in the route's `headers` export. React Router deduplicates `Set-Cookie` headers if that export also returns them.

### Status codes from thrown client action data

*Source: `7.6.0`.*

In Framework Mode, a `clientAction` that throws `data()` with a status now preserves that status in the route error.

### Status text from thrown route data

*Source: `7.10.0`.*

When a route handler throws `data()` with a `statusText` response option, the resulting `ErrorResponse` preserves that text for the error boundary.

### Loader data at action error boundaries in 7.5.3

*Source: `7.5.0`.*

When an action error bubbles to an ancestor `ErrorBoundary`, React Router preserves the handling route's existing `loaderData`.

### Server error serialization in 7.14.2

*Source: `7.14.0`.*

React Router automatically serializes only `Error` and its standard subtypes, such as `TypeError` and `SyntaxError`. Pass any custom error fields the client needs as explicit route data. [Error serialization change](https://github.com/remix-run/react-router/pull/14992)

### Redirect path normalization in 7.14.1

*Source: `7.14.0`.*

React Router now normalizes double slashes in redirect paths. [Redirect path normalization](https://github.com/remix-run/react-router/pull/14962)

### SSR hydration error formats

*Source: `7.18.0`.*

Framework Mode now encodes and decodes hydration errors with `turbo-stream`. Data Mode removes React Router's custom error serialization from its built-in SSR hydration flow. [Hydration error serialization](https://github.com/remix-run/react-router/pull/15175)

### Default server handling of HEAD requests

*Source: `7.9.0`.*

In 7.9.6, the default `entry.server.tsx` short-circuits document `HEAD` requests before React renders the response stream.

## Raw requests, normalized URLs, and data paths

### Data request defaults

*Source: `8.0.0`.*

Remove `future.v8_trailingSlashAwareDataRequests` and `future.v8_passThroughRequests` from the framework config. Trailing-slash-aware data URLs are mandatory, and loaders and actions always receive the raw `request` alongside the normalized `url`.

### Pass-through requests and URL normalization

*Source: `7.15.0`.*

Rename `future.unstable_passThroughRequests` to `future.v8_passThroughRequests` and read the normalized URL from `url` in loader, action, middleware, and instrumentation arguments. Custom servers using `staticHandler.query()` or `staticHandler.queryRoute()` should rename the `unstable_normalizePath` option to `normalizePath`. [API stabilization](https://github.com/remix-run/react-router/pull/14999)

```ts
// react-router.config.ts
export default { future: { v8_passThroughRequests: true } };
```

### Raw requests and normalized route URLs (unstable)

*Source: `7.13.0`.*

Starting in 7.13.2, enable `future.unstable_passThroughRequests` to receive the original HTTP `Request` in loaders, actions, and middleware. Use the `unstable_url` argument for the normalized `URL`, with the `.data` suffix and internal `index` and `_routes` query parameters removed. With the flag off, `unstable_url` represents the same URL as `request.url`. [Pass-through requests](https://github.com/remix-run/react-router/pull/14775)

```ts
// react-router.config.ts
export default {
  future: { unstable_passThroughRequests: true },
};
```

```ts
// app/routes/items.ts
import type { Route } from "./+types/items";

export function loader({ request, unstable_url }: Route.LoaderArgs) {
  return {
    pathname: unstable_url.pathname,
    requestPathname: new URL(request.url).pathname,
  };
}
```

### Stable trailing-slash-aware data requests

*Source: `7.16.0`.*

Rename `future.unstable_trailingSlashAwareDataRequests` to `future.v8_trailingSlashAwareDataRequests`. The old key now causes Framework Mode config resolution to fail. [Flag stabilization](https://github.com/remix-run/react-router/pull/15098)

```ts
// react-router.config.ts
export default {
  future: { v8_trailingSlashAwareDataRequests: true },
};
```

### Trailing-slash-aware data requests (unstable)

*Source: `7.12.0`.*

Enable `future.unstable_trailingSlashAwareDataRequests` so middleware, loaders, and actions see the same pathname in `request.url` for document and client data requests, including a trailing slash. Check cache rules and any logic that matches data request paths. The data URL for `/a/b/c/` changes from `/a/b/c.data` to `/a/b/c/_.data`, and the URL for `/` changes from `/_root.data` to `/_.data`. The data URL for `/a/b/c` is `/a/b/c.data`. [Trailing-slash data requests](https://github.com/remix-run/react-router/pull/14644)

```ts
// react-router.config.ts
export default {
  future: { unstable_trailingSlashAwareDataRequests: true },
};
```

### Single Fetch at the router basename (7.3.0)

With `basename: "/shop"`, Single Fetch uses `/shop/_root.data` for the app's root route. Include that path in any proxy rules for Single Fetch requests. [Basename handling](https://github.com/remix-run/react-router/pull/12898)

## Navigation promises and transitions

### Awaiting back and forward navigations

*Source: `7.10.0`.*

In Framework and Data Mode, the promise returned by `navigate(-1)` or another history delta now tracks the resulting navigation. Use `await navigate(-1)` when subsequent work depends on the navigation completing.

### Stable router transition controls

*Source: `7.15.0`.*

Rename `unstable_useTransitions` to `useTransitions` on `<BrowserRouter>`, `<HashRouter>`, `<HistoryRouter>`, `<MemoryRouter>`, `<Router>`, `<RouterProvider>`, and `<HydratedRouter>`, and in `useLinkClickHandler` options. [Transition API changes](https://github.com/remix-run/react-router/pull/14999)

### Router transition controls (unstable)

*Source: `7.10.0`.*

In Declarative Mode, `<BrowserRouter unstable_useTransitions>` wraps `Link` and `Form` navigations in `React.startTransition` as well as router state updates. Leaving the option unset wraps state updates only, and `unstable_useTransitions={false}` disables router-managed transitions.

In Framework and Data Mode, enabling the option requires React 19 and also exposes pending state through hooks such as `useNavigation()` and `useFetchers()` via `React.useOptimistic`. Use `useNavigate()` or `useSubmit()` to bypass the outer transition applied by `Link` and `Form`. Setting the option to `false` disables both router-managed transitions and optimistic updates. [React transitions guide](https://reactrouter.com/7.10.0/explanation/react-transitions)

### Navigation options inside descendant `<Routes>`

*Source: `2026-11-react-router-release-notes`.*

In Data and Framework modes, navigation from `<Link>` and the functions returned by `useNavigate()` and `useSearchParams()` inside descendant `<Routes>` now preserves supported options such as `mask`, `defaultShouldRevalidate`, `flushSync`, and `viewTransition`. [Navigation options](https://github.com/remix-run/react-router/pull/15781)

### Native browser downloads from router links

*Source: `2026-11-react-router-release-notes`.*

The browser handles clicks on `<Link download>` and custom links with a `download` attribute that use `useLinkClickHandler`. [Download links](https://github.com/remix-run/react-router/pull/15815)

## Masked locations and browser history

### Stable URL masking APIs

*Source: `7.15.0`.*

Use `mask` in place of `unstable_mask` on `<Link>` and in options for `useLinkClickHandler` and the function returned by `useNavigate()`. Read the optional `Location.mask` field in place of `Location.unstable_mask`. [Masking API changes](https://github.com/remix-run/react-router/pull/14999)

### URL masking in Framework and Data Mode (unstable)

*Source: `7.13.0`.*

Starting in 7.13.1, `<Link unstable_mask>` lets `to` select the route for a client-side navigation while `unstable_mask` sets the address shown in the browser. Read the masked location from `useLocation().unstable_mask`. A direct visit to the displayed URL loads that route on its own. [URL masking](https://github.com/remix-run/react-router/pull/14716)

```tsx
<Link to="/gallery?image=42" unstable_mask="/images/42">
  Open image
</Link>
```

### Masked history state across SSR (7.13.1, unstable)

React Router clears masking information from `history.state` on an SSR document load. Code that reads that state should account for it being cleared on a full reload. [Masking and history state](https://github.com/remix-run/react-router/pull/14716)

### Masked locations in hash history

*Source: `2026-11-react-router-release-notes`.*

Back and forward navigation to a masked hash-history entry restores the underlying router location associated with that entry. [Hash history](https://github.com/remix-run/react-router/pull/15771)

### URL origin with a custom browser window (7.16.0)

When browser history is configured with a custom `window`, React Router uses that window's origin to construct URLs. This affects routers mounted in a separate window or frame. [Custom window URL handling](https://github.com/remix-run/react-router/pull/15066)
