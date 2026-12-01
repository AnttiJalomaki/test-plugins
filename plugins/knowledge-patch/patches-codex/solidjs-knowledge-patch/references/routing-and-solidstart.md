# Routing and SolidStart

## Tooling, deployment, and package alignment

### Vite replaces Vinxi

SolidStart 2.0.0 supports Solid v1 applications and replaces Vinxi with direct use of Vite 8’s Environment API, powered by Rolldown. Deployment plugins integrate directly with the Vite setup.

### Router 1.x version alignment

Router 1.0 is a nonbreaking version realignment from 0.16. Use Router 1.x with Solid 1.x and SolidStart 2.0. For Solid 2, the router's `next` tag moves from `1.0.0-next.*` to `2.0.0-next.*`.

### Vite 6 support on the 1.x line

SolidStart 1.1 adds support for Vite 6. The DeVinxi migration moved maintenance of SolidStart 1.x to the `1.x` branch.

### Nitro 2 deployment plugin

Nitro 2 integration for Vite is published as `@solidjs/vite-plugin-nitro-2`. Its `0.2.0` release includes support fixes for the Netlify and Cloudflare edge presets.

### Vite preview command

SolidStart adds `vite preview` support in `2.0.0-alpha.2` for serving a local preview of a built application.

### Configurable public directory

SolidStart 1.2 allows a custom directory for public assets. The default is `public`.

## Filesystem routes and layouts

### Parenthesized route names

SolidStart 1.0 (source batch: `solidstart-1.0.0`).

SolidStart omits parenthesized parts of filesystem route names from URL matching while retaining their effect on the route tree. This supports route groups, named index routes, and breaks from normal nesting.

```tsx
// src/routes/(shop)/products.tsx matches /products
export default function Products() {
  return <h1>Products</h1>;
}
```

### Accessing generated route configuration

SolidStart 1.0 (source batch: `solidstart-1.0.0`).

Call `FileRoutes()` directly to get SolidStart's generated configuration for use with your chosen router.

```ts
import { FileRoutes } from "@solidjs/start/router";

const routes = FileRoutes();
```

### Route-module configuration in 1.0

SolidStart 1.0 (source batch: `solidstart-1.0.0`).

Export `route` from a filesystem route module to supply router options such as `load` and `matchFilters`. SolidStart lazy-wraps the default export and sets it as the route's `component`.

```tsx
import type { RouteDefinition } from "@solidjs/router";
import { getStory } from "~/lib/api";

export const route = {
  load({ params }) {
    void getStory(params.id);
  },
  matchFilters: { id: /^\d+$/ },
} satisfies RouteDefinition;

export default function Story() {
  return <h1>Story</h1>;
}
```

### Suspense for file-routed pages

Wrap the root layout's children in `<Suspense>` to avoid hydration errors when using `<FileRoutes />`. Its generated router config contains UI routes only.

```tsx
import { Router } from "@solidjs/router";
import { FileRoutes } from "@solidjs/start/router";
import { Suspense } from "solid-js";

export default function App() {
  return (
    <Router root={props => <Suspense>{props.children}</Suspense>}>
      <FileRoutes />
    </Router>
  );
}
```

### Optional and catch-all file routes

`src/routes/users/[[id]].tsx` matches both `/users` and `/users/42`. `src/routes/blog/[...post].tsx` captures the remaining segments as one slash-delimited string, so `useParams().post` is `news/today` for `/blog/news/today`.

### Layout files and index pages

Use `src/routes/blog.tsx` to render a shared layout around routes in `src/routes/blog/`, placing the active child at `props.children`. `src/routes/blog/index.tsx` renders the index page at `/blog`.

## Path matching, URL parameters, and navigation

### Static path matching

As of 0.16.2, paths with doubled slashes such as `//dash` and `/foo//bar` go to the not-found state. A single trailing slash still matches, and static segments such as `/+foo` and `/@user` match their raw pathnames.

### Optional and repeated URL parameters

Search parameter arrays represent repeated keys, such as `?tag=solid&tag=router`. As of 0.15.4, `Params` and the exported `SearchParams` type allow missing values, and `"id" in params` works on the object from `useParams()`.

### Search parameter updates in the same tick

From 0.16.2, consecutive synchronous `setSearchParams` calls merge into the pending destination, so both updates survive.

```tsx
const [, setSearchParams] = useSearchParams();
setSearchParams({ page: "2" });
setSearchParams({ sort: "name" });
```

### Route configuration types

In 0.16.2, an annotated `RouteDefinition[]` accepts typed preload functions and route components because its data generic defaults to `any`. A `VoidComponent` is a valid route component, so a page without an outlet can omit `children` from its props.

