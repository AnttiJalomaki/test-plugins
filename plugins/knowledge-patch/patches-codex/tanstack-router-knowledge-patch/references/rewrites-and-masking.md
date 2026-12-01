# Rewrites and Masking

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

## Route masks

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
