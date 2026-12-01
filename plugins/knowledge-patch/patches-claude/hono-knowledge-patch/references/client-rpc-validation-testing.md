# Client, RPC, Validation, and Testing

## Response parsing and inferred types

### RPC client method types

(4.11.0)

In 4.11.5, `ClientRequest` drops `$all`. Call the concrete method, such as `$get()` or `$post()`, in the RPC client. [#4611](https://github.com/honojs/hono/pull/4611)

### RPC response parsing

(4.9.0)

Pass an `hc` call to `parseResponse` from `hono/client` to get the body parsed according to its `Content-Type`. A non-OK HTTP response throws a `DetailedError`. [#4314](https://github.com/honojs/hono/pull/4314)

```ts
import { parseResponse } from 'hono/client'

const body = await parseResponse(client.hello.$get())
```

### Middleware responses in RPC types

(4.10.0)

When middleware registered inline with a route returns a typed response, the `hc` client includes it in the response union alongside the final handler's response. Check `res.status` to narrow the body type. [#4393](https://github.com/honojs/hono/pull/4393)

```ts
import { Hono } from 'hono'
import { hc } from 'hono/client'

const app = new Hono()
const routes = app.get(
  '/',
  async (c, next) => {
    if (c.req.header('X-Preview') !== '1') {
      return c.json({ error: 'Preview disabled' }, 403)
    }
    await next()
  },
  (c) => c.json({ message: 'Preview ready' }, 200)
)

const res = await hc<typeof routes>('/').index.$get()
if (res.status === 403) {
  console.log((await res.json()).error)
} else if (res.status === 200) {
  console.log((await res.json()).message)
}
```

### Typed custom 404 responses

(4.11.0)

Augment `NotFoundResponse` in the `hono` module and register a matching `app.notFound()` handler. When a route returns `c.notFound()`, its RPC response type includes the declared 404 body. [#4518](https://github.com/honojs/hono/pull/4518)

```ts
import { Hono, type TypedResponse } from 'hono'

declare module 'hono' {
  interface NotFoundResponse extends Response, TypedResponse<{ error: string }, 404, 'json'> {}
}

const app = new Hono()
  .get('/posts/:id', (c) =>
    c.req.param('id') === '1' ? c.json({ title: 'Hello' }, 200) : c.notFound()
  )
  .notFound((c) => c.json({ error: 'Post not found' }, 404))
```

### Global RPC response types

(4.12.0)

Use `ApplyGlobalResponse` to declare responses from `app.onError()` or global middleware across the RPC client. The type helper is exported from `hono/client` in 4.12.1, and 4.12.4 fixes preservation of the route schema. [#4556](https://github.com/honojs/hono/pull/4556) · [#4743](https://github.com/honojs/hono/pull/4743) · [#4777](https://github.com/honojs/hono/pull/4777)

```ts
import { Hono } from 'hono'
import { hc, type ApplyGlobalResponse } from 'hono/client'

const app = new Hono()
  .get('/users', (c) => c.json({ users: ['Ada'] }, 200))
  .onError((err, c) => c.json({ error: err.message }, 500))

type AppType = ApplyGlobalResponse<typeof app, { 500: { json: { error: string } } }>
const client = hc<AppType>('https://api.example.com')
```

### RPC responses by status

(4.12.0)

Starting in 4.12.9, use `PickResponseByStatusCode` from `hono/client` to select the response type for a particular status, as in `PickResponseByStatusCode<Awaited<ReturnType<typeof client.users.$get>>, 200>`. [#4791](https://github.com/honojs/hono/pull/4791)

### Pathless handler inference

(4.11.0)

A chain such as `app.get('/posts', middleware).get(handler)` now infers the final handler's response on the current route path. [#4552](https://github.com/honojs/hono/pull/4552)

### Recursive and optional JSON response types

(2026-11-hono-release-notes)

Starting in 4.13.19, `JSONParsed` stops expanding when it reaches a recursive JSON type. Starting in 4.13.20, it preserves optional properties. [#5645](https://github.com/honojs/hono/pull/5645) · [#5664](https://github.com/honojs/hono/pull/5664)

### RPC types across TypeScript projects

(rpc-and-validation)

When the server and client are separate TypeScript projects, add a project reference from the client to the server project that exports `AppType` so the client can consume the inferred route types. [TypeScript project references](https://hono.dev/docs/guides/rpc#typescript-project-references)

## URLs, path parameters, and query serialization

### Exact RPC client URL types

(4.11.0)

Pass the absolute base URL as the second type argument to `hc` to preserve the protocol, host, and route path in the type returned by `$url()`. [#4502](https://github.com/honojs/hono/pull/4502)

```ts
import { Hono } from 'hono'
import { hc } from 'hono/client'

const app = new Hono().get('/api/posts', (c) => c.text('Posts'))
const client = hc<typeof app, 'https://api.example.com'>('https://api.example.com')
const url = client.api.posts.$url()
```

### RPC client path generation

(4.12.0)

Use `$path()` on an `hc` route to produce a string containing the path and any query string. Pass `param` and `query` as you would with `$url()`. [#4636](https://github.com/honojs/hono/pull/4636)

```ts
const client = hc<typeof app>('https://api.example.com')
const path = client.posts[':id'].$path({ param: { id: '123' } }) // '/posts/123'
```

### Slashes in RPC path parameters

(rpc-and-validation)

`hc` inserts `param` values without URL-encoding them. Use `encodeURIComponent()` to keep a value containing `/` in a single path segment, or use a server route such as `:path{.+}` when the parameter should span segments. [RPC path parameters](https://hono.dev/docs/guides/rpc#include-slashes)

```ts
import { Hono } from 'hono'
import { hc } from 'hono/client'

const app = new Hono()
  .get('/posts/:id', (c) => c.text(c.req.param('id')))
  .get('/files/:path{.+}', (c) => c.text(c.req.param('path')))
const client = hc<typeof app>('https://api.example.com')

await client.posts[':id'].$get({ param: { id: encodeURIComponent('123/456') } })
await client.files[':path'].$get({ param: { path: 'reports/annual.pdf' } })
```

### RPC path parameter values

(4.13.0)

Starting in 4.13.3, the RPC client preserves literal dollar sequences in route parameter values. Starting in 4.13.6, both `$url()` and `$path()` also preserve a parameter whose value is `index`. [#5227](https://github.com/honojs/hono/pull/5227) · [#5297](https://github.com/honojs/hono/pull/5297)

### RPC clients with relative base URLs

(2026-11-hono-release-notes)

Use 4.13.21 or later with relative `hc` base URLs so route parameter values cannot change the destination host. [4.13.21 release](https://github.com/honojs/hono/releases/tag/v4.13.21)

### Custom RPC query serialization

(4.11.0)

Set `buildSearchParams` in the `hc` options to convert the query object to a `URLSearchParams`. For example, serialize a list as repeated bracketed keys when the server expects `tag[]=a&tag[]=b`. [#4535](https://github.com/honojs/hono/pull/4535)

```ts
const client = hc<AppType>('https://api.example.com', {
  buildSearchParams(query) {
    const params = new URLSearchParams()
    for (const [key, value] of Object.entries(query)) {
      if (Array.isArray(value)) {
        for (const item of value) params.append(`${key}[]`, item)
      } else if (value !== undefined) {
        params.set(key, value)
      }
    }
    return params
  },
})
```

### RPC WebSocket query serialization

(4.13.0)

Starting in 4.13.4, `$ws()` uses the client’s custom `buildSearchParams` function and omits undefined query values. [#5256](https://github.com/honojs/hono/pull/5256)

## Request options, headers, and body serialization

### RPC request option precedence

(rpc-and-validation)

Pass Fetch options such as `{ init: { signal } }` in the second argument to a client call. The `init` fields take precedence over Hono's generated request options, so `init.headers` replaces the assembled headers, including any generated `Content-Type`. [RPC request options](https://hono.dev/docs/guides/rpc#init-option)

### RPC header factories

(4.12.0)

Starting in 4.12.29, headers returned from the RPC client's `headers` function are merged with per-request headers. [#5092](https://github.com/honojs/hono/pull/5092)

### Class instances in RPC request options

(2026-11-hono-release-notes)

Starting in 4.13.20, the RPC client preserves class instances such as `Headers` when merging `init` options. [#5650](https://github.com/honojs/hono/pull/5650)

### Undefined RPC form fields

(4.12.0)

The RPC client's FormData serialization omits fields whose value is `undefined`. [#4732](https://github.com/honojs/hono/pull/4732)

### RPC request serialization

(4.13.0)

In 4.13.2, the RPC client sends falsy JSON bodies such as `false` and `0` and correctly serializes multiple cookies on one request. In 4.13.4, it omits undefined header and cookie values as well as undefined entries in query and form arrays. [#5215](https://github.com/honojs/hono/pull/5215) · [#5202](https://github.com/honojs/hono/pull/5202) · [#5244](https://github.com/honojs/hono/pull/5244) · [#5272](https://github.com/honojs/hono/pull/5272) · [#5280](https://github.com/honojs/hono/pull/5280)

## Validation and in-process testing

### Content types for body validators

(rpc-and-validation)

The `json` and `form` validators pass `{}` to the validation callback when the request lacks a matching `Content-Type`. Set the header explicitly in `app.request()` tests that send a JSON string. [Manual validation](https://hono.dev/docs/guides/validation#manual-validator)

```ts
import { Hono } from 'hono'
import { validator } from 'hono/validator'

const app = new Hono().post(
  '/posts',
  validator('json', (value) => value),
  (c) => c.json(c.req.valid('json'))
)

const res = await app.request('/posts', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ title: 'Hello' }),
})
console.log(await res.json()) // { title: 'Hello' }
```

### Content-Type parameters in body validators

(2026-11-hono-release-notes)

Starting in 4.13.18, `validator('json')` and `validator('form')` select the parser by media type alone, so formatting differences in `Content-Type` parameters no longer affect whether validation sees the request body. [4.13.18 release](https://github.com/honojs/hono/releases/tag/v4.13.18)

### Header keys in validators

(rpc-and-validation)

Use lowercase keys in header validators. A `validator('header', ...)` callback reads `Idempotency-Key` through `value['idempotency-key']`. [Manual validation](https://hono.dev/docs/guides/validation#manual-validator)

### Literal unions in validator inputs

(4.11.0)

Starting in 4.11.2, validator input inference preserves literal unions such as `'asc' | 'desc'`, so RPC input types can retain the allowed values. [#4583](https://github.com/honojs/hono/pull/4583)

### RPC input types from Typia, TypeBox, and ArkType

(hono-blog-hono-rpc-current)

Use the corresponding Hono validation middleware on a route to infer typed request inputs in `hc` from a Typia, TypeBox, or ArkType schema.

### Client options in tests

(4.8.0)

`testClient()` accepts `hc()` client options when creating the in-process RPC client.
