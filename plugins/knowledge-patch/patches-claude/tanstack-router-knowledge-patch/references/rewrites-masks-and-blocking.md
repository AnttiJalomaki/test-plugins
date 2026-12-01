# URL Rewrites, Route Masks, and Navigation Blocking

## Public and internal URLs

### Bidirectional URL rewrites

Set `rewrite.input` on `createRouter` to map incoming URLs before route matching and `rewrite.output` to map internal URLs when generating links and committing navigation. Each optional callback receives `{ url: URL }` and can return a mutated or new `URL`, a full URL string, or `undefined` to skip the rewrite.

```ts
import { createRouter } from '@tanstack/react-router'

const router = createRouter({
  routeTree,
  rewrite: {
    input: ({ url }) => {
      if (url.pathname !== '/about-us') return undefined
      url.pathname = '/about'
      return url
    },
    output: ({ url }) => {
      if (url.pathname !== '/about') return undefined
      url.pathname = '/about-us'
      return url
    },
  },
})
```

### Rewrite composition and basepaths

Set `rewrite: composeRewrites([localeRewrite, legacyRewrite])` to run inputs left to right and outputs right to left. The router strips its configured `basepath` before custom inputs and adds it after custom outputs.

### Public URLs and cross-origin links

Read `location.publicHref` for the public URL used in sharing or canonical links and `location.href` for the internal URL. When an output rewrite changes the origin, `<Link>` uses an ordinary anchor that triggers a full page load.

### Percent-encoded path characters

Path normalization preserves percent encoding for URL-unsafe characters such as braces and ASCII control characters. An incoming URL such as `/%7B%7Btemplate%7D%7D` can now match without triggering a 307 redirect loop.

## Typed masks and browser history

### Route mask configuration

Declare a typed mask with `createRouteMask` and register it in `routeMasks` to apply it whenever its `from` route ID matches. For an individual `<Link>` or `navigate()` call, pass a typed navigation object as `mask`, with its own destination, params, and search.

```ts
import { createRouteMask, createRouter } from '@tanstack/react-router'

const photoMask = createRouteMask({
  routeTree,
  from: '/photos/$photoId/modal',
  to: '/photos/$photoId',
  params: (prev) => ({ photoId: prev.photoId }),
})

const router = createRouter({ routeTree, routeMasks: [photoMask] })
```

### Route mask lifetime

A local reload preserves the mask by default because it uses the same browser history entry. Opening a copied URL matches the visible path because the mask state stays in that entry.

Set `unmaskOnReload: true` to match the visible path on a local reload. In increasing order of precedence, set it on the router, the `createRouteMask` configuration, or the individual `<Link>` or `navigate()` call.

## Blocking navigation and unloads

### Typed navigation blocker locations

`shouldBlockFn` receives typed `current` and `next` locations. Checking `fullPath` or `routeId` narrows a location to the corresponding route's params and validated search fields.

```tsx
useBlocker({
  shouldBlockFn: ({ current, next }) =>
    current.routeId === '/foo' &&
    next.fullPath === '/bar/$id' &&
    next.params.id === '123' &&
    next.search.hello === 'world',
})
```

### Before-unload blocking

`enableBeforeUnload` independently controls the browser confirmation for reloads and tab closures, even when `shouldBlockFn` allows in-app navigation. It accepts a boolean or a predicate.

```tsx
useBlocker({
  shouldBlockFn: () => formIsDirty,
  enableBeforeUnload: () => formIsDirty,
})
```

### Multiple navigation blockers

The router awaits blockers in sequence during an in-app navigation. Canceling in one blocker skips the remaining blockers.

## Link destinations, updates, and preloading

### Link destinations during pending navigation

Source batch: `2026-10-tanstack-react-router-release-notes`.

In React Router 1.170.42, links in routes being left skip recomputing their destination while navigation is pending. Clicks and preloads follow the displayed `href`, and `buildLocation` resolves explicit `mask` options and configured `routeMasks` from the same source location as the destination.

### Mounted link prop updates

Source batch: `2026-10-tanstack-react-router-release-notes`.

React Router 1.170.42 applies changes to `href` and `reloadDocument` on an already mounted `<Link>`.

### Delayed link preloads on navigation

Source batch: `2026-10-tanstack-react-router-release-notes`.

Starting navigation in React Router 1.170.42 cancels pending link preload timers, so a previously scheduled preload cannot fire while the destination is loading.

### Viewport preloading after cleanup

Source batch: `2026-09-tanstack-react-router-release-notes`.

In `@tanstack/react-router` 1.170.40, `<Link>` discards viewport notifications that arrive after preload cleanup, so a queued visibility event cannot start a route preload after the link unmounts.

## Hash navigation and scroll restoration

### Hash links and scroll restoration

Hash links still scroll to the anchor with `resetScroll={false}`. The anchor takes precedence over stale window positions through destination invalidation, and hash navigation skips resets for elements configured in `scrollToTopSelectors`.

### Window and element scroll restoration

The router restores the window and configured scroll elements independently, so it can reset an uncached target even when it restores another target. It samples positions when leaving the route, capturing changes made since the last scroll event.
