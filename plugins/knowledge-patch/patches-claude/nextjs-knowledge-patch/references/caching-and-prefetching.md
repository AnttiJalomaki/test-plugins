# Caching and Prefetching

## Cache Components and `use cache`

### Cache a whole route
Version boundary: unversioned, documented as of 2025-10-21

With `cacheComponents: true`, add `'use cache'` at the top of both the `layout` and `page` files to prerender the entire route. Next.js caches each segment independently and includes its imported components in that segment’s cached output.

Source: <https://nextjs.org/docs/app/api-reference/directives/use-cache>

### Pass JSX and Server Actions through a cached component
Version boundary: unversioned, documented as of 2025-10-21

A cached component can return JSX and forward slots such as `children` and Server Actions without making them part of its cache key. Pass those values through without inspecting the slots or invoking the actions inside the cached scope.

```jsx
async function CachedForm({ action, children }) {
  'use cache'
  return <form action={action}>{children}</form>
}
```

Source: <https://nextjs.org/docs/app/api-reference/directives/use-cache>

### `React.cache` isolation
Version boundary: unversioned, documented as of 2025-10-21

`React.cache` values from outside a `'use cache'` boundary are invisible inside it. Pass data across the boundary as function arguments.

Source: <https://nextjs.org/docs/app/api-reference/directives/use-cache>

### Runtime cache storage
Version boundary: unversioned, documented as of 2025-10-21

Serverless requests typically start without access to in-memory `use cache` entries from earlier requests, while build-time caching works normally. Self-hosted servers retain entries across requests and let you control cache size with `cacheMaxMemorySize` or customize storage with `cacheHandlers`.

Source: <https://nextjs.org/docs/app/api-reference/directives/use-cache>

### Minimum browser cache lifetime
Version boundary: unversioned, documented as of 2025-10-21

For `use cache` content, the client router keeps entries in browser memory according to `cacheLife`'s `stale` setting, with a 30-second minimum regardless of configuration.

Source: <https://nextjs.org/docs/app/api-reference/directives/use-cache>

### Request-time promises during prerendering
Version boundary: unversioned, documented as of 2025-10-21

Awaiting a promise for uncached or request-time data inside `'use cache'` can make prerendering time out after 50 seconds if the promise was created outside the cached scope. For request data such as cookies, await it outside the boundary and pass the resolved values the cached function needs.

Source: <https://nextjs.org/docs/app/api-reference/directives/use-cache>

### Cache tags from fetched data
Version boundary: unversioned, documented as of 2025-10-21

Call `cacheTag` after fetching data inside `'use cache'` to tag an entry with identifiers discovered in the response.

```ts
import { cacheTag } from 'next/cache'

export async function getPost(url: string) {
  'use cache'
  const response = await fetch(url)
  const post = await response.json()
  cacheTag(post.authorId)
  return post
}
```

Source: <https://nextjs.org/blog/composable-caching>

### Cache debug logging
Version boundary: unversioned, documented as of 2025-10-21

Set `NEXT_PRIVATE_DEBUG_CACHE=1` for verbose cache logs with either `next dev` or `next start`. In development, logs from cached functions appear with a `Cache` prefix.

Source: <https://nextjs.org/docs/app/api-reference/directives/use-cache>

### Literal exports in `'use cache'` files
Version boundary: Added in 16.3.1

A file with a top-level `'use cache'` directive can export literal values alongside cached functions.

```ts
'use cache'

export const catalogLabel = 'Catalog'

export async function getCatalog() {
  return ['Books', 'Music']
}
```

Source: <https://github.com/vercel/next.js/releases/tag/v16.3.1>

### Cache Components in new projects
Version boundary: Changed in 16.4.0

`create-next-app` enables Cache Components by default in newly scaffolded apps.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### Custom cache handler types
Version boundary: Added in 16.4.0

TypeScript implementations of custom cache handlers can import their types from `next/cache-handlers`.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### Cross-deployment caching
Version boundary: Added in 16.5

Next.js supports reusing cache entries across deployments.

Source: <https://nextjs.org/blog>

## Revalidation and fetch caching

### Revalidation before a Route Handler redirect
Version boundary: Changed in 15.3.0

Revalidation now takes effect when a Route Handler calls it before redirecting.

Source: <https://nextjs.org/blog/next-15-3>

### Strong consistency after Server Action revalidation
Version boundary: Changed in 15.3.0

Revalidation from a Server Action now provides strong consistency for subsequent reads.

Source: <https://nextjs.org/blog/next-15-3>

### Fetch cache options in Proxy
Version boundary: unversioned, documented as of 2025-10-21

In Proxy, `fetch` options `cache`, `next.revalidate`, and `next.tags` have no effect.

Source: <https://nextjs.org/docs/app/getting-started/proxy>

### Server-side fetch caching with request bodies
Version boundary: Changed in 15.5.21

The update fixes cases where cached server-side `fetch` calls to the same URL could return each other's response when the request bodies differed. The fixes cover `Request` inputs supplied with separate `init` options and request bodies containing invalid UTF-8 byte sequences.

Source: <https://nextjs.org/blog/july-2026-security-release>

### Cache entries after tag revalidation
Version boundary: Changed in 16.3.1

Tag revalidation discards only entries for the tag that predate the revalidation. Next.js reuses completed entries that remain valid.

