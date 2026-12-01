# Data fetching and state

## Async-data state, reactive keys, and lifetime

### Shared async-data refetches

*Source: `3.17-announcement`.*

Calls to `useAsyncData` or `useFetch` with the same key share their state refs. When multiple consumers of a key watch the same dependency, a change triggers a single fetch and updates all of them.

### Reactive async-data keys

*Source: `3.17.0`.*

`useAsyncData` accepts a ref, computed ref, or getter as its key. When the key changes, Nuxt fetches data for the new key and can clean up the previous entry once no components use it.

```ts
const userId = ref('123')
const { data: user } = await useAsyncData(
  () => `user-${userId.value}`,
  () => $fetch(`/api/users/${userId.value}`),
)
```

*Source: `3.18.0`.*

When a computed `useAsyncData` key changes, the previous result can remain available while Nuxt fetches data for the new key.

### Fetch keys with watching disabled

*Source: `4.4.0`.*

From 4.4.6, a `useFetch` key can still update when its reactive inputs change with `watch: false`. Pass a fixed string as `key` when the cache entry should keep the same key.

### Async-data cache lifetime

*Source: `3.17-announcement`.*

Nuxt can purge cached data after the components using it unmount. Set `experimental.purgeCachedData` to `false` if you rely on the cache surviving unmount, and keep `experimental.granularCachedData` at its default of `false` to preserve the previous cache lookup behavior.

```ts
export default defineNuxtConfig({
  experimental: { purgeCachedData: false },
})
```

### Options API async-data reactivity

*Source: `3.21.0`.*

Properties returned from the Options API's `asyncData` hook are now reactive.

## Request execution and cancellation

### Conditional async-data execution

*Source: `4.5`.*

`useFetch` and `useAsyncData` accept a reactive `enabled` option that gates initial, watched, and manual executions. Switching it to `false` cancels an in-flight execution and preserves the existing data.

```ts
const query = ref('')
const { data } = await useFetch('/api/search', {
  query: { q: query },
  enabled: () => query.value.length > 2,
})
```

### Aborting async-data requests

*Source: `4.2-announcement`.*

Forward the handler’s `signal` to `$fetch` so that `clear()` or a refresh with `dedupe: 'cancel'` aborts the pending request. Pass an `AbortController` signal to `refresh()` or `execute()` to cancel that run yourself.

```ts
const { refresh } = await useAsyncData('users', (_nuxtApp, { signal }) =>
  $fetch('/api/users', { signal }),
)

const controller = new AbortController()
refresh({ signal: controller.signal })
// Call when the refresh should be cancelled.
controller.abort()
```

### Clearing a data fetch

*Source: `3.11.0`.*

Call the `clear()` function returned by `useAsyncData` or `useFetch` to reset `data` to `undefined`, `error` to `null`, `pending` to `false`, and `status` to `'idle'`. It marks pending requests as cancelled.

### Async-data status after an early exit

*Source: `4.5.2`.*

Nuxt settles the `status` ref when an async-data execution exits early, so loading UI driven by `status` can clear.

### Deduplicated async-data promises

*Source: `3.20.0`.*

In 3.20.2, when `useAsyncData` deduplicates overlapping executions, the returned promise follows the latest execution.

### Getter request bodies in `useFetch`

*Source: `3.21.9`.*

Pass a getter as `body` to compute the request body from reactive state. `useFetch` now evaluates the getter before handing the body to the fetch implementation.

```ts
const query = ref('nuxt')

await useFetch('/api/search', {
  method: 'POST',
  body: () => ({ query: query.value }),
})
```

### Request headers on absolute URLs

*Source: `2026-11-nuxt-release-notes`.*

