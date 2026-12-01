# Modules and layers

## Layer discovery, precedence, aliases, and directories

### File placement in the `app/` layout

*Source: `4.0.0`.*

Place `app.config.ts` and `error.vue` alongside `app.vue` in `app/`. Keep `nuxt.config.ts`, `content/`, and `public/` at the project root.

### Shared code across the app and server

*Source: `3.14.0`.*

Put runtime-independent utilities and types in `shared/` alongside `server/`, outside `app/` when using Nuxt 4 compatibility. Code in `shared/` must avoid Vue and Nitro imports. Both runtimes can import via `#shared`, and `future.compatibilityVersion: 4` also enables shared auto-imports.

```ts
// Import shared/format.ts from app or server code.
import { format } from '#shared/format'
```

### Automatic local layer registration

*Source: `3.12.0`.*

Nuxt discovers local layers in the project's `layers/` directory, so those layers can be omitted from `extends`.

### Duplicate layer registration

*Source: `release-catalogs`.*

Nuxt 4.5.1 loads a layer once when it is both auto-scanned from `layers/` and listed explicitly in `extends`.

### Layer override order

*Source: `4.0-platform-guide`.*

Project files take precedence over auto-scanned `~~/layers` directories, which take precedence over layers in `extends`. Among auto-scanned layers, later alphabetical names win (`2.theme` overrides `1.base`). In `extends`, the first entry has the highest priority.

### Named layer aliases

*Source: `3.16.0`.*

Nuxt gives auto-discovered local layers aliases such as `#layers/test` for `~~/layers/test`. For other layers, set `$meta.name` in the layer's `nuxt.config.ts` to make its files importable through `#layers/<name>`.

```ts
export default defineNuxtConfig({
  $meta: { name: 'example-layer' },
})
```

### Alias overrides for extended layers

*Source: `4.0-platform-guide`.*

Set `meta.name` in the layer's `extends` tuple to choose the `#layers/<name>` alias for its source directory.

```ts
export default defineNuxtConfig({
  extends: [
    ['github:my-org/theme', { meta: { name: 'store-theme' } }],
  ],
})
```

### Authentication for private GitHub layers

*Source: `4.0-platform-guide`.*

Pass a token in the layer's `auth` option in `nuxt.config.ts`. A GitHub layer without an explicit branch or tag uses `main`.

```ts
export default defineNuxtConfig({
  extends: [
    ['github:my-org/private-layer', { auth: process.env.GITHUB_TOKEN }],
  ],
})
```

### Resolved layer directories

*Source: `3.19.0`.*

Call `getLayerDirectories()` from `@nuxt/kit` in module setup to get the resolved directory paths for the project and its layers.

*Source: `4.1-announcement`.*

Read `appPages` on a directory record from `getLayerDirectories()` to get the layer's resolved pages directory.

*Source: `4.1.0`.*

On a directory record from `getLayerDirectories()`, read `app`, `server`, and `public` for the layer's resolved app, server, and public directories, which default to `app/`, `server/`, and `public/` respectively.

### Disabling a module inherited from a layer

*Source: `3.21.0`.*

Set the module's configuration key to `false` in the extending project's config.

```ts
export default defineNuxtConfig({
  extends: ['../shared-layer'],
  image: false,
})
```

## Module lifecycle, dependencies, and compatibility

### Module dependencies

*Source: `3.19.0`.*

Use `moduleDependencies` on a module definition to declare dependencies that Nuxt should load before your module. Each entry can specify a compatible version range.

```ts
import { defineNuxtModule } from '@nuxt/kit'

export default defineNuxtModule({
  moduleDependencies: {
    '@nuxtjs/i18n': { version: '>=9.0.0' },
  },
})
```

*Source: `4.1-announcement`.*

Nuxt adds `moduleDependencies` entries to its module install list by default, and `optional: true` limits the entry to projects that already use the dependency. From highest to lowest, option precedence is `overrides`, project configuration, `defaults`, then the dependency's own defaults.

```ts
import { defineNuxtModule } from '@nuxt/kit'

export default defineNuxtModule({
  moduleDependencies: {
    'some-module': {
      optional: true,
      defaults: { /* fallback options */ },
      overrides: { /* forced options */ },
    },
  },
})
```

