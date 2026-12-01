# Routing, rendering, and caching

## Redirects and generated URLs

### Trailing-slash redirects for on-demand routes

(5.2.0)

Set `trailingSlash` to `'always'` or `'never'` in `astro.config.mjs` to redirect noncanonical URLs for on-demand routes in production, including URLs with multiple trailing slashes. GET requests receive 301 and other methods receive 308 to preserve the method. The development server displays an error page for a noncanonical URL.

### External redirects in configuration

(5.2.0)

The `redirects` map in `astro.config.mjs` accepts absolute HTTP or HTTPS destinations. With an adapter, use an object with `status` and `destination` to choose the redirect status.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  redirects: {
    '/about': 'https://example.com/about',
  },
});
```

With an adapter configured, the same entry can be written as `'/about': { status: 302, destination: 'https://example.com/about' }`.

### Experimental static redirect page

(2026-10-astro-release-notes)

Set `experimental.redirectPage: true` and create `src/pages/3xx.astro` to customize static HTML redirects from `redirects`, prerendered `Astro.redirect()` calls, and i18n. The page receives `{ from, to, status, delay }` as `RedirectPageProps` from `astro`. Render a meta refresh pointing at `to` to perform the redirect.

```astro
---
import type { RedirectPageProps as Props } from 'astro';
const { to, delay } = Astro.props;
---
<head>
  <meta http-equiv="refresh" content={`${delay};url=${to}`} />
</head>
<body><a href={to}>Continue to {to}</a></body>
```

### Pagination URL formatting

(7.0.1-7.2.4)

Pass a `format` callback to `paginate()` in `getStaticPaths()` to transform the generated pagination URLs. For example, `paginate(posts, { pageSize: 10, format: (url) => `${url}.html` })` appends an `.html` extension.

### Pathnames with `build.format: 'preserve'`

(7.0.1-7.2.4)

For a page such as `src/pages/about-me.astro` that emits `dist/about-me.html`, `Astro.url.pathname` now reports `/about-me.html`. Dynamic routes also build with `trailingSlash: 'always'` under this format.

### Route patterns in `getStaticPaths()`

(5.14.0)

Destructure `routePattern` from the `getStaticPaths()` argument to read the original route pattern with its bracketed segments. Use it when generating `params` and `props` for routes with different segment layouts.

```astro
---
// src/pages/[lang]/[slug].astro
export function getStaticPaths({ routePattern }) {
  return [
    { params: { lang: 'en', slug: 'intro' }, props: { routePattern } },
  ];
}
---
<p>{Astro.props.routePattern}</p>
```

### Prerendered route conflicts

(5.14.0)

When two dynamic routes try to prerender the same path, Astro warns with the path and the conflicting routes and renders the highest-priority route. Enable `experimental.failOnPrerenderConflict` to fail the build on a collision.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  experimental: { failOnPrerenderConflict: true },
});
```

### Static route generation without parameters

(2026-11-astro-release-notes)

Call `route.generate()` without arguments to generate the URL of a static route.

### Prerendered path parameters and skipped pages

(2026-11-astro-release-notes)

Static builds handle literal `%` and `\` in `getStaticPaths()` parameter values. Astro warns when it skips a prerendered page because the page returned an empty error response.

## Request pipelines and endpoints

### Advanced routing entrypoint

(7.0.0)

Create `src/fetch.ts` and default-export a `{ fetch(request) { … } }` handler or a Hono app to control the request pipeline. Register `astro()` from `astro/hono` after any Hono middleware that should run before Astro's built-in pipeline.

```ts
// src/fetch.ts
import { astro } from 'astro/hono';
import { Hono } from 'hono';

const app = new Hono();
app.get('/healthz', (context) => context.text('ok'));
app.use(astro());
export default app;
```

### Experimental advanced routing

(6.3.0)

Default-export a `fetch(request)` handler and pass a `FetchState` to `astro()` to run the built-in request pipeline. Compose `trailingSlash`, `redirects`, `sessions`, `actions`, `middleware`, `pages`, `cache`, and `i18n` in your chosen order using handlers from `astro/fetch` or middleware factories from `astro/hono`. [Setup guide](https://docs.astro.build/en/reference/experimental-flags/advanced-routing/)

```ts
import { FetchState, astro } from 'astro/fetch';

