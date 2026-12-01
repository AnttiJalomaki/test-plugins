# Framework Routing and Configuration

Load this reference for framework routing and configuration. Version labels distinguish migration steps and behavior changes; unstable and experimental labels are retained where applicable.

## Defining route configuration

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

### Existing Remix route callbacks

*Source: `7.0.0`.*

Use `remixConfigRoutes` to adapt a Remix `defineRoutes` callback to the `RouteConfig` format for `app/routes.ts`. This also lets you keep the Remix v1 filesystem convention during migration.

```ts
import { remixConfigRoutes } from "@react-router/remix-config-routes-adapter";
import { createRoutesFromFolders } from "@remix-run/v1-route-convention";

const routes = remixConfigRoutes((defineRoutes) =>
  createRoutesFromFolders(defineRoutes, { ignoredFilePatterns: ["**/.*", "**/*.css"] }),
);
```

### ESM route config extensions

*Source: `7.7.0`.*

Framework Mode accepts `app/routes.mts` and `app/routes.mjs` as route configuration files.

### Missing filesystem route directory

*Source: `7.1.0`.*

`flatRoutes()` from `@react-router/fs-routes` throws when the routes directory it scans is missing. Ensure the directory exists if your route config calls `flatRoutes()`.

### Filesystem routes outside the app directory

*Source: `7.13.0`.*

