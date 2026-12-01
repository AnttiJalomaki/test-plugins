# Routing and navigation

## Page discovery and route records

### Page discovery patterns

(3.16-announcement)

Set `pages.pattern` to glob patterns that select which files Nuxt scans for routes.

```ts
export default defineNuxtConfig({
  pages: { pattern: ['**/*.vue'] },
})
```

### Filesystem route ordering

(4.4.0)

Nuxt generates filesystem routes with `unrouting`. The generated routes are independent of the order in which Nuxt discovers page files.

### File-based named views

(4.5)

For `/parent/child`, put `child.vue` and `child@sidebar.vue` together under `app/pages/parent/`. Nuxt reads `definePageMeta` from the default file, `child.vue`, and treats rendering mode as a page-level setting.

```vue
<!-- app/pages/parent.vue -->
<template>
  <div>
    <NuxtPage />
    <aside><NuxtPage name="sidebar" /></aside>
  </div>
</template>
```

### Parent routes without components

(4.4.0)

From 4.4.6, client-side navigation renders children under a parent route record that omits its component.

### Per-page keepalive

(3.21.9)

Nuxt now applies the page's `keepalive` setting from `definePageMeta`. Set `keepalive: true` on a page whose component state should survive navigation away and back.

### Typed parameters for custom page paths

(4.5.2)

When typed pages are enabled, Nuxt generates parameter types from custom paths set in `definePageMeta`. For example, `definePageMeta({ path: '/products/:sku' })` gives the route a typed `sku` parameter.

### Route groups in page metadata

(3.21.0)

Parenthesized page directories now populate `route.meta.groups`. For `pages/(admin)/reports.vue`, check `to.meta.groups?.includes('admin')` in route middleware.

## Build-time page metadata

### Metadata scanning and route extension

(3.12.0)

`experimental.scanPageMeta` now defaults to `true`. Nuxt extracts route metadata from `definePageMeta` at build time so modules can inspect and augment it.

(3.14.0)

With Nuxt 4 compatibility, metadata scanning runs after `pages:extend`, so pages added in that hook get their `definePageMeta` metadata. Use `pages:resolved` to inspect the augmented pages, and set `experimental.scanPageMeta` to `'after-resolve'` to opt in on Nuxt 3.

```ts
export default defineNuxtConfig({
  experimental: { scanPageMeta: 'after-resolve' },
  hooks: {
    'pages:resolved'(pages) {
      console.log(pages.map(page => page.meta))
    },
  },
})
```

### Custom page metadata at build time

(3.15-announcement)

List custom `definePageMeta` keys in `experimental.extraPageMetaExtractionKeys`. Modules can then read those values from `page.meta` in the `pages:resolved` hook.

```ts
export default defineNuxtConfig({
  experimental: {
    extraPageMetaExtractionKeys: ['requiresSubscription'],
  },
})
```

### One metadata declaration with local functions and TypeScript

(3.15-announcement)

`definePageMeta` can reference locally declared functions, including a page validator.

```vue
<script setup>
function validateIdParam(route) {
  const id = route.params.id
  return typeof id === 'string' && /^\d+$/.test(id)
}

definePageMeta({ validate: validateIdParam })
</script>
```

(3.19.0)

Build-time page metadata extraction now handles `satisfies`, `as` assertions, and parenthesized expressions in `definePageMeta`.

(3.17-announcement)

Using `definePageMeta` more than once in a file now raises an error. Combine all page metadata in one call.

### Explicit page composable imports

(4.4.0)

Nuxt exposes page composables through `#app/composables/pages`, so a page can import `definePageMeta` explicitly.

```ts
import { definePageMeta } from '#app/composables/pages'

definePageMeta({ layout: false })
```

## Layout selection, props, and slots

### Layouts in route rules

(3.21.0)

Set `appLayout` on a route rule to select a named layout for matching pages.

