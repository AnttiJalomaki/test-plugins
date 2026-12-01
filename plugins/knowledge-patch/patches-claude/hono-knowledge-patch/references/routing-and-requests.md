# Routing and Requests

## Mount migration and path forwarding

### Mount middleware migration

(2026-10-hono-release-notes)

Starting in 4.13.13, replace `app.mount('/legacy', handler)` with `app.all('/legacy/*', mount(handler))` using `mount` from `hono/mount`. The `app.mount()` method is deprecated in v4 and scheduled for removal in v5. [4.13.13 release](https://github.com/honojs/hono/releases/tag/v4.13.13)

```ts
import { Hono } from 'hono'
import { mount } from 'hono/mount'

const app = new Hono()
const handler = (request: Request) => new Response(new URL(request.url).pathname)
app.all('/legacy/*', mount(handler))
```

### Mount path restrictions and forwarding

(2026-11-hono-release-notes)

Starting in 4.13.16, mount paths reject suffix wildcards such as `/assets*` and duplicate parameter names, and 4.13.18 also rejects optional regex parameters. Use 4.13.22 or later for corrected forwarding when a custom `getPath` prepends a prefix and for the `400` response if forwarding would change the path’s meaning. [4.13.16 release](https://github.com/honojs/hono/releases/tag/v4.13.16) · [4.13.18 release](https://github.com/honojs/hono/releases/tag/v4.13.18) · [#5675](https://github.com/honojs/hono/pull/5675)

### Percent-encoded mount paths

(4.12.21)

Starting in 4.12.21, `app.mount()` strips the prefix at the correct position when the mount prefix or request path contains percent-encoded characters, so the mounted app receives the intended path. [GHSA-2gcr-mfcq-wcc3](https://github.com/advisories/GHSA-2gcr-mfcq-wcc3)

### Custom path resolution requires strict routing

(2026-10-hono-release-notes)

Starting in 4.13.14, Hono disallows combining a custom `getPath` with `strict: false`. Use strict routing when supplying a custom path resolver. [#5563](https://github.com/honojs/hono/pull/5563)

## Route introspection and mounted parameters

### Route introspection via `hono/route`

(4.8.0)

Use `matchedRoutes(c)` for the matched handlers and `routePath(c)` for the current route pattern. In a mounted app, `baseRoutePath(c)` gives the base route pattern and `basePath(c)` gives the app's base path.

### Parameters in mounted paths

(routing-best-practices)

In a mounted handler, `routePath(c)` returns the sub-app's local pattern. Use `basePath(c)` to get the mount prefix with parameters filled in from the request. [Mounted route helpers](https://hono.dev/docs/helpers/route#working-with-sub-applications)

```ts
import { Hono } from 'hono'
import { basePath, routePath } from 'hono/route'

const app = new Hono()
const posts = new Hono()

// For GET /acme/posts/123
posts.get('/posts/:id', (c) => c.json({
  pattern: routePath(c), // '/posts/:id'
  prefix: basePath(c), // '/acme'
}))
app.route('/:tenant', posts)
```

### Indexed route matches

(routing-best-practices)

Pass an index to `routePath(c, index)` or `baseRoutePath(c, index)` to inspect a specific match, including middleware. The index follows `Array.prototype.at()` conventions, so `0` selects the first match and `-1` selects the last. [Route helper](https://hono.dev/docs/helpers/route#routepath)

```ts
import { Hono } from 'hono'
import { baseRoutePath, routePath } from 'hono/route'

const app = new Hono()
const api = new Hono()

app.use('/api/*', (c, next) => next())
api.get('/users/:id', (c) => c.json({
  firstPattern: routePath(c, 0), // '/api/*'
  lastBasePattern: baseRoutePath(c, -1), // '/api'
}))
app.route('/api', api)
```

### Regex parameters in mounted base paths

(2026-10-hono-release-notes)

Starting in 4.13.14, the `basePath(c)` route helper follows the router’s matching rules when resolving regex-constrained parameters in a mounted path. [#5498](https://github.com/honojs/hono/pull/5498)

## Methods and dispatch

### QUERY handlers

(4.13.0)

Register a safe, idempotent request with a body using `app.query()`. Read the body through the usual request methods, such as `c.req.json()`. [#5070](https://github.com/honojs/hono/pull/5070)

```ts
import { Hono } from 'hono'

const app = new Hono()
app.query('/search', async (c) => {
  const { term } = await c.req.json<{ term: string }>()
  return c.json(['Ada', 'Grace'].filter((name) => name.includes(term)))
})
```

### Method Not Allowed middleware

(4.13.0)

Register `methodNotAllowed({ app })` from `hono/method-not-allowed` to return 405 when the path matches a registered route but the method does not. The default `Allow` header includes `HEAD` for `GET` routes, and `onMethodNotAllowed(c, methods)` lets you supply a custom response. [#5132](https://github.com/honojs/hono/pull/5132)

```ts
import { Hono } from 'hono'
import { methodNotAllowed } from 'hono/method-not-allowed'

const app = new Hono()
app.use(methodNotAllowed({
  app,
  onMethodNotAllowed: (c, methods) =>
    c.json({ error: 'Method not allowed' }, 405, { Allow: methods.join(', ') }),
}))
app.get('/hello', (c) => c.text('Hello'))
```

### HEAD dispatch through GET routes

(routing-best-practices)

Hono matches HEAD requests against GET routes, bypassing dedicated registrations such as `app.on('HEAD', ...)` and dropping the response body. The GET handler and its middleware still see `c.req.method === 'HEAD'` for method-specific behavior. [HEAD request handling](https://hono.dev/docs/guides/best-practices#understanding-hono-s-head-handling)

```ts
import { Hono } from 'hono'

const app = new Hono()
app.get('/report', (c) => {
  c.header('Content-Type', 'text/plain; charset=UTF-8')
  return c.req.method === 'HEAD' ? c.body(null) : c.text('Report')
})
```

## Router constraints and wildcard matching

### Unsupported route patterns

(4.13.0)

When a route combination is unsupported, `RegExpRouter` can now throw `UnsupportedPathError` during registration. [#5171](https://github.com/honojs/hono/pull/5171)

### RegExpRouter pattern restrictions

(2026-11-hono-release-notes)

After upgrading to 4.13.16, regenerate any `PreparedRegExpRouter` data to pick up the wildcard middleware fix. Custom route patterns that match an empty string now throw `UnsupportedPathError`. [4.13.16 release](https://github.com/honojs/hono/releases/tag/v4.13.16)

### Wildcard route matching

(4.13.0)

In 4.13.3, `TrieRouter` correctly matches suffix wildcards, and `PatternRouter` and `LinearRouter` respect path boundaries when matching wildcard prefixes. In 4.13.4, `RegExpRouter` attaches wildcard middleware to the matching routes. [#5236](https://github.com/honojs/hono/pull/5236) · [#5252](https://github.com/honojs/hono/pull/5252) · [#5266](https://github.com/honojs/hono/pull/5266)

### Empty LinearRouter path parameters

(2026-09-hono-release-notes)

Starting in 4.13.9, `LinearRouter` requires a nonempty path segment for a path parameter. [#5373](https://github.com/honojs/hono/pull/5373)

### Duplicate TrieRouter parameters

(2026-10-hono-release-notes)

Starting in 4.13.14, `TrieRouter` keeps the first captured value when a route has repeated parameter names. [#5423](https://github.com/honojs/hono/pull/5423)

### Routing security update

(2026-11-hono-release-notes)

Use 4.13.23 or later for TrieRouter with arbitrary HTTP method names, Bun behind a path-filtering reverse proxy, or `except()` with alternation in a route parameter constraint. In this release, each alternative must match the complete parameter in both `except()` and TrieRouter constraints. [4.13.23 release](https://github.com/honojs/hono/releases/tag/v4.13.23)

## Request body reuse and parsing

### Cloning a consumed request

(4.10.0)

Use `cloneRawRequest` from `hono/request` with `c.req` to obtain a raw `Request` with a readable body after a validator or middleware has consumed the body through Hono. [#4382](https://github.com/honojs/hono/pull/4382)

```ts
import { Hono } from 'hono'
import { cloneRawRequest } from 'hono/request'

const app = new Hono()
app.post('/api', async (c) => {
  await c.req.json()
  const clonedRequest = await cloneRawRequest(c.req)
  return c.text(await clonedRequest.text())
})
```

### Cloning JSON and form bodies

(4.13.0)

Starting in 4.13.4, `cloneRawRequest()` serializes cached JSON into the cloned body and drops the stale `Content-Length` when reconstructing `FormData`. [#5288](https://github.com/honojs/hono/pull/5288) · [#5282](https://github.com/honojs/hono/pull/5282)

### Media type on repeated body reads

(2026-09-hono-release-notes)

Starting in 4.13.8, Hono preserves the original request media type when a body reader reuses a cached request body. [#5366](https://github.com/honojs/hono/pull/5366)

### Dot-notation body parsing

(4.13.0)

Use 4.13.5 or later with `parseBody({ dot: true })` to bound the expansion of dot-separated field names. [4.13.5 release](https://github.com/honojs/hono/releases/tag/v4.13.5)

## Query parsing and request maps

### Invalid query parameters

(4.8.0)

Request query parsing now tolerates invalid parameters without raising an exception.

### Query parsing at URL fragments

(4.13.0)

Use 4.13.5 or later when using the cache middleware or a proxy or WAF that inspects query strings. Hono's query parser now stops at the URL fragment. [4.13.5 release](https://github.com/honojs/hono/releases/tag/v4.13.5)

### Order of encoded duplicate query parameters

(2026-10-hono-release-notes)

Starting in 4.13.14, query parsing preserves the original order of repeated parameters when percent-encoding is involved. [#5495](https://github.com/honojs/hono/pull/5495)

### Request maps without prototypes

(4.12.0)

Starting in 4.12.32, parsed query, header, and route parameter maps have a null prototype. Use `Object.hasOwn(c.req.query(), 'page')` to check for a key. [#5161](https://github.com/honojs/hono/pull/5161)

### Unix-socket URLs

(4.8.0)

Hono recognizes the `http+unix:` scheme for HTTP URLs over Unix-domain sockets.

## Context and response access

### Public Context class

(4.12.0)

Starting in 4.12.23, `import { Context } from 'hono'` gives you the runtime class, including for `instanceof Context` checks. [#4543](https://github.com/honojs/hono/pull/4543)

### Symbol context keys

(4.13.0)

Starting in 4.13.6, the fallback overloads for `c.set()` and `c.get()` accept symbol keys. For example, with `const key = Symbol('traceId')`, store and retrieve a value with `c.set(key, traceId)` and `c.get(key)`. [#5300](https://github.com/honojs/hono/pull/5300)

### Blob response bodies

(2026-09-hono-release-notes)

Starting in 4.13.10, TypeScript accepts a `Blob` passed to `c.body()`, as in `c.body(new Blob(['hello'], { type: 'text/plain' }))`. [#5446](https://github.com/honojs/hono/pull/5446)

### Response headers after body consumption

(2026-11-hono-release-notes)

Starting in 4.13.15, middleware can call `c.header()` after the response body has already been consumed. [#5587](https://github.com/honojs/hono/pull/5587)

## Trailing slashes

### Trailing-slash redirects on wildcard routes

(4.12.0)

Pass `trimTrailingSlash({ alwaysRedirect: true })` to redirect before a matching handler runs, including a wildcard handler that would otherwise serve the URL with the slash. Starting in 4.12.13, the trailing-slash middleware also accepts a `skip` option for exempting requests. [#4658](https://github.com/honojs/hono/pull/4658) · [#4862](https://github.com/honojs/hono/pull/4862)
