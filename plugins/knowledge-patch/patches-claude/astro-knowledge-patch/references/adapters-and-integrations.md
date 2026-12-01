# Adapters and integrations

## Cloudflare Workers

### Cloudflare runtime in development (6.0.0)

The rebuilt `@astrojs/cloudflare` adapter uses `workerd` for `astro dev` and prerendering as well as production. Use `cloudflare:workers` to access configured KV, D1, R2, and Durable Object bindings locally when migrating code that used `Astro.locals.runtime`.

### Cloudflare runtime compatibility (7.2)

Use Wrangler `^4.125.0` with the Cloudflare adapter. Generated and default `compatibility_date` values now match the installed runtime.

### Wrangler configuration scaffolding (5.15.0)

`npx astro add cloudflare` now generates `wrangler.jsonc` when adding the Cloudflare adapter.

### Finalizing custom Cloudflare Worker responses (7.3)

In a custom Cloudflare Worker fetch handler, call `finalize(state, response)` from `@astrojs/cloudflare/fetch` after the Astro pipeline to apply cookies and Cloudflare CDN cache defaults. The `@astrojs/cloudflare/hono` middleware applies those headers automatically.

```ts
import { astro, FetchState } from 'astro/fetch';
import { cf, finalize } from '@astrojs/cloudflare/fetch';

export default {
  async fetch(request: Request, env: Env, context: ExecutionContext) {
    const state = new FetchState(request);
    const asset = await cf(state, env, context);
    if (asset) return asset;
    return finalize(state, await astro(state));
  },
};
```

### Worker bindings in experimental advanced routing (6.4.0)

The `cf()` helper sets up the `SESSION` KV binding, serves static assets through `ASSETS`, and configures `locals.cfContext`, `waitUntil`, the client address from `cf-connecting-ip`, and prerendered error pages. In a custom fetch handler, return any asset response from `cf()` before calling `astro(state)`, or register `cf()` before Astro's routing middleware in Hono.

```ts
import { astro, FetchState } from 'astro/fetch';
import { cf } from '@astrojs/cloudflare/fetch';

export default {
  async fetch(request: Request, env: Env, ctx: ExecutionContext) {
    const state = new FetchState(request);
    const asset = await cf(state, env, ctx);
    if (asset) return asset;
    return astro(state);
  },
};
```

```ts
import { Hono } from 'hono';
import { pages } from 'astro/hono';
import { cf } from '@astrojs/cloudflare/hono';

const app = new Hono<{ Bindings: Env }>();
app.use(cf());
app.use(pages());
export default app;
```

### Custom Cloudflare Workers entrypoint (5.10.0)

Set `workerEntryPoint.path` on `@astrojs/cloudflare` and list exports such as Durable Object classes in `workerEntryPoint.namedExports`. In `createExports(manifest)`, return the named exports and a `default` handler object that forwards `fetch` to Astro and can define additional handlers such as `queue` or `scheduled`.

```js
// astro.config.mjs
import { defineConfig } from 'astro/config';
import cloudflare from '@astrojs/cloudflare';

export default defineConfig({
  adapter: cloudflare({
    workerEntryPoint: {
      path: 'src/worker.ts',
      namedExports: ['MyDurableObject'],
    },
  }),
});
```

```ts
// src/worker.ts
import type { SSRManifest } from 'astro';
import { App } from 'astro/app';
import { handle } from '@astrojs/cloudflare/handler';
import { DurableObject } from 'cloudflare:workers';

// Declare the Worker bindings in wrangler.toml or wrangler.jsonc.
class MyDurableObject extends DurableObject<Env> {}

export function createExports(manifest: SSRManifest) {
  const app = new App(manifest);
  return {
    default: {
      async fetch(request, env, ctx) {
        return handle(manifest, app, request, env, ctx);
      },
    } satisfies ExportedHandler<Env>,
    MyDurableObject,
  };
}
```

## Netlify

### Bundle file controls in `@astrojs/netlify` (5.3.0)

Pass `includeFiles` and `excludeFiles` to the adapter to add or remove files from the serverless bundle. Each option accepts an array of paths or globs.

