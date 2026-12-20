# Types and Configuration

## Type checking

### Route export validation in Turbopack builds
Version boundary: Added in 15.5.0

During `next build`, Turbopack uses TypeScript to validate exports from pages, layouts, and route handlers, catching errors such as invalid values for `dynamic`.

Source: <https://nextjs.org/blog/next-15-5>

### TypeScript 7 build type checking
Version boundary: Added in 16.3

To use TypeScript 7 for type checking during `next build`, update the project's local dependency with `pnpm add -D typescript@^7`.

Source: <https://nextjs.org/blog/next-16-3>

### TypeScript 6 package alias in builds
Version boundary: Changed in 16.3.4

Aliasing `typescript` to `@typescript/typescript6` no longer causes a Next.js build error.

Source: <https://github.com/vercel/next.js/releases/tag/v16.3.4>

## Next.js configuration

### Canary preview flags
Version boundary: unversioned, documented as of 2025-07-14

On the `canary` channel, use these experimental settings in `next.config.ts` to try browser log forwarding, client-side router improvements, route inspection, and Turbopack persistent caching.

```ts
export default {
  experimental: {
    browserDebugInfoInTerminal: true, // Forward browser logs to the terminal.
    clientSegmentCache: true, // Enable client-side router improvements.
    devtoolSegmentExplorer: true, // Inspect route composition and segment overrides in DevTools.
    turbopackPersistentCaching: true, // Persist the cache for Turbopack development and builds.
  },
}
```

Source: <https://nextjs.org/blog/next-15-4>

### Native TypeScript loading for Next.js configuration
Version boundary: Added in 16.0.0

Enable Node.js native TypeScript loading for `next.config.ts` with `--experimental-next-config-strip-types` on `next dev`, `next build`, or `next start`.

```sh
next dev --experimental-next-config-strip-types
```

Source: <https://nextjs.org/blog/next-16>

### Automatic tainting of environment variables
Version boundary: unversioned, documented as of 2026-10-23

Enabling `experimental.taint` also taints `process.env`.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

## Scaffolding and linting

### Biome in `create-next-app`
Version boundary: Added in 15.5.0

Select Biome when scaffolding a project to get Next.js and React lint rules and a formatter. The generated `lint` and `format` scripts run `biome check` and `biome format --write`, respectively.

Source: <https://nextjs.org/blog/next-15-5>

### ESLint 10 support
Version boundary: Added in 16.4.0

`eslint-config-next` supports ESLint 10.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>
