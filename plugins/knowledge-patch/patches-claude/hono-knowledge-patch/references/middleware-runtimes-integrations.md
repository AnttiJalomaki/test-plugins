# Middleware, Runtimes, and Integrations

## Runtime adapter migration and access

### Standalone runtime adapter packages

(2026-09-hono-release-notes)

Starting in 4.13.10, install the adapter separately and switch its imports to `@hono/bun`, `@hono/deno`, `@hono/cloudflare-workers`, `@hono/aws-lambda`, `@hono/lambda-edge`, `@hono/netlify`, `@hono/vercel`, or `@hono/service-worker`. The `hono/<adapter>` imports still work in v4, are deprecated, and are scheduled for removal in v5. [4.13.10 release](https://github.com/honojs/hono/releases/tag/v4.13.10)

`@hono/bun` ships as ESM only, and `@hono/deno` is also available on JSR. The migration path for the deprecated `hono/cloudflare-pages` adapter is Workers with static assets. [4.13.10 release](https://github.com/honojs/hono/releases/tag/v4.13.10)

```diff
- import { serveStatic } from 'hono/bun'
+ import { serveStatic } from '@hono/bun'
```

### Adapter peer dependencies for Hono 5

(2026-10-hono-release-notes)

The 4.13.14 release widens the adapters’ `hono` peer dependency range to accept Hono v5 prereleases. [#5537](https://github.com/honojs/hono/pull/5537)

### Service Worker startup

(4.8.0)

`app.fire()` is deprecated. Import `fire` from `hono/service-worker` and call `fire(app)` to register the app as the Service Worker request handler.

### Bun server access

(4.11.0)

Starting in 4.11.6, import `getBunServer` from `hono/bun` and call `getBunServer(c)` in a request handler to access the Bun server instance. [#4626](https://github.com/honojs/hono/pull/4626)

### Connection information on hosted adapters

(4.12.0)

Import `getConnInfo` from `hono/aws-lambda`, `hono/cloudflare-pages`, or `hono/netlify` and read `getConnInfo(c).remote.address` in a handler. The Lambda adapter supports API Gateway v1, API Gateway v2, and ALB. [#4649](https://github.com/honojs/hono/pull/4649)

### Lambda binary response types

(4.9.0; 2026-09-hono-release-notes)

The Lambda adapter lets you mark a response `Content-Type` as binary. Use this for binary payloads served with a custom media type. [#4250](https://github.com/honojs/hono/pull/4250)

Starting in 4.13.9, the Lambda adapter treats binary archive media types ending in `+xml` as binary. Lambda@Edge uses the same content-type detection as the Lambda adapter. [#5424](https://github.com/honojs/hono/pull/5424) · [#5426](https://github.com/honojs/hono/pull/5426)

### Empty Lambda query parameters

(2026-09-hono-release-notes)

Starting in 4.13.9, the Lambda adapter preserves query parameters with empty values when converting an event to a request. [#5292](https://github.com/honojs/hono/pull/5292)

### Execution context properties

(4.8.0)

The `ExecutionContext` type exposes `props`, accessible in handlers through `c.executionCtx.props`.

### Cloudflare Worker exports in Hono types

(4.12.0)

Use `c.executionCtx.exports` to access Worker module exports. Augment `ExecutionContext` with Wrangler's generated `Cloudflare.Exports` type. [#4719](https://github.com/honojs/hono/pull/4719)

```ts
import 'hono'

declare module 'hono' {
  interface ExecutionContext {
    readonly exports: Cloudflare.Exports
  }
}
```

### Logger color on Workers

(4.8.0)

On Workers, the middleware from `hono/logger` honors `NO_COLOR` to disable colored output.

## WebSocket runtime behavior and types

### Direct Bun WebSocket exports

(4.9.0)

Import `upgradeWebSocket` and `websocket` directly from the Bun adapter. Use `upgradeWebSocket` for the route and pass `websocket` to the Bun server. [#4242](https://github.com/honojs/hono/pull/4242)

### Bun WebSocket handler errors

(2026-11-hono-release-notes)

Starting in 4.13.19, the Bun adapter passes exceptions thrown by WebSocket event handlers to the WebSocket `onError` callback. [#5620](https://github.com/honojs/hono/pull/5620)

### WebSocket types without the DOM library

(2026-11-hono-release-notes)

Starting in 4.13.20, the WebSocket helper works in TypeScript projects that omit the DOM library from `tsconfig.json`. [#5653](https://github.com/honojs/hono/pull/5653)

## Static files and MIME lookup

### Literal percent signs in static-file paths

(2026-09-hono-release-notes)

The 4.13.11 security update makes `serveStatic()` reject paths that still contain `%` after decoding. This applies to `hono/serve-static` and the Bun, Deno, and Workers adapters built on it. The fix also ships in `@hono/node-server` 2.1.3. [4.13.11 release](https://github.com/honojs/hono/releases/tag/v4.13.11)

To serve filenames that contain a literal `%`, set `serveStatic({ root: './public', allowPercentInPath: true })`. [4.13.11 release](https://github.com/honojs/hono/releases/tag/v4.13.11)

### Static-file route consistency with literal percent signs

(2026-11-hono-release-notes)

Starting in 4.13.18, when `allowPercentInPath` is enabled, `serveStatic()` returns `404` if decoding would make the file path differ from the path Hono routed. [4.13.18 release](https://github.com/honojs/hono/releases/tag/v4.13.18)

### Static file request methods

(2026-10-hono-release-notes)

Starting in 4.13.14, `serveStatic()` serves files only for `GET` and `HEAD` requests. [#5514](https://github.com/honojs/hono/pull/5514)

### Precompressed file negotiation

(2026-10-hono-release-notes)

Starting in 4.13.14, `serveStatic()` uses the request’s `Accept-Encoding` quality values to choose among available precompressed files. [#5436](https://github.com/honojs/hono/pull/5436)

### Web app manifest MIME lookup

(4.8.0)

Hono's MIME lookup recognizes the `.webmanifest` extension.

## Cache keys, eligibility, and availability

### QUERY caching and cache-key migration

(4.13.0)

`cache()` caches QUERY responses using a SHA-256 digest of the request body and its representation metadata as part of the key. Keys for all methods, including GET, now use `/.hono/cache?__hono_cache_key=...`, so update purge logic that looks up entries by the original URL and expect cache misses for entries stored before the upgrade. [#5119](https://github.com/honojs/hono/pull/5119)

### Cacheable response statuses

(4.8.0)

Pass `cacheableStatusCodes: [200, 404]` in the options to `cache()` from `hono/cache` to make both successful and not-found responses eligible for caching.

### Cache exclusions

(4.11.0)

Starting in 4.11.7, `hono/cache` skips responses with `Cache-Control: private` or `no-store`, including on Deno, Bun, and Node.js. [4.11.7 release](https://github.com/honojs/hono/releases/tag/v4.11.7)

### Cache variation by request headers

(4.12.0)

Starting in 4.12.19, `cache()` incorporates values of the configured `vary` headers into the cache key. The 4.12.18 security update skips caching responses that vary on `Authorization` or `Cookie`. [#4915](https://github.com/honojs/hono/pull/4915) · [4.12.18 release](https://github.com/honojs/hono/releases/tag/v4.12.18)

### Cache API availability

(4.12.0)

Starting in 4.12.13, set `onCacheNotAvailable` in `cache()` to handle runtimes without the Cache API. [#4876](https://github.com/honojs/hono/pull/4876)

## ETag generation and conditional responses

### Conditional requests for QUERY

(4.13.0)

`etag()` returns 304 for QUERY requests with a matching `If-None-Match` tag. Starting in 4.13.1, the non-wildcard case skips unsafe methods and error responses. [#5111](https://github.com/honojs/hono/pull/5111) · [#5196](https://github.com/honojs/hono/pull/5196)

### ETag generation for streamed responses

(4.13.3)

When `etag()` computes a tag for a streamed response, it copies pending bytes so later changes to the stream buffer cannot alter the bytes used to compute the tag. [4.13.3 release](https://github.com/honojs/hono/releases/tag/v4.13.3)

### Header filtering on ETag 304 responses

(4.13.3)

When `etag()` returns a 304 response, it consistently removes all headers excluded by its 304 response filter. [4.13.3 release](https://github.com/honojs/hono/releases/tag/v4.13.3)

### Case-insensitive retention of ETag response headers

(2026-09-hono-release-notes)

Starting in 4.13.12, `etag()` matches configured header names case-insensitively when retaining them on a 304 response. [#5475](https://github.com/honojs/hono/pull/5475)

## Compression and response formatting

### Compression content filtering

(4.12.0)

Starting in 4.12.23, set `contentTypeFilter` to choose which media types the middleware compresses, for example `compress({ contentTypeFilter: (type) => type?.startsWith('text/') ?? false })`. Import `COMPRESSIBLE_CONTENT_TYPE_REGEX` from `hono/compress` to reuse the default media-type matching in your filter. [#4961](https://github.com/honojs/hono/pull/4961)

### Compression response variation

(4.13.0)

The compression middleware now sets `Vary: Accept-Encoding` on negotiated responses, so shared caches can distinguish encoding variants. [#5137](https://github.com/honojs/hono/pull/5137)

### Compression headers on HEAD responses

(2026-11-hono-release-notes)

Starting in 4.13.20, `compress()` sends the negotiated compression headers on `HEAD` responses. [#5651](https://github.com/honojs/hono/pull/5651)

### Forced pretty JSON

(4.11.0)

Use `prettyJSON({ force: true })` from `hono/pretty-json` to format JSON responses even when the request omits `?pretty`. [#4531](https://github.com/honojs/hono/pull/4531)

### Pretty printing structured JSON

(4.13.0)

Starting in 4.13.3, `prettyJSON()` can format responses with a `+json` media type, such as `application/problem+json`. [#5226](https://github.com/honojs/hono/pull/5226)

### Unparseable JSON responses

(2026-09-hono-release-notes)

Starting in 4.13.9, `prettyJSON()` leaves an unparseable JSON response intact. [#5377](https://github.com/honojs/hono/pull/5377)

## Media and locale negotiation

### Progressive locale lookup

(4.12.0)

`languageDetector({ supportedLanguages: ['en', 'ja'], fallbackLanguage: 'en' })` can match `ja-JP` to `ja` by progressively dropping locale subtags. It uses the configured fallback when lookup finds no supported locale. [#4717](https://github.com/honojs/hono/pull/4717)

### Media-type matching

(4.13.0)

Starting in 4.13.4, the default matcher in `hono/accepts` supports wildcard media types and orders matches by specificity. [#5255](https://github.com/honojs/hono/pull/5255)

### Accept header matching

(2026-09-hono-release-notes)

Starting in 4.13.8, `accepts()` and language negotiation skip entries with `q=0`. The quality parser treats the `q` parameter name case-insensitively and clamps negative values to zero. Starting in 4.13.9, media types and language tags match case-insensitively. [4.13.8 release](https://github.com/honojs/hono/releases/tag/v4.13.8) · [4.13.9 release](https://github.com/honojs/hono/releases/tag/v4.13.9)

### Quality values for exact media types

(2026-11-hono-release-notes)

Starting in 4.13.17, `accepts()` uses the exact match’s quality value when a subtype wildcard also matches that media type. [#5427](https://github.com/honojs/hono/pull/5427)

## Middleware composition and proxying

### Short-circuit responses from `some()`

(2026-09-hono-release-notes)

Starting in 4.13.12, `some()` returns the `Response` from a middleware that short-circuits the chain. [#5391](https://github.com/honojs/hono/pull/5391)

### Boolean conditions in `every()`

(2026-11-hono-release-notes)

Starting in 4.13.19, a condition that returns `true` in `every()` from `hono/combine` advances to the next entry in the chain. [#5392](https://github.com/honojs/hono/pull/5392)

### Overriding a request to GET or HEAD

(2026-11-hono-release-notes)

Starting in 4.13.19, method-override middleware drops the incoming body when dispatching a request with an overridden method of `GET` or `HEAD`. [#5641](https://github.com/honojs/hono/pull/5641)

### Proxy hop-by-hop headers

(4.10.0)

The proxy strips hop-by-hop headers when forwarding messages, including fields named by the `Connection` header, following RFC 9110. [#4459](https://github.com/honojs/hono/pull/4459)

## MCP and crawler integrations

### Streamable HTTP MCP endpoints

(4.8.0)

For a stateless MCP endpoint, connect an SDK `McpServer` to the `StreamableHTTPTransport` from `@hono/mcp` and pass the Hono context to `handleRequest(c)`.

```ts
import { Hono } from 'hono'
import { StreamableHTTPTransport } from '@hono/mcp'
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js'

const app = new Hono()

app.all('/mcp', async (c) => {
  const server = new McpServer({ name: 'example', version: '1.0.0' })
  const transport = new StreamableHTTPTransport()
  await server.connect(transport)
  return transport.handleRequest(c)
})
```

### User-agent blocking

(4.8.0)

Apply `uaBlocker({ blocklist: ['ForbiddenBot'] })` from `@hono/ua-blocker` to reject matching user agents. Import `aiBots` from `@hono/ua-blocker/ai-bots` and use it as the blocklist to block the package's listed AI crawlers.

### Robots.txt for AI crawlers

(4.8.0-release-capture)

Mount the `useAiRobotsTxt()` middleware at `/robots.txt` with `app.use('/robots.txt', useAiRobotsTxt())` to serve directives that discourage AI crawlers. [4.8.0 release notes](https://github.com/honojs/hono/releases/tag/v4.8.0#ua-blocker-middleware)

## Third-party integrations

### Effect Schema request validation

(hono-docs-middleware-third-party-current)

Hono's middleware repository provides `effect-validator` for validating requests with Effect Schema. [Effect Schema Validator](https://github.com/honojs/middleware/tree/main/packages/effect-validator)

### Swagger Editor

(hono-docs-middleware-third-party-current)

Add an OpenAPI definition editor to a Hono app through the `swagger-editor` integration. [Swagger Editor](https://github.com/honojs/middleware/tree/main/packages/swagger-editor)

### Bun and esbuild transpilers

(hono-docs-middleware-third-party-current)

Hono provides transpiler middleware backed by either Bun or esbuild. [Bun Transpiler](https://github.com/honojs/middleware/tree/main/packages/bun-transpiler) · [esbuild Transpiler](https://github.com/honojs/middleware/tree/main/packages/esbuild-transpiler)

### Qwik City adapter

(hono-docs-middleware-third-party-current)

Use the `qwik-city` integration to serve a Qwik City app through Hono. [Qwik City](https://github.com/honojs/middleware/tree/main/packages/qwik-city)

### React integrations

(hono-docs-middleware-third-party-current)

Hono's middleware repository provides `react-compat` for React compatibility and `react-renderer` for rendering React components. [React Compatibility](https://github.com/honojs/middleware/tree/main/packages/react-compat) · [React Renderer](https://github.com/honojs/middleware/tree/main/packages/react-renderer)

### GlideMQ queue endpoints

(hono-docs-middleware-third-party-current)

The GlideMQ Hono integration exposes message queues through a REST API and server-sent events. [GlideMQ](https://github.com/avifenesh/glidemq-hono)

### Intlayer internationalization

(hono-docs-middleware-third-party-current)

Intlayer has a Hono integration for internationalization. [Intlayer i18n](https://intlayer.org/doc/environment/hono)

### Request idempotency middleware

(hono-docs-middleware-third-party-current)

Hono Idempotency supports Stripe-style idempotency keys. The `idempot-js` middleware supports Redis, PostgreSQL, MySQL, and SQLite as storage backends. [Hono Idempotency](https://github.com/paveg/hono-idempotency) · [idempot-js](https://js.idempot.dev/)

### jsonv-ts integration

(hono-docs-middleware-third-party-current)

`jsonv-ts` provides validation, OpenAPI, and MCP support for Hono. [jsonv-ts](https://github.com/dswbx/jsonv-ts)

### StitchAPI integration

(hono-docs-middleware-third-party-current)

StitchAPI's Hono integration supports typed API calls and server-sent events. [StitchAPI](https://github.com/rejifald/StitchAPI/tree/main/packages/hono)
