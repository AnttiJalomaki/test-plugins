# SvelteKit routing and runtime

## Paths, matchers, and endpoint handlers

### Search strings and hashes in `resolve()`

Source batch: `sveltekit-2.54.0`.

`resolve()` from `$app/paths` accepts a pathname with a search string, a hash, or both. For an app with a `/products` route, pass the full path in one call. [Release change](https://github.com/sveltejs/kit/pull/15458)

```ts
import { resolve } from '$app/paths';

const href = resolve('/products?sort=price#results');
```

### Matcher-narrowed route parameters

Source batch: `sveltekit-2.55.0`.

A route matcher's TypeScript type predicate narrows the corresponding page or layout parameter in `$app/types`. The narrower type also carries through to `$app/state` and hooks. [Release change](https://github.com/sveltejs/kit/pull/15502)

For a route such as `/docs/[lang=lang]`, this matcher narrows `lang` to `'en' | 'fr'`.

```ts
// src/params/lang.ts
export function match(value: string): value is 'en' | 'fr' {
  return value === 'en' || value === 'fr';
}
```

### `QUERY` endpoint handlers

> **Prerelease (`sveltekit-3.0.0-next.24`):** This guidance may change before stable release.

Source batch: `sveltekit-3.0.0-next.24`.

Export `QUERY` from a `+server.js` endpoint to handle HTTP `QUERY` requests, such as a read-only lookup with a JSON request body. [Release change](https://github.com/sveltejs/kit/pull/16782)

```js
// src/routes/people/+server.js
import { json } from '@sveltejs/kit';

export async function QUERY({ request }) {
  const { prefix } = await request.json();
  return json(['Ada', 'Grace'].filter((name) => name.startsWith(prefix)));
}
```

## Navigation, invalidation, and restoration

### Shallow routing with `goto`

> **Prerelease (`3`):** This guidance may change before stable release.

Source batch: `3`.

Use `goto` with `shallow: true` in place of `pushState` and `replaceState`. Shallow navigation now runs navigation hooks such as `beforeNavigate`, and `persistState: true` keeps page state across a reload.

```ts
import { goto } from '$app/navigation';

await goto('?photo=42', { shallow: true });
```

### Code preloading during initial load

Source batch: `sveltekit-2.65.0`.

As of 2.65.2, `preloadCode` can run during the initial page load, so a page can start preloading a likely next route as it opens. [Release change](https://github.com/sveltejs/kit/pull/16028)

### Changes in tracked search parameter counts

> **Prerelease (`sveltekit-3.0.0-next.24`):** This guidance may change before stable release.

Source batch: `sveltekit-3.0.0-next.24`.

SvelteKit reruns a `load` function when the number of values for a tracked search parameter changes. For example, a `load` that reads `url.searchParams.getAll('tag')` reruns when navigation changes `?tag=red` to `?tag=red&tag=blue`. [Release change](https://github.com/sveltejs/kit/pull/16495)

### Invalidation across navigation

> **Prerelease (`sveltekit-3.0.0-next.25`):** This guidance may change before stable release.

Source batch: `sveltekit-3.0.0-next.25`.

If a navigation completes while an invalidation is still loading, SvelteKit discards the invalidation results. [Release change](https://github.com/sveltejs/kit/pull/16852)

### Blur handlers during navigation

Source batch: `sveltekit-2.66.0`.

Navigation blurs the active element before updating the component. `blur` and `focusout` handlers still see the outgoing component's data. [Release change](https://github.com/sveltejs/kit/pull/15452)

### Snapshot restoration after navigation callbacks

Source batch: `sveltekit-2.66.0`.

SvelteKit restores snapshots after `afterNavigate` callbacks run. A callback that reads snapshot-backed state can still see the state from before restoration. [Release change](https://github.com/sveltejs/kit/pull/16066)

## Rendering errors and error-page data

### Error boundaries during server rendering

Source batch: `sveltekit-2.54.0`.

A `<svelte:boundary>` can catch errors from its contents during server rendering and render its `failed` snippet as a fallback. [Release change](https://github.com/sveltejs/kit/pull/15308)

### Route rendering errors

> **Prerelease (`3`):** This guidance may change before stable release.

Source batch: `3`.

`+error.svelte` can handle errors thrown during route rendering as well as errors from `load`.

### Expected errors in `handleError`

> **Prerelease (`3`):** This guidance may change before stable release.

Source batch: `3`.

The `handleError` hook now receives deliberate `error(...)` calls too. Account for expected HTTP errors when logging or reporting from the hook.

### Sourcemapped stack traces

> **Prerelease (`3`):** This guidance may change before stable release.

Source batch: `3`.

SvelteKit applies sourcemaps to error stacks. Production coverage depends on the adapter.

### Enhanced form error pages

> **Prerelease (`sveltekit-3.0.0-next.24`):** This guidance may change before stable release.

Source batch: `sveltekit-3.0.0-next.24`.

If an enhanced form submission receives an HTTP error response without an `ActionResult`, SvelteKit renders the nearest error page. [Release change](https://github.com/sveltejs/kit/pull/16308)

### Layout depth for errors thrown during rendering

Source batch: `sveltekit-releases`.

In SvelteKit `3.0.0-next.24`, the nearest `+error.svelte` renders at its own depth in the layout hierarchy when a route throws during rendering. [Release change](https://github.com/sveltejs/kit/pull/16526)

### Root layout server data on missing routes

Source batch: `sveltekit-releases`.

SvelteKit `3.0.0-next.24` includes data from the root layout’s server load function in error-page data responses for missing routes. [Release change](https://github.com/sveltejs/kit/pull/16376)

## Server rendering responses and preload selection

### Font preload filtering by source filename

> **Prerelease (`sveltekit-3.0.0-next.24`):** This guidance may change before stable release.

Source batch: `sveltekit-3.0.0-next.24`.

The `preload` filter receives a project-relative `filename` for fonts. Use it to select a font by its source path across builds. [Release change](https://github.com/sveltejs/kit/pull/16443)

```js
// src/hooks.server.js
export function handle({ event, resolve }) {
  return resolve(event, {
    preload: ({ type, filename }) =>
      type === 'js' || type === 'css' ||
      (type === 'font' && filename === 'src/lib/fonts/body.woff2')
  });
}
```

### Reusing cross-origin fetch responses during hydration

Source batch: `sveltekit-releases`.

SvelteKit `3.0.0-next.24` can reuse a cross-origin fetch response captured during server rendering when the request URL is in a noncanonical form. Hydration can therefore use the captured response at that URL without issuing another browser request. [Release change](https://github.com/sveltejs/kit/pull/16339)

## Security and observability

### CSRF protection with a custom `NODE_ENV`

Source batch: `svelte-5.56.5-5.56.9-kit-2.70.0-2.70.3`.

SvelteKit 2.70.0 enables CSRF protection in builds with a non-production `NODE_ENV`, including builds made with `NODE_ENV=staging`. [Release change](https://github.com/sveltejs/kit/pull/16313)

### Additional CSP sources

Source batch: `sveltekit-2.66.0`.

`kit.csp.directives` accepts `ws:` and `wss:` as WebSocket scheme sources and `trusted-types-eval` as a script source keyword. [Release change](https://github.com/sveltejs/kit/pull/15938)

```js
// svelte.config.js
export default {
  kit: {
    csp: {
      directives: {
        'connect-src': ['self', 'wss:'],
        'script-src': ['self', 'trusted-types-eval']
      }
    }
  }
};
```

### Server observability initialization

Source batch: `svelte-news`.

Initialize server observability in `instrumentation.server.ts`. SvelteKit can emit OpenTelemetry traces for the app. [Integrated observability](https://svelte.dev/blog/sveltekit-integrated-observability)
