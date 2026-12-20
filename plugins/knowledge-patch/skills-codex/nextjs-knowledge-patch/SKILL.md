---
name: nextjs-knowledge-patch
description: "Next.js"
---

# Next.js Knowledge Patch

## Reference index

- [Migration and Runtime](references/migration-and-runtime.md)
- [Routing and Rendering](references/routing-and-rendering.md)
- [Caching and Prefetching](references/caching-and-prefetching.md)
- [Bundlers and Builds](references/bundlers-and-builds.md)
- [Images, CSS, and Assets](references/images-css-and-assets.md)
- [Tooling and Observability](references/tooling-and-observability.md)
- [Types and Configuration](references/types-and-configuration.md)

## Breaking changes and deprecations

### Migration from `next lint` to ESLint CLI
Version boundary: Deprecated in 15.5.0

`next lint` now emits a deprecation warning ahead of its removal in Next.js 16. The migration codemod rewrites `package.json` scripts to call ESLint directly, maps `--strict` to `--max-warnings 0`, and installs the required dependencies.

```bash
npx @next/codemod@latest next-lint-to-eslint-cli .
```

Source: <https://nextjs.org/blog/next-15-5>

### Browser minimums
Version boundary: Changed in 16.0.0

The minimum supported browser versions are Chrome 111, Edge 111, Firefox 111, and Safari 16.4.

Source: <https://nextjs.org/blog/next-16>

### Removed development indicator options
Version boundary: Removed in 16.0.0

The `devIndicators` config no longer accepts `appIsrStatus`, `buildActivity`, or `buildActivityPosition`.

Source: <https://nextjs.org/blog/next-16>

### Root parameter helper
Version boundary: Removed in 16.0.0

Next.js removed `unstable_rootParams()` and announced plans for a replacement in a later minor release.

Source: <https://nextjs.org/blog/next-16>

### Strict App Router matching
Version boundary: Changed in 16.4.0

Strict route matching is enabled by default. Interception routes require a canonical route, incompatible parallel route slots are reported, and app pages that match no route cause errors.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### App Router scroll option
Version boundary: Removed in 16.4.0

The `experimental.appNewScrollHandler` opt-in is removed from Next.js configuration.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### React 18 in the Pages Router
Version boundary: Deprecated in 16.4.0

React 18 support is deprecated for the Pages Router.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

## Common workflows

- Plan an upgrade with the [upgrade commands and codemods](references/migration-and-runtime.md#upgrade-commands-and-codemods) and [security upgrade targets](references/migration-and-runtime.md#security-upgrade-targets).
- Update route code using the references for [route matching and parameters](references/routing-and-rendering.md#route-matching-and-parameters) and [error boundaries and retries](references/routing-and-rendering.md#error-boundaries-and-retries).
- Work with [Cache Components and cached functions](references/caching-and-prefetching.md#cache-components-and-cached-functions) or [Instant Navigations and Partial Prefetching](references/caching-and-prefetching.md#instant-navigations-and-partial-prefetching).
- Configure [Turbopack filesystem caching](references/bundlers-and-builds.md#turbopack-filesystem-caching) or inspect a build with [bundle analysis](references/tooling-and-observability.md#bundle-analysis).
- Review [image optimization](references/images-css-and-assets.md#image-optimization), [logging and profiling](references/tooling-and-observability.md#logging-and-profiling), or [type checking](references/types-and-configuration.md#type-checking).
