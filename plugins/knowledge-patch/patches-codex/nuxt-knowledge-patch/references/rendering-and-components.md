# Rendering and components

## SSR streaming and errors

### Experimental SSR streaming

(4.5)

Set `experimental.ssrStreaming` to `true` to flush the HTML shell first, committing the HTTP status and headers before rendering finishes. Use `streaming: false` for routes that set status, headers, or cookies during rendering, and expect buffered responses for crawlers and routes with `redirect`, `cache`, `isr`, `swr`, `noScripts`, or `ssr: false`.

```ts
export default defineNuxtConfig({
  experimental: { ssrStreaming: { botRegex: /googlebot|bingbot/i } },
  routeRules: { '/account/**': { streaming: false } },
})
```

### Nuxt errors and production error details

(3.21.0)

In app code, use `createError({ status: 404, statusText: 'Not Found' })`. The older `statusCode` and `statusMessage` names are deprecated, and Nuxt 3.21.1 adds `status` and `statusText` getters to `NuxtError`.

(2026-11-nuxt-release-notes)

Nuxt 4.6.4 exposes an SSR rendering error's message and data in the production error page and payload only when the error comes from `createError()`. Use `createError()` for details intended for the client. [Release notes](https://github.com/nuxt/nuxt/releases/tag/v4.6.4)

### Experimental multi-app flag

(3.12.0)

`experimental.multiApp` is available for testing the runtime support for parallel Nuxt app instances. Full multi-app support is still in development.

## Server components and islands

### Server-only pages

(3.11.0)

A `.server.vue` page supplies server-rendered HTML during client navigation and can be prefetched when a link to it enters the viewport. Nuxt automatically enables experimental server components when the project or any of its layers contains a server-only component or page.

### Deep selective client hydration

(3.11.0)

Set `experimental.componentIslands.selectiveClient` to `'deep'` to use the `nuxt-client` attribute on client components nested anywhere in a server component's tree.

```ts
export default defineNuxtConfig({
  experimental: { componentIslands: { selectiveClient: 'deep' } },
})
```

### Typed server-component fallback slots

(3.12.0)

Server components now expose types for their `#fallback` slots.

### Server component and island loading failures

(3.11.0)

Listen for `@error` on a server component to handle failures loading it.

(3.16.0)

Nuxt now displays its error page when an island page fails to render.

### Server component root element

(3.17-announcement)

Nuxt warns when a server component has no root element. Give its template a root element to satisfy the check.

### Server components on static hosting

(4.0-platform-guide)

Nuxt prerenders server components encountered while generating pages. For static hosting, crawl every page that uses them, render the components during generation, and keep their props fixed at runtime. With payload extraction enabled, Nuxt can prefetch those rendered components for linked pages.

### App plugins in server components

(4.0-platform-guide)

Nuxt runs app plugins when it renders a server component. Account for plugin side effects during island rendering, where components can also access the current route and shared state.

### Links inside server component HTML

(4.0-platform-guide)

A `<NuxtLink>` rendered as static server component HTML behaves like a regular anchor. For client-side routing, put the link in an interactive client slot or handle navigation in the hydrated parent.

(4.5)

From 4.5.2, internal links rendered inside islands use client-side navigation.

### Island props must be objects

(4.5.2)

Pass island props as an object, for example `:props="{ id }"` on `<NuxtIsland>`. Nitro now rejects non-object island props.

### Reserved server island props

(release-catalogs)

Nuxt 4.5.1 and 3.21.10 reject the top-level `as` prop on islands and reject `template` when the Vue runtime compiler is enabled. Rename custom island props that use those reserved names.

### Island loops and numeric sources

(4.5.2)

Nuxt’s island transform now supports `v-for` in Vue Options API components.

(2026-10-nuxt-release-notes)

Nuxt 4.6.3 clamps numeric `v-for` sources when it renders server islands. Validate island props before using them as loop counts.

### Dot segments in island URLs

(2026-11-nuxt-release-notes)

In Nuxt 4.7.1, the Nitropack builder rejects `.` and `..` path segments in a server island's `url`. [Builder scope](https://github.com/nuxt/nuxt/commit/302412661)

## Hydration timing

### Pre-hydration browser hook

(3.12.0)

Use `onPrehydrate` to run browser code before Vue hydrates the server-rendered app.

```vue
<script setup lang="ts">
onPrehydrate(() => {
  document.documentElement.classList.add('js')
})
</script>
```

### Delayed hydration triggers and completion

(3.16.0)

On a `Lazy` component, use `hydrate-on-idle` for browser idle time, `hydrate-on-interaction` for a DOM event, `hydrate-on-media-query` for a CSS media query, or `hydrate-after` for a delay in milliseconds.

```vue
<template>
  <LazyChart hydrate-on-idle />
  <LazyDropdown hydrate-on-interaction="mouseover" />
  <LazyMobileMenu hydrate-on-media-query="(max-width: 768px)" />
  <LazyFooter :hydrate-after="2000" />
</template>
```

(3.16-announcement)