```ts
export default defineNuxtConfig({
  routeRules: { '/admin/**': { appLayout: 'admin' } },
})
```

### Layout props from middleware

(3.21.0)

Pass layout props as the second argument to `setPageLayout`. Declare the corresponding props in the layout with `defineProps`. Nuxt 3.21.6 preserves these props when navigation stays on the same path.

```ts
export default defineNuxtRouteMiddleware(() => {
  setPageLayout('admin', { sidebar: true })
})
```

### Typed layout props in page metadata

(4.4-announcement)

Set `layout` to an object with `name` and `props` in `definePageMeta`. Nuxt types the page's `props` against the selected layout's `defineProps` declaration.

```ts
// In the script setup of app/layouts/panel.vue
defineProps<{ sidebar?: boolean }>()
```

```ts
// In the script setup of a page
definePageMeta({ layout: { name: 'panel', props: { sidebar: true } } })
```

### Reading the active layout

(4.5)

`const layout = useLayout()` gives a readonly computed ref to the resolved layout. It follows navigation and layout selections from route rules or page metadata.

### Named layout slots

(4.5)

With the experimental TypeScript plugin enabled, set `dxup.features.namedLayoutSlots` to forward top-level named slot templates from a page to its active layout.

```ts
export default defineNuxtConfig({
  experimental: { typescriptPlugin: true },
  dxup: { features: { namedLayoutSlots: true } },
})
```

```vue
<!-- app/layouts/default.vue -->
<template>
  <div><slot /><aside><slot name="side" /></aside></div>
</template>
```

```vue
<!-- app/pages/about.vue -->
<script setup lang="ts">
definePageMeta({ layout: 'default' })
</script>

<template>
  <template #side>Related links</template>
  <article>About</article>
</template>
```

### Layout types and disabling layouts

(release-catalogs)

From 4.5.1 and 3.21.10, Nuxt generates layout types even with `pages: false`.

(2026-10-nuxt-release-notes)

From 4.6.1, `setPageLayout(false)` type-checks when disabling a layout.

## Route-rule configuration and matching

### Page middleware in route rules

(3.11.0)

Use `appMiddleware` on Vue page route rules to apply named middleware by path. It accepts a name or an array of names, and a name mapped to `false` disables middleware that would otherwise run.

```ts
export default defineNuxtConfig({
  routeRules: {
    '/admin/**': { appMiddleware: ['auth'] },
    '/admin/login': { appMiddleware: { auth: false } },
  },
})
```

### Inline rules and page-record rules

(3.19.0)

With `experimental.inlineRouteRules` enabled, Nuxt extracts a page's `defineRouteRules()` declaration into `page.rules` on the resolved page record, where modules can read it.

(4.1-announcement)

With `experimental.inlineRouteRules` enabled, assign rules directly to a page record in `pages:extend` to configure the route from a module or from `nuxt.config.ts`.

```ts
export default defineNuxtConfig({
  experimental: { inlineRouteRules: true },
  hooks: {
    'pages:extend'(pages) {
      const docs = pages.find(page => page.path === '/docs')
      if (docs) {
        docs.rules = { ...docs.rules, prerender: true }
      }
    },
  },
})
```

(release-catalogs)

Nuxt 4.5.1 warns and drops an inline `defineRouteRules()` rule if it cannot map the page path to an equivalent route-rule pattern. Use top-level `routeRules` in `nuxt.config.ts` to configure the intended URL pattern in that case.

### URL fragments in route-rule redirects

(4.2-announcement)

Redirects configured in `routeRules` now preserve the original URL fragment.

### Case sensitivity and regex constraints

(3.21.0)

Starting in 3.21.7, route rules match paths case-insensitively, consistent with Vue Router's default matching.

(2026-10-nuxt-release-notes)

From 4.6.2, server route rules follow the router's case sensitivity setting. In 4.6.3, Nuxt preserves the case of regex constraints and rejects case-dependent constraints with `sensitive: false`.

### Decoded paths and encoded separators