During SSR, `useRequestFetch()` forwards request headers even when the destination is an absolute URL. [Documentation update](https://github.com/nuxt/nuxt/commit/fd3d23e9d)

## Custom composables and cache lookups

### Cache lookups for async data

*Source: `4.4.0`.*

From 4.4.5, concurrent callers sharing an async-data key share a `getCachedData` lookup. From 4.4.7, later fetch executions can call `getCachedData` again after the initial fetch.

### Cache misses in `getCachedData`

*Source: `4.3.0`.*

Return `undefined` from a custom `getCachedData` callback to run the async-data handler. A `null` result counts as cached data.

### Custom async-data composables

*Source: `4.4-announcement`.*

Use `createUseFetch` or `createUseAsyncData` in your composables directory to define reusable defaults with automatic key injection for SSR. Call-site options override object defaults, while a factory function controls how the options are merged.

```ts
// app/composables/api.ts
export const useClientFetch = createUseFetch({ server: false })
export const useApiFetch = createUseFetch(options => ({
  ...options,
  baseURL: options.baseURL ?? '/api',
}))
```

*Source: `4.4.0`.*

Nuxt 4.4.5 applies factory-provided `$fetch` and `baseURL` during server-side `useFetch` calls. Nuxt 4.4.7 propagates factory types to the composables returned by `createUseFetch` and `createUseAsyncData`.

## Payload extraction and preview mode

### Payload extraction requires SSR

*Source: `4.4.0`.*

Nuxt extracts payloads only for routes rendered with SSR. From 4.4.7, the renderer applies the effective route-level SSR setting before it decides whether to extract the payload.

### Payload extraction for cached routes and development

*Source: `3.21.0`.*

With payload extraction enabled, SSR pages using `isr`, `swr`, or `cache` route rules can serve `_payload.json` for client navigation. In development, extraction works with `nitro.static: true` or on individual routes with `isr`, `swr`, `prerender`, or `cache` rules.

```ts
export default defineNuxtConfig({
  routeRules: { '/products/**': { isr: 3600 } },
})
```

### Client-only payload extraction

*Source: `4.4-announcement`.*

For ISR and SWR routes, the `'client'` mode inlines the full payload in the initial HTML and keeps `_payload.json` available for client navigation. This mode becomes the default with compatibility version `5`.

```ts
export default defineNuxtConfig({
  experimental: { payloadExtraction: 'client' },
})
```

### Payload cache restricted to prerendering

*Source: `release-catalogs`.*

From 4.5.1, Nitro confines Nuxt's in-memory payload cache to prerendering. For caching payload responses across requests at runtime, rely on your route's caching configuration.

### Cached route payload requests

*Source: `4.5`.*

Nuxt 4.5.1 preserves query parameters during cached route payload extraction and revalidates cached payloads.

### Payload cache busting

*Source: `3.11.0`.*

With the app manifest enabled, Nuxt automatically cache-busts payloads after a deployment.

### Preview mode data refresh

*Source: `3.11.0`.*

Enabling preview mode causes `useAsyncData` and `useFetch` to rerun and bypass their cached payload data.

```ts
// plugins/preview.client.ts
export default defineNuxtPlugin(() => {
  usePreviewMode()
})
```

*Source: `4.5.2`.*

`usePreviewMode` checks again for preview mode after a prerendered page hydrates, allowing preview conditions that depend on the browser URL to take effect on the initial visit.

### Async-data handler extraction

*Source: `4.2-announcement`.*

Enable `experimental.extractAsyncDataHandlers` to put handlers passed to `useAsyncData` and `useLazyAsyncData` in separate chunks that load on demand. A prerendered payload can supply the data without loading the handler on the client.

```ts
export default defineNuxtConfig({
  experimental: { extractAsyncDataHandlers: true },
})
```

## Cookies, shared state, and once-only work

### `callOnce` during hot reload

*Source: `3.20.0`.*

Nuxt 3.20.2 can rerun `callOnce()` callbacks during development hot reload.

### Clearing state to its initial value

*Source: `4.4-announcement`.*

Calling `clearNuxtState` for state created with a `useState` initializer restores its initial value.

```ts
const count = useState('counter', () => 0)
count.value = 42
clearNuxtState('counter') // count.value is 0
```

### Cookie expiration refresh

*Source: `4.4-announcement`.*

With `refresh: true`, assigning the current value back to a cookie restarts its `maxAge` countdown.

```ts
const session = useCookie('session-id', { maxAge: 3600, refresh: true })
session.value = session.value
```

*Source: `2026-10-nuxt-release-notes`.*

In 4.6.3, `useCookie` updates received through the Cookie Store API leave the cookie's expiration intact when `refresh: true` is set.

### Cookie refs outside components

*Source: `2026-11-nuxt-release-notes`.*

In 4.7.1, calls to `useCookie()` for the same cookie share a ref when made outside components. [Release notes](https://github.com/nuxt/nuxt/releases/tag/v4.7.1)

### Cookie Store reactivity

*Source: `3.10.0`.*

With Cookie Store support enabled, `useCookie` reacts to browser cookie changes through the Cookie Store API where available. Other browsers continue to use `BroadcastChannel`.

*Source: `3.20.0`.*

The 3.20.1 docs clarify that `experimental.cookieStore` defaults to `true`.

### Retrying rejected `callOnce` work

*Source: `3.21.0`.*

In 3.21.3, a rejected `callOnce` callback is cleared from the cache so a later call with the same key can retry it.

### Unsafe integers in cookies

*Source: `4.3.0`.*

The default `useCookie` decoder preserves bare integer values outside JavaScript's safe integer range as strings, keeping every digit of numeric identifiers.
