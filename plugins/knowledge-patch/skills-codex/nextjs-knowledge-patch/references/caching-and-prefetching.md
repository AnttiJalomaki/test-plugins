# Caching and Prefetching

## Cache Components and cached scopes

### Cache Components configuration

**16.0.0:** Replace `experimental.dynamicIO` and `experimental.ppr` with top-level `cacheComponents: true` in your Next.js configuration. Remove route-level `export const experimental_ppr` declarations.

**2026-10-next-release-notes:** `create-next-app` enables Cache Components by default. Use the Cache Components setup prompt to opt out.

### Independent layout and page entries

**16.0-guide:** A route layout and page are separate cache entry points. Put `'use cache'` at the top of both `layout.tsx` and `page.tsx` to cache both.

### Cache keys and captured values

**16.0-guide:** A `'use cache'` key includes the build and function IDs and the serialized props or arguments. Next.js also includes values captured from the enclosing scope, so a user ID referenced from a closure varies the key even when the explicit arguments stay the same.

### JSX and Server Actions as opaque props

**16.0-guide:** A cached component can return JSX and forward JSX slots or Server Actions as opaque props. Keep these inputs out of the cache key by forwarding the slots without inspecting them and passing actions to the rendered form without invoking them inside the cached scope.

```tsx
import type { ReactNode } from 'react'

export async function CachedForm({
  children,
  action,
}: {
  children: ReactNode
  action: (data: FormData) => Promise<void>
}) {
  'use cache'
  return <form action={action}>{children}</form>
}
```

### Request data and React.cache isolation

**16.0-guide:** Read `cookies()`, `headers()`, and `searchParams` outside the cached scope and pass resolved values as arguments. Each `'use cache'` boundary also has its own `React.cache` scope, so pass any values from the caller’s `React.cache` explicitly.

### Root parameter accessors

**16.3:** Import an async accessor from `next/root-params` for each dynamic segment above the root layout. Server Components can call these accessors inside `'use cache'` scopes, too.

```tsx
// app/[lang]/components/language-label.tsx
import { lang } from 'next/root-params'

export default async function LanguageLabel() {
  return <span lang={await lang()}>Language</span>
}
```

### Literal exports in cached files

**16.3.1:** A file with a top-level `'use cache'` directive can export literal constants alongside cached functions.

```ts
'use cache'

export const pageSize = 20

export async function firstPage(items: string[]) {
  return items.slice(0, pageSize)
}
```

### Prerender cache timeouts

**16.0-guide:** Awaiting a promise for runtime or uncached data from outside the cached scope can cause a 50-second prerender timeout, including when the promise comes from a closure or shared map. Resolve request data in the caller and pass serializable values into the cached function.

### Static export support

**16.0-guide:** Static export does not support `'use cache'`. Use a Node.js server, Docker, or an adapter that supports the directive.

## Storage, lifetimes, and invalidation

### Default lifetime and client stale time

**16.0-guide:** The default `cacheLife` profile has a five-minute client stale time and a 15-minute server revalidation interval, with no time-based expiration. The client router enforces a 30-second minimum stale time even when the profile specifies a shorter value.

### Runtime storage and custom handler types

**16.0-guide:** The default runtime cache is in memory, so serverless requests may miss entries created on another instance. Set `cacheMaxMemorySize` to size the in-memory cache or configure `cacheHandlers` in your Next.js config for custom storage.

**2026-10-next-release-notes:** Import types for custom `cacheHandlers` from the public `next/cache-handlers` entrypoint.

### Tags derived from cached results

**16.0-guide:** Call `cacheTag` after fetching data when tags depend on the result, such as tagging a post entry with the author ID returned by the CMS.

### Inline expiration for tag revalidation

**16.0.0:** The second argument to `revalidateTag()` accepts an inline expiration in seconds as well as a built-in or custom `cacheLife` profile name.

```ts
import { revalidateTag } from 'next/cache'

revalidateTag('products', { expire: 3600 })
```

### Entries after tag revalidation

**16.3.1:** Tag revalidation discards matching cache entries that predate the revalidation. Completed entries created after the revalidation can be reused.

### Server Action revalidation consistency

**15.3.0:** Revalidation triggered by a Server Action now provides strong consistency for the invalidated cache entries.

### Revalidate before a Route Handler redirect

**15.3.0:** A Route Handler can invalidate cached data and then redirect in the same request.

```ts
import { revalidatePath } from 'next/cache'
import { redirect } from 'next/navigation'

export function POST() {
  revalidatePath('/posts')
  redirect('/posts')
}
```

### Fetch cache isolation by request body

**15.5.21:** The server-side `fetch()` cache keeps responses separate for requests to the same URL with different bodies, including when the `init` argument overrides a `Request` object's body or when the bodies contain invalid UTF-8 bytes.

### Fetch cache options in Proxy

**16.0-guide:** Proxy ignores the `cache`, `next.revalidate`, and `next.tags` options on `fetch()`.

## Prefetching and repeat navigation

### Partial Prefetching shells

**16.3.0:** In production, Partial Prefetching fetches one reusable shell per route pattern for links in the viewport and caches it for the session, so links to `/chat/1` and `/chat/2` share the `/chat/[id]` shell. Enable it alongside Cache Components in `next.config.ts`.

```ts
export default { cacheComponents: true, partialPrefetching: true }
```

### Deeper per-link prefetching

**16.3.0:** With Partial Prefetching enabled, `<Link prefetch={true}>` extends a link’s prefetch to synchronous or `'use cache'` content available at build time. Set `export const prefetch = 'allow-runtime'` on the route to also include request-time cached content.

### Partial Prefetching render stages

**2026-10-next-release-notes:** Use `prefetch()` to defer content beyond the shared shell and `navigation()` to defer it until navigation. The stable exports drop the `unstable_` prefix, and Instant Insights checks both calls. [API rename](https://github.com/vercel/next.js/pull/99241) [Instant Insights](https://github.com/vercel/next.js/pull/97801)

### Static rendering requirements

**2026-10-next-release-notes:** Set the stable `ensureStatic` segment export to `'shell'`, `'prefetch'`, or `'navigation'` to choose which stage Next.js verifies as static. [Route segment reference change](https://github.com/vercel/next.js/pull/99355)

```ts
export const ensureStatic = 'shell'
```

### Automatic and experimental prefetch inlining

**16.3:** Next.js automatically bundles small prefetch payloads. Large shared segments stay separate so multiple routes can reuse them.

**16.2.0:** Set `experimental.prefetchInlining: true` in `next.config.ts` to fetch all prefetched segment data in one response per link. Shared layout data can be duplicated across the inlined responses.

### Independent cached navigation control

**16.2.0:** Enable `experimental.cachedNavigations` with `cacheComponents: true` to reuse static and dynamic Server Component data from initial HTML loads and client navigations on repeat visits.

### First-visit ISR loading shells

**16.3:** With Instant Navigations enabled, a URL omitted from `generateStaticParams` can serve its loading shell on the first visit while prerendering runs in the background. Later visitors get the completed content from the cache.