export default {
  fetch(request: Request) {
    const state = new FetchState(request);
    if (state.url.pathname === '/healthz') {
      return new Response('ok');
    }
    return astro(state);
  },
};
```

```ts
import { Hono } from 'hono';
import { actions, middleware, pages, i18n } from 'astro/hono';

const app = new Hono();
app.use(actions());
app.use(middleware());
app.use(pages());
app.use(i18n());
export default app;
```

### Custom 404 pages in composable routing

(2026-10-astro-release-notes)

Import `notFound` from `astro/fetch` or `astro/hono` and register it before `pages()` in a standalone server or worker entrypoint. It renders the custom 404 page, including a prerendered `404.astro`, for unmatched routes. The built-in `astro()` handler already does this. The composable `i18n()` handler also renders the custom 404 page for missing locale prefixes, and `pages()` preserves the error status of localized error pages.

### Rewrites for requests with host-provided bodies

(7.2)

Middleware can use `rewrite()` and `next(payload)` for `GET` and `HEAD` requests when the host supplies a request body.

### Over-encoded paths in composable routing

(2026-10-astro-release-notes)

The composable `trailingSlash()`, `redirects()`, `actions()`, `middleware()`, and `pages()` handlers now return `400 Bad Request` for over-encoded paths. Custom pipelines should propagate that response from `redirects()` and `actions()`.

### Malformed request paths

(2026-11-astro-release-notes)

Requests with malformed percent-encoding in the path now return `400 Bad Request` in production, `astro dev`, and static `astro preview`.

### Automatic `HEAD` handling for API endpoints

(5.3.0)

When an endpoint exports `GET`, Astro handles `HEAD` requests by calling `GET` and returning its status and headers with an empty body. Export a `HEAD` handler to override that fallback.

## Locale negotiation and fallback routes

### Locale negotiation quality values

(7.2)

`Astro.preferredLocale` and `Astro.preferredLocaleList` treat an omitted `q` value in `Accept-Language` as `1.0` and exclude languages with `q=0`. Locale preference follows the resulting quality ranking.

### Prerendered locale fallback status

(7.2)

With `fallbackType: 'rewrite'`, a prerendered dynamic route returns 404 when neither the requested locale nor its fallback has a matching static path.

### Browser language matching for custom locale paths

(2026-09-astro-release-notes)

For locales configured as `{ path, codes }`, `Astro.preferredLocaleList` now matches browser language codes across casing and separator differences. For example, `en-US` and `en_US` can match a configured `en-us`.

### Host allowlist for domain-based locales

(2026-09-astro-release-notes)

Domain-based i18n now respects `security.allowedDomains` when selecting a locale from request host headers. Include the relevant hosts in that allowlist when locale selection relies on those headers.

### Custom locale paths in typed configuration

(2026-10-astro-release-notes)

For a locale configured with `{ path, codes }`, use its `path` in `i18n.defaultLocale`, `i18n.fallback`, and `i18n.domains`. Astro 7.4.2 aligns the `defineConfig()` types with this runtime behavior.

### On-demand locale fallbacks

(2026-11-astro-release-notes)

On-demand pages use `i18n.routing.fallbackType` to rewrite or redirect to the fallback locale, including for encoded paths and sites with a configured `base`, while preserving the query string. Explicit page statuses and redirects take precedence, and fallback targets defined with a custom locale `path` resolve correctly.

## Rendering and browser navigation

### Server island caching and props

(5.0.0)

Set response headers inside a server island to control its cache lifetime independently of the page and other islands. Astro automatically encrypts server island props with a server-generated key.

### Prefetch eagerness

(5.6.0)

With `experimental.clientPrerender` enabled, pass `eagerness` to `prefetch()` to influence when the browser speculates on a link target. The supported values are `'immediate'` (the default), `'eager'`, `'moderate'`, and `'conservative'`.

```astro
<script>
  import { prefetch } from 'astro:prefetch';

  prefetch('/dashboard', { eagerness: 'conservative' });