### Navigation vetoes

From 0.16.2, a `useBeforeLeave` listener can check `event.defaultPrevented` to see whether another listener has already canceled the navigation.

### Reading current route matches

Call the accessor returned by `useCurrentMatches()` to read the current matches. In 0.16.2 the returned array is a copy, so mutating it has no effect on router state.

### Back and forward scroll restoration

Enable `scrollRestoration` to let the browser router manage history-entry scroll positions, including across reloads. Router 1.0 restores the saved offset once after navigation settles, so content that grows later leaves the viewport at the position the document could reach at that point.

```tsx
<Router scrollRestoration>
  <Route path="/" component={() => <main>Home</main>} />
</Router>
```

### Preloading a route by path

Call the function returned by `usePreloadRoute()` to preload a destination. It accepts a string path as of 0.14.9.

```tsx
const preloadRoute = usePreloadRoute();
preloadRoute("/reports");
```

## API routes and request locals

### File-routed `OPTIONS` handlers

SolidStart 1.1 recognizes an `OPTIONS` export from an API route module, so the endpoint can handle CORS preflight requests at the same path.

```ts
// src/routes/api/items.ts
export function OPTIONS() {
  return new Response(null, {
    status: 204,
    headers: {
      "Access-Control-Allow-Origin": "https://app.example.com",
      "Access-Control-Allow-Methods": "GET, OPTIONS",
    },
  });
}
```

### Application-typed request locals

From 1.1, augment `App.RequestEventLocals` in a declaration file to type the values your application stores on the request event's `locals`.

```ts
// src/app.d.ts
export {};

declare global {
  namespace App {
    interface RequestEventLocals {
      userId?: string;
    }
  }
}
```

### API routes under an application base URL

SolidStart `2.0.0-alpha.1` applies the configured base URL to API route matching, so callers include that prefix when addressing the endpoint.

## Server functions and mutation responses

### Server-function metadata import

From 1.1, import `getServerFunctionMeta` from `@solidjs/start`. The export from `@solidjs/start/server` is deprecated.

### Server-function transport in 1.x

SolidStart 1.1 switched to the TanStack server-functions plugin in a breaking upgrade and returns HTTP 404 for an unknown server function. SolidStart 1.3 switched to Seroval's JSON mode, and 1.3.2 fixes a 1.3.0 regression that could loop indefinitely on an unexpected response such as an S3 XML error.

### Server-function serialization

SolidStart 1.0 (source batch: `solidstart-1.0.0`).

Client calls to functions marked `"use server"` can receive serialized async iterables, streams, and promises, allowing the client to consume results as they become available.

### Single-flight mutations

SolidStart 1.0 (source batch: `solidstart-1.0.0`).

After a mutation, Solid Router can start loading data for the redirect destination on the server and stream it in the mutation response while the client follows the redirect.

### Streaming server functions

Source batch: `2026-11-solid-js-release-notes`.

Use `live()` to stream server functions over a persistent connection.

### Server functions in TSRX modules

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

Lowered `.tsrx` modules can go through the server-function directive transform while retaining path-stable function IDs.

## Server-function transport and SSR response handling

### The provideEvent callback

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

An HTTP dispatch hook must invoke the callback passed to `provideEvent` exactly once. Skipping it or invoking it twice causes a sanitized HTTP 500.

### Preserving transport headers in prepareRequest

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

Build on the supplied request init and preserve the transport headers when adding headers such as authorization. An invalid return fails at the call site, and a hook can deliberately replace the body or signal while preserving the transport headers.

### Recognizing successful server-function responses

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

A 2xx response must carry the transport’s body-format tag or its verbatim-passthrough marker. An untagged success, such as an HTML response from an incorrect proxy route, rejects the call.

### Request context for streamed server functions

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

The server-function request event remains available inside generator bodies, stream pulls, and encoded result getters for HTTP dispatch and direct SSR calls.

### Empty server-function POSTs from adapters

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

An adapter-provided empty POST stream can represent a zero-argument call. A non-empty body still requires valid transport framing.

### Decoded server-function argument keys

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

The transport strips own `__proto__` keys recursively from decoded JSON and codec arguments, including nested values in arrays, maps, and sets.

### Composed SSR responses and late redirects

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

Runtime-composed SSR responses drop stale body-framing headers when the body changes. A redirect issued after streaming starts emits a client redirect script only for relative or HTTP(S) targets.

### Server-function error stacks

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

Server-function errors default to serializing stacks according to the compiled development variant.
