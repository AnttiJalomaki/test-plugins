# Migration and Packages

Source batches: `router-changelog`, `core-changelog`, `v1.8-1.13`.

## Package names and module formats

### Qwik Router package (v2)

Qwik City becomes Qwik Router. Change v1 `@builder.io/qwik-city` imports to `@qwik.dev/router` when migrating.

### ESM-only builds (v2 beta.14)

Qwik drops its CommonJS and UMD builds. Switch tooling that loads Qwik with `require()` to ESM imports.

## Library consumers and build constants

### Building v1 libraries for v2 consumers (v1.9–1.11)

Rebuild v1 libraries with v1.9 or later so the consumer’s build can apply the Qwik transform. v2 apps using those libraries can keep `@builder.io/qwik` at `^1.11.0` alongside `@qwik.dev/core` to resolve their v1 types.

### Direct build-constant imports (v1.12)

Import the build constants directly from `@builder.io/qwik`.

```ts
import { isBrowser, isDev, isServer } from '@builder.io/qwik';
```

## Insights integration

### Insights migration (v2)

Replace `qwik-labs` with the experimental Insights integration. Set `qwikVite({ experimental: ['insights'] })`, add `qwikInsights()` from `@qwik.dev/core/insights/vite` to the Vite plugins, and render `<Insights publicApiKey="…" postUrl="…" />` from `@qwik.dev/core/insights` in the root.
