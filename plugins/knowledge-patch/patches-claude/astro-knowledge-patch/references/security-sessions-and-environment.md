# Security, sessions, and environment

## Environment variables

### `astro:env` secrets in build output (5.0.0)

Declaring a server variable as a secret keeps its value out of both client bundles and the generated server build.

### Module-scope `astro:env` on Cloudflare (5.6.0)

With the Cloudflare adapter, you can now read `astro:env/server` variables at module scope. This lets you initialize shared clients before handling requests.

```js
import { API_URL } from 'astro:env/server';

const apiBase = new URL(API_URL);
```

### Experimental environment value migrations

**Experimental static `import.meta.env` (5.13.0).**

Enable `experimental.staticImportMetaEnv` and remove `experimental.rawEnvValues` if present to preview Astro 6's defaults. Astro inlines private `import.meta.env` values as strings, so use `process.env` for values you need to read at runtime.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  experimental: { staticImportMetaEnv: true },
});
```

**Experimental raw environment values (5.12.0).**

Set `experimental.rawEnvValues: true` in `astro.config.mjs` to preserve values such as `"true"` and `"0"` as strings. The flag applies only to `import.meta.env`.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  experimental: { rawEnvValues: true },
});
```

## Sessions

### Storage configuration and stabilization

**Stable sessions and storage configuration (5.7.0).**

Remove `experimental.session` when upgrading to stable sessions. The Vercel adapter uses Redis via Upstash with minimal setup, and you can override an adapter's storage driver with an unstorage driver and its options in the top-level `session` config.

```js
// astro.config.mjs
import { defineConfig } from 'astro/config';
import netlify from '@astrojs/netlify';

export default defineConfig({
  adapter: netlify(),
  session: {
    driver: 'redis',
    options: { url: process.env.REDIS_URL },
  },
});
```

**Experimental session storage configuration (5.3.0).**

Enable sessions with the boolean `experimental.session: true` in `astro.config.mjs` to use the filesystem by default with `@astrojs/node` or Blobs storage with `@astrojs/netlify`. Move previous settings from `experimental.session` to the top-level `session` object, where you can specify a `driver`, a storage key prefix (`base`), or an expiration (`ttl`).

```js
import { defineConfig } from 'astro/config';
import node from '@astrojs/node';

export default defineConfig({
  adapter: node({ mode: 'standalone' }),
  experimental: { session: true },
});
```

### Cloudflare KV storage

**Cloudflare KV for experimental sessions (5.6.0).**

The Cloudflare adapter automatically configures KV storage when experimental sessions are enabled. Create a namespace with `npx wrangler kv namespace create SESSION` and bind its ID as `SESSION` in your Wrangler config.

```json
{
  "kv_namespaces": [{ "binding": "SESSION", "id": "<SESSION_ID>" }]
}
```

**Cloudflare KV during local development (5.13.0).**

The Cloudflare adapter supports local Workers KV for sessions in `astro dev`. Connect to a remote KV namespace if you need to use its data during local development.

### Typed experimental session data (5.5.0)

Extend the global `App.SessionData` interface in `src/env.d.ts` to type-check writes to declared session keys and infer their types on reads, including `undefined` when a value is absent. Undeclared keys still use `any`.

```ts
declare namespace App {
  interface SessionData {
    user: { id: string; email: string };
    lastLogin: Date;
  }
}
```

### Loading an experimental session by ID (5.6.0)

When your application manages the session ID, call `session.load(id)` before reading session data. Astro creates a session if the supplied ID has no stored session.

```js
await session.load(sessionId);
const cart = await session.get('cart');
```

### Reading the session ID (5.7.0)

Use `session.sessionId` to return the current ID to a client that tracks sessions outside cookies, such as through a custom API header.

### Disabling sessions (7.0.1-7.2.4)

Set top-level `session: false` in `astro.config.mjs` to opt out of sessions. Astro excludes the session runtime and its dependencies from the SSR bundle when no session driver is wired.

### Session cookie IDs (7.2)

Astro requires a UUID in the session cookie before using its value as a storage key.

## Cookie handling

### Partitioned cookies (5.17.0)

Set `partitioned: true` on `Astro.cookies.set()` to scope a cookie to the top-level site. Partitioned cookies require `secure: true`, and cross-site iframe usage typically also sets `sameSite: 'none'`.

```astro
---
Astro.cookies.set('theme', 'dark', {
  partitioned: true,
  secure: true,
  sameSite: 'none',
});
---
```

### Instance cookie consumption (6.3.0)

Use `cookies.consume()` to mark an `AstroCookies` instance as consumed and retrieve its `Set-Cookie` header values. Later calls to `cookies.set()` log a warning, and the static `AstroCookies.consume(cookies)` method is deprecated but still supported for existing adapters.

### Cookie header encoding (7.0.1-7.2.4)

