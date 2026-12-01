# Types and Configuration

## TypeScript and browser compatibility

### Browser and TypeScript minimums

**16.0.0:** The minimum TypeScript version is 5.1.0. Supported browser versions start at Chrome 111, Edge 111, Firefox 111, and Safari 16.4.

### TypeScript 7 build checking

**16.3:** Upgrade the project's local `typescript` dependency to use TypeScript 7 for type checking during `next build`.

```sh
pnpm add -D typescript@^7
```

### TypeScript 6 package alias

**16.3.4:** Upgrade to 16.3.4 to fix the build error when the project's `typescript` dependency is aliased to `@typescript/typescript6`. [#97997](https://github.com/vercel/next.js/pull/97997)

### Native TypeScript configuration loading

**16.0.0:** Pass `--experimental-next-config-strip-types` to `next dev`, `next build`, or `next start` to load `next.config.ts` with Node.js native type stripping.

```sh
next build --experimental-next-config-strip-types
```

## Linting and project creation

### ESLint configuration and compatibility

**16.0.0:** `@next/eslint-plugin-next` defaults to ESLint Flat Config.

**2026-10-next-release-notes:** `eslint-config-next` supports ESLint 10.

### Biome in create-next-app

**15.5.0:** Select Biome when creating a project to generate Next.js and React lint rules. The scaffold runs `biome check` for linting and `biome format --write` for formatting.

## Canary configuration previews

### Canary preview flags

**15.4.0:** On the canary channel, use these experimental settings in `next.config.ts` to try the client segment cache, development diagnostics, and persistent Turbopack caching.

```ts
export default {
  experimental: {
    browserDebugInfoInTerminal: true, // Forward browser logs to the terminal
    clientSegmentCache: true, // Preview App Router navigation and prefetching changes
    devtoolSegmentExplorer: true, // Inspect route segments and try segment overrides
    turbopackPersistentCaching: true, // Persist the Turbopack dev and build cache
  },
}
```

## Script integrity and policy

### Subresource Integrity in Turbopack

**16.2-guide:** Turbopack builds now support `experimental.sri` to generate script hashes the browser can verify.

```ts
export default { experimental: { sri: { algorithm: 'sha256' } } }
```

### CSP nonces for generated scripts

**2026-09-next-release-notes:** Next.js 16.3.5 applies the Content Security Policy nonce to script tags emitted for `loading` and `template` files so those scripts can run under a nonce-based policy. [16.3.5 release notes](https://github.com/vercel/next.js/releases/tag/v16.3.5)

**2026-11-next-release-notes:** In 16.4.4, the Turbopack shared-runtime bootstrap script receives the Content Security Policy nonce when a partially prerendered page resumes rendering. [16.4.4 release notes](https://github.com/vercel/next.js/releases/tag/v16.4.4)
