# Migration and Packaging

## Package imports, module formats, and library compatibility

### Qwik Router package (v2)

Qwik City becomes Qwik Router. Change v1 `@builder.io/qwik-city` imports to `@qwik.dev/router` when migrating.

### ESM-only builds (v2 beta.14)

Qwik drops its CommonJS and UMD builds. Switch tooling that loads Qwik with `require()` to ESM imports.

### Building v1 libraries for v2 consumers (v1.9–1.11)

Rebuild v1 libraries with v1.9 or later so the consumer’s build can apply the Qwik transform. v2 apps using those libraries can keep `@builder.io/qwik` at `^1.11.0` alongside `@qwik.dev/core` to resolve their v1 types.

### Vite peer dependency (v1.10)

Qwik, Qwik City, Qwik React, and Qwik Labs declare Vite as a peer dependency. Declare `vite` directly in the app so these packages share the app's Vite installation.

### Direct build-constant imports (v1.12)

Import the build constants directly from `@builder.io/qwik`.

```ts
import { isBrowser, isDev, isServer } from '@builder.io/qwik';
```

## CLI integrations and Insights

### CLI integrations in monorepos (v1.11)

Run `qwik add --projectDir=packages/my-package` to target that project directory. For compiled internationalization, v1.18 adds `qwik add compiled-i18`.

### Tailwind integrations (v1.12.1–1.13)

The Tailwind CSS integration adds v4 support in v1.12.1. The `qwik add` CLI offers a Tailwind CSS v3 integration in v1.13.

### Insights migration (v2)

Replace `qwik-labs` with the experimental Insights integration. Set `qwikVite({ experimental: ['insights'] })`, add `qwikInsights()` from `@qwik.dev/core/insights/vite` to the Vite plugins, and render `<Insights publicApiKey="…" postUrl="…" />` from `@qwik.dev/core/insights` in the root.
