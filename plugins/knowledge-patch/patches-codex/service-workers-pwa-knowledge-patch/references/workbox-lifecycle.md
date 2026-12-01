# Workbox Lifecycle and Deployment

## Service worker registration, updates, and activation

### Top-level await in module service workers

> **Prerelease (`service-workers-spec`):** This guidance may change before stable release.

A module service worker’s registration or update rejects with `TypeError` if the entry module or a statically imported dependency uses top-level `await`. Move asynchronous initialization into the events that need it and pass its promise to `waitUntil()` or `respondWith()` as appropriate. [Update](https://www.w3.org/TR/2026/CRD-service-workers-20260812/#update-algorithm) · [Is Async Module](https://www.w3.org/TR/2026/CRD-service-workers-20260812/#is-async-module-algorithm)

### Trusted Types for registration URLs

> **Prerelease (`service-workers-spec`):** This guidance may change before stable release.

When the page enforces Trusted Types for script sinks, pass a `TrustedScriptURL` from an allowed policy as the first argument to `navigator.serviceWorker.register()`. [Registration steps](https://www.w3.org/TR/2026/CRD-service-workers-20260812/#navigator-service-worker-register)

```js
const policy = trustedTypes.createPolicy("service-worker", {
  createScriptURL(url) {
    if (url !== "/sw.js") throw new TypeError("Unexpected service worker URL");
    return url;
  },
});

navigator.serviceWorker.register(policy.createScriptURL("/sw.js"));
```

### Registration and update jobs wait for DOMContentLoaded

> **Prerelease (`service-workers-spec`):** This guidance may change before stable release.

For a document that calls `navigator.serviceWorker.register()` or `registration.update()`, the draft schedules the job after that document’s `DOMContentLoaded` event has been dispatched. An early call can therefore leave its promise pending while the page is still parsing. [Run Job](https://www.w3.org/TR/2026/CRD-service-workers-20260812/#run-job-algorithm)

### Update checks on service worker events

A service worker event can trigger an update check if the worker script has not been downloaded in the previous 24 hours. [Download, install and activate](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API#download_install_and_activate)

### Activation continues after a rejected lifetime promise

> **Prerelease (`service-workers-spec`):** This guidance may change before stable release.

During `activate`, the worker waits for promises passed to `waitUntil()` to settle and can reach `activated` even if one rejects. The worker must be able to handle subsequent events if an activation-time migration or cleanup fails or is interrupted. [Activation steps](https://www.w3.org/TR/2026/CRD-service-workers-20260812/#activation-algorithm)

### HTTP testing in Firefox

For HTTP testing, turn on **Enable Service Workers over HTTP (when toolbox is open)** in Firefox DevTools settings and keep the toolbox open. [Service worker concepts and usage](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API#service_worker_concepts_and_usage)

## Fetch lifetime and navigation preload

### `FetchEvent.handled` settles before response streaming completes

> **Prerelease (`20260804`):** This guidance may change before stable release.

`event.handled` fulfills once the worker hands over a response or lets the request fall through, and rejects with a `NetworkError` DOM exception if handling fails. Use it for follow-up work in `waitUntil()`, since awaiting it inside the promise passed to `respondWith()` creates a dependency cycle.

### Speculative requests for GET navigations

> **Prerelease (`20260804`):** This guidance may change before stable release.

With navigation preload disabled and no static route matched, the browser may start a network request for a GET navigation before the fetch handler runs, even if the handler ultimately serves a cached response. `event.preloadResponse` resolves to `undefined` for this speculative request, and an explicit `"fetch-event"` route skips this speculation.

### Empty fetch listeners skip navigation preload

> **Prerelease (`20260804`):** This guidance may change before stable release.

When every registered `fetch` listener has an empty function body, the draft skips fetch event dispatch and navigation preload, even if preload is enabled. The browser can still start the worker.

## Navigation clients and page messages

### Looking up the client for a pending navigation

> **Prerelease (`service-workers-spec`):** This guidance may change before stable release.

For a navigation’s reserved client, `clients.get(event.resultingClientId)` can wait until the new document is ready to run or resolve to `undefined` if the client is discarded. Keep that lookup out of the promise passed to `respondWith()`, since the new document can need the response before it becomes ready. [Client lookup](https://www.w3.org/TR/2026/CRD-service-workers-20260812/#clients-get) · [Resulting client ID](https://www.w3.org/TR/2026/CRD-service-workers-20260812/#fetch-event-resultingclientid)

### `FetchEvent.replacesClientId`

> **Prerelease (`20260804`):** This guidance may change before stable release.

For a navigation that replaces a document, the draft’s `replacesClientId` identifies the outgoing client and `resultingClientId` identifies the incoming one. Feature-detect `replacesClientId` before using it, and treat an empty string as no replacement ID.

### `WindowClient.ancestorOrigins`

> **Prerelease (`20260804`):** This guidance may change before stable release.

A `WindowClient` exposes a frozen array of its active document’s ancestor origin strings, captured when the client object is created. This gives the worker access to an embedded window’s ancestor origins through APIs such as `clients.get()` and `clients.matchAll()`.

### Client URLs reflect document creation

> **Prerelease (`service-workers-spec`):** This guidance may change before stable release.

`Client.url` exposes the client’s creation URL, so same-document navigation via `history.pushState()` or `history.replaceState()` leaves it unchanged. Have a single-page app report its current URL to the worker if routing decisions depend on the active page location. [Client URL](https://www.w3.org/TR/2026/CRD-service-workers-20260812/#client-url)

### Window navigation requires control

> **Prerelease (`service-workers-spec`):** This guidance may change before stable release.

`WindowClient.navigate()` rejects with `TypeError` if the calling worker does not control that client, including uncontrolled windows returned by `clients.matchAll({ includeUncontrolled: true })`. Relative destinations resolve against the worker’s API base URL, so pass an absolute URL when deriving the destination from the page’s location. [Window navigation](https://www.w3.org/TR/2026/CRD-service-workers-20260812/#client-navigate)

### Service workers and shared workers

Worker contexts that expose `WorkerNavigator.serviceWorker` can use `navigator.serviceWorker` to access the `ServiceWorkerContainer`. A controlled `SharedWorker` can appear as a `Client`, so check for a `WindowClient` before using window-specific methods. [Interfaces](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API#interfaces) · [Extensions to other interfaces](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API#extensions_to_other_interfaces)

### Starting page message delivery explicitly

> **Prerelease (`service-workers-spec`):** This guidance may change before stable release.

To receive queued worker messages early, attach the page’s `message` listener to `navigator.serviceWorker` and call `navigator.serviceWorker.startMessages()`. Assigning `onmessage` enables the queue automatically when the setter first runs. [Starting messages](https://www.w3.org/TR/2026/CRD-service-workers-20260812/#navigator-service-worker-startMessages) · [Event handlers](https://www.w3.org/TR/2026/CRD-service-workers-20260812/#service-worker-container-event-handlers)

## Cache reset behavior

### Deleting a cache leaves existing handles usable

> **Prerelease (`service-workers-spec`):** This guidance may change before stable release.

After `await caches.delete(name)`, existing `Cache` references still work, while `caches.open(name)` opens a fresh cache if the name has not already been recreated. Reopen by name after a reset before writing entries that should be visible under that name. [Deleting a cache](https://www.w3.org/TR/2026/CRD-service-workers-20260812/#cache-storage-delete) · [Opening a cache](https://www.w3.org/TR/2026/CRD-service-workers-20260812/#cache-storage-open)

## Workbox builds and registration

### ES2015+ source entry point

The standard `workbox-window` package entry points ship ES5 builds, with UMD for CommonJS and an ES module for bundlers. To use the ES2015+ source directly, import `Workbox.mjs` and configure the production build to minify it and remove development-only code. [Advanced bundling](https://developer.chrome.com/docs/workbox/modules/workbox-window/#advanced_bundling_concepts)

```js
import { Workbox } from "workbox-window/Workbox.mjs";
```

### Registration waits for the page to load

`wb.register()` waits for the window's `load` event by default, which lets the page finish loading before install-time precaching starts. Attach listeners before registration and pass `{ immediate: true }` if registration should start sooner. [Workbox API](https://developer.chrome.com/docs/workbox/modules/workbox-window/#types) · [Precaching timing](https://developer.chrome.com/docs/workbox/service-worker-deployment/#its_all_in_the_timing)

```js
const wb = new Workbox("/sw.js");
wb.register({ immediate: true });
```

### Update and waiting event metadata

`isUpdate` is true when another worker was controlling the page at registration, and Workbox v6+ sets `isExternal: true` on lifecycle events for a worker installed independently of the current `Workbox` instance. If a worker is already waiting when the page registers, the `waiting` event has `wasWaitingBeforeRegister: true`, so a reload can surface the same pending update again. [Lifecycle events](https://developer.chrome.com/docs/workbox/modules/workbox-window/#important_service_worker_lifecycle_moments)

## Workbox activation and messaging

### Requesting activation of the current waiting worker

In Workbox v6+, `wb.messageSkipWaiting()` sends `{ type: "SKIP_WAITING" }` to the worker currently waiting on the registration, even if `getSW()` previously selected a different worker. The call has no effect before registration or when no worker is waiting, and a custom worker needs to handle the message and call `self.skipWaiting()`. [Skip waiting helper](https://developer.chrome.com/docs/workbox/modules/workbox-window/#skip_waiting_helper)

```js
// Page
const wb = new Workbox("/sw.js");
wb.addEventListener("waiting", () => {
  if (window.confirm("Activate the update?")) wb.messageSkipWaiting();
});
wb.register();
```

```js
// Service worker
self.addEventListener("message", (event) => {
  if (event.data?.type === "SKIP_WAITING") {
    event.waitUntil(self.skipWaiting());
  }
});
```

### Message targeting and replies

The instance method `wb.messageSW(data)` uses `getSW()`, which at registration prefers a worker waiting with the matching script URL over a matching active worker and otherwise waits for a matching worker to start installing. Use the standalone `messageSW(sw, data)` to target a specific worker, and reply in the worker via `event.ports[0].postMessage(...)` so the returned promise resolves. [Messaging API](https://developer.chrome.com/docs/workbox/modules/workbox-window/)

```js
import { messageSW } from "workbox-window";

const controller = navigator.serviceWorker.controller;
if (controller) {
  const version = await messageSW(controller, { type: "GET_VERSION" });
  console.log(version);
}
```

```js
// Service worker
self.addEventListener("message", (event) => {
  if (event.data?.type === "GET_VERSION") {
    event.ports[0].postMessage("1.0.0");
  }
});
```

### Caching previously loaded URLs through routes

Send a `CACHE_URLS` message with `payload.urlsToCache` to apply the router's caching strategies to URLs the page has already loaded. The default `workbox-routing` router handles this message for matching routes, while a separately constructed `Router` needs `router.addCacheListener()`. [Caching URLs from the page](https://developer.chrome.com/docs/workbox/modules/workbox-window/#send_the_service_worker_a_list_of_urls_to_cache)

```js
const wb = new Workbox("/sw.js");
wb.addEventListener("activated", () => {
  const urlsToCache = performance.getEntriesByType("resource").map((entry) => entry.name);
  wb.messageSW({ type: "CACHE_URLS", payload: { urlsToCache } });
});
wb.register();
```