Values made entirely of URL-safe characters now appear without percent-encoding in `Set-Cookie` headers. Encoded values continue to round-trip.

## Content Security Policy

### Policy configuration and migration

**Stable Content Security Policy (6.0.0).**

Move `experimental.csp` to `security.csp`, which accepts `true` or a policy options object. The generated policy now covers Astro's responsive image styles automatically.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({ security: { csp: true } });
```

**Experimental Content Security Policy (5.9.0).**

Enable `experimental.csp` to generate a CSP `<meta>` element with hashes for scripts and styles, including assets loaded dynamically. If the response also sets a `Content-Security-Policy` header, browsers enforce both policies.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  experimental: { csp: true },
});
```

Use the object form of `experimental.csp` to change the hash `algorithm` or add `directives`. In `styleDirective` and `scriptDirective`, `hashes` adds hashes and `resources` replaces the default source list.

### Headers and prerendered pages

**CSP response headers and prerendered pages (5.10.0).**

With `experimental.csp` enabled, on-demand pages send a `Content-Security-Policy` response header, which supports directives such as `frame-ancestors` and `report-uri`. Prerendered pages emit a CSP `<meta>` tag by default and can use headers by updating `@astrojs/netlify` or `@astrojs/vercel` and setting `experimentalStaticHeaders: true` in the adapter options.

```js
import { defineConfig } from 'astro/config';
import netlify from '@astrojs/netlify';

export default defineConfig({
  adapter: netlify({ experimentalStaticHeaders: true }),
  experimental: { csp: true },
});
```

**Prerendered CSP headers with the Node adapter (5.11.0).**

With `experimental.csp` enabled, set `experimentalStaticHeaders: true` on `@astrojs/node` to serve `Content-Security-Policy` as a response header on prerendered pages. Custom adapters can provide this capability through the Adapter API's `experimentalStaticHeaders` feature.

```js
import { defineConfig } from 'astro/config';
import node from '@astrojs/node';

export default defineConfig({
  experimental: { csp: true },
  adapter: node({
    mode: 'standalone',
    experimentalStaticHeaders: true,
  }),
});
```

### CSP scopes for elements and attributes (7.0.1-7.2.4)

In `security.csp.scriptDirective` and `styleDirective`, resource and hash objects accept `kind: 'element'` or `kind: 'attribute'` for the corresponding `-elem` or `-attr` directive. Use `kind: 'default'` or a bare string for `script-src` or `style-src`. Runtime methods such as `context.csp.insertScriptResource()` accept the same objects.

```js
export default {
  security: {
    csp: {
      styleDirective: { resources: [{ resource: "'unsafe-inline'", kind: 'attribute' }] },
    },
  },
};
```

### CSP hashes with inline resources (7.2)

Adding `'unsafe-inline'` as a CSP resource suppresses Astro’s generated hashes for that directive.

### Bundled scripts under strict CSP (2026-11-astro-release-notes)

With `security.csp.scriptDirective.strictDynamic` enabled, Astro adds bundled script hashes to `script-src` and emits an import map with integrity data in the page head. This lets bundled scripts and hydrated islands run under the generated policy.

```js
export default {
  security: { csp: { scriptDirective: { strictDynamic: true } } },
};
```

## Host and origin validation

### Forwarded host, protocol, and port validation (2026-11-astro-release-notes)

Astro validates `X-Forwarded-Host`, `X-Forwarded-Proto`, and `X-Forwarded-Port` together against one `security.allowedDomains` entry, using the server protocol when a forwarded host arrives without a forwarded protocol and requiring an explicit port match to apply a forwarded port. Host headers accept a plain hostname with an optional port, forwarded protocols are limited to HTTP(S), and an entry with the protocol’s default port (`443` for HTTPS or `80` for HTTP) also matches a host with the port omitted.

### Forwarded client addresses (7.0.1-7.2.4)

Behind a reverse proxy, Astro uses `X-Forwarded-For` for `clientAddress` only when `X-Forwarded-Host` matches `security.allowedDomains`.

### Node adapter host validation (2026-10-astro-release-notes)

The Node adapter now validates the request's `Host` header against `security.allowedDomains`.

### Origin-check behavior

**Origin checks by content type (2026-10-astro-release-notes).**

For unsafe requests, `security.checkOrigin` applies when `Content-Type` is absent or is `application/x-www-form-urlencoded`, `multipart/form-data`, or `text/plain`.

**Origin checks with composable routing (7.0.1-7.2.4).**

`security.checkOrigin` applies to Astro Actions and on-demand endpoints regardless of where `astro/hono`’s `middleware()` primitive is registered or whether it is omitted.

**Origin checks behind a development proxy (6.1.0).**

During `astro dev`, `checkOrigin` uses `X-Forwarded-Proto` behind a TLS-terminating reverse proxy so same-origin HTTPS form submissions can pass the origin check.