Listen for `@hydrated` on a delayed-hydration component to run code once hydration completes.

```vue
<LazyChart hydrate-on-visible @hydrated="onChartHydrated" />
```

### Explicit lazy hydration imports and disabled discovery

(3.18.0)

Use `defineLazyHydrationComponent` with a hydration strategy and a dynamic import to delay hydration of an explicitly imported component.

```vue
<script setup lang="ts">
const LazyChart = defineLazyHydrationComponent('visible', () => import('./components/Chart.vue'))
</script>

<template>
  <LazyChart :hydrate-on-visible="{ rootMargin: '100px' }" />
</template>
```

(3.19.0)

The `defineLazyHydrationComponent` macro now works when `imports.autoImport` is set to `false`.

(4.1-announcement)

`defineLazyHydrationComponent` can use a dynamic import for a component even when `components: false` disables component discovery.

## Head metadata and Unhead compatibility

### Head imports under Unhead v2

(3.16-announcement)

Use Nuxt's auto-imported head composables or import them from `#app/composables/head`. A direct import from `@unhead/vue` can lose Nuxt's async context.

```ts
import { useHead } from '#app/composables/head'
```

### Unhead on Nuxt 4.4.8

(release-catalogs)

Nuxt 4.4.8 reverted its Unhead dependency to v2. Match any direct `@unhead/vue` dependency to that major when using 4.4.8.

### Unhead 3 inputs and types

(4.5)

Unhead 3 narrows the types accepted by `useHead` and removes promise input. Resolve asynchronous values before passing them to `useHead`.

### Explicit head instances

(3.19.0)

In 3.19.3, Nuxt's `useHead` accepts a head instance in its options, as in `useHead({ title: 'Preview' }, { head })`.

### Explicit keys on head tags

(4.3.0)

Give declarative head tags the same `key` when one should replace another. Nuxt uses the key when deduplicating tags rendered through `<Head>`.

```vue
<template>
  <Head>
    <Meta key="summary" name="description" content="Catalog preview" />
  </Head>
</template>
```

### Head entries from server islands

(3.13.0)

Server component islands can contribute head entries such as SEO metadata when they render.

(2026-10-nuxt-release-notes)

Nuxt 4.6.2 applies `useHeadSafe` rules to head entries contributed by server islands.

### Head updates during page transitions

(4.4.0)

From 4.4.5, Nuxt defers updates to the document head until the page transition finishes.

## Component naming and render functions

### Component names beginning with `Lazy`

(3.13.0)

Nuxt now emits a development warning when a user-defined component name begins with `Lazy`.

### Nested component names in Nuxt 4 compatibility

(3.14.0)

With `future.compatibilityVersion: 4`, `~/components/App/Header.vue` has the Vue component name `AppHeader`. Update any manual `<KeepAlive>` include or exclude patterns that match the previous name `Header`.

### Page component names from route names

(4.4-announcement)

Set `experimental.normalizeComponentNames` to `true` to give page components the same names as their routes.

```ts
export default defineNuxtConfig({
  experimental: { normalizeComponentNames: true },
})
```

### Component auto-imports in render functions

(4.2-announcement)

Nuxt now resolves auto-imported components used as arguments to Vue’s `h()` function.

## Conditional rendering, boundaries, and time

### Conditional component slots and fallback tags

(3.18.0)

`<ClientOnly>` and `<DevOnly>` now expose typed slots for template checking and editor completion.

(3.21.9)

`<ClientOnly>` now validates the tag name passed through `fallback-tag`. Use a valid element name when choosing the fallback wrapper.

### Error-boundary refs and types

(3.17-announcement)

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

(2026-11-nuxt-release-notes)

The `<NuxtErrorBoundary>` error type in 4.7.1 exposes `NuxtError` fields to TypeScript.

### NuxtTime rendering, prop types, and relative time

(3.17.0)

Pass a timestamp to `<NuxtTime>` using the `datetime` prop. The component prevents hydration mismatches even when the timestamp is evaluated during render.

```vue
<NuxtTime :datetime="Date.now()" />
```

(3.18.0)

`<NuxtTime>` now exports its prop types for use in typed wrappers and extensions.

(4.2.0)

With `relative` enabled, use `numeric="auto"` to allow phrases such as “yesterday” or `numeric="always"` to require a number. Set `relative-style` to `long`, `short`, or `narrow` to control the format.

```vue
<NuxtTime :datetime="Date.now() - 86_400_000" relative numeric="auto" relative-style="short" />
```

## Loading indicator controls

### Completion, delay props, and readonly state

(3.11.0)

The loading indicator supports custom hide timing and lets you force its `finish()` method.

(3.17-announcement)

Set `hide-delay` and `reset-delay` directly on `<NuxtLoadingIndicator>` to control when the bar disappears and when its state resets, in milliseconds.

```vue
<NuxtLoadingIndicator :hide-delay="500" :reset-delay="300" />
```

(4.4.0)

From 4.4.6, the state returned by `useLoadingIndicator`, including `progress` and `isLoading`, is readonly. Use the composable's methods to update the indicator.
