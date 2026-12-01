# SSR, Hydration, and Routing

## Server rendering and prerendering

### Server route and app shell providers

*Source: `20-guides`.*

Register the separate `ServerRoute[]` table in `app.config.server.ts` using `provideServerRendering` from `@angular/ssr`. To serve an app shell for routes with `RenderMode.Client`, add `withAppShell` to the same provider.

```ts
import {provideServerRendering, withAppShell, withRoutes} from '@angular/ssr';
import {AppShell} from './app-shell';
import {serverRoutes} from './app.routes.server';

export const serverConfig = {
  providers: [provideServerRendering(withRoutes(serverRoutes), withAppShell(AppShell))],
};
```

### Default rendering for SSR routes

*Source: `19.0.0`.*

With SSR enabled, v19 prerenders routes without parameters and renders parameterized routes on the server by default. The preview server-route configuration can also prerender a parameterized route at build time by returning one parameter object per URL, such as `[{id: '1'}, {id: '2'}]` for `product/:id`.

### Hybrid and static build output

*Source: `20-guides`.*

The default hybrid configuration uses prerendering and emits a server entry point. Use `RenderMode.Server` for routes that need per-request rendering, or set `"outputMode": "static"` in the build target options in `angular.json` to emit a fully static build without a server entry point.

### Catch-all prerender parameters and fallbacks

*Source: `20-guides`.*

For a catch-all segment, return the slash-separated path under the literal key `'**'`. Set `fallback` to `PrerenderFallback.Client` for client rendering or `PrerenderFallback.None` to leave ungenerated paths unhandled. The default is `PrerenderFallback.Server`. If fetching parameter values through DI, call `inject()` before the first `await` in `getPrerenderParams()`.

```ts
import {PrerenderFallback, RenderMode, ServerRoute} from '@angular/ssr';

export const serverRoutes: ServerRoute[] = [{
  path: 'docs/:version/**',
  renderMode: RenderMode.Prerender,
  fallback: PrerenderFallback.Client,
  async getPrerenderParams() {
    return [{version: 'v1', '**': 'setup/linux'}];
  },
}];
```

### Redirects in prerendered pages

*Source: `20-guides`.*

A route's `redirectTo` produces an HTTP redirect during SSR. Prerendering emits an HTML page with a `<meta http-equiv="refresh">` redirect.

### CLI request handlers for custom SSR servers

*Source: `20-guides`.*

For the CLI dev server and build, export the Web request handler using `createRequestHandler`. In Node, export `createNodeRequestHandler(app)` from `@angular/ssr/node` for an Express app. Pass the incoming request to `AngularNodeAppEngine.handle(req)`, write a returned response with `writeResponseToNodeResponse(response, res)`, and call `next()` when the engine returns `null`.

```ts
import {AngularAppEngine, createRequestHandler} from '@angular/ssr';

const engine = new AngularAppEngine();
export const reqHandler = createRequestHandler((request: Request) => engine.handle(request));
```

### Server-side URL resolution

*Source: `2026-09-angular-core-release-notes`.*