*Source: `4.1.0`.*

For dependencies between Nuxt modules, replace calls to the deprecated `installModule()` with a `moduleDependencies` declaration.

*Source: `3.20.0`.*

In 3.20.2, a `moduleDependencies` key can match the `meta.name` of a registered module. For a module with `meta.name` set to `catalog`, use `moduleDependencies: { catalog: {} }`. Kit’s `installModule()` also processes the loaded module’s declared dependencies.

*Source: `3.21.0`.*

A module can compute its dependency map asynchronously with `moduleDependencies`.

```ts
import { defineNuxtModule } from '@nuxt/kit'

export default defineNuxtModule({
  async moduleDependencies() {
    return { '@nuxtjs/i18n': { version: '>=9.0.0' } }
  },
})
```

*Source: `2026-10-nuxt-release-notes`.*

In 4.6.2, Nuxt Kit resolves module dependencies relative to the module that declares them.

### Module installation and upgrade hooks

*Source: `3.19.0`.*

Add `onInstall` and `onUpgrade` to a named, versioned module definition to run code on first installation or when Nuxt detects a version upgrade.

```ts
import { defineNuxtModule } from '@nuxt/kit'

export default defineNuxtModule({
  meta: { name: 'catalog', version: '1.0.0' },
  onInstall() {
    console.info('Catalog installed')
  },
  onUpgrade() {
    console.info('Catalog upgraded')
  },
})
```

*Source: `4.1-announcement`.*

The hook signatures are `onInstall(nuxt)` and `onUpgrade(inlineOptions, nuxt, previousVersion)`. Commit `.nuxtrc`, where Nuxt records module versions for upgrade detection.

### Module compatibility enforcement

*Source: `3.17-announcement`.*

Set `experimental.enforceModuleCompatibility` to make loading an incompatible module throw. Nuxt 4 enables this by default.

```ts
export default defineNuxtConfig({
  experimental: { enforceModuleCompatibility: true },
})
```

### Module builder compatibility

*Source: `3.12.0`.*

Module authors can declare which builders their module supports, such as Vite or webpack, in the module's compatibility metadata.

### Prereleases in Kit compatibility checks

*Source: `3.21.0`.*

Nuxt Kit 3.21.1 includes prerelease versions when evaluating whether a version satisfies a semver range.

### Typed module installation

*Source: `3.12.0`.*

`installModule` supports type-checking the options passed to a typed Nuxt module.

### Inferred types for merged module options

*Source: `3.13.0`.*

Use `defineNuxtModule().with()` to improve type inference for module options after defaults and user settings are merged.

## Kit registration of imports, components, and types

### Aliases in auto-import directories

*Source: `3.19.0`.*

In 3.19.3, Nuxt resolves aliases in `imports.dirs`, so `imports: { dirs: ['~/stores'] }` can scan a directory through the source alias.

### Component declaration paths

*Source: `4.2-announcement`.*

Set `declarationPath` when registering a component to supply a custom TypeScript declaration file.

```ts
import { addComponent, createResolver } from '@nuxt/kit'

const resolver = createResolver(import.meta.url)
addComponent({
  name: 'CatalogCard',
  filePath: resolver.resolve('./runtime/CatalogCard.vue'),
  declarationPath: resolver.resolve('./runtime/CatalogCard.vue.d.ts'),
})
```

### Components from named exports

*Source: `3.17-announcement`.*

Use Nuxt Kit’s `addComponentExports` to register all the components a file exports by name.

### Core auto-import overrides

*Source: `3.17.0`.*

Nuxt now warns when a core auto-import preset is overridden.

### Deprecated auto-import preset type

*Source: `3.20.0`.*

Nuxt 3.20.1 deprecates `ImportPresetWithDeprecation` for auto-import presets.

### Module additions to TypeScript hoisting

*Source: `3.18.0`.*

Modules can now add entries to `typescript.hoist` for dependencies that need to be visible in Nuxt's generated TypeScript configuration.

### Module schema augmentations

*Source: `4.4.0`.*