```js
import { defineConfig } from 'astro/config';
import netlify from '@astrojs/netlify';

export default defineConfig({
  adapter: netlify({
    includeFiles: ['src/locales/**/*.po'],
    excludeFiles: ['node_modules/big-package/large-file.bin'],
  }),
});
```

### Netlify features in `astro dev` (5.12.0)

With the updated `@astrojs/netlify` adapter, `astro dev` serves images through the local Image CDN, stores sessions in local Blobs by default, applies redirects, rewrites, and headers from your Netlify config, and provides Edge Context to on-demand pages. In the adapter's `devFeatures` option, `images` defaults to `true` and `environmentVariables` defaults to `false`. Enable `environmentVariables` to load variables from your linked site.

```js
import { defineConfig } from 'astro/config';
import netlify from '@astrojs/netlify';

export default defineConfig({
  adapter: netlify({
    devFeatures: { images: false, environmentVariables: true },
  }),
});
```

### Netlify deployment skew protection (5.15.0)

Astro automatically attaches the deployment ID to asset requests and built-in fetches for Actions, View Transitions, Server Islands, and Prefetch on Netlify. For custom requests to your app, forward `import.meta.env.DEPLOY_ID` in the `x-deploy-id` header so Netlify can route them to the matching deployment.

```js
const response = await fetch('/api/endpoint', {
  headers: { 'x-deploy-id': import.meta.env.DEPLOY_ID },
});
```

## Vercel

### RegExp exclusions for Vercel ISR (5.4.0)

In the Vercel adapter, `isr.exclude` accepts JavaScript regular expressions alongside literal and dynamic route strings. Use a pattern to exclude a group of routes from ISR caching.

```js
import { defineConfig } from 'astro/config';
import vercel from '@astrojs/vercel';

export default defineConfig({
  output: 'server',
  adapter: vercel({
    isr: { exclude: ['/preview', '/auth/[page]', /^\/api\/.+/] },
  }),
});
```

### Vercel deployment skew protection (5.15.0)

Enable `VERCEL_SKEW_PROTECTION_ENABLED` to apply the updated Vercel skew protection to asset URLs and built-in fetches for Actions, View Transitions, Server Islands, and Prefetch.

## Node adapter

### Disabling HTML streaming with the Node adapter (5.11.0)

Set `experimentalDisableStreaming: true` on `@astrojs/node` to disable HTML streaming for on-demand pages, for example when your CDN can cache only non-streamed HTML.

```js
import { defineConfig } from 'astro/config';
import node from '@astrojs/node';

export default defineConfig({
  adapter: node({
    mode: 'standalone',
    experimentalDisableStreaming: true,
  }),
});
```

### Experimental host for prerendered error pages (5.13.0)

In `@astrojs/node` 9.4.0, add `experimentalErrorPageHost: 'http://localhost:4321'` to your `node()` adapter options to fetch prerendered custom error pages from that origin. This lets a server behind a reverse proxy fetch its error pages locally.

## Adapter and prerenderer APIs

### Custom fetching for prerendered error pages (5.6.0)

Adapters can pass `prerenderedErrorPageFetch` to `app.render()` to retrieve prerendered `404` and `500` pages from disk or another source. The callback takes the error page URL and returns a `Response`. By default, Astro uses `fetch` for `/404` or `/500`.

```js
import { readFile } from 'node:fs/promises';

return app.render(request, {
  prerenderedErrorPageFetch: async (url) => {
    const status = url.includes('/500') ? 500 : 404;
    const html = await readFile(`${status}.html`, 'utf8');
    return new Response(html, {
      status,
      headers: { 'Content-Type': 'text/html' },
    });
  },
});
```

### Suppressing adapter feature-support messages (5.9.0)

In `setAdapter()`, set `suppress` on an object entry under `supportedAstroFeatures`. Use `'default'` to keep the adapter's custom message and suppress Astro's default message, or `'all'` to suppress both.

```js
setAdapter({
  name: 'example-adapter',
  supportedAstroFeatures: {
    staticOutput: 'stable',
    hybridOutput: 'stable',
    sharpImageService: {
      support: 'limited',
      message: 'Sharp is available only for images processed at build time.',
      suppress: 'default',
    },
  },
});
```

