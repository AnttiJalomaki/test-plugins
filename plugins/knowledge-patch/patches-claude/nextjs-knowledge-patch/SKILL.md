---
name: nextjs-knowledge-patch
description: Use when upgrading Next.js or checking version-specific changes to routing, caching, builds, images, runtime behavior, and tooling in the 15.3 through 16.4 release lines.
---

# Next.js knowledge patch

## References

- [Migration and Runtime](references/migration-and-runtime.md) — Security upgrades, codemods, server request and response behavior, CSP, and tainting.
- [Routing and Rendering](references/routing-and-rendering.md) — Route matching, root parameters, prerendering, scroll behavior, and error boundaries.
- [Caching and Prefetching](references/caching-and-prefetching.md) — Cache Components, revalidation, prefetching, and Instant Insights.
- [Bundlers and Builds](references/bundlers-and-builds.md) — Turbopack, build adapters, filesystem caching, module resolution, and static exports.
- [Images, CSS, and Assets](references/images-css-and-assets.md) — Image optimization, metadata images, icons, and CSS configuration.
- [Tooling and Observability](references/tooling-and-observability.md) — Linting, development diagnostics, bundle analysis, and agent tooling.
- [Types and Configuration](references/types-and-configuration.md) — Canary settings, TypeScript build validation, and Next.js configuration loading.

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

### React 18 in the Pages Router
Version boundary: Deprecated in 16.4.0

React 18 support is deprecated for the Pages Router.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### Routing and image migration references

- [Root parameters](references/routing-and-rendering.md#root-parameters)
- [Strict App Router matching](references/routing-and-rendering.md#strict-app-router-matching)
- [App Router scroll option](references/routing-and-rendering.md#app-router-scroll-option)
- [Image optimization configuration](references/images-css-and-assets.md#image-optimization-configuration)
- [Asynchronous metadata image arguments](references/images-css-and-assets.md#asynchronous-metadata-image-arguments)

## Common workflows

### Built-in upgrade command
Version boundary: Added in 16.1.0

Run `next upgrade` from a 16.1.0 or later installation to upgrade Next.js. The release announcement lists `npx @next/codemod@canary upgrade latest` as the automated upgrade command for earlier installations.

Source: <https://nextjs.org/blog/next-16-1>

### Agent-assisted upgrades
Version boundary: Added in 16.4.0

Run `next upgrade --ai` for agent-assisted security upgrades, upgrades to the latest release, or adoption of future defaults. The workflow can run without Git, and agent upgrade reminders are enabled by default.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>