`@react-router/fs-routes` now resolves route file paths correctly when the directory scanned by `flatRoutes()` is outside the configured app directory. [Filesystem route paths](https://github.com/remix-run/react-router/pull/13937)

### Reserved root route ID

*Source: `7.6.0`.*

Starting in 7.6.3, route config rejects `id: "root"` for a configured route. Give it a distinct ID.

### Route error-boundary declarations

*Source: `8.0.0`.*

Remove `hasErrorBoundary` from route objects, `<Route>` props, and lazy route definitions. The router infers it from `ErrorBoundary` or `errorElement`, and `MapRoutePropertiesFunction` no longer requires that field in its return value.

### Future flags from config presets

*Source: `7.9.0`.*

Starting in 7.9.2, future flags supplied by `presets` in `react-router.config.ts` take effect during config resolution.

## Path matching and case sensitivity

### Optional marker limit in `matchPath()`

*Source: `2026-11-react-router-release-notes`.*

React Router 8.5.3 limits each `matchPath()` pattern to 12 optional (`?`) markers. Patterns with more than 12 are rejected. [Pattern limit](https://github.com/remix-run/react-router/pull/15827)

### Route params after optional static segments

*Source: `8.2.0`.*

A route like `/school?/user/:id` now extracts `id` correctly for both `/school/user/42` and `/user/42`. Consecutive optional static segments such as `/one?/two?` also match correctly.

### Ranking routes with extension suffixes

*Source: `8.2.0`.*

A parameter with a static suffix still ranks as a dynamic segment. A literal route such as `/sitemap.xml` now wins over `/:name.xml` regardless of their declaration order.

### Case-sensitive client routes and route stubs

*Source: `2026-11-react-router-release-notes`.*

Framework Mode applies `caseSensitive` during client hydration, navigation, and lazy route discovery, matching server route behavior. `createRoutesStub()` also honors `caseSensitive`. [Case-sensitive matching](https://github.com/remix-run/react-router/pull/15808)

### Data router base paths in 7.8.2

*Source: `7.8.0`.*

Data router `basename` accepts values such as `"app"` without a leading slash.

## Discovering routes and updating manifests

### Route discovery configuration

*Source: `7.6.0`.*

In `react-router.config.ts`, set `routeDiscovery: { mode: "initial" }` to include all routes in the initial document manifest. Lazy discovery defaults to `/__manifest`. Set a distinct manifest path when multiple apps share a server.

```ts
import type { Config } from "@react-router/dev/config";

export default {
  routeDiscovery: { mode: "lazy", manifestPath: "/shop-manifest" },
} satisfies Config;
```

### Manifest path with eager route discovery

*Source: `7.16.0`.*

React Router disables the route manifest path when Lazy Route Discovery is off, including with `routeDiscovery: { mode: "initial" }`. [Manifest path change](https://github.com/remix-run/react-router/pull/15068)

### Lazy Route Discovery with SSR disabled

*Source: `7.2.0`.*

React Router disables Lazy Route Discovery whenever `ssr: false`, including when the app prerenders routes.

### Document reloads after manifest changes

*Source: `7.3.0`.*

When a deployment changes the route manifest, Framework Mode's Lazy Route Discovery detects a stale manifest in an open session. A navigation to an undiscovered route reloads the destination URL, while a fetcher request to an undiscovered route reloads the current page.

### Ancestor routes in on-demand discovery

*Source: `7.4.0`.*

When an upward navigation triggers Lazy Route Discovery on demand, React Router also discovers ancestor pathless and index routes.

### Fetcher-aware route patching

*Source: `7.3.0`.*

The `patchRoutesOnNavigation` callback now receives `fetcherKey`, which identifies the fetcher that triggered route discovery.

### Fetcher route-patching paths

*Source: `7.7.0`.*

For fetcher calls, `patchRoutesOnNavigation` now receives `path` without the query string. A fetcher request to `/items?sort=name` supplies `/items` for route discovery.

### Lazy Route Discovery manifest requests

*Source: `7.9.0`.*

Starting in 7.9.2, manifest requests send one comma-separated `paths` query parameter in place of repeated `p` parameters. Update any custom manifest proxy or cache key that reads the old parameter.

### Lazy Route Discovery flag in Remix 2.11

When upgrading from Remix 2.10 to 2.11, rename `future.unstable_fogOfWar` to `future.unstable_lazyRouteDiscovery` to keep Lazy Route Discovery enabled. [Fog of War](https://remix.run/blog/fog-of-war#fog-of-war)

### Link discovery and prefetching

The `discover` and `prefetch` props on `<Link>` and `<NavLink>` are available only in Framework Mode. [API availability by mode](https://reactrouter.com/start/modes#api--mode-availability-table)

## Splitting route modules

### Top-level route-module splitting

*Source: `8.0.0`.*

Move `future.v8_splitRouteModules` to the top-level `splitRouteModules` option in `react-router.config.ts`, where it defaults to `true`. Set it to `false` to keep each route module in a single chunk or `"enforce"` to require all routes to be splittable.

```ts
export default { splitRouteModules: false };
```

### Stable route-module splitting flag

*Source: `7.10.0`.*

In `react-router.config.ts`, replace `future.unstable_splitRouteModules` with `future.v8_splitRouteModules`.

### Automatic and best-effort route-module splitting

*Source: `7.0-guide`.*

React Router v7.2 adds support for automatic code splitting of route modules in Framework Mode.

Set `future.unstable_splitRouteModules: true` in `react-router.config.ts` to opt in to splitting route exports in production builds. An export that cannot be split stays in the main route chunk and the build succeeds. [Split Route Modules](https://remix.run/blog/split-route-modules#try-it-out)

```ts
export default {
  future: { unstable_splitRouteModules: true },
};
```

### Enforced splitting of route exports

*Source: `7.2.0`.*

In `react-router.config.ts`, set the unstable flag to `"enforce"` to fail a production build when `clientLoader`, `clientAction`, or `HydrateFallback` cannot be split. If exports share code defined in the route file, move that code into a separate module and import it.

```ts
export default {
  future: { unstable_splitRouteModules: "enforce" },
};
```

### Root route under enforced module splitting (unstable)

*Source: `7.4.0`.*

With `future.unstable_splitRouteModules: "enforce"`, the root route can contain exports that would fail the split check in another route. It always stays in a single chunk.

### Client middleware chunks in 7.4.1 (unstable)

*Source: `7.4.0`.*

With both `future.unstable_middleware` and `future.unstable_splitRouteModules` enabled, React Router can split `unstable_clientMiddleware` route exports into separate chunks.

## Loading individual route properties

### Per-property lazy loading for route objects

*Source: `7.5.0`.*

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

### Lazy hydration fallbacks in 7.5.1

*Source: `7.5.0`.*

After hydration, the object form of `route.lazy` skips the functions for `HydrateFallback` and `hydrateFallbackElement`. Put the fallback in its own module if it should load only when needed during hydration.

## Build manifests and completion hooks

### Build manifest migration

*Source: `7.0.0`.*

Replace the Remix Vite plugin's `manifest` option with `buildEnd({ buildManifest })` in `react-router.config.ts`. The hook's `reactRouterConfig` argument drops `publicPath`, and Vite manifests, when enabled, are written to `build/client/.vite/manifest.json` and `build/server/.vite/manifest.json`.

```ts
import type { Config } from "@react-router/dev/config";
import { writeFile } from "node:fs/promises";

export default {
  async buildEnd({ buildManifest }) {
    await writeFile("build/manifest.json", JSON.stringify(buildManifest, null, 2));
  },
} satisfies Config;
```

### Vite config in the build hook

Read the resolved Vite configuration from the `viteConfig` property of the `buildEnd` callback's argument, for example to locate the project with `viteConfig.root`. [Build hook](https://reactrouter.com/api/framework-conventions/react-router.config.ts#buildend)

### Build completion after prerendering

*Source: `8.1.0`.*

The `buildEnd` hook in `react-router.config.ts` runs after prerendering completes, so it can process the generated files.

## Vite environments and server bundles

### Vite Environment API and prerendering

*Source: `8.0.0`.*

Remove `future.v8_viteEnvironmentApi` and `future.unstable_previewServerPrerendering`. Framework Mode always uses the Vite Environment API, and builds prerender through the Vite preview server.

### Stable Vite Environment API flag

*Source: `7.10.0`.*

In `react-router.config.ts`, replace `future.unstable_viteEnvironmentApi` with `future.v8_viteEnvironmentApi`.

### Vite Environment API opt-in

*Source: `7.2.0`.*

Set `future.unstable_viteEnvironmentApi: true` in `react-router.config.ts` to opt in to experimental Vite Environment API support.

### Assign routes to server bundles

The `serverBundles` callback receives the matched route branch and returns a bundle ID. React Router uses that ID as the directory name under the server build directory. [Server bundles configuration](https://reactrouter.com/api/framework-conventions/react-router.config.ts#serverbundles)

```ts
import type { Config } from "@react-router/dev/config";

export default {
  serverBundles: ({ branch }) =>
    branch.some((route) => route.id === "admin") ? "admin" : "main",
} satisfies Config;
```

### Server bundle IDs under the Vite Environment API

*Source: `7.3.0`.*

When combining `future.unstable_viteEnvironmentApi` with `serverBundles`, use bundle IDs without hyphens, such as `apiV1`, because each ID also names a Vite environment.

### Prerendering with multiple server bundles

*Source: `7.14.0`.*

With `future.v8_viteEnvironmentApi: true`, you can use `prerender` and `serverBundles` together in `react-router.config.ts`. [Multi-bundle prerendering](https://github.com/remix-run/react-router/pull/14921)

### Custom Vite SSR environments

*Source: `7.3.0`.*

With `future.unstable_viteEnvironmentApi` enabled, another Vite plugin can provide a custom `Vite.DevEnvironment` for `ssr`.

### Vite SSR environment plugin order (unstable)

*Source: `7.4.0`.*

With `future.unstable_viteEnvironmentApi` enabled, a Vite plugin that overrides the default SSR environment can appear before or after the React Router plugin.

### External Vite server environments

*Source: `7.18.0`.*

With `future.v8_viteEnvironmentApi: true`, the Framework Mode build hooks process only the app's own server build. Additional server environments registered by plugins such as Nitro are skipped. [Vite environment build hooks](https://github.com/remix-run/react-router/pull/14883)

### SSR dependency discovery in Vite (7.3.0, unstable)

With `future.unstable_viteEnvironmentApi` enabled, React Router populates `optimizeDeps.entries` and `optimizeDeps.include` for the SSR environment when `environments.ssr.optimizeDeps.noDiscovery` is set to `false` in the Vite config. [SSR dependency optimization](https://github.com/remix-run/react-router/pull/13007)

## Vite configuration, assets, and development transforms

### Environment variables in route configuration

*Source: `7.10.0`.*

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

### Custom Vite client output (7.3.0)

Framework Mode honors a custom Vite `build.assetsDir` and client `build.rollupOptions.output.entryFileNames`. For example, put the browser entry files under `static/`. [Asset directory](https://github.com/remix-run/react-router/pull/13077) · [Client entry names](https://github.com/remix-run/react-router/pull/13098)

```ts
// vite.config.ts
import { reactRouter } from "@react-router/dev/vite";
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [reactRouter()],
  build: {
    assetsDir: "static",
    rollupOptions: {
      output: { entryFileNames: "static/[name]-[hash].js" },
    },
  },
});
```

### Vite client asset directory fallback (7.6.0, unstable)

With `future.unstable_viteEnvironmentApi` enabled, React Router uses Vite's `environments.client.build.assetsDir` for the client build and falls back to `build.assetsDir` when the client environment has no override. [Asset directory resolution](https://github.com/remix-run/react-router/pull/13491)

### Server build assets

*Source: `7.6.0`.*

Starting in 7.6.1, React Router retains assets in the server build when `build.ssrEmitAssets` is enabled in the Vite config.

### Vite Rolldown options

*Source: `8.2.0`.*

On Vite 8 and later, `@react-router/dev` detects user-supplied `rolldownOptions` in the Vite config.

### Vite watch settings in development

*Source: `7.18.0`.*

`@react-router/dev` now applies Vite's `server.watch` settings to the child compiler in development, so configured watch exclusions apply there too. [Vite watch settings](https://github.com/remix-run/react-router/pull/15178)

### Critical CSS transforms in development (7.6.0)

React Router extracts critical CSS through Vite's client environment during development. Apply any Vite plugin transforms needed for the inline styles in that environment. [Critical CSS extraction](https://github.com/remix-run/react-router/pull/13503)