### Adapter hooks for fetch headers and asset URLs (5.15.0)

In `astro:config:done`, pass `client` to `setAdapter()`. Set `internalFetchHeaders` to a function returning headers for Astro's built-in client fetches, and set `assetQueryParams` to a `URLSearchParams` instance to append parameters to asset URLs.

```js
export default function exampleAdapter() {
  return {
    name: 'example-adapter',
    hooks: {
      'astro:config:done': ({ setAdapter }) => {
        const deployId = process.env.DEPLOY_ID;
        setAdapter({
          name: 'example-adapter',
          serverEntrypoint: 'example-adapter/ssr.js',
          client: {
            internalFetchHeaders: () => (deployId ? { 'x-deploy-id': deployId } : {}),
            assetQueryParams: deployId ? new URLSearchParams({ deployId }) : undefined,
          },
        });
      },
    },
  };
}
```

### Allowed hosts in adapter preview entrypoints (6.2.0)

Adapter authors can read the configured `server.allowedHosts` from `options.allowedHosts` in the preview entrypoint.

### Prerenderer results and image metadata

`AstroPrerenderer.render()` can return a `Response` or a `PrerenderResult` with `{ response, metadata }`. Import `PrerenderResult` from `astro` and return it from out-of-process prerenderers to report the content entries and image transforms Astro needs to track and replay for skipped pages (7.0.1-7.2.4).

When wrapping `getStaticPaths()`, return `{ paths, metadata }` and preserve `metadata` even if you filter `paths`. Astro now uses this and the render result's metadata to generate images for prerendered pages. Returning a bare paths array or a bare `Response` is deprecated and leaves Astro without the image data those pages need (2026-10-astro-release-notes).

### Prerenderer output directories (2026-10-astro-release-notes)

In a `setPrerenderer()` factory, read `outputDirectories.client`, `outputDirectories.server`, and `outputDirectories.prerender` from the second argument to find the final build output locations.

## Framework integrations

### Experimental React streaming opt-out (5.2.0)

Update `@astrojs/react` and set `experimentalDisableStreaming: true` in the React integration options for libraries that require non-streamed rendering, such as some CSS-in-JS libraries.

```js
import { defineConfig } from 'astro/config';
import react from '@astrojs/react';

export default defineConfig({
  integrations: [react({ experimentalDisableStreaming: true })],
});
```

### Async server rendering for Svelte (5.14.0)

Astro can server-render components that use Svelte 5.36's experimental `await` support. Enable it in `svelte.config.js` to use `await` at the component script's top level, in `$derived`, or in markup.

```js
export default {
  compilerOptions: { experimental: { async: true } },
};
```

### Sparse array props in hydrated components (2026-11-astro-release-notes)

Astro serializes holes in sparse array props as `undefined` when passing the props to hydrated framework components.

## Sitemaps and locale route hooks

### Additional sitemaps in the generated index (5.13.0)

Pass external sitemap URLs in the `@astrojs/sitemap` integration's `customSitemaps` array to list them alongside Astro's sitemaps in `sitemap-index.xml`.

```js
import { defineConfig } from 'astro/config';
import sitemap from '@astrojs/sitemap';

export default defineConfig({
  site: 'https://example.com',
  integrations: [
    sitemap({ customSitemaps: ['https://example.com/blog/sitemap.xml'] }),
  ],
});
```

### Sitemap XML namespaces (5.14.0)

Pass `namespaces` to the sitemap integration to control `news`, `xhtml`, `image`, and `video` independently. All four default to enabled, so `sitemap({ namespaces: { video: false } })` removes only `xmlns:video`.

### i18n fallback routes in integrations (6.1.0)

With i18n `fallbackType: 'rewrite'`, each route in `astro:routes:resolved` exposes its generated locale routes through `route.fallbackRoutes`. `@astrojs/sitemap` now includes these fallback pages automatically.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  integrations: [{
    name: 'list-fallbacks',
    hooks: {
      'astro:routes:resolved': ({ routes }) => {
        for (const route of routes) {
          console.log(route.pathname, route.fallbackRoutes.map(({ pathname }) => pathname));
        }
      },
    },
  }],
});
```
