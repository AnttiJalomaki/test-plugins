# Pinia 3 and 4

## Package requirements and Devtools

### TypeScript 4.5 minimum

*Source: `3.0.0`.*

Pinia 3.0 requires TypeScript 4.5 or later because its declarations use the built-in `Awaited` utility type.

### ESM package metadata and CommonJS builds

*Source: `3.0.0`.*

Pinia declares `"type": "module"` in `package.json` and continues to ship CommonJS builds in `dist`.

### ESM-only packaging and Devtools installation

*Source: `4.0.3`.*

Pinia 4 ships as ESM only. Install `@vue/devtools-api` v8 alongside it.

```sh
npm install pinia@4 @vue/devtools-api@8
```

### Vue Devtools with the IIFE build

*Source: `3.0.0`.*

Load Vue Devtools separately when you use it with the IIFE build. The bundle no longer includes it.

### TypeScript package exports

*Source: `4.0.3`.*

The `types` condition in package exports was restored in `pinia@4.0.1`, `@pinia/testing@2.0.1`, and `@pinia/nuxt@1.0.1`.

### Nuxt 5 compatibility

*Source: `4.0.3`.*

`@pinia/nuxt@1.0.2` declares compatibility with Nuxt 5.

### Writable getters in Vue Devtools

*Source: `4.0.3`.*

You can edit a store getter in Vue Devtools when it is a computed ref with a setter.

## Store access, subscriptions, and hot updates

### Public `piniaSymbol`

*Source: `4.0.3`.*

Pinia exports `piniaSymbol` as the Vue injection key for the Pinia instance. A component under an app that has installed Pinia can use it with `inject()`.

```vue
<script setup lang="ts">
import { inject } from 'vue'
import { piniaSymbol } from 'pinia'

const pinia = inject(piniaSymbol)
</script>
```

### Nullish properties in `storeToRefs()`

*Source: `4.0.3`.*

`storeToRefs()` skips store properties that are themselves `null` or `undefined`.

### Repeated store subscriptions

*Source: `4.0.3`.*

Passing the same callback to `$subscribe()` twice now avoids creating a duplicate watcher.

### Setup-store state during hot updates

*Source: `4.0.3`.*

Properties added to setup-store refs at runtime survive hot updates.

## Store hydration

### Hydration markers on non-plain objects

*Source: `4.0.3`.*

`shouldHydrate()` now honors `skipHydrate()` on non-plain objects such as collection instances. A marked object keeps its client-side state during hydration.

### Reactive collections during SSR hydration

*Source: `4.0.3`.*

Hydrating a reactive `Set` or `Map` replaces its contents with the server state. Entries present only in the client defaults are discarded.