Source: <https://github.com/vercel/next.js/releases/tag/v16.3.1>

## Partial Prefetching and Instant Navigations

### Inlined segment prefetches
Version boundary: Added in 16.2.0

Set `experimental.prefetchInlining: true` in `next.config.ts` to prefetch all segment data for a route in one response per link. Shared layout data is duplicated across inlined responses.

Source: <https://nextjs.org/blog/next-16-2>

### Independent control of cached navigations
Version boundary: Added in 16.2.0

`experimental.cachedNavigations` independently controls whether the router caches static and dynamic Server Component data from navigations and initial HTML loads for repeat visits. It requires `cacheComponents` to be enabled.

Source: <https://nextjs.org/blog/next-16-2>

### Automatic selective prefetch inlining
Version boundary: Changed in 16.3

Next.js automatically bundles prefetch payloads below a size threshold. Larger shared segments are still fetched separately so multiple routes can reuse them.

Source: <https://nextjs.org/blog/next-16-3>

### Experimental offline recovery
Version boundary: Added in 16.3

Opt in with `experimental.useOffline: true` to keep soft navigations, data fetches, and Server Actions pending when connectivity drops and retry them on reconnect. With Partial Prefetching, a prefetched route still renders its shell offline and streams its data on reconnect, while `useOffline()` reports offline status to Client Components.

```ts
// next.config.ts
export default { experimental: { useOffline: true } }
```

```tsx
'use client'

import { useOffline } from 'next/offline'

export function OfflineBanner() {
  return useOffline() ? <p>Offline. Retrying when you reconnect.</p> : null
}
```

Source: <https://nextjs.org/blog/next-16-3>

### Partial Prefetching APIs
Version boundary: Added in 16.4.0

Partial Prefetching exposes `prefetch()` and `navigation()` without the `unstable_` prefix. Instant Insights covers both APIs.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### Static rendering requirements for route segments
Version boundary: Added in 16.4.0

Use the stable `ensureStatic` segment option to declare which stage must remain static. For example, set `export const ensureStatic = 'shell'`. The other levels are `'prefetch'` and `'navigation'`.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### Query parameters on privately cached pages
Version boundary: Changed in 16.4.0-canary.13

With Partial Prefetching, pages that use private caching receive the original `searchParams`.

Source: <https://github.com/vercel/next.js/releases>

## 16.3 Preview of Instant Navigations and Partial Prefetching

### Partial Prefetching
Version boundary: Added in 16.3 Preview

Install the preview with `npm install next@preview` and set `export default { cacheComponents: true, partialPrefetching: true }` in `next.config.ts` to opt in. In production, visible links to the same route pattern share one reusable shell, so links to different `/chat/[id]` URLs reuse a shell cached for the session.

Source: <https://nextjs.org/blog/next-16-3-instant-navigations>

### Instant Insights and blocking routes
Version boundary: Added in 16.3 Preview

With `cacheComponents: true`, Instant Insights reports blocking navigations as development errors. Stream uncached work behind `<Suspense>`, cache eligible work with `'use cache'`, or explicitly allow a blocking navigation with `export const instant = false` in the page or layout.

Source: <https://nextjs.org/blog/next-16-3-instant-navigations>

### Per-link prefetch depth
Version boundary: Changed in 16.3 Preview

With Partial Prefetching enabled, `<Link href="/chat/123" prefetch={true}>Chat</Link>` opts into deeper per-link prefetching of synchronous or `'use cache'` content known at build time. Add `export const prefetch = 'allow-runtime'` to extend it to request-time cached content, with additional server load.

Source: <https://nextjs.org/blog/next-16-3-instant-navigations>

### Navigation Inspector
Version boundary: Added in 16.3 Preview

In development, the DevTools Navigation Inspector pauses navigation at the shell until you select **Resume**. With Partial Prefetching on, reading params inside a shell blocks navigation without raising an Instant Insight in this preview, and you can still check the shell with the inspector or `instant()`.

Source: <https://nextjs.org/blog/next-16-3-instant-navigations>

### Playwright assertions for instant navigation
Version boundary: Added in 16.3 Preview

Use `instant()` from `@next/playwright` to assert what appears after a link click without waiting for the network. Assert on content that arrives later outside the callback.

```ts
import { expect, test } from '@playwright/test'
import { instant } from '@next/playwright'

test('the product shell appears immediately', async ({ page }) => {
  await page.goto('/products/shoes')
  await instant(page, async () => {
    await page.locator('a[href="/products/hats"]').click()
    await expect(page.getByRole('heading', { name: 'Baseball Cap' })).toBeVisible()
  })
  await expect(page.getByText('12 in stock')).toBeVisible()
})
```

Source: <https://nextjs.org/blog/next-16-3-instant-navigations>

## Partial Prerendering and ISR

### Partial Prerendering for intercepted dynamic routes
Version boundary: Added in 15.4.0

Intercepted dynamic routes can now use Partial Prerendering.

Source: <https://nextjs.org/blog/next-15-4>

### Loading shells during first-visit ISR
Version boundary: Changed in 16.3

With the opt-in Instant Navigations setup, a path omitted from `generateStaticParams` serves an instant loading shell on its first visit while the full page prerenders in the background. Later visitors get the prerendered content from the cache.

Source: <https://nextjs.org/blog/next-16-3>