</script>
```

### Browser-provided navigation transitions

(6.1.0)

Astro's client router skips its animation when the browser already provides a visual transition, as with back and forward swipe gestures in iOS Safari.

### Container rendering with inlined assets

(2026-09-astro-release-notes)

Use `renderComponent()` to render an Astro component with its styles and scripts inlined. Import the component with the `?container` query.

```js
import { experimental_AstroContainer } from 'astro/container';
import TodoList from '../components/TodoList.astro?container';

const container = await experimental_AstroContainer.create();
const html = container.renderComponent(TodoList);
```

## Route caching and invalidation

### Stable route cache configuration

(7.0.0)

Move `experimental.cache` and `experimental.routeRules` to the top level of `astro.config.mjs`. Use route patterns in `routeRules` to set cache lifetimes for groups of routes.

```js
import { defineConfig, memoryCache } from 'astro/config';

export default defineConfig({
  cache: { provider: memoryCache() },
  routeRules: { '/blog/[...path]': { maxAge: 300, swr: 60 } },
});
```

### Experimental route caching

(6.0.0)

Configure `experimental.cache.provider` and call `Astro.cache.set()` in an on-demand page or `context.cache.set()` in an endpoint to set lifetimes and invalidation tags. Pass a content entry to `Astro.cache.set(entry)` to associate the response with that entry for invalidation.

```js
// astro.config.mjs
import { defineConfig, memoryCache } from 'astro/config';

export default defineConfig({
  experimental: { cache: { provider: memoryCache() } },
});
```

```astro
---
export const prerender = false;
Astro.cache.set({ maxAge: 120, swr: 60, tags: ['home'] });
---
<p>Cached page</p>
```

### Cache invalidation

(7.0.0)

In an API endpoint, await `context.cache.invalidate({ tags: ['products'] })` to purge responses by tag or `context.cache.invalidate({ path: '/products/widget' })` to purge one path.

### Experimental CDN cache providers

(7.0.0)

Set `cache.provider` to `cacheNetlify()` from `@astrojs/netlify/cache` or `cacheVercel()` from `@astrojs/vercel/cache` to apply route cache directives at the CDN. `cacheCloudflare()` from `@astrojs/cloudflare/cache` was in private beta at 7.0.0.

```js
import { defineConfig } from 'astro/config';
import netlify from '@astrojs/netlify';
import { cacheNetlify } from '@astrojs/netlify/cache';

export default defineConfig({
  adapter: netlify(),
  cache: { provider: cacheNetlify() },
});
```

### Memory cache exclusions and error pages

(7.2)

`memoryCache()` skips responses that set cookies through `Astro.cookies` or `Astro.session`.

(7.3)

Astro’s `memoryCache()` skips responses with `Vary: Cookie` or `Vary: *`.

(2026-10-astro-release-notes)

When a page returns an empty 404 or 500 response, `memoryCache()` lets Astro render the corresponding error page on every request.

### Browser revalidation of cached responses

(7.2.10)

Astro now prevents heuristic browser caching for cached responses that include a `Last-Modified` or `ETag` validator, so browsers can use that validator to revalidate the response.

## Incremental builds

### Experimental incremental builds and concurrent rendering

(7.0.1-7.2.4)

Enable `experimental.incrementalBuild` and return a `cacheKey` that changes with each page’s data from `getStaticPaths()`. Astro reuses pages from dynamic routes when both that key and their module dependencies match the previous build. Persist the Astro cache directory between CI builds (`node_modules/.astro/` by default) so Astro can restore skipped pages after clearing the output directory.

```js
// astro.config.mjs
export default { experimental: { incrementalBuild: true } };
```

```astro
---
import { getCollection } from 'astro:content';

export async function getStaticPaths() {
  const posts = await getCollection('blog');
  return posts.map((post) => ({
    params: { slug: post.id },
    props: { post },
    cacheKey: post.digest,
  }));
}
---
```

(7.3)

With `experimental.incrementalBuild` enabled, Astro can reuse cached pages when `build.concurrency` is greater than `1`, including with `@astrojs/cloudflare`. Remove `build.concurrency: 1` if it was set solely to keep incremental caching enabled.