From 4.4.3, module declarations that augment `@nuxt/schema` also apply to types imported from `nuxt/schema`.

### Nitro type augmentation from modules

*Source: `3.16-announcement`.*

Pass `{ nitro: true }` as the second argument to `addTypeTemplate` to include a generated declaration in Nitro's types.

```ts
import { addTypeTemplate, defineNuxtModule } from '@nuxt/kit'

export default defineNuxtModule({
  setup() {
    addTypeTemplate({
      filename: 'types/my-module.d.ts',
      getContents: () => `
        import 'nitropack'
        declare module 'nitropack' {
          interface NitroRouteConfig {
            myCustomOption?: boolean
          }
        }
      `,
    }, { nitro: true })
  },
})
```

### Separate auto-import type sources

*Source: `3.19.0`.*

In 3.19.3, set `typeFrom` on a Kit auto-import descriptor to use a separate module for the generated TypeScript declarations. The runtime import still uses `from`.

*Source: `4.3.0`.*

The generated `imports.d.ts` now honors `typeFrom` for its named exports. Code that imports a name explicitly from `#imports` gets its type from the configured type source.

### Single server auto-import registration

*Source: `3.18.0`.*

Pass a single import descriptor to Nuxt Kit's `addServerImports` to register one server utility.

```ts
import { addServerImports, defineNuxtModule } from '@nuxt/kit'

export default defineNuxtModule({
  setup() {
    addServerImports({ from: 'my-package', name: 'myUtility' })
  },
})
```

### Virtual files for Nitro routes

*Source: `3.14.0`.*

Nuxt modules can use `addServerTemplate` to register a virtual file that Nitro runtime routes can import.

## Kit configuration, resolution, and build integration

### Async build plugin factories

*Source: `3.21.0`.*

Nuxt Kit's `addVitePlugin` and `addWebpackPlugin` accept factories that return promises, so a module can import the plugin when its builder needs it.

```ts
import { addVitePlugin, defineNuxtModule } from '@nuxt/kit'

export default defineNuxtModule({
  setup() {
    addVitePlugin(() => import('vite-plugin-inspect').then(({ default: Inspect }) => Inspect()))
  },
})
```

### Concurrent config loading

*Source: `4.2.0`.*

Nuxt Kit’s `loadNuxtConfig()` now supports concurrent calls with safe cleanup.

### Environment loading before schema resolution

*Source: `3.21.0`.*

From 3.21.5, Nuxt Kit loads `.env` before resolving the Nuxt schema, so schema resolution can see those values.

### Kit file and directory resolution

*Source: `3.19.0`.*

Pass an `ignore` glob list as the third argument to filter Kit file matches, for example `await resolveFiles(dir, '**/*.ts', { ignore: ['**/*.test.ts'] })`. Kit's `resolvePath` now also resolves directories.

*Source: `release-catalogs`.*

From 4.4.8 and 3.21.8, `findPath` honors its `type` option when choosing a matching file or directory.

### Module resolution extensions

*Source: `4.2-announcement`.*

Pass an array of file extensions to Nuxt Kit’s `resolveModule`, for example `resolveModule('some-module', { extensions: ['.mjs', '.js'] })`.

### Resolved runtime config in module setup

*Source: `3.12.0`.*

Use `useRuntimeConfig` and `updateRuntimeConfig` from Nuxt Kit to read and update resolved runtime configuration while a module is being set up.

```ts
import { defineNuxtModule, updateRuntimeConfig } from '@nuxt/kit'

export default defineNuxtModule({
  setup() {
    updateRuntimeConfig({ public: { apiBase: '/api' } })
  },
})
```

### TypeScript module resolution

*Source: `4.5`.*

Nuxt Kit honors TypeScript's `allowImportingTsExtensions` option, and 4.5.1 adds `.mts` to the resolver's default extensions.

### Vite environment plugin registration

*Source: `4.5.2`.*

Nuxt Kit’s Vite environment wrapper respects nested plugins’ `apply`, `applyToEnvironment`, and `enforce` settings. Passing `{ prepend: true }` to `addVitePlugin` also prepends the wrapper to the plugin list.
