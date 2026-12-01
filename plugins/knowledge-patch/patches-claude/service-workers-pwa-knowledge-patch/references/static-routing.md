# Static Service-Worker Routing

## Availability and rule inputs

### Feature detection for static routes

Source: `static-routing-api`.

`InstallEvent.addRoutes()` has limited browser support. Check for the method in the install listener and use the worker’s `fetch` listener for any required request handling on browsers without static routing. [Availability](https://developer.mozilla.org/en-US/docs/Web/API/InstallEvent/addRoutes)

### Rule arrays and URL pattern inputs

Source: `static-routing-api`.

Pass one rule object or a single array of rules to `addRoutes()`. A rule’s `urlPattern` also accepts a `URLPattern` constructor input object or an existing instance with `hasRegExpGroups === false`. [Parameters](https://developer.mozilla.org/en-US/docs/Web/API/InstallEvent/addRoutes#parameters)

```js
self.addEventListener("install", (event) => {
  if (typeof event.addRoutes !== "function") return;

  event.waitUntil(event.addRoutes([
    {
      condition: { urlPattern: { pathname: "/assets/*", baseURL: self.location.origin } },
      source: "network",
    },
    {
      condition: { urlPattern: new URLPattern("/fonts/*", self.location.origin) },
      source: "network",
    },
  ]));
});
```

## Matching, validation, and registration

### Boolean route conditions

> **Prerelease (`service-workers-crd-2026-06`):** This guidance may change before stable release.

The fields `urlPattern`, `requestMethod`, `requestMode`, `requestDestination`, and `runningStatus` combine with AND, and `runningStatus` accepts `"running"` or `"not-running"`. Use `or` (an array of conditions) or `not` (one condition) as the sole recognized member at its level, and give every condition object at least one recognized member.

```js
self.addEventListener("install", event => {
  event.waitUntil(event.addRoutes({
    condition: {
      or: [
        { urlPattern: "/assets/*", requestMethod: "GET" },
        { urlPattern: "/updates/*", runningStatus: "not-running" },
      ],
    },
    source: "network",
  }));
});
```

### URL pattern and method validation

> **Prerelease (`service-workers-crd-2026-06`):** This guidance may change before stable release.

Relative `urlPattern` values use the service worker script URL as their base, and patterns with custom regular-expression groups fail validation. `requestMethod` must be a valid, non-forbidden HTTP method and is normalized before matching.

### Route order and condition limits

> **Prerelease (`service-workers-crd-2026-06`):** This guidance may change before stable release.

Calls to `addRoutes()` append rules, and the first matching rule supplies the source. The draft's quota check rejects registration with `TypeError` at the 1,024th condition object across all rules or past 10 levels of nesting, counting the root and nested condition objects.

### Install lifetime and registration failures

> **Prerelease (`service-workers-crd-2026-06`):** This guidance may change before stable release.

`addRoutes()` rejects with `TypeError` for conditions that fail router validation, and its automatic install lifetime extension fulfills even when the registration promise rejects. Use `event.waitUntil(event.addRoutes(rule))` if a route registration failure should fail the install.

## Cache sources and network races

### Cache sources and network fallback

> **Prerelease (`service-workers-crd-2026-06`):** This guidance may change before stable release.

Use `source: { cacheName: "images-v1" }` to query a specific Cache Storage cache with default matching options. The draft's unnamed `"cache"` source checks the first cache in storage order, and a missing cache or cache miss sends the request to the network, bypassing the fetch handler and later routes.

### GET races and fetch listeners

> **Prerelease (`service-workers-crd-2026-06`):** This guidance may change before stable release.

Register a `fetch` listener during the worker script's initial evaluation to use `"fetch-event"` or `"race-network-and-fetch-handler"` as a source, since `addRoutes()` rejects these sources with `TypeError` without one. Set `requestMethod: "GET"` on race routes because the race runs only for GET, only a 2xx network response can win outright on the network branch, and `event.preloadResponse` resolves to `undefined` on that route.

### Reusing the network request in a static route race

> **Prerelease (`20260804`):** This guidance may change before stable release.

Forward the original request with `fetch(event.request)` to let the browser reuse the in-flight network response. If the handler leaves the request unhandled, the browser can use the already-started network response, including a non-2xx response.

## Navigation speculation and preload

### Speculative requests for GET navigations

> **Prerelease (`20260804`):** This guidance may change before stable release.

With navigation preload disabled and no static route matched, the browser may start a network request for a GET navigation before the fetch handler runs, even if the handler ultimately serves a cached response. `event.preloadResponse` resolves to `undefined` for this speculative request, and an explicit `"fetch-event"` route skips this speculation.

### Empty fetch listeners skip navigation preload

> **Prerelease (`20260804`):** This guidance may change before stable release.

When every registered `fetch` listener has an empty function body, the draft skips fetch event dispatch and navigation preload, even if preload is enabled. The browser can still start the worker.
