# Rendering and components

## Hydration and conditional components

### Delayed hydration triggers

*Source: `3.16.0`.*

On a `Lazy` component, use `hydrate-on-idle` for browser idle time, `hydrate-on-interaction` for a DOM event, `hydrate-on-media-query` for a CSS media query, or `hydrate-after` for a delay in milliseconds.

```vue
<template>
  <LazyChart hydrate-on-idle />
  <LazyDropdown hydrate-on-interaction="mouseover" />
  <LazyMobileMenu hydrate-on-media-query="(max-width: 768px)" />
  <LazyFooter :hydrate-after="2000" />
</template>
```

### Delayed hydration completion

*Source: `3.16-announcement`.*

Listen for `@hydrated` on a delayed-hydration component to run code once hydration completes.

```vue
<LazyChart hydrate-on-visible @hydrated="onChartHydrated" />
```

### Lazy hydration for explicit imports

*Source: `3.18.0`.*

Use `defineLazyHydrationComponent` with a hydration strategy and a dynamic import to delay hydration of an explicitly imported component.

```vue
<script setup lang="ts">
const LazyChart = defineLazyHydrationComponent('visible', () => import('./components/Chart.vue'))
</script>

<template>
  <LazyChart :hydrate-on-visible="{ rootMargin: '100px' }" />
</template>
```

*Source: `3.19.0`.*

The `defineLazyHydrationComponent` macro now works when `imports.autoImport` is set to `false`.

*Source: `4.1-announcement`.*

`defineLazyHydrationComponent` can use a dynamic import for a component even when `components: false` disables component discovery.

### Pre-hydration browser hook

*Source: `3.12.0`.*

Use `onPrehydrate` to run browser code before Vue hydrates the server-rendered app.

```vue
<script setup lang="ts">
onPrehydrate(() => {
  document.documentElement.classList.add('js')
})
</script>
```

### Deep selective client hydration

*Source: `3.11.0`.*

Set `experimental.componentIslands.selectiveClient` to `'deep'` to use the `nuxt-client` attribute on client components nested anywhere in a server component's tree.

```ts
export default defineNuxtConfig({
  experimental: { componentIslands: { selectiveClient: 'deep' } },
})
```

### `ClientOnly` fallback tag validation

*Source: `3.21.9`.*

`<ClientOnly>` now validates the tag name passed through `fallback-tag`. Use a valid element name when choosing the fallback wrapper.

### Typed server-component fallback slots

*Source: `3.12.0`.*

Server components now expose types for their `#fallback` slots.

### Typed slots for conditional components

*Source: `3.18.0`.*

`<ClientOnly>` and `<DevOnly>` now expose typed slots for template checking and editor completion.

## Server pages, islands, and streaming

### Experimental SSR streaming

*Source: `4.5`.*

Set `experimental.ssrStreaming` to `true` to flush the HTML shell first, committing the HTTP status and headers before rendering finishes. Use `streaming: false` for routes that set status, headers, or cookies during rendering, and expect buffered responses for crawlers and routes with `redirect`, `cache`, `isr`, `swr`, `noScripts`, or `ssr: false`.

```ts
export default defineNuxtConfig({
  experimental: { ssrStreaming: { botRegex: /googlebot|bingbot/i } },
  routeRules: { '/account/**': { streaming: false } },
})
```

### Server-only pages

*Source: `3.11.0`.*

A `.server.vue` page supplies server-rendered HTML during client navigation and can be prefetched when a link to it enters the viewport. Nuxt automatically enables experimental server components when the project or any of its layers contains a server-only component or page.

### Server components on static hosting

*Source: `4.0-platform-guide`.*

Nuxt prerenders server components encountered while generating pages. For static hosting, crawl every page that uses them, render the components during generation, and keep their props fixed at runtime. With payload extraction enabled, Nuxt can prefetch those rendered components for linked pages.

### App plugins in server components

*Source: `4.0-platform-guide`.*

Nuxt runs app plugins when it renders a server component. Account for plugin side effects during island rendering, where components can also access the current route and shared state.

### Links inside server component HTML

*Source: `4.0-platform-guide`.*

A `<NuxtLink>` rendered as static server component HTML behaves like a regular anchor. For client-side routing, put the link in an interactive client slot or handle navigation in the hydrated parent.

### Links inside server islands

*Source: `4.5`.*

From 4.5.2, internal links rendered inside islands use client-side navigation.

### Options API loops in islands

*Source: `4.5.2`.*

Nuxt’s island transform now supports `v-for` in Vue Options API components.

### Experimental multi-app flag

*Source: `3.12.0`.*

`experimental.multiApp` is available for testing the runtime support for parallel Nuxt app instances. Full multi-app support is still in development.

## Island validation and errors

### Dot segments in island URLs

*Source: `2026-11-nuxt-release-notes`.*

In Nuxt 4.7.1, the Nitropack builder rejects `.` and `..` path segments in a server island's `url`. [Builder scope](https://github.com/nuxt/nuxt/commit/302412661)

### Error pages for island failures

*Source: `3.16.0`.*

Nuxt now displays its error page when an island page fails to render.

### Island props must be objects

*Source: `4.5.2`.*

Pass island props as an object, for example `:props="{ id }"` on `<NuxtIsland>`. Nitro now rejects non-object island props.

### Numeric loops in server islands

*Source: `2026-10-nuxt-release-notes`.*

Nuxt 4.6.3 clamps numeric `v-for` sources when it renders server islands. Validate island props before using them as loop counts.

