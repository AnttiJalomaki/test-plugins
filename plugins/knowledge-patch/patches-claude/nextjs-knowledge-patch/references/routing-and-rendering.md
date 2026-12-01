# Routing and Rendering

## Route matching, metadata, and parameters

### Strict App Router matching (2026-10-next-release-notes)

Strict route matching is enabled by default. Give intercepted routes a canonical route, check for incompatible parallel route slots, and fix App Router pages that fail to match a route.

### Dynamic Pages API routes with i18n (16.3.1)

With built-in i18n configured, call dynamic Pages Router API routes at their unprefixed paths. For example, call `/api/posts/42` for `pages/api/posts/[id].ts`.

### Global 404 page metadata (15.4.0)

Enable `experimental.globalNotFound` in your Next.js configuration, then export `metadata` from `app/global-not-found.tsx` to set the global 404 page’s title and other metadata.

```tsx
export const metadata = { title: 'Page not found' }

export default function GlobalNotFound() {
  return (
    <html lang="en">
      <body><h1>Page not found</h1></body>
    </html>
  )
}
```

### Root parameter accessors (16.3)

Import an async accessor from `next/root-params` for each dynamic segment above the root layout. Server Components can call these accessors inside `'use cache'` scopes, too.

```tsx
// app/[lang]/components/language-label.tsx
import { lang } from 'next/root-params'

export default async function LanguageLabel() {
  return <span lang={await lang()}>Language</span>
}
```

### Client Component restriction for `unstable_rootParams` (15.4.0)

Call `unstable_rootParams` in a Server Component and pass any values the Client Component needs as props.

### Removed root parameter helper (16.0.0)

Next.js 16.0 removes `unstable_rootParams()`.

## Loading shells and instant navigation

### Partial Prerendering for intercepted dynamic routes (15.4.0)

With Partial Prerendering enabled, intercepted routes with dynamic segments can be partially prerendered.

### Loading shells on first-visit ISR (16.3)

With Instant Navigations enabled, a URL omitted from `generateStaticParams` can serve its loading shell on the first visit while prerendering runs in the background. Later visitors get the completed content from the cache.

### Instant Insights and blocking routes (16.3.0)

The 16.3 Preview (`npm install next@preview`) reports blocking navigations as development errors with Cache Components enabled, and the overlay’s **Copy prompt** button copies the selected fix for a coding agent. Stream the slow subtree behind `<Suspense>`, cache eligible work with `'use cache'`, or allow the route to block with `export const instant = false` in its page or layout.

### Playwright assertions for instant navigation (16.3.0)

Wrap the link click and shell assertions in `instant()` from `@next/playwright` to check what appears without waiting for the network. Assert streamed content after the callback returns.

```ts
import { expect, test } from '@playwright/test'
import { instant } from '@next/playwright'

test('product shell appears immediately', async ({ page }) => {
  await page.goto('/products/shoes')
  await instant(page, async () => {
    await page.locator('a[href="/products/hats"]').click()
    await expect(page.getByText('Checking inventory...')).toBeVisible()
  })
  await expect(page.getByText('12 in stock')).toBeVisible()
})
```

### Navigation Inspector (16.3.0)

In Next.js DevTools, pause a navigation at its shell and click **Resume** to reveal the completed page. In the preview, reading route params inside a partially prefetched shell can block without triggering an Instant Insight, so check that case with the inspector or `instant()`.

## Error boundaries and retry

### Stable custom error boundary APIs (16.3)

Import `catchError` from `next/error`. The fallback's `ErrorInfo` now provides `retry()` to refetch the boundary's children.

```tsx
'use client'

import { catchError, type ErrorInfo } from 'next/error'

export default catchError(function Fallback(
  { title }: { title: string },
  { retry }: ErrorInfo,
) {
  return <button onClick={() => retry()}>Retry {title}</button>
})
```

### Component-level error boundaries (16.2.0)

In a Client Component module, pass a fallback to `unstable_catchError` from `next/error` and wrap the desired subtree with the resulting component. The fallback receives the caller’s props and an `ErrorInfo` argument, while the boundary lets `redirect()` and `notFound()` propagate and clears its error on client navigation to a different route.

```tsx
'use client'

import { unstable_catchError, type ErrorInfo } from 'next/error'

export default unstable_catchError(function Fallback(
  { title }: { title: string },
  { error, unstable_retry }: ErrorInfo,
) {
  return (
    <div>
      <h2>{title}</h2>
      <p>{error.message}</p>
      <button onClick={() => unstable_retry()}>Try again</button>
    </div>
  )
})
```

### Server-aware retry in `error.tsx` (16.2.0)

Call the `unstable_retry` prop to refresh the route and reset the boundary in a transition. This retries server rendering and data fetching for the failed segment.

```tsx
'use client'

import type { ErrorInfo } from 'next/error'

export default function Error({ unstable_retry }: ErrorInfo) {
  return <button onClick={() => unstable_retry()}>Try again</button>
}
```

## Scrolling, focus, and transitions

### Smooth scrolling opt-in (16.0.0)

If your site sets `scroll-behavior: smooth`, add `data-scroll-behavior="smooth"` to the root `<html>` element to opt in to Next.js handling of smooth scrolling during navigation.

### Removed App Router scroll option (2026-10-next-release-notes)

Remove `experimental.appNewScrollHandler` from your Next.js configuration when upgrading to 16.4.

### App Router focus handling (16.2.0)

Set `experimental.appNewScrollHandler: true` to have App Router navigations blur the active element, matching browser navigation.

### View Transition types on links (16.2.0)

Pass an array of strings to `transitionTypes` on `next/link` to select animations for an App Router navigation. Next.js passes each type to `React.addTransitionType` during navigation, and the Pages Router silently ignores the prop.

```tsx
import Link from 'next/link'

export default function AboutLink() {
  return <Link href="/about" transitionTypes={['slide']}>About</Link>
}
```

### Removed View Transition flag (release-catalogs)

Remove `experimental.viewTransition` from your Next.js configuration when upgrading to `16.4.0-canary.13`, where the flag has already been removed. [Flag removal reference](https://github.com/vercel/next.js/pull/98116)
