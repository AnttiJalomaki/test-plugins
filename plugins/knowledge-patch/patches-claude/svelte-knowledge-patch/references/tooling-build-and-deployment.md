# Tooling, build, and deployment

## Migrate SvelteKit configuration and imports

### Upgrade requirements and migration

> **Prerelease (`3`):** This guidance may change before stable release.

SvelteKit 3 requires Svelte 5 and Vite 8. The migrator applies supported changes and generates a TODO list for the rest. To start a new app on the release candidate, run `npx sv@next create my-new-app`.

```sh
npx sv@next migrate sveltekit-3 --tasks all --confirm
```

_Source batch: `3`._

### Configuration in Vite

> **Prerelease (`3`):** This guidance may change before stable release.

Move SvelteKit configuration from `svelte.config.js` into `vite.config.ts`.

_Source batch: `3`._

### Shared-code imports with `#lib`

> **Prerelease (`3`):** This guidance may change before stable release.

Replace `$lib` imports with Node subpath imports under `#lib`. Spell out the filename and extension, including `index.ts` for a directory entry point.

```ts
import { formatDate } from '#lib/dates.ts';
import { Button } from '#lib/components/index.ts';
```

_Source batch: `3`._

### Generated TypeScript base config

> **Prerelease (`3`):** This guidance may change before stable release.

Set `extends` to `$app/tsconfig` in the app’s `tsconfig.json`. The generated base supplies more recommended compiler options, and the app config should specify `include` and `exclude` explicitly, with the service worker excluded.

```json
{
  "extends": "$app/tsconfig",
  "include": ["src/**/*", "vite.config.ts"],
  "exclude": ["src/service-worker"]
}
```

_Source batch: `3`._

### Vite development environments

> **Prerelease (`3`):** This guidance may change before stable release.

SvelteKit 3 uses Vite’s Environment API. Integrations that rely on `FetchableDevEnvironment` need a different development environment to work with SvelteKit 3.

_Source batch: `3`._

## Environment variables and service workers

### Importing `defineEnvVars`

