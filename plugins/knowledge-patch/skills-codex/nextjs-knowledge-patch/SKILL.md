---
name: nextjs-knowledge-patch
description: "Next.js"
---

# Next.js Knowledge Patch

## Reference index

- [Bundlers and Builds](references/bundlers-and-builds.md)
- [Caching and Prefetching](references/caching-and-prefetching.md)
- [Images, CSS, and Assets](references/images-css-and-assets.md)
- [Migration and Runtime](references/migration-and-runtime.md)
- [Routing and Rendering](references/routing-and-rendering.md)
- [Tooling and Observability](references/tooling-and-observability.md)
- [Types and Configuration](references/types-and-configuration.md)

## Breaking changes and deprecations

- [Migration from `next lint` to ESLint CLI](references/migration-and-runtime.md#migration-from-next-lint-to-eslint-cli)
- [Removed development indicator options](references/tooling-and-observability.md#removed-development-indicator-options)
- [Root parameter helper](references/routing-and-rendering.md#root-parameter-helper) and [root parameter accessors](references/routing-and-rendering.md#root-parameter-accessors)
- [Asynchronous metadata image arguments](references/images-css-and-assets.md#asynchronous-metadata-image-arguments) and [local image query warnings](references/images-css-and-assets.md#local-image-query-warnings)
- [Strict App Router matching](references/routing-and-rendering.md#strict-app-router-matching) and [App Router scroll option](references/routing-and-rendering.md#app-router-scroll-option)
- [React 18 in the Pages Router](references/migration-and-runtime.md#react-18-in-the-pages-router)
- [Webpack deprecation and removal plan](references/bundlers-and-builds.md#webpack-deprecation-and-removal-plan)

## Common workflows

- Upgrade an app. [Upgrades and codemods](references/migration-and-runtime.md#upgrades-and-codemods) · [Security updates](references/migration-and-runtime.md#security-updates)
- Configure caching and revalidation. [Cache Components and cached functions](references/caching-and-prefetching.md#cache-components-and-cached-functions) · [Revalidation and fetch caching](references/caching-and-prefetching.md#revalidation-and-fetch-caching)
- Configure prefetching and test navigation. [Prefetching and cached navigations](references/caching-and-prefetching.md#prefetching-and-cached-navigations) · [16.3 Preview navigation and prefetching](references/caching-and-prefetching.md#163-preview-navigation-and-prefetching)
- Configure prerendering and error recovery. [Prerendering and navigation](references/routing-and-rendering.md#prerendering-and-navigation) · [Error boundaries and retry](references/routing-and-rendering.md#error-boundaries-and-retry)
- Configure builds and diagnose build output. [Turbopack filesystem caching and development updates](references/bundlers-and-builds.md#turbopack-filesystem-caching-and-development-updates) · [Build analysis and Web Vitals](references/tooling-and-observability.md#build-analysis-and-web-vitals)
- Inspect a running app. [Development server and logs](references/tooling-and-observability.md#development-server-and-logs) · [Debugging and testing](references/tooling-and-observability.md#debugging-and-testing) · [Agent tools and documentation](references/tooling-and-observability.md#agent-tools-and-documentation)
