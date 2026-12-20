# Routing and Rendering

## Route matching and URL handling

### Middleware checks with a single locale
Version boundary: Changed in 15.5.21

The update restores Middleware or Proxy checks for Turbopack-built App Router applications that configure a single entry in `i18n.locales`.

Source: <https://nextjs.org/blog/july-2026-security-release>

### External rewrite and redirect hostnames
Version boundary: Changed in 15.5.21

The update fixes enforcement of the destination hostname restriction for external `rewrites()` and `redirects()` whose hostname is built from request input.

Source: <https://nextjs.org/blog/july-2026-security-release>

### i18n routing for dynamic Pages API routes
Version boundary: Changed in 16.3.1

Next.js rolls back the i18n localization change for dynamic Pages Router API routes.

Source: <https://github.com/vercel/next.js/releases/tag/v16.3.1>

### Strict App Router matching
Version boundary: Changed in 16.4.0

Strict route matching is enabled by default. Interception routes require a canonical route, incompatible parallel route slots are reported, and app pages that match no route cause errors.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

## Root parameters

### Client Component restriction for `unstable_rootParams`
Version boundary: Changed in 15.4.0

Next.js disallows `unstable_rootParams` in Client Components.

Source: <https://nextjs.org/blog/next-15-4>

### Root parameter helper
Version boundary: Removed in 16.0.0

Next.js removed `unstable_rootParams()` and announced plans for a replacement in a later minor release.

Source: <https://nextjs.org/blog/next-16>

### Root parameter accessors
Version boundary: Added in 16.3

Import a named async accessor from `next/root-params` for a dynamic segment above the root layout. Accessors work in Server Components, including within `'use cache'` scopes, with Route Handler and Server Action support planned for a future release.

```tsx
// app/[lang]/posts/[slug]/page.tsx
import { lang } from 'next/root-params'

export default async function Page() {
  return <p>{await lang()}</p>
}
```

Source: <https://nextjs.org/blog/next-16-3>

## Prerendering and route segments

### Partial Prerendering for intercepted dynamic routes
Version boundary: Added in 15.4.0

Intercepted dynamic routes can now use Partial Prerendering.

Source: <https://nextjs.org/blog/next-15-4>

### Loading shells during first-visit ISR
Version boundary: Changed in 16.3

With the opt-in Instant Navigations setup, a path omitted from `generateStaticParams` serves an instant loading shell on its first visit while the full page prerenders in the background. Later visitors get the prerendered content from the cache.

Source: <https://nextjs.org/blog/next-16-3>

### Static rendering requirements for route segments
Version boundary: Added in 16.4.0

Use the stable `ensureStatic` segment option to declare which stage must remain static. For example, set `export const ensureStatic = 'shell'`. The other levels are `'prefetch'` and `'navigation'`.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

## Navigation, offline recovery, and scroll behavior

### View Transition types on links
Version boundary: Added in 16.2.0

In the App Router, `next/link` accepts a `transitionTypes` array of strings and passes each string to `React.addTransitionType` during navigation. The Pages Router silently ignores the prop.

```tsx
import Link from 'next/link'

export default function AboutLink() {
  return (
    <Link href="/about" transitionTypes={['slide']}>
      About
    </Link>
  )
}
```

Source: <https://nextjs.org/blog/next-16-2>

### Experimental App Router scroll and focus handler
Version boundary: Added in 16.2.0

Set `experimental.appNewScrollHandler: true` in `next.config.ts` to opt in to the new App Router handler, which blurs the active element on navigation to match browser behavior.

Source: <https://nextjs.org/blog/next-16-2>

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

### App Router scroll option
Version boundary: Removed in 16.4.0

The `experimental.appNewScrollHandler` opt-in is removed from Next.js configuration.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

## Error boundaries and retry

### Component-level error boundaries
Version boundary: Added in 16.2.0

Call the experimental `unstable_catchError()` from a Client Component to wrap a subtree with a fallback that receives the caller's props and `ErrorInfo`. The boundary lets `redirect()` and `notFound()` work normally and clears its error state when client navigation moves to a different route.

```tsx
// app/retry-boundary.tsx
'use client'

import { unstable_catchError, type ErrorInfo } from 'next/error'

function Fallback({ title }: { title: string }, { error, unstable_retry }: ErrorInfo) {
  return (
    <div>
      <h2>{title}</h2>
      <p>{error.message}</p>
      <button onClick={() => unstable_retry()}>Try again</button>
    </div>
  )
}

export default unstable_catchError(Fallback)
```

Source: <https://nextjs.org/blog/next-16-2>

### Server-aware retry in `error.tsx`
Version boundary: Added in 16.2.0

The experimental `unstable_retry` prop runs `router.refresh()` and `reset()` in a transition to refetch data and rerender the segment after an error. It is expected to be preferred over `reset()` for most error recovery scenarios.

```tsx
// app/error.tsx
'use client'

import type { ErrorInfo } from 'next/error'

export default function Error({ error, unstable_retry }: ErrorInfo) {
  return <button onClick={() => unstable_retry()}>Retry: {error.message}</button>
}
```

Source: <https://nextjs.org/blog/next-16-2>

### Unprefixed custom error boundary APIs
Version boundary: Changed in 16.3

Use the unprefixed `catchError` export from `next/error` and the `retry()` method on the fallback's `ErrorInfo`.

```tsx
'use client'

import { catchError, type ErrorInfo } from 'next/error'

function Fallback({ title }: { title: string }, { error, retry }: ErrorInfo) {
  return <button onClick={() => retry()}>{title}: {error.message}</button>
}

export default catchError(Fallback)
```

Source: <https://nextjs.org/blog/next-16-3>