SvelteKit 2.70.0 moves `defineEnvVars` to `@sveltejs/kit/env`. Update the import in your environment variable configuration. [Release change](https://github.com/sveltejs/kit/pull/16378)

```js
import { defineEnvVars } from '@sveltejs/kit/env';
```

_Source batch: `svelte-5.56.5-5.56.9-kit-2.70.0-2.70.3`._

### Explicit environment variables

> **Prerelease (`3`):** This guidance may change before stable release.

Remove the experimental opt-in for explicit environment variables. Declare variables in `src/env.ts`, choosing which are public and which resolve at build time or application startup. Standard Schema validators can validate the declared values.

_Source batch: `3`._

### Build-time environment validation

In 2.65.2, `building` resolves correctly during the build. Use it to defer validation of explicit environment variables that are supplied only at runtime. [Release change](https://github.com/sveltejs/kit/pull/16058)

_Source batch: `sveltekit-2.65.0`._

### Dynamic public variables in prerendered pages and service workers

SvelteKit 2.65.2 lets prerendered pages and service workers read explicitly declared dynamic public environment variables. [Release change](https://github.com/sveltejs/kit/pull/16024)

_Source batch: `sveltekit-2.65.0`._

### Service-worker base in development

`base` from `$service-worker` is available in development, so service-worker URLs can use the configured base path in both development and production. [Release change](https://github.com/sveltejs/kit/pull/15882)

_Source batch: `sveltekit-2.66.0`._

### Service-worker imports and types

> **Prerelease (`3`):** This guidance may change before stable release.

Replace `$service-worker` imports with the corresponding exports from `$app/env`, `$app/paths`, and `$app/manifest`. For typed worker events, import `self` from `$app/service-worker` and put a `tsconfig.json` alongside the worker with this base config.

```json
{
  "extends": "$app/tsconfig/service-worker"
}
```

_Source batch: `3`._

## Build output and prerendering

### Builds with client-side rendering disabled

SvelteKit skips the client build when every route has `csr` disabled. Build and deployment steps for these apps can expect server output without a client bundle. [Release change](https://github.com/sveltejs/kit/pull/15936)

_Source batch: `sveltekit-2.65.0`._

### Inline bundle output

With `bundleStrategy: 'inline'`, SvelteKit 2.65.1 stops emitting the unused standalone bundle and stylesheet files. Deployment steps that consume the build output should account for those files being absent. [Release change](https://github.com/sveltejs/kit/pull/16025)

_Source batch: `sveltekit-2.65.0`._

### Builds with a custom `NODE_ENV`

As of 2.65.1, builds with a non-standard `NODE_ENV` exclude the Vite development client. [Release change](https://github.com/sveltejs/kit/pull/16023)

_Source batch: `sveltekit-2.65.0`._

### Precompression for prerendered Markdown

When precompression is enabled, the build also produces compressed copies of prerendered `.md` and `.mdx` files. [Release change](https://github.com/sveltejs/kit/pull/15893)

_Source batch: `sveltekit-2.66.0`._

### Non-HTML responses at a prerendered root

Prerendering fails in 2.65.2 if the root `src/routes/+server.js` returns a non-HTML response. Serve a prerendered JSON or other non-HTML response from a non-root route. [Release change](https://github.com/sveltejs/kit/pull/15994)

_Source batch: `sveltekit-2.65.0`._

### Page and endpoint prerendering

Prerendering gives pages precedence over endpoints. Marking a route that contains both `+page` and `+server` as prerenderable fails early. [Page precedence](https://github.com/sveltejs/kit/pull/16076) [Prerender validation](https://github.com/sveltejs/kit/pull/16075)

_Source batch: `sveltekit-2.66.0`._

### Invalid URLs found during prerendering

Set `kit.prerender.handleInvalidUrl` in `svelte.config.js` to control how the prerender crawler handles invalid URLs it discovers. [Release change](https://github.com/sveltejs/kit/pull/16088)

_Source batch: `sveltekit-2.67.0`._

### Vite 8 code splitting

SvelteKit honors an explicit Vite 8 `codeSplitting` setting unless its build requires an override. [Release change](https://github.com/sveltejs/kit/pull/16118)

_Source batch: `sveltekit-2.67.0`._

## Adapters and deployment routing

### Rerouting in split serverless deployments

> **Prerelease (`sveltekit-3.0.0-next.25`):** This guidance may change before stable release.

Adapters that deploy separate serverless functions can use `applyReroute` to apply the app’s `reroute` hook when routing requests. [Release change](https://github.com/sveltejs/kit/pull/16665)

_Source batch: `sveltekit-3.0.0-next.25`._

### Rerouting with the Vercel and Netlify adapters

When an app uses split serverless functions, the Vercel adapter from `7.0.0-next.8` and the Netlify adapter from `7.0.0-next.10` use the result of the app’s `reroute` hook to select the function. [Release change](https://github.com/sveltejs/kit/pull/16665)

_Source batch: `sveltekit-releases`._

### Vercel ISR output for server-only routes

The Vercel adapter `7.0.0-next.8` omits incremental static regeneration (ISR) data endpoints for server-only routes. Account for the omission when checking the generated deployment routes. [Release change](https://github.com/sveltejs/kit/pull/16731)

_Source batch: `sveltekit-releases`._

### Netlify’s prerendered root under a base path

With the Netlify adapter `7.0.0-next.9`, a prerendered root page under a configured base path is served statically. The adapter strips trailing slashes from the paths in the edge function’s exclusion list. [Release change](https://github.com/sveltejs/kit/pull/16788)

_Source batch: `sveltekit-releases`._

### Base paths in preview redirects

In SvelteKit `3.0.0-next.24`, `vite preview` keeps `paths.base` when redirecting a prerendered page to its configured trailing-slash form. [Release change](https://github.com/sveltejs/kit/pull/16836)

_Source batch: `sveltekit-releases`._

### Automatic Cloudflare adapter setup

SvelteKit supports automatic Cloudflare adapter setup when targeting Cloudflare deployments. [January 2026 update](https://svelte.dev/blog/whats-new-in-svelte-january-2026)

_Source batch: `svelte-news`._

### Client manifest imports with a custom Vite root

SvelteKit `3.0.0-next.24` resolves client manifest imports relative to the configured Vite `root`. [Release change](https://github.com/sveltejs/kit/pull/16803)

_Source batch: `sveltekit-releases`._

## Types, Vite integration, and project tooling

### Node types in the generated TypeScript config

The generated `tsconfig.json` no longer sets `types: ['node']`, so projects can use it without installing `@types/node`. Projects that use Node APIs can still install their own Node typings. [Release change](https://github.com/sveltejs/kit/pull/15709)

_Source batch: `sveltekit-2.66.0`._

### Trusted Types dependency

Svelte lists `@types/trusted-types` as a development dependency. If your application relies on ambient types such as `TrustedHTML` from that package, declare it as a direct development dependency. [Release change](https://github.com/sveltejs/svelte/pull/18730)

_Source batch: `5.57.0`._

### TypeScript 6 support

SvelteKit supports projects using TypeScript 6, and Svelte’s language tools also support TypeScript 6. [SvelteKit support](https://svelte.dev/blog/whats-new-in-svelte-may-2026) [Language tools support](https://svelte.dev/blog/whats-new-in-svelte-june-2026)

_Source batch: `svelte-news`._

### Svelte options on the Vite plugin

Pass `vite-plugin-svelte` options to `sveltekit()` in `vite.config.js`. The SvelteKit Vite plugin forwards options it does not recognize to `vite-plugin-svelte`. [Release change](https://github.com/sveltejs/kit/pull/16010)

_Source batch: `sveltekit-2.66.0`._

### Defined globals in Vitest

SvelteKit 2.69.2 sets its Vite `define` values on `globalThis` during Vitest runs, so tests can read them as globals. [Release change](https://github.com/sveltejs/kit/pull/16246)

_Source batch: `sveltekit-2.69.0`._

### pnpm global virtual store support in development

The development server in 2.65.2 can serve the client entry when dependencies are installed through pnpm's global virtual store. [Release change](https://github.com/sveltejs/kit/pull/16045)

_Source batch: `sveltekit-2.65.0`._

### Vite settings for dev-server response logs

> **Prerelease (`sveltekit-3.0.0-next.25`):** This guidance may change before stable release.

SvelteKit sends dev-server response logs through Vite’s logger, so Vite’s `logLevel` and `customLogger` settings control them. [Release change](https://github.com/sveltejs/kit/pull/16858)

_Source batch: `sveltekit-3.0.0-next.25`._

### Function-valued configuration

Svelte tooling accepts functions in configuration, allowing configuration values to be computed. [April 2026 update](https://svelte.dev/blog/whats-new-in-svelte-april-2026)

_Source batch: `svelte-news`._

### Community CLI add-ons

The Svelte CLI supports community-maintained add-ons for configuring a project. [May 2026 update](https://svelte.dev/blog/whats-new-in-svelte-may-2026)

_Source batch: `svelte-news`._

### Scaffolding a project from a playground

`sv create` can use a Svelte playground as the starting point for a local project. [October 2025 update](https://svelte.dev/blog/whats-new-in-svelte-october-2025)

_Source batch: `svelte-news`._

## Compiler output and sourcemaps

### Preprocessor sourcemaps with an empty source name

Svelte 5.56.5 chains a preprocessor sourcemap into the compiler output even if its first source name (`sources[0]`) is an empty string. [Release change](https://github.com/sveltejs/svelte/pull/18518)

_Source batch: `svelte-5.56.5-5.56.9-kit-2.70.0-2.70.3`._

### AST printer indentation

Svelte 5.56.7 adds an `indent` option to the compiler’s AST printer. Set it with `print(ast, { indent })` when generating component source. [Release change](https://github.com/sveltejs/svelte/pull/18474)

_Source batch: `svelte-5.56.5-5.56.9-kit-2.70.0-2.70.3`._

### Printing pending-only await blocks

The compiler’s `print` function in Svelte 5.57.2 preserves `{#await}` blocks with just a pending branch, such as `{#await request}<p>Loading…</p>{/await}`. [Release change](https://github.com/sveltejs/svelte/pull/18908)

_Source batch: `2026-10-svelte-release-notes`._

### Explicit directive values in compiler output

In Svelte 5.58.0, the compiler’s `print` preserves an explicit directive value that matches its name. For example, `use:enhance={enhance}` retains the argument passed to the action. [Release change](https://github.com/sveltejs/svelte/pull/19229)

_Source batch: `2026-11-svelte-release-notes`._
