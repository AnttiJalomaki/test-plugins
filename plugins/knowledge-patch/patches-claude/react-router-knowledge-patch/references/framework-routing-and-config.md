# Framework Routing and Configuration

## Route configuration and filesystem helpers

### Existing Remix route callbacks (batch 7.0.0)

Use `remixConfigRoutes` to adapt a Remix `defineRoutes` callback to the `RouteConfig` format for `app/routes.ts`. This also lets you keep the Remix v1 filesystem convention during migration.

```ts
import { remixConfigRoutes } from "@react-router/remix-config-routes-adapter";
import { createRoutesFromFolders } from "@remix-run/v1-route-convention";

const routes = remixConfigRoutes((defineRoutes) =>
  createRoutesFromFolders(defineRoutes, { ignoredFilePatterns: ["**/.*", "**/*.css"] }),
);
```

### Remix adapter type for defining individual routes (batch 7.7.0)

Import `DefineRouteFunction` from `@react-router/remix-config-routes-adapter` to type a helper that receives the callback for defining a single route. `DefineRoutesFunction` remains available for the enclosing function.

### Explicit and filesystem routes in one config

In `app/routes.ts`, await `flatRoutes()` from `@react-router/fs-routes` before spreading the generated routes alongside explicit entries. [Configuring routes](https://reactrouter.com/start/framework/routing#configuring-routes)

```ts
import { route, type RouteConfig } from "@react-router/dev/routes";
import { flatRoutes } from "@react-router/fs-routes";

export default [
  route("/", "./home.tsx"),
  ...(await flatRoutes()),
] satisfies RouteConfig;
```

### Directory-relative route helpers

Use `relative(directory)` from `@react-router/dev/routes` to resolve route module files from a feature directory when splitting up `app/routes.ts`. [Route helpers](https://reactrouter.com/api/framework-conventions/routes.ts#basic)

```ts
import { relative, type RouteConfig } from "@react-router/dev/routes";

const { route } = relative("features/admin");

export default [route("admin", "./dashboard.tsx")] satisfies RouteConfig;
```

### Missing filesystem route directory (batch 7.1.0)

`flatRoutes()` from `@react-router/fs-routes` throws when the routes directory it scans is missing. Ensure the directory exists if your route config calls `flatRoutes()`.

### Filesystem routes outside the app directory (batch 7.13.0)

`@react-router/fs-routes` now resolves route file paths correctly when the directory scanned by `flatRoutes()` is outside the configured app directory. [Filesystem route paths](https://github.com/remix-run/react-router/pull/13937)

### ESM route config extensions (batch 7.7.0)

Framework Mode accepts `app/routes.mts` and `app/routes.mjs` as route configuration files.

### Reserved root route ID (batch 7.6.0)

Starting in 7.6.3, route config rejects `id: "root"` for a configured route. Give it a distinct ID.

### Environment variables in route configuration (batch 7.10.0)

Vite loads environment variables before evaluating `app/routes.ts`, so the route config can use `import.meta.env.VITE_*` values to decide which routes to register.

```ts
import { route, type RouteConfig } from "@react-router/dev/routes";

export default (
  import.meta.env.VITE_ENV_ROUTE === "my-route"
    ? [route("my-route", "routes/my-route.tsx")]
    : []
) satisfies RouteConfig;
```

### Custom Vite environment directory (7.2.0)

Framework Mode honors a custom `envDir` from `vite.config.ts` when locating `.env` files. [Environment directory support](https://github.com/remix-run/react-router/pull/12969)

### Future flags from config presets (batch 7.9.0)

Starting in 7.9.2, future flags supplied by `presets` in `react-router.config.ts` take effect during config resolution.

### React Router v8 upgrade warnings (batch 7.16.0)

Framework Mode tooling now warns about disabled v8 future flags, including `v8_middleware`, `v8_splitRouteModules`, `v8_viteEnvironmentApi`, `v8_passThroughRequests`, and `v8_trailingSlashAwareDataRequests`. [Future flag warnings](https://github.com/remix-run/react-router/pull/15029)

## Route-module splitting and lazy properties

### Automatic route-module splitting and best-effort opt-in (batch 7.0-guide)

React Router v7.2 adds support for automatic code splitting of route modules in Framework Mode.

Set `future.unstable_splitRouteModules: true` in `react-router.config.ts` to opt in to splitting route exports in production builds. An export that cannot be split stays in the main route chunk and the build succeeds. [Split Route Modules](https://remix.run/blog/split-route-modules#try-it-out)

```ts
export default {
  future: { unstable_splitRouteModules: true },
};
```

### Enforced splitting of route exports (batch 7.2.0)

In `react-router.config.ts`, set the unstable flag to `"enforce"` to fail a production build when `clientLoader`, `clientAction`, or `HydrateFallback` cannot be split. If exports share code defined in the route file, move that code into a separate module and import it.

```ts
export default {
  future: { unstable_splitRouteModules: "enforce" },
};
```

### Root route under enforced module splitting (unstable) (batch 7.4.0)

With `future.unstable_splitRouteModules: "enforce"`, the root route can contain exports that would fail the split check in another route. It always stays in a single chunk.

### Client middleware chunks in 7.4.1 (unstable) (batch 7.4.0)

With both `future.unstable_middleware` and `future.unstable_splitRouteModules` enabled, React Router can split `unstable_clientMiddleware` route exports into separate chunks.

### Stable route-module splitting flag (batch 7.10.0)

In `react-router.config.ts`, replace `future.unstable_splitRouteModules` with `future.v8_splitRouteModules`.

### Top-level route-module splitting (batch 8.0.0)

Move `future.v8_splitRouteModules` to the top-level `splitRouteModules` option in `react-router.config.ts`, where it defaults to `true`. Set it to `false` to keep each route module in a single chunk or `"enforce"` to require all routes to be splittable.

```ts
export default { splitRouteModules: false };
```

### Per-property lazy loading for route objects (batch 7.5.0)

In Data Mode, `route.lazy` accepts an object of async functions. Each function resolves to the value for its route property, so the loader, action, and component can live in separate modules.

```ts
import { createBrowserRouter } from "react-router";

const router = createBrowserRouter([
  {
    path: "/shows/:showId",
    lazy: {
      loader: async () => (await import("./show.loader")).loader,
      Component: async () => (await import("./show.component")).Component,
    },
  },
]);
```

### Lazy hydration fallbacks in 7.5.1 (batch 7.5.0)

After hydration, the object form of `route.lazy` skips the functions for `HydrateFallback` and `hydrateFallbackElement`. Put the fallback in its own module if it should load only when needed during hydration.

### Route error-boundary declarations (batch 8.0.0)

Remove `hasErrorBoundary` from route objects, `<Route>` props, and lazy route definitions. The router infers it from `ErrorBoundary` or `errorElement`, and `MapRoutePropertiesFunction` no longer requires that field in its return value.

## Route discovery and manifest deployment

### Lazy Route Discovery flag in Remix 2.11

When upgrading from Remix 2.10 to 2.11, rename `future.unstable_fogOfWar` to `future.unstable_lazyRouteDiscovery` to keep Lazy Route Discovery enabled. [Fog of War](https://remix.run/blog/fog-of-war#fog-of-war)

### Route discovery configuration (batch 7.6.0)

In `react-router.config.ts`, set `routeDiscovery: { mode: "initial" }` to include all routes in the initial document manifest. Lazy discovery defaults to `/__manifest`. Set a distinct manifest path when multiple apps share a server.

```ts
import type { Config } from "@react-router/dev/config";

export default {
  routeDiscovery: { mode: "lazy", manifestPath: "/shop-manifest" },
} satisfies Config;
```

### Lazy Route Discovery with SSR disabled (batch 7.2.0)

React Router disables Lazy Route Discovery whenever `ssr: false`, including when the app prerenders routes.

### Manifest path with eager route discovery (batch 7.16.0)

React Router disables the route manifest path when Lazy Route Discovery is off, including with `routeDiscovery: { mode: "initial" }`. [Manifest path change](https://github.com/remix-run/react-router/pull/15068)

### Lazy Route Discovery manifest requests (batch 7.9.0)

Starting in 7.9.2, manifest requests send one comma-separated `paths` query parameter in place of repeated `p` parameters. Update any custom manifest proxy or cache key that reads the old parameter.

### Document reloads after manifest changes (batch 7.3.0)

When a deployment changes the route manifest, Framework Mode's Lazy Route Discovery detects a stale manifest in an open session. A navigation to an undiscovered route reloads the destination URL, while a fetcher request to an undiscovered route reloads the current page.

### Ancestor routes in on-demand discovery (batch 7.4.0)

When an upward navigation triggers Lazy Route Discovery on demand, React Router also discovers ancestor pathless and index routes.

### Fetcher-aware route patching (batch 7.3.0)

The `patchRoutesOnNavigation` callback now receives `fetcherKey`, which identifies the fetcher that triggered route discovery.

### Fetcher route-patching paths (batch 7.7.0)

For fetcher calls, `patchRoutesOnNavigation` now receives `path` without the query string. A fetcher request to `/items?sort=name` supplies `/items` for route discovery.

### Link discovery and prefetching

The `discover` and `prefetch` props on `<Link>` and `<NavLink>` are available only in Framework Mode. [API availability by mode](https://reactrouter.com/start/modes#api--mode-availability-table)

## Server bundles and deployment base paths

### Assign routes to server bundles

The `serverBundles` callback receives the matched route branch and returns a bundle ID. React Router uses that ID as the directory name under the server build directory. [Server bundles configuration](https://reactrouter.com/api/framework-conventions/react-router.config.ts#serverbundles)

```ts
import type { Config } from "@react-router/dev/config";

export default {
  serverBundles: ({ branch }) =>
    branch.some((route) => route.id === "admin") ? "admin" : "main",
} satisfies Config;
```

### Server bundle IDs under the Vite Environment API (batch 7.3.0)

When combining `future.unstable_viteEnvironmentApi` with `serverBundles`, use bundle IDs without hyphens, such as `apiV1`, because each ID also names a Vite environment.

### Prerendering with multiple server bundles (batch 7.14.0)

With `future.v8_viteEnvironmentApi: true`, you can use `prerender` and `serverBundles` together in `react-router.config.ts`. [Multi-bundle prerendering](https://github.com/remix-run/react-router/pull/14921)

### Data router base paths in 7.8.2 (batch 7.8.0)

Data router `basename` accepts values such as `"app"` without a leading slash.

### Vite base and router basename in 7.15.1 (batch 7.15.0)

`@react-router/dev` supports setting both Vite `base` and React Router `basename` to `/app/` when the app directory is named `app`. The virtual server build now resolves its imports correctly in that configuration. [Base path fix](https://github.com/remix-run/react-router/pull/15027)

## Matching and route ranking

### Route params after optional static segments (batch 8.2.0)

A route like `/school?/user/:id` now extracts `id` correctly for both `/school/user/42` and `/user/42`. Consecutive optional static segments such as `/one?/two?` also match correctly.

### Ranking routes with extension suffixes (batch 8.2.0)

A parameter with a static suffix still ranks as a dynamic segment. A literal route such as `/sitemap.xml` now wins over `/:name.xml` regardless of their declaration order.

### Optional marker limit in `matchPath()` (batch 2026-11-react-router-release-notes)

React Router 8.5.3 limits each `matchPath()` pattern to 12 optional (`?`) markers. Patterns with more than 12 are rejected. [Pattern limit](https://github.com/remix-run/react-router/pull/15827)

### Case-sensitive client routes and route stubs (batch 2026-11-react-router-release-notes)

Framework Mode applies `caseSensitive` during client hydration, navigation, and lazy route discovery, matching server route behavior. `createRoutesStub()` also honors `caseSensitive`. [Case-sensitive matching](https://github.com/remix-run/react-router/pull/15808)

## Navigation, history, and link behavior

### Awaiting back and forward navigations (batch 7.10.0)

In Framework and Data Mode, the promise returned by `navigate(-1)` or another history delta now tracks the resulting navigation. Use `await navigate(-1)` when subsequent work depends on the navigation completing.

### Isolated `setSearchParams` updater values (batch 7.7.0)

The functional updater passed to `setSearchParams` receives a copy of the current `URLSearchParams`. Mutating and returning that copy leaves the hook's current value in sync with the URL if a navigation blocker cancels the update.

### History constructors for v6 migrations (batch 7.12.0)

`react-router` exports `UNSAFE_createMemoryHistory` and `UNSAFE_createHashHistory` alongside `UNSAFE_createBrowserHistory`. Use these exports to carry a custom history through a v6-to-v7 migration with `unstable_HistoryRouter`. [History exports](https://github.com/remix-run/react-router/pull/14663)

### URL origin with a custom browser window (7.16.0)

When browser history is configured with a custom `window`, React Router uses that window's origin to construct URLs. This affects routers mounted in a separate window or frame. [Custom window URL handling](https://github.com/remix-run/react-router/pull/15066)

### Navigation options inside descendant `<Routes>` (batch 2026-11-react-router-release-notes)

In Data and Framework modes, navigation from `<Link>` and the functions returned by `useNavigate()` and `useSearchParams()` inside descendant `<Routes>` now preserves supported options such as `mask`, `defaultShouldRevalidate`, `flushSync`, and `viewTransition`. [Navigation options](https://github.com/remix-run/react-router/pull/15781)

### Native browser downloads from router links (batch 2026-11-react-router-release-notes)

The browser handles clicks on `<Link download>` and custom links with a `download` attribute that use `useLinkClickHandler`. [Download links](https://github.com/remix-run/react-router/pull/15815)

## URL masking

### URL masking in Framework and Data Mode (unstable) (batch 7.13.0)

Starting in 7.13.1, `<Link unstable_mask>` lets `to` select the route for a client-side navigation while `unstable_mask` sets the address shown in the browser. Read the masked location from `useLocation().unstable_mask`. A direct visit to the displayed URL loads that route on its own. [URL masking](https://github.com/remix-run/react-router/pull/14716)

```tsx
<Link to="/gallery?image=42" unstable_mask="/images/42">
  Open image
</Link>
```

### Masked history state across SSR (7.13.1, unstable)

React Router clears masking information from `history.state` on an SSR document load. Code that reads that state should account for it being cleared on a full reload. [Masking and history state](https://github.com/remix-run/react-router/pull/14716)

### Stable URL masking APIs (batch 7.15.0)

Use `mask` in place of `unstable_mask` on `<Link>` and in options for `useLinkClickHandler` and the function returned by `useNavigate()`. Read the optional `Location.mask` field in place of `Location.unstable_mask`. [Masking API changes](https://github.com/remix-run/react-router/pull/14999)

### Masked locations in hash history (batch 2026-11-react-router-release-notes)

Back and forward navigation to a masked hash-history entry restores the underlying router location associated with that entry. [Hash history](https://github.com/remix-run/react-router/pull/15771)

## Router transitions

### Router transition controls (unstable) (batch 7.10.0)

In Declarative Mode, `<BrowserRouter unstable_useTransitions>` wraps `Link` and `Form` navigations in `React.startTransition` as well as router state updates. Leaving the option unset wraps state updates only, and `unstable_useTransitions={false}` disables router-managed transitions.

In Framework and Data Mode, enabling the option requires React 19 and also exposes pending state through hooks such as `useNavigation()` and `useFetchers()` via `React.useOptimistic`. Use `useNavigate()` or `useSubmit()` to bypass the outer transition applied by `Link` and `Form`. Setting the option to `false` disables both router-managed transitions and optimistic updates. [React transitions guide](https://reactrouter.com/7.10.0/explanation/react-transitions)

### Stable router transition controls (batch 7.15.0)

Rename `unstable_useTransitions` to `useTransitions` on `<BrowserRouter>`, `<HashRouter>`, `<HistoryRouter>`, `<MemoryRouter>`, `<Router>`, `<RouterProvider>`, and `<HydratedRouter>`, and in `useLinkClickHandler` options. [Transition API changes](https://github.com/remix-run/react-router/pull/14999)
