# Upgrading and compatibility

## Upgrade commands and support

### Upgrading with dependency deduplication

*Source: `3.16-announcement`.*

Run `npx nuxi@latest upgrade --dedupe` to refresh the lockfile and pick up Nuxt's updated transitive dependencies.

### Upgrading within Nuxt 3

*Source: `3.20.0`.*

Pass `--channel=v3` to stay on the Nuxt 3 release line. If your installed CLI lacks `--channel`, run the same upgrade through `npx nuxi@latest`.

```sh
npx nuxt upgrade --dedupe --channel=v3
```

### Nuxt 4 migration recipe

*Source: `4.0.0`.*

Run the optional codemod to automate common Nuxt 3-to-4 migration steps. Review the resulting changes for steps that still need manual work.

```sh
npx codemod@latest nuxt/4/migration-recipe
```

### Nuxt 4 migration codemod version

*Source: `3.20.0`.*

The Nuxt 3.20 migration instructions pin the Nuxt 4 migration recipe to `codemod@0.18.7`.

### Cache purge after the security upgrade

*Source: `4.5`.*

Run `npx nuxt upgrade --dedupe` to pick up the security fixes shipped in 4.5.1. If routes use `cache`, `swr`, or `isr`, purge their CDN or edge caches after upgrading because earlier `_payload.json` responses may still be cached.

### DevTools dependency in the security upgrade

*Source: `release-catalogs`.*

The security release accompanying Nuxt 4.5.1 and 3.21.10 includes a separate fix in `@nuxt/devtools` 3.3.1. Refresh the lockfile and check the resolved DevTools version when upgrading. [Release notes](https://github.com/nuxt/nuxt/releases/tag/v4.5.1)

### Nuxt 4.6 security upgrade

*Source: `2026-10-nuxt-release-notes`.*

Upgrade to 4.6.3 for Vite dev-server and Nitro request-path security fixes. This release also applies `redirect` route rules to page islands. [Nuxt 4.6.3 release notes](https://github.com/nuxt/nuxt/releases/tag/v4.6.3)

### h3 security update

*Source: `nitro-2.13.2`.*

Nitro 2.13.2 upgrades h3 to `1.15.9`, which includes security fixes.

### Nuxt 3 maintenance window

*Source: `3.21.0`.*

The 3.21 release extends security updates and critical bug fixes for Nuxt 3 through July 31, 2026.

### Nuxt 4 release tag

*Source: `2026-10-nuxt-release-notes`.*

The 4.6.1 release workflow publishes Nuxt 4.x to npm's `latest` dist-tag.

## Compatibility settings and removed APIs

### Removed experimental options

*Source: `3.12.0`.*

Remove `experimental.treeshakeClientOnly`, `experimental.configSchema`, `experimental.polyfillVueUseHead`, and `experimental.respectNoSSRHeader` from your config. Use an application plugin for VueUse head compatibility and server middleware for the no-SSR header if you relied on those options.

### Web API names for Nuxt errors

*Source: `3.21.0`.*

In app code, use `createError({ status: 404, statusText: 'Not Found' })`. The older `statusCode` and `statusMessage` names are deprecated, and Nuxt 3.21.1 adds `status` and `statusText` getters to `NuxtError`.

### `mergeModels` auto-import removal

*Source: `4.2.0`.*

Nuxt removed `mergeModels` from its auto-imports. Code that calls this Vue helper directly must import it from `vue`.

### Nuxt Kit compatibility with Nuxt 2

*Source: `4.0-announcement`.*

Nuxt 4 removes Nuxt 2 compatibility from `@nuxt/kit`, affecting modules that relied on Kit to support Nuxt 2.

### Reserved runtime configuration namespace

*Source: `3.17.0`.*

Nuxt now warns when custom runtime configuration uses the reserved `runtimeConfig.app` namespace. Put custom keys in a separate namespace.

### Automatic detection of the Nuxt 3 layout

*Source: `4.0-announcement`.*

Nuxt 4 detects an existing Nuxt 3 layout automatically, so you can keep your app files at the project root when upgrading to the release that defaults to `app/`.

### Nuxt 4 compatibility and async-data reactivity

*Source: `3.12.0`.*

Set `future.compatibilityVersion` to `4` to try the upcoming Nuxt 4 defaults on Nuxt 3. One change under this flag is shallow reactivity for async-data payloads.

```ts
export default defineNuxtConfig({
  future: { compatibilityVersion: 4 },
})
```

### Nuxt 5 compatibility preview

*Source: `4.2-announcement`.*

For testing, set `future.compatibilityVersion` to `5` to enable the Vite Environment API and opt into future Nuxt 5 breaking changes, including Nitro v3 once its integration ships.

```ts
export default defineNuxtConfig({
  future: { compatibilityVersion: 5 },
})
```

### Vue Options API under Nuxt 5 compatibility

*Source: `release-catalogs`.*

Nuxt 4.5.1 adds `vue.optionsApi` and defaults it to `false` at compatibility version 5 and later. Explicitly enable it if your app or a dependency uses the Options API.

```ts
export default defineNuxtConfig({
  future: { compatibilityVersion: 5 },
  vue: { optionsApi: true },
})
```

## Dependency migration boundaries

### ESM-only dependency upgrades

*Source: `3.16-announcement`.*

The upgraded versions of `db0` (0.3), `ohash` (2), `untyped` (2), `c12` (3), `pathe` (2), and `cookie-es` (2) ship as ESM. Use ESM imports in code that loads these versions directly.

### Nitro and h3 upgrade boundary

*Source: `4.0-platform-guide`.*

Nuxt 4 initially keeps the existing Nitro and h3 major versions. The roadmap targets Nitro 3 and h3 2 for the Nuxt 5 upgrade.

### Unhead on Nuxt 4.4.8

*Source: `release-catalogs`.*

Nuxt 4.4.8 reverted its Unhead dependency to v2. Match any direct `@unhead/vue` dependency to that major when using 4.4.8.

### Vue Router 5

*Source: `4.4-announcement`.*

Nuxt now uses `vue-router` v5. You can remove a direct dependency on `unplugin-vue-router` when upgrading. Typed routes remain experimental.