(4.5)

From 4.5.2, route rules match against decoded request paths.

(2026-11-nuxt-release-notes)

From 4.6.4, an encoded slash can act as a segment separator when matching route rules. For example, `/api/**` also covers `/api%2Fadmin`. [Route matching change](https://github.com/nuxt/nuxt/commit/084396b10)

### Route rules for dynamic pages

(2026-10-nuxt-release-notes)

In 4.6.3, Nuxt treats a constrained route rule as covering only a subset of a dynamic page's URLs. Use an unconstrained pattern for settings that should apply to every URL the page matches.

### `noScripts` wildcard scope

(2026-10-nuxt-release-notes)

From 4.6.3, a `noScripts` rule such as `/docs/*` matches a single segment after `/docs/`. Use `/docs/**` for nested paths.

### Wildcard proxy and redirect targets

(2026-11-nuxt-release-notes)

Nitropack 2.13.6 rejects requests when a wildcard `proxy` or `redirect` rule resolves to a target outside the rule's scope. Nuxt 4.6.4 also preserves the original case of the matched wildcard tail in case-insensitive Nitro route rules. [Release notes](https://github.com/nuxt/nuxt/releases/tag/v4.6.4)

### Module-defined route-rule keys

(2026-11-nuxt-release-notes)

The Vite server in 4.7.1 matches route rules with keys declared by Nuxt modules.

## Links, prefetching, and speculation

### NuxtLink prefetch configuration and development behavior

(3.13.0)

Set `experimental.defaults.nuxtLink.prefetchOn` to choose when links prefetch across the app. Override it on a link with `prefetch-on="interaction"` for hover or focus, or with `:prefetch-on="{ visibility: true, interaction: true }"` to prefetch on interaction or viewport entry.

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  experimental: {
    defaults: {
      nuxtLink: {
        prefetch: true,
        prefetchOn: { visibility: false, interaction: true },
      },
    },
  },
})
```

(4.4-announcement)

Nuxt disables visibility-triggered `NuxtLink` prefetching in development.

### Prefetching from a custom NuxtLink

(4.5)

With `custom`, attach prefetch handlers to your own markup. The slot exposes `prefetch()`, the `prefetched` state, and `shouldPrefetch(trigger)` to check the connection and link settings.

```vue
<NuxtLink to="/about" custom v-slot="{ href, navigate, prefetch, shouldPrefetch }">
  <a
    :href="href"
    @click="navigate"
    @pointerenter="shouldPrefetch('interaction') && prefetch()"
    @focus="shouldPrefetch('interaction') && prefetch()"
  >About</a>
</NuxtLink>
```

### Destination preload hints during prefetch

(4.5)

Enable `experimental.prefetchPreloadTags` to add a payload-extracted destination's `preload` and `modulepreload` hints to the current document as `prefetch` links.

```ts
export default defineNuxtConfig({ experimental: { prefetchPreloadTags: true } })
```

### Prefetch hints in the build manifest

(2026-10-nuxt-release-notes)

Use the `build:manifest` hook to control which built assets receive prefetch hints. [Prefetch hook documentation](https://github.com/nuxt/nuxt/pull/36695)

### Per-link and omitted trailing-slash options

(3.17-announcement)

Use the `trailing-slash` prop to append a trailing slash to a particular `<NuxtLink>` URL.

```vue
<NuxtLink to="/about" trailing-slash>About</NuxtLink>
```

(release-catalogs)

From 4.5.1 and 3.21.10, `NuxtLink` preserves the destination's trailing slash when no `trailingSlash` option is set.

### Location objects and prop precedence

(4.2-announcement)

`<NuxtLink>` accepts a Vue Router location object in `href`.

```vue
<NuxtLink :href="{ path: '/docs', hash: '#installation' }">Installation</NuxtLink>
```

(4.2.0)

Declared `<NuxtLink>` props now take precedence over conflicting native attributes.

### Reactive inputs to `NuxtLink.useLink`

(4.4.0)

Pass refs directly to `NuxtLink.useLink` to keep the resolved link reactive when its destination changes.

```ts
import { NuxtLink } from '#components'