Angular 22.1.5 treats HTTP(S) URLs without an authority as relative during SSR. The platform-server URL resolver rejects protocol-relative paths in 20.3.33, 21.2.25, and 22.2.1, so use an explicit scheme and host for external URLs. [Relative URL resolution](https://github.com/angular/angular/commit/3b8723ce3d88b2bf871185736bc33e3cf9a189f4) · [20.3.33](https://github.com/angular/angular/releases/tag/v20.3.33) · [21.2.25](https://github.com/angular/angular/releases/tag/v21.2.25) · [22.2.1](https://github.com/angular/angular/releases/tag/v22.2.1)

## Request state and pending work

### Request-scoped provider values

*Source: `20-guides`.*

Top-level server providers configured with `useValue` reuse the same value across requests. Use a provider such as `{provide: REQUEST_STATE, useFactory: () => new Map()}` to give each SSR request its own state.

### Request and response injection tokens

*Source: `20-guides`.*

Import `REQUEST`, `RESPONSE_INIT`, and `REQUEST_CONTEXT` from `@angular/core` to read the Web `Request`, set response headers or status at runtime, and receive the optional second argument to the server engine's `handle(request, context)`. The tokens can be `null` during builds, prerendering, browser rendering, and route extraction during a development request.

### Document injection from core

*Source: `20-guides`.*

`@angular/core` exports `DOCUMENT`. Use `inject(DOCUMENT)` in a service that updates the rendered document, such as a service that adds a canonical link during SSR.

### Pending observable work in zoneless SSR

*Source: `19.0.0`.*

The router and `HttpClient` already register pending work. For a custom observable, use `pendingUntilEvent(injector)` to keep the application pending through its first emission.

```ts
results$.pipe(pendingUntilEvent(injector)).subscribe();
```

### Manually tracking pending SSR tasks

*Source: `21-platform-guides`.*

`PendingTasks.add()` returns a cleanup function. When custom asynchronous work must finish before Angular serializes the page, call the cleanup function in `finally` so a failure releases the pending task too.

```ts
// In an async method, with PendingTasks injected as this.pendingTasks.
const finish = this.pendingTasks.add();
try {
  this.data.set(await loadData());
} finally {
  finish();
}
```

## Hydration and transferred state

### Nested incremental hydration

*Source: `19-guides`.*

An event trigger on a nested `@defer` block hydrates its dehydrated ancestors first, and `hydrate when` can fire only once the block has no dehydrated ancestor. `hydrate never` keeps the entire subtree dehydrated on the initial server-rendered load, while regular triggers and placeholders still apply on subsequent client-side renders.

```html
@defer (on viewport; hydrate never) {
  <app-article />
} @placeholder {
  <p>Loading article…</p>
}
```

### Missing hydration nodes

*Source: `2026-11-angular-core-release-notes`.*

In 22.2.7, a missing hydration comment produces `NG0502`, and a missing hydration text node produces `NG0512`. [Missing comment](https://github.com/angular/angular/commit/22b7937849e7bdbf1dc1f465d01b8828a986170e) · [Missing text node](https://github.com/angular/angular/commit/490be3e2c24328048217c251e8e37afa32a3a6fc)

### HTTP transfer-cache settings

*Source: `20-guides`.*

Configure `provideClientHydration(withHttpTransferCacheOptions(...))` from `@angular/platform-browser`. Eligible requests default to `GET` and `HEAD` without `Authorization` or `Proxy-Authorization`. Cached responses omit headers by default. Use `includeHeaders` to retain selected response headers, `includePostRequests` for read-only POSTs, or `includeRequestsWithAuthHeaders` when auth headers leave the response content unchanged.

```ts
http.get('/api/catalog', {transferCache: {includeHeaders: ['ETag']}});
http.get('/api/profile', {transferCache: false});
```

When the server and browser use different API origins, use the `HTTP_TRANSFER_CACHE_ORIGIN_MAP` token from `@angular/common/http` to map server origins to browser origins so hydration can reuse the responses.

### TransferState keys named like prototype properties

*Source: `2026-10-angular-core-release-notes`.*

In 22.2.4, Angular preserves keys named like object prototype properties when reading serialized transfer state. This lets a `TransferState` key such as `makeStateKey<string>('constructor')` survive the server-to-client transfer. [Transfer state change](https://github.com/angular/angular/commit/be85e4eb749e14f78b5fd2b385912759ee35ddc6)

## HTTP requests, headers, and responses

### Exact HTTP header value deletion

*Source: `21.2.20`.*

`HttpHeaders.delete(name, value)` now removes only exact value matches. For a header containing `alpha` and `alphabet`, deleting `alphabet` leaves `alpha`. [HTTP fix](https://github.com/angular/angular/commit/fec5977df4dda3a10d5ce2923e3e06d86ba11ee7)

### Immutability of HTTP clones

*Source: `21.2.20`.*

Changes to a clone of an immutable HTTP value stay local to the clone when a read materializes it. [HTTP fix](https://github.com/angular/angular/commit/e33d69a71c5beb8fe5785b53fd6b37658334e8e0)

### Root HTTP interceptor placement

*Source: `21.2.20`.*

Root interceptors now run in the terminal request chain. When a child `HttpClient` delegates with `withRequestsMadeViaParent()`, these interceptors run in the chain that sends the request to the backend. [HTTP fix](https://github.com/angular/angular/commit/caf616670fd20d528aa69e0131cc17d60f0cc27d)

### UTF-8 decoding for JSON responses

*Source: `22.1.2`.*

`HttpClient` decodes JSON responses as UTF-8 even when the response's `Content-Type` declares another charset. [HTTP fix](https://github.com/angular/angular/commit/4f7e9987fa35888de43895bfd859382dfa436e51)

### Multiple Cache-Control headers

*Source: `2026-10-angular-core-release-notes`.*

In 22.2.4, Angular's HTTP cache handling considers all `Cache-Control` header values when directives are split across multiple header fields. [Cache-Control handling](https://github.com/angular/angular/commit/2251098d520c8825965cecabe54792a0c9949fcc)

### Empty arrays in HTTP parameters

*Source: `2026-11-angular-core-release-notes`.*

In 22.2.6, `new HttpParams({fromObject: {tag: []}})` omits the `tag` parameter. [HTTP parameter handling](https://github.com/angular/angular/commit/5cd5f0b76094eb6e1d456371d25371561f60b594)

### HTTP QUERY requests

*Source: `2026-11-angular-core-release-notes`.*

Angular 22.3.0 adds `HttpClient.query()` for sending an HTTP `QUERY` request with a body, for example `const matches$ = http.query('/api/books', {author: 'Octavia Butler'})`. [HTTP client method](https://github.com/angular/angular/commit/effbe56432499b961b0c8ad97e4777c310923cad)

## Route redirects and URL matching

### Asynchronous route redirects

*Source: `20.0.0`.*

A `redirectTo` function can resolve the destination asynchronously, for example `{path: 'start', redirectTo: async () => await loadLandingPath()}`.

### Redirecting by throwing a command

*Source: `2026-09-angular-core-release-notes`.*

The Router now handles a `RedirectCommand` thrown during navigation as a redirect. With `RedirectCommand` imported from `@angular/router`, use `throw new RedirectCommand(router.parseUrl('/sign-in'))`. [Router change](https://github.com/angular/angular/commit/b65dea4f03e5fc01093a718c990c72ae9165c43f)

*Source: `2026-10-angular-core-release-notes`.*

In 22.2.4, redirects thrown as a `RedirectCommand` follow the configured guard order. A cancellation or redirect from an earlier guard takes precedence over a later guard's thrown redirect. [Guard ordering](https://github.com/angular/angular/commit/2f0e2ac5e7fbf91cbec2399cb2fb069cc03d4e27)

### Absolute redirects from redirect functions

*Source: `2026-09-angular-core-release-notes`.*

In 22.2.1 the Router also applies its absolute redirect limit to destinations produced by a `redirectTo` function. [Router change](https://github.com/angular/angular/commit/8b6dd5e947d74af79d50f1bace38b3229b451bab)

### Comparing URL trees directly

*Source: `2026-09-angular-core-release-notes`.*

Import `containsTree` from `@angular/router` to compare two `UrlTree` values with explicit matching rules. [Router API](https://github.com/angular/angular/commit/2720362818cdeb2a940171e4ab6f21cf78c6a302)

```ts
import {containsTree, type Router} from '@angular/router';

function isInCatalog(router: Router, url: string): boolean {
  return containsTree(router.parseUrl(url), router.parseUrl('/catalog'), {
    paths: 'subset',
    queryParams: 'ignored',
    matrixParams: 'ignored',
    fragment: 'ignored',
  });
}
```

### Protocol-relative URLs in the Router

*Source: `22.1.2`.*

The Router applies special handling for protocol-relative URLs such as `//example.com/path` only during serialization. [Router fix](https://github.com/angular/angular/commit/2f82601662a958b3accd4d22dff7ad4ec7c56d77)

### Named outlet validation

*Source: `2026-09-angular-core-release-notes`.*

In 20.3.33, 21.2.25, and 22.2.1, the Router rejects duplicate outlet names in a URL even in production builds. An outlet must match a route before the Router processes the outlet's child segments. [20.3.33](https://github.com/angular/angular/releases/tag/v20.3.33) · [21.2.25](https://github.com/angular/angular/releases/tag/v21.2.25) · [22.2.1](https://github.com/angular/angular/releases/tag/v22.2.1)

### Null query parameters in snapshot URL trees

*Source: `2026-10-angular-core-release-notes`.*

In 22.2.4, `createUrlTreeFromSnapshot(snapshot, [], {page: null})` creates a tree with the `page` query parameter omitted. [Snapshot URL tree change](https://github.com/angular/angular/commit/d1da1a7c4ccb0b0648bd58fcf90d864eb8894582)

### Changing RouterLinkActive classes

*Source: `2026-10-angular-core-release-notes`.*

In 22.2.4, changing the `routerLinkActive` input on an active link replaces the previously applied classes with the new list. [Active class change](https://github.com/angular/angular/commit/702ba3a2eb60e537b2398815ba6f83777d0572bc)

## Navigation, resource loading, and route lifecycle

### Router integration with the Navigation API

*Source: `22`.*

Opt in with `provideRouter(routes, withExperimentalPlatformNavigation())`. The Router can intercept navigation from ordinary anchors as well as `RouterLink` and use native scroll restoration for back and forward navigation.

### Downloads and history redirects with the Navigation API

*Source: `2026-10-angular-core-release-notes`.*

With the Router's Navigation API integration enabled in 22.2.4, links with `download` go through the browser's download handling. The integration also handles Router redirects during browser back and forward navigation. [Downloads](https://github.com/angular/angular/commit/6ccbb0f6aa74770e7fb6d40988dc289c06b1787f) · [History redirects](https://github.com/angular/angular/commit/b8383a1987ab25a402112f5de3208de2073cde74)

### History restoration after canceled navigation

*Source: `2026-11-angular-core-release-notes`.*

In 22.2.6, cancellation before the first successful navigation leaves browser history in place. With Navigation API integration, the Router restores the URL without reloading the page. [Initial cancellation](https://github.com/angular/angular/commit/0a40f5ac4e3468a17062d27349831a17e3df387b) · [URL restoration](https://github.com/angular/angular/commit/53e9164101487537e919a828247473ea3a28521c)

### Focus reset for individual navigations

*Source: `2026-11-angular-core-release-notes`.*

In 22.2.5, the Router reads `focusReset` from navigation extras. In 22.3.0, it is typed on `NavigationBehaviorOptions`, so a caller can pass it in `router.navigateByUrl('/orders', {focusReset})`. [Navigation extras](https://github.com/angular/angular/commit/ca42fefa566048ac6f52b5e3714ec61929d81ad3) · [Navigation option](https://github.com/angular/angular/commit/8260542ce03780d158638723ccaf7f52e9708da1)

### Per-link scroll behavior

*Source: `2026-11-angular-core-release-notes`.*

In 22.3.0, `RouterLink` takes a `scroll` input for the link's navigation. For example, use `<a routerLink="/orders" [scroll]="scrollMode">Orders</a>` with the component's scroll setting. [Link input](https://github.com/angular/angular/commit/34ea5922baba42439f8bca6382dc61be73743672)

### Public Router resources

*Source: `2026-09-angular-core-release-notes`.*

Router resources are public in 22.2.0, and a resource on `ActivatedRoute` can be refreshed with `reload()`. Blocking depends on the resource's loading status, and 22.2.1 sets a blocking resource's initial input synchronously on route activation. [Public API](https://github.com/angular/angular/commit/3064f3f1dccd78177bf3b86f8ea231102884f0d7) · [Reload](https://github.com/angular/angular/commit/6f5a4a06c2e7c565e584c72910c2d8fa7ba9cb2f) · [Blocking status](https://github.com/angular/angular/commit/094bce9e3defe7e9fd56f951641f3bb74248d06a) · [Initial input](https://github.com/angular/angular/commit/d23932f2fd134e6e2608b2ccefdd69c5d9b8f83c)

*Source: `2026-11-angular-core-release-notes`.*

In 22.3.0, route resources react to changes in their inputs, and resource loading can run in parallel as dependencies become available. [Router resources](https://github.com/angular/angular/commit/4742af1435957d4a325c338255e0dbed8c4b0298)

### Route cleanup

*Source: `22`.*

Opt in to automatic teardown of inactive routes' injectors with `provideRouter(routes, withExperimentalAutoCleanupInjectors())`. When a custom `RouteReuseStrategy` evicts a cached route, call `destroyDetachedRouteHandle(handle)` from `@angular/router` to destroy its detached component.

*Source: `2026-09-angular-core-release-notes`.*

Automatic cleanup of inactive route injectors is stable in 22.2.0. [Router stabilization](https://github.com/angular/angular/commit/7137a41223079b4b172aeccb5031347fcc947b79)

### Route error boundaries

*Source: `2026-11-angular-core-release-notes`.*

In 22.3.0, enable route error boundaries with `provideRouter(routes, withErrorBoundaries())` and set `errorComponent: OrderErrorComponent` on a route to give it a fallback. The Router warns if a route sets `errorComponent` while the feature is disabled. [Route error handling](https://github.com/angular/angular/commit/262417f15558b8999da310613173c2f88b6ede62) · [Configuration warning](https://github.com/angular/angular/commit/d536c91325ff68b714e7e3ed822a66d98b327acf)

### Stable Router view transitions

*Source: `2026-11-angular-core-release-notes`.*

Router view transitions are stable in 22.3.0. Enable them with `provideRouter(routes, withViewTransitions())`. [View transition stabilization](https://github.com/angular/angular/commit/64502f9ae23ce7ec0ca7769f68854273c097aeeb)
