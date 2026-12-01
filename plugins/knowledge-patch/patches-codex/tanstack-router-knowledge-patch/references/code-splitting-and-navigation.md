# Code Splitting and Navigation

## Automatic and lazy route splitting

### Vite plugin order for automatic splitting

Automatic file-route splitting runs in the bundler plugin. In Vite, register `tanstackRouter` before the React plugin.

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import { tanstackRouter } from '@tanstack/router-plugin/vite'

export default defineConfig({
  plugins: [tanstackRouter({ autoCodeSplitting: true }), react()],
})
```

### Lazy file route options

`createLazyFileRoute` accepts four options: `component`, `errorComponent`, `pendingComponent`, and `notFoundComponent`. Keep route matching and data-loading options in the critical route file.

### File-route loader splitting

Automatic file-route splitting keeps loaders eager by default. To split `loader`, opt in through the bundler plugin's automatic code-splitting options.

### Lazy components on route revisits

*Source batch: `1.170.28`.*

When you revisit a code-split route, the router reuses its resolved lazy component, avoiding the pending UI caused by loading that component again.

## Navigation blockers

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

## Link destinations and preloading

### Link destinations during pending navigation

*Source batch: `2026-10-tanstack-react-router-release-notes`.*

In React Router 1.170.42, links in routes being left skip recomputing their destination while navigation is pending. Clicks and preloads follow the displayed `href`, and `buildLocation` resolves explicit `mask` options and configured `routeMasks` from the same source location as the destination.

### Mounted link prop updates

*Source batch: `2026-10-tanstack-react-router-release-notes`.*

React Router 1.170.42 applies changes to `href` and `reloadDocument` on an already mounted `<Link>`.

### Delayed link preloads on navigation

*Source batch: `2026-10-tanstack-react-router-release-notes`.*

Starting navigation in React Router 1.170.42 cancels pending link preload timers, so a previously scheduled preload cannot fire while the destination is loading.

### Viewport preloading after cleanup

*Source batch: `2026-09-tanstack-react-router-release-notes`.*

In `@tanstack/react-router` 1.170.40, `<Link>` discards viewport notifications that arrive after preload cleanup, so a queued visibility event cannot start a route preload after the link unmounts.

## Scroll behavior

### Hash links and scroll restoration

Hash links still scroll to the anchor with `resetScroll={false}`. The anchor takes precedence over stale window positions through destination invalidation, and hash navigation skips resets for elements configured in `scrollToTopSelectors`.

### Window and element scroll restoration

The router restores the window and configured scroll elements independently, so it can reset an uncached target even when it restores another target. It samples positions when leaving the route, capturing changes made since the last scroll event.
