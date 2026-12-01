# Vue Router 5

## Package migration and integration

### Built-in file-based routing

*Source: `5.0.0`.*

Vue Router 5 incorporates `unplugin-vue-router`. When upgrading a file-based routing project, remove the standalone dependency and switch the Vite plugin import to `vue-router/vite`.

```ts
import Vue from '@vitejs/plugin-vue'
import { defineConfig } from 'vite'
import VueRouter from 'vue-router/vite'

export default defineConfig({
  plugins: [VueRouter(), Vue()],
})
```

For Webpack, Rollup, or esbuild, use the corresponding adapter on the default export of `vue-router/unplugin`, such as `VueRouter.webpack()`. Custom integrations import utilities such as `createRoutesContext` and `resolveOptions` from that same entry point.

### Generated route declarations

*Source: `5.0.0`.*

Remove the `unplugin-vue-router/client` reference from `tsconfig.json` or `env.d.ts` and keep the generated declaration file in the TypeScript project. Set `VueRouter({ dts: 'src/routes.d.ts' })` if you want to place it under an existing `src` include.

### ESM-only experimental entry point

*Source: `5.1.0`.*

`vue-router/experimental` is now ESM-only. Load it with an ES module import.

### Optional Vite peer dependency

*Source: `5.1.0`.*

Vue Router declares `vite` as an optional peer dependency, so projects built with another bundler can omit it.

### Devtools API in the IIFE build

*Source: `5.0.0`.*

The Vue Router IIFE bundle now omits `@vue/devtools-api` after the dependency moved to v8, which lacks its own IIFE build.

### Pinia 4 compatibility

*Source: `5.2.0`.*

Vue Router 5.2.0 supports projects using Pinia 4.

## Route declarations, types, and parameter parsing

### File-local route types in Volar

*Source: `5.0.0`.*

With the bundled Volar plugins, `useRoute()` and template `$route` can infer the route from the page file. For example, in `src/pages/users/[id].vue`, `useRoute().params.id` is typed as a string without passing a route name.

```json
{
  "compilerOptions": {
    "rootDir": "."
  },
  "vueCompilerOptions": {
    "plugins": [
      "vue-router/volar/sfc-typed-router",
      "vue-router/volar/sfc-route-blocks"
    ]
  }
}
```

### Route definitions have a JSON Schema

*Source: `5.0.0`.*

Vue Router provides a JSON Schema for validating route definitions with schema-aware tooling.

### Typed path parameters and defaults in `definePage()`

*Source: `5.1.0`.*

TypeScript checks `params.path` in `definePage()` and requires parameter defaults to match their declared types.

### Parameter parser errors and types

*Source: `5.0.0`.*

A route that references a missing parameter parser now raises a runtime error. Generated route declarations include types for parameter parsers, including when the declaration file is outside the project root.

### Raw parameter parsers and string shorthand

*Source: `5.1.0`.*

Experimental routes support raw parameter parsers, including forced array typing. A string is also accepted as shorthand for a parameter parser.

### Router type overrides

*Source: `5.1.0`.*

The global `Router` type can be overridden. The experimental types configuration also controls the return type of `useRouter()`.

### Optional experimental query parameters

*Source: `5.0.0`.*

With experimental routing, query parameters are optional by default. Code that reads them must handle omitted values.

### Invalid and undefined query parameter values

*Source: `5.1.0`.*

Invalid values for formatted query parameters trigger a runtime warning and are dropped while the route still matches. Query parameters also accept explicit `undefined` values.

### Repeatable parameters in subsegments

*Source: `5.1.0`.*

Experimental routes can use a repeatable parameter alongside other parts of the same path segment.

### Hexadecimal route character codes

*Source: `5.2.0`.*

The file-based routing plugin rejects `[x+hh]` character codes with invalid hexadecimal digits. For example, `[x+2B]` is valid and `[x+2G]` is rejected.

## Navigation and scrolling

### Navigation guards on KeepAlive reactivation

*Source: `5.0.0`.*

Navigation guards run when a cached component is reactivated for a different route.

### Stale asynchronous scroll results

*Source: `5.2.0`.*

If another route becomes current before an asynchronous `scrollBehavior` resolves, Vue Router ignores the earlier result. This prevents a slow scroll handler from changing the scroll position for the newer route.

## Experimental data loaders

### Data-loader plugin setup

*Source: `5.0-migration`.*

Import `DataLoaderPlugin` from `vue-router/experimental` and pass it the router in `{ router }`. Install it before `app.use(router)` so it can handle the initial navigation.

```ts
import { createApp } from 'vue'
import { createRouter, createWebHistory } from 'vue-router'
import { routes } from 'vue-router/auto-routes'
import { DataLoaderPlugin } from 'vue-router/experimental'
import App from './App.vue'

const router = createRouter({ history: createWebHistory(), routes })
const app = createApp(App)
app.use(DataLoaderPlugin, { router })
app.use(router)
app.mount('#app')
```

### Page exports and basic loader behavior

*Source: `5.0-migration`.*

Export the loader from the page's ordinary `<script>`, re-exporting it there if it lives in a separate module. The router awaits the basic loader when navigating to the page, including between different parameter values on the same page, and components calling the composable share its state and can refetch with `reload()` without navigating.

```vue
<!-- src/pages/users/[id].vue -->
<script lang="ts">
import { defineBasicLoader } from 'vue-router/experimental'
import { getUserById } from '../../api'

export const useUserData = defineBasicLoader('/users/[id]', (to) =>
  getUserById(to.params.id),
)
</script>

<script setup lang="ts">
const { data: user, isLoading, error, reload } = useUserData()
</script>

<template>
  <p v-if="isLoading">Loading…</p>
  <button v-else-if="error" @click="reload()">Retry</button>
  <p v-else>{{ user }}</p>
</template>
```

### Pinia Colada loader import

*Source: `5.0.0`.*

The experimental Pinia Colada loader has its own entry point.

```ts
import { defineColadaLoader } from 'vue-router/experimental/pinia-colada'
```
