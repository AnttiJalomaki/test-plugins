# Types and Configuration

## TypeScript configuration and validation

### Route export validation in Turbopack builds
Version boundary: Added in 15.5.0

During `next build`, Turbopack uses TypeScript to validate exports from pages, layouts, and route handlers, catching errors such as invalid values for `dynamic`.

Source: <https://nextjs.org/blog/next-15-5>

### Native TypeScript loading for Next.js configuration
Version boundary: Added in 16.0.0

Enable Node.js native TypeScript loading for `next.config.ts` with `--experimental-next-config-strip-types` on `next dev`, `next build`, or `next start`.

```sh
next dev --experimental-next-config-strip-types
```

Source: <https://nextjs.org/blog/next-16>

### TypeScript 7 build type checking
Version boundary: Added in 16.3

To use TypeScript 7 for type checking during `next build`, update the project's local dependency with `pnpm add -D typescript@^7`.

Source: <https://nextjs.org/blog/next-16-3>

### TypeScript 6 package alias in builds
Version boundary: Changed in 16.3.4

Aliasing `typescript` to `@typescript/typescript6` no longer causes a Next.js build error.

Source: <https://github.com/vercel/next.js/releases/tag/v16.3.4>

### TypeScript 7 in new projects
Version boundary: Changed in 16.6.0-canary.23

`create-next-app` scaffolds TypeScript projects with TypeScript 7 unless ESLint is enabled.

Source: <https://github.com/vercel/next.js/releases>

## Linting and formatting

### Biome in `create-next-app`
Version boundary: Added in 15.5.0

Select Biome when scaffolding a project to get Next.js and React lint rules and a formatter. The generated `lint` and `format` scripts run `biome check` and `biome format --write`, respectively.

Source: <https://nextjs.org/blog/next-15-5>

### ESLint 10 support
Version boundary: Added in 16.4.0

`eslint-config-next` supports ESLint 10.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

## Environment variables

### Automatic tainting of environment variables
Version boundary: unversioned, documented as of 2026-10-23

Enabling `experimental.taint` also taints `process.env`.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### System environment inlining warnings
Version boundary: Changed in 16.6.0-canary.21

`experimental.reportSystemEnvInlining` defaults to `'warn'`.

Source: <https://github.com/vercel/next.js/releases>