const to = ref('/catalog')
const link = NuxtLink.useLink({ to })
```

### Trailing slashes in speculation rules

(2026-11-nuxt-release-notes)

Nuxt 4.7.1 matches paths ending in `/` when applying speculation rules.

## View transitions, scrolling, and accessibility

### Experimental view transitions, hooks, and types

(3.10.0)

Enable experimental view transitions to control them with `definePageMeta`, including when `app.viewTransition` sets the default to `false`. A value of `true` respects the browser's reduced-motion preference, while `'always'` overrides it.

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  experimental: { viewTransition: true },
  app: { viewTransition: false },
})
```

```vue
<!-- pages/index.vue -->
<script setup lang="ts">
definePageMeta({ viewTransition: true })
</script>
```

(3.11.0)

With experimental view transitions enabled, subscribe to `page:view-transition:start` in a client plugin to run code when a page view transition starts.

(4.4-announcement)

Nuxt's experimental view transitions support transition types, so navigation patterns such as forward and backward navigation can use different transition styles.

### Hash scrolling, focus, and layout transitions

(3.18.0)

`scrollBehaviorType` now applies only to scrolling to a URL hash.

(4.3.0)

In Nuxt 4.3.1, client-side navigation to a URL hash moves keyboard focus to the anchor target.

(4.4.0)

When Nuxt scrolls to the top on navigation, it waits for the layout transition to finish.

### Route announcements in templates and the built-in app

(3.12.0)

New project templates include `<NuxtRouteAnnouncer />` for screen-reader navigation announcements. Add the component to an existing app's root template or use `useRouteAnnouncer()` when implementing a custom announcer.

(3.18.0)

Nuxt's built-in `app.vue` now includes `<NuxtRouteAnnouncer />`. Keep the announcer in your root template if your project supplies its own `app.vue`.

### Screen-reader announcements for in-page updates

(4.4-announcement)

Render `<NuxtAnnouncer />` in `app.vue`. Call `polite` or `assertive` from `useAnnouncer()` to announce in-page changes, such as a save result, while focus stays where it is.

```ts
const { polite } = useAnnouncer()

function onSaveSuccess() {
  polite('Changes saved')
}
```

## Route state and navigation lifecycle

### Page hook ordering and completed route state

(3.20.0)

In 3.20.2, Nuxt updates its route state before firing `page:finish`, so Nuxt’s `useRoute()` reflects the completed navigation in that hook.

(3.21.9)

Asynchronous `page:start` handlers finish before `page:finish` handlers begin.

### Route state during prerendered page hydration

(4.4.0)

Nuxt hydrates a prerendered page using the route it was rendered with, then replaces it with the current browser route after hydration.

### Route state in detached effect scopes

(release-catalogs)

From 4.5.1 and 3.21.10, `useRoute()` falls back to the app-wide route when called in a detached Vue effect scope. Pass a page's locally injected route into the scope if it needs that specific route.

### Route middleware for page islands

(3.21.0)

In 3.21.6, Nuxt runs route middleware when it renders page islands such as `.server.vue` pages.

### Startup and overlapping navigation

(3.21.9)

Nuxt now preserves navigation initiated by an app plugin during startup.

(3.21.9)

When `navigateTo` calls overlap, Nuxt's built-in router applies the most recent navigation.

### Redirect results from `navigateTo`

(2026-10-nuxt-release-notes)

In 4.6.3, `navigateTo` returns a redirect target only while route middleware is running, and its public return type drops `RouteLocationRaw`. Return `navigateTo(...)` from middleware and await it in ordinary app code.

### Same-origin app reloads

(3.21.0)

In 3.21.7, `reloadNuxtApp({ path })` requires a same-origin path.
