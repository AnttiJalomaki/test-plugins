# Ecosystem modules

## Nuxt Scripts

### Consent and interaction triggers

*Source: `module-major-launches`.*

Override script loading with `trigger`. Element event triggers can wait for interactions such as a click or form submission, and `load()` starts loading manually.

```vue
<script setup lang="ts">
const consent = useScriptTriggerConsent()
useScript('/hello.js', { trigger: consent })
</script>

<template>
  <button type="button" @click="consent.accept()">Accept cookies</button>
</template>
```

### First-party script bundling

*Source: `module-major-launches`.*

Set `bundle: true` to ship a remote script with the app and serve it from the site's own `/_scripts/{hash}` URL.

```ts
useScript('https://cdn.jsdelivr.net/npm/js-confetti@latest/dist/js-confetti.browser.js', {
  bundle: true,
})
```

### Nuxt Scripts installation prompts

*Source: `3.12.0`.*

Calling a Nuxt Scripts stub composable prompts installation of the `@nuxt/scripts` module.

### Script facade placeholders

*Source: `module-major-launches`.*

Script facades provide accessible, unstyled placeholders that activate the third-party widget on interaction. Customize the YouTube player's placeholder with `#awaitingLoad`.

```vue
<template>
  <ScriptYouTubePlayer video-id="d_IFKP1Ofq0">
    <template #awaitingLoad>Play video</template>
  </ScriptYouTubePlayer>
</template>
```

### Script registry option validation

*Source: `module-major-launches`.*

Registry integrations accept environment-variable configuration and validate their options at runtime in development.

### Typed access to third-party script APIs

*Source: `module-major-launches`.*

Pass a `use()` callback to `useScript` to expose the script's browser API. The typed `proxy` is safe to call during SSR and queues early client calls until the script loads. Use `onLoaded` when you need direct access to the loaded API.

```js
// public/hello.js
window.helloWorld = { greeting: () => console.log('Hello, world!') }
```

```ts
// Inside <script setup lang="ts">
const { proxy } = useScript('/hello.js', {
  use: () => (window as Window & { helloWorld: { greeting(): void } }).helloWorld,
})
proxy.greeting()
```

## Nuxt Icon

### Dynamic icon sources

*Source: `module-major-launches`.*

Nuxt Icon checks the client bundle and SSR payload first. A missing icon goes through the app's icon endpoint, which checks the server bundle and then falls back to the public Iconify API.

### Server-rendered icon modes

*Source: `module-major-launches`.*

Choose CSS or SVG rendering per `<Icon>` instance. Both render on the server. CSS mode emits the icon in CSS, and SVG mode inlines it in the HTML.

## Nuxt Content v3

### Collection-specific navigation and search

*Source: `module-major-launches`.*

Use `queryCollectionNavigation('posts')` for generated navigation, `queryCollectionItemSurroundings('posts', '/blog/intro')` for siblings around a page, and `queryCollectionSearchSections('posts')` for searchable sections.

### Content queries in the browser

*Source: `module-major-launches`.*

The first browser content query downloads a generated dump and initializes SQLite in WebAssembly. Later queries in that browser session run against the local database.

### Content v3 databases and deployment

*Source: `module-major-launches`.*

Development, server hosting, and static generation still work without database setup. For serverless hosting, select a persistent adapter through the Content database configuration, such as Postgres on Vercel or D1 on NuxtHub.

### Integrated Content preview API

*Source: `module-major-launches`.*

Content v3 includes the preview API. Point `content.preview.api` at Studio or another compatible preview provider.

```ts
export default defineNuxtConfig({
  content: { preview: { api: 'https://api.nuxt.studio' } },
})
```

### Markdown slots

*Source: `module-major-launches`.*

Replace `ContentSlot` with `Slot` in Content v3. Use the unwrapping directive for components that need to unwrap Markdown content while working in both Vue and Markdown.

### Typed collection fields

*Source: `module-major-launches`.*

Use the `z` export from `@nuxt/content` to define a collection's custom fields. The schema drives the types returned by the query utilities.

```ts
// content.config.ts
import { defineCollection, z } from '@nuxt/content'

export const collections = {
  posts: defineCollection({
    type: 'page',
    source: 'blog/**/*.md',
    schema: z.object({ image: z.object({ src: z.string(), alt: z.string() }) }),
  }),
}
```

## Nuxt Image v2

### Custom image directories in layers

*Source: `nuxt-image`.*

A Nuxt layer can now use a custom image directory for its images.

### Custom provider exports

*Source: `nuxt-image`.*

Replace the named `getImage` export with a default export created by `defineProvider` from `@nuxt/image/runtime`. Define `getImage` inside the wrapper to get type inference for the provider's options and modifiers.

```ts
import { defineProvider } from '@nuxt/image/runtime'

export default defineProvider({
  getImage(src) {
    return { url: new URL(src, 'https://images.example.com').href }
  },
})
```

### Custom provider URL formatters

*Source: `nuxt-image`.*