### Reserved server island props

*Source: `release-catalogs`.*

Nuxt 4.5.1 and 3.21.10 reject the top-level `as` prop on islands and reject `template` when the Vue runtime compiler is enabled. Rename custom island props that use those reserved names.

### Server component loading errors

*Source: `3.11.0`.*

Listen for `@error` on a server component to handle failures loading it.

### Server component root element

*Source: `3.17-announcement`.*

Nuxt warns when a server component has no root element. Give its template a root element to satisfy the check.

## Head metadata

### Explicit head instances

*Source: `3.19.0`.*

In 3.19.3, Nuxt's `useHead` accepts a head instance in its options, as in `useHead({ title: 'Preview' }, { head })`.

### Explicit keys on head tags

*Source: `4.3.0`.*

Give declarative head tags the same `key` when one should replace another. Nuxt uses the key when deduplicating tags rendered through `<Head>`.

```vue
<template>
  <Head>
    <Meta key="summary" name="description" content="Catalog preview" />
  </Head>
</template>
```

### Head imports under Unhead v2

*Source: `3.16-announcement`.*

Use Nuxt's auto-imported head composables or import them from `#app/composables/head`. A direct import from `@unhead/vue` can lose Nuxt's async context.

```ts
import { useHead } from '#app/composables/head'
```

### Head metadata from server islands

*Source: `3.13.0`.*

Server component islands can contribute head entries such as SEO metadata when they render.

*Source: `2026-10-nuxt-release-notes`.*

Nuxt 4.6.2 applies `useHeadSafe` rules to head entries contributed by server islands.

### Head updates during page transitions

*Source: `4.4.0`.*

From 4.4.5, Nuxt defers updates to the document head until the page transition finishes.

### Unhead 3 inputs and types

*Source: `4.5`.*

Unhead 3 narrows the types accepted by `useHead` and removes promise input. Resolve asynchronous values before passing them to `useHead`.

## Component styles

### Default style inlining in Nuxt 4 compatibility

*Source: `3.15-announcement`.*

With `future.compatibilityVersion: 4`, Nuxt defaults to inlining styles only for Vue components.

### Server-rendered component styles

*Source: `2026-11-nuxt-release-notes`.*

Nuxt 4.6.4 renders inlined component style blocks after stylesheet links, giving the component rules precedence when the cascade otherwise ties.

### SSR style inlining with webpack and Rspack

*Source: `3.21.0`.*

The `features.inlineStyles` setting now also works with the webpack and Rspack builders.

### Vite CSS extraction for server pages

*Source: `3.21.9`.*

Vite now extracts CSS for server-only pages when `features.inlineStyles` is disabled.

### Vite style inlining for lazy imports

*Source: `3.21.9`.*

Vite now includes the CSS of lazy components imported explicitly from `#components` when inlining styles.

## Time formatting, component names, and error boundaries

### Component auto-imports in render functions

*Source: `4.2-announcement`.*

Nuxt now resolves auto-imported components used as arguments to Vue’s `h()` function.

### Component names beginning with `Lazy`

*Source: `3.13.0`.*

Nuxt now emits a development warning when a user-defined component name begins with `Lazy`.

### Error-boundary template refs

*Source: `3.17-announcement`.*

`<NuxtErrorBoundary>` exposes `error` and `clearError()` on its component instance, so controls outside the error slot can inspect or reset the boundary via `useTemplateRef`.

```vue
<script setup lang="ts">
const boundary = useTemplateRef('boundary')
</script>

<template>
  <NuxtErrorBoundary ref="boundary"><slot /></NuxtErrorBoundary>
  <button v-if="boundary?.error" @click="boundary?.clearError()">Retry</button>
</template>
```

*Source: `2026-11-nuxt-release-notes`.*

The `<NuxtErrorBoundary>` error type in 4.7.1 exposes `NuxtError` fields to TypeScript.

### Nested component names in Nuxt 4 compatibility

*Source: `3.14.0`.*

With `future.compatibilityVersion: 4`, `~/components/App/Header.vue` has the Vue component name `AppHeader`. Update any manual `<KeepAlive>` include or exclude patterns that match the previous name `Header`.

### Page component names from route names

*Source: `4.4-announcement`.*

Set `experimental.normalizeComponentNames` to `true` to give page components the same names as their routes.

```ts
export default defineNuxtConfig({
  experimental: { normalizeComponentNames: true },
})
```

### Production SSR error details

*Source: `2026-11-nuxt-release-notes`.*

Nuxt 4.6.4 exposes an SSR rendering error's message and data in the production error page and payload only when the error comes from `createError()`. Use `createError()` for details intended for the client. [Release notes](https://github.com/nuxt/nuxt/releases/tag/v4.6.4)

### Relative-time formatting in `NuxtTime`

*Source: `4.2.0`.*

With `relative` enabled, use `numeric="auto"` to allow phrases such as “yesterday” or `numeric="always"` to require a number. Set `relative-style` to `long`, `short`, or `narrow` to control the format.

```vue
<NuxtTime :datetime="Date.now() - 86_400_000" relative numeric="auto" relative-style="short" />
```

### SSR-safe timestamps

*Source: `3.17.0`.*

Pass a timestamp to `<NuxtTime>` using the `datetime` prop. The component prevents hydration mismatches even when the timestamp is evaluated during render.

```vue
<NuxtTime :datetime="Date.now()" />
```

*Source: `3.18.0`.*

`<NuxtTime>` now exports its prop types for use in typed wrappers and extensions.
