# Routing and Rendering

## Route matching and parameters

### Client Component restriction for `unstable_rootParams`
Version boundary: Changed in 15.4.0

Next.js disallows `unstable_rootParams` in Client Components.

Source: <https://nextjs.org/blog/next-15-4>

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

### i18n routing for dynamic Pages API routes
Version boundary: Changed in 16.3.1

Next.js rolls back the i18n localization change for dynamic Pages Router API routes.

Source: <https://github.com/vercel/next.js/releases/tag/v16.3.1>

## Prerendering and navigation

### Partial Prerendering for intercepted dynamic routes
Version boundary: Added in 15.4.0

Intercepted dynamic routes can now use Partial Prerendering.

Source: <https://nextjs.org/blog/next-15-4>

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

## Error boundaries and retries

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

## Script integrity and CSP

### Subresource Integrity in Turbopack
Version boundary: Added in 16.2

Set `experimental.sri.algorithm` to generate JavaScript integrity hashes at build time with Turbopack, allowing browsers to verify scripts for a hash-based Content Security Policy.

```js
// next.config.js
module.exports = { experimental: { sri: { algorithm: 'sha256' } } }
```

Source: <https://nextjs.org/blog/next-16-2-turbopack>

### CSP nonces for loading and template scripts
Version boundary: Changed in 16.3.5

When a CSP nonce is present, Next.js applies it to script tags for App Router `loading` and `template` files.

Source: <https://github.com/vercel/next.js/releases/tag/v16.3.5>

### CSP nonce on resumed Turbopack pages
Version boundary: Changed in 16.4.4

When Partial Prerendering resumes a page in a Turbopack build, the shared-runtime bootstrap receives the CSP nonce if one is present.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.4>