Replace `joinWith` with the `formatter` function when using `createOperationsGenerator` to format provider URL parameters. [Migration guide](https://image.nuxt.com/get-started/migration#url-formatter-changes)

### GitHub avatars

*Source: `nuxt-image`.*

With `provider="github"`, pass the GitHub username as `src`. You can supply width alone or omit dimensions to use the provider's default size.

```vue
<NuxtImg provider="github" src="unjs" width="512" />
```

### Image URLs in Nitro endpoints

*Source: `nuxt-image`.*

Call `useImage()` directly in a Nitro handler to generate a URL with the configured provider.

```ts
// server/api/og-image.ts
export default defineEventHandler(() => {
  const img = useImage()
  return { url: img('/hero.jpg', { width: 1200, height: 630, fit: 'cover' }) }
})
```

### IPX deployment binaries

*Source: `nuxt-image`.*

Nuxt Image v2 uses IPX v3, which automatically selects the `sharp` binaries for the deployment architecture.

### Minimum Nuxt version

*Source: `nuxt-image`.*

Nuxt Image v2 requires Nuxt 3.1 or later. Upgrade Nuxt first if the app still runs 3.0.x.

### Native image element ref

*Source: `nuxt-image`.*

A template ref on `<NuxtImg>` exposes the rendered `<img>` through `imgEl`.

```vue
<script setup>
const image = useTemplateRef('image')
onMounted(() => console.log(image.value?.imgEl))
</script>

<template>
  <NuxtImg ref="image" src="/image.jpg" />
</template>
```

### Removed providers

*Source: `nuxt-image`.*

Switch configurations using `layer0` or `edgio` to another provider before upgrading. Both provider keys were removed in v2.

### Responsive image breakpoints

*Source: `nuxt-image`.*

The default breakpoints now match Tailwind CSS. Restore the `xs` (320 px) and `xxl` (2560 px) entries in your image configuration if your `sizes` values rely on them. [Migration guide](https://image.nuxt.com/get-started/migration#screen-size-changes)

### Shopify provider

*Source: `nuxt-image`.*

Use `shopify` and set `image.shopify.baseURL` to the store URL.

```ts
export default defineNuxtConfig({
  image: {
    provider: 'shopify',
    shopify: { baseURL: 'https://your-store.myshopify.com' },
  },
})
```

### Type-checked provider options

*Source: `nuxt-image`.*

Provider options in `nuxt.config.ts` are checked against the provider's types. For example, a `bunny` options object requires `baseURL`.

## Nuxt UI v3

### v3 component theme overrides

*Source: `nuxt-ui`.*

In `app.config.ts`, customize a component under `ui.<component>`. Use `slots` for element classes and `defaultVariants` for defaults applied when a caller omits the corresponding props.

```ts
export default defineAppConfig({
  ui: {
    button: {
      slots: { base: 'font-bold rounded-lg' },
      defaultVariants: { size: 'md', color: 'error' },
    },
  },
})
```

### v3 semantic colors

*Source: `nuxt-ui`.*

Components use the semantic color aliases `primary`, `secondary`, `success`, `info`, `warning`, `error`, and `neutral`. Use utilities such as `bg-muted`, `text-muted`, and `text-highlighted` to style surrounding markup with colors that adapt to light and dark modes.

### v3 Tailwind CSS dependency with pnpm

*Source: `nuxt-ui`.*

Install `tailwindcss` in the project root or set `shamefully-hoist=true` in `.npmrc` when installing Nuxt UI v3 with pnpm.

### v3 Vite integration for Vue

*Source: `nuxt-ui`.*

In a Vue project, add the plugin from `@nuxt/ui/vite` alongside the Vue plugin to enable Nuxt UI component auto-imports, theming, and TypeScript support.

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import ui from '@nuxt/ui/vite'

export default defineConfig({
  plugins: [vue(), ui()],
})
```

## Nuxt UI v4

### v4 AI SDK v5 chat

*Source: `nuxt-ui`.*

Nuxt UI v4 chat components support AI SDK v5's `Chat` class and message format. Read message content from `message.parts` when updating a chat integration.

### v4 documentation integrations

*Source: `nuxt-ui`.*

Connect an editor to the Nuxt UI MCP server to query component documentation and metadata. The docs also provide `llms.txt` files covering components and theming. [MCP setup](https://ui.nuxt.com/docs/getting-started/ai/mcp) · [llms.txt files](https://ui.nuxt.com/docs/getting-started/ai/llms-txt)

### v4 package unification

*Source: `nuxt-ui`.*

Use `@nuxt/ui` v4 for former Nuxt UI Pro components such as `UHeader`, `UPageHero`, and `UPricingPlans`. The same package includes prose components that integrate with Nuxt Content.

### v4 project templates

*Source: `nuxt-ui`.*

Use `npm create nuxt@latest -- -t ui` for the starter. For a specialized template, pass its repository under `github:nuxt-ui-templates/` as the template name.

```sh
npm create nuxt@latest -- -t github:nuxt-ui-templates/dashboard
```
