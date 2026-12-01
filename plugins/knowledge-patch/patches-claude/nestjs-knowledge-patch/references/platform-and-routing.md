# Platform and Routing

## HTTP adapters, listening, rendering, and tests

### Native Node.js HTTP adapter

Source: `2026-10-nestjs-core-release-notes`.

Version 12.3.0 adds `@nestjs/platform-node`, an HTTP platform adapter built on Node.js’s native HTTP server. [12.3.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.3.0)

### Application type inference from adapters

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.6.0, `await NestFactory.create(AppModule, new FastifyAdapter())` infers `NestFastifyApplication`. The Express and Node adapters also infer their application types, and custom adapters supply their application type as the fourth generic argument of `AbstractHttpAdapter`. [Adapter type inference](https://github.com/nestjs/nest/pull/18623)

### Fastify sockets and listen backlog

Source: `2026-10-nestjs-core-release-notes`.

A Fastify-backed Nest application can listen on a Unix socket with `app.listen({ path: '/tmp/nest.sock' })` in 12.1.3 and on an existing file descriptor with `app.listen({ fd: 3 })` in 12.3.0. [Socket path support](https://github.com/nestjs/nest/pull/18053) · [File descriptor support](https://github.com/nestjs/nest/pull/18226)

Source: `2026-11-nestjs-core-release-notes-2`.

In 12.6.3, `app.listen(port, host, backlog)` forwards the third argument as the Fastify listen backlog. [Fastify listen arguments](https://github.com/nestjs/nest/pull/18736)

### HTTP connection shutdown

Source: `2026-09-nestjs-core-release-notes`.

Starting in 12.1.0, the Fastify adapter honors the Nest application option `forceCloseConnections` when initializing its HTTP server. [Fastify shutdown option](https://github.com/nestjs/nest/pull/17824)

Source: `12.0.0`.

The Express adapter drains in-flight requests during shutdown.

### View rendering

Source: `2026-11-nestjs-core-release-notes-1`.

The Node adapter supports shared view locals and rendering with Eta, LiquidJS, and art-template in 12.4.0. In 12.5.1 it renders Nunjucks views through a Nunjucks `Environment`. [Shared locals](https://github.com/nestjs/nest/pull/18396) · [Template engines](https://github.com/nestjs/nest/pull/18395) · [Nunjucks rendering](https://github.com/nestjs/nest/pull/18509)

Source: `2026-11-nestjs-core-release-notes-2`.

In 12.6.3, `httpAdapter.render()` accepts the raw Fastify response received by middleware and its exception filters. [Raw response rendering](https://github.com/nestjs/nest/pull/18719)

### In-process HTTP tests on the Node adapter

Source: `2026-11-nestjs-core-release-notes-1`.

The Node adapter adds `inject()` in 12.4.1 so tests can send requests without opening a listening socket. Starting in 12.6.0, both Node and Fastify injection return an empty body for `HEAD` requests and for 204 and 304 responses. [Node request injection](https://github.com/nestjs/nest/pull/18435) · [Injection response handling](https://github.com/nestjs/nest/pull/18570)

## Route declarations, conflicts, prefixes, and versioning

### Express wildcard and route-string syntax

Source: `11.0-migration`.

NestJS 11 automatically converts legacy wildcard patterns such as `@Get('users/*')` and `forRoutes('*')` for Express 5. Use `@Get('users/*splat')` for paths below `users` and `forRoutes('{*splat}')` for middleware that also runs on the root path.

Source: `11-announcement`.

Escape literal route characters such as `(`, `)`, `[`, `]`, `?`, `+`, and `!` with a backslash. Quote parameter names that are invalid JavaScript identifiers, as in `:"user-id"`.

```typescript
@Get('reports\\(draft\\)/:"user-id"')
findDraft(@Param('user-id') userId: string) {
  return userId;
}
```

### Fastify middleware wildcard syntax

Source: `11.0-migration`.

Fastify controller routes keep their wildcard syntax. For middleware registered through `MiddlewareConsumer`, migrate `forRoutes('(.*)')` to `forRoutes('*splat')`. NestJS 11 automatically converts the legacy middleware pattern.

Source: `2026-11-nestjs-core-release-notes-1`.

On Fastify 11.2.11, use `forRoutes('{*path}')` to include `/` in a wildcard middleware registration. After the `@fastify/middie` update in this release, `*path` matches only subpaths. [11.2.11 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.11)

### HTTP method support

Source: `11.0.0`.

The common, core, and Fastify packages recognize WebDAV HTTP methods, so Fastify applications can route requests using those methods.

Source: `11.2.0`.

NestJS supports the HTTP `QUERY` method (RFC 10008) in controller routes on Fastify. Select it with `RequestMethod.QUERY`.

```typescript
import { Controller, RequestMapping, RequestMethod } from '@nestjs/common';

@Controller('items')
export class ItemsController {
  @RequestMapping({ path: 'search', method: RequestMethod.QUERY })
  search() {
    return [];
  }
}
```

Source: `2026-11-nestjs-core-release-notes-1`.

Starting in 12.5.0 and 11.2.10, `@All()` on Fastify includes `SEARCH` and WebDAV methods. Declaring both `@All()` and a dedicated handler for one of those methods on the same path fails startup in either declaration order. [Fastify route methods](https://github.com/nestjs/nest/commit/a1695d18ead1fea97b204968817d281154a2f558) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### Legacy route conversion and diagnostics

Source: `11.1.x-selected`.

Starting in 11.1.28, legacy-route warnings include the converted pattern you can use to update the original route declaration.

Source: `11.2.0`.

Legacy route conversion handles consecutive wildcard segments, such as those in `/files/*/*/details`.

### Route conflict policy and resolution

Source: `12.0.0`.

Set `routeConflictPolicy` to report duplicate and shadowed routes. On order-sensitive adapters, opt into `routeResolutionStrategy: 'specificity'` to prioritize static routes such as `me` over parameterized routes such as `:id`.

```typescript
const app = await NestFactory.create(AppModule, {
  routeConflictPolicy: { duplicate: 'error', shadow: 'warn' },
  routeResolutionStrategy: 'specificity',
});
```

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.6.0, route-conflict diagnostics treat string hosts as patterns and can report overlapping host-qualified routes, such as `:tenant.example.com` and `admin.example.com` on the same path. [Host overlap detection](https://github.com/nestjs/nest/pull/18609)

Source: `2026-11-nestjs-core-release-notes-2`.

In 12.6.3, the duplicate-route policy follows the router's case sensitivity. With default Express routing or Fastify configured with `caseSensitive: false`, `GET /users` and `GET /Users` are duplicates, and `routeConflictPolicy: { duplicate: 'error' }` stops bootstrap. [Route path comparison](https://github.com/nestjs/nest/pull/18721)

### Multiple global prefixes

Source: `2026-09-nestjs-core-release-notes`.

Starting in 12.1.0, pass an array to `setGlobalPrefix()` to expose application routes under multiple prefixes. [Global prefix change](https://github.com/nestjs/nest/pull/17713)

```typescript
app.setGlobalPrefix(['api', 'internal']);
```

### Version resolution and reusable options

Source: `2026-09-nestjs-core-release-notes`.

Starting in 12.0.2, Fastify treats a request without an `Accept` header as version-neutral when using media-type versioning. [Version resolution change](https://github.com/nestjs/nest/pull/17705)

Source: `2026-11-nestjs-core-release-notes-2`.

In 12.6.3, `app.enableVersioning(options)` leaves the supplied options object unchanged, so the same object can be reused across applications. [Versioning options](https://github.com/nestjs/nest/pull/18731)

## Middleware matching, ordering, and exclusions

### Global module middleware runs first

Source: `11.0-migration`.

Middleware registered by global modules runs before middleware from imported modules, regardless of where the global module sits in the dependency graph.

### Fastify middleware root exclusions

Source: `11.0.0`.

When a Fastify middleware registration excludes `/`, the middleware still runs on other matching routes.

### Fastify trailing-slash matching

Source: `11.1.25`.

The Fastify adapter strips a trailing slash from the request pathname used for middleware matching. For example, it checks `/items/` using the same pathname as `/items`.

Source: `11.1.x-selected`.

Version 11.1.27 fixes trailing-slash handling for Fastify middleware registered with `forRoutes()`.

### Fastify prefixes and excluded routes

Source: `11.2.0`.

Fastify runs registered middleware on routes excluded through the `exclude` option of `app.setGlobalPrefix()`. If `/health` is excluded from an `api` prefix, middleware registered for the health route runs on `/health`.

Fastify applies the prefix only once to inherited middleware, so it runs on the intended prefixed route.

### Router-aware middleware exclusions

Source: `2026-10-nestjs-core-release-notes`.

In 12.2.0 and 11.2.8, `MiddlewareConsumer.exclude()` follows the router’s case and trailing-slash rules. Update core and the Express or Fastify adapter together, because core matches excluded paths strictly when the adapter lacks the optional `HttpServer.getRouteMatchingOptions()` hook. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

### Versioned middleware and CSRF exclusions

Source: `2026-10-nestjs-core-release-notes`.

With header, media type, or custom versioning in 12.2.0, a version-qualified `exclude({ path, method, version })` or `enableCsrfProtection({ exclude })` entry applies only to requests that ask for an excluded version. In 12.3.0, media-type exclusions also recognize quoted version parameters. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [Quoted version exclusions](https://github.com/nestjs/nest/pull/18201)

Source: `2026-11-nestjs-core-release-notes-2`.

Starting in 12.6.3, an entry without a version in `MiddlewareConsumer.exclude()` or `enableCsrfProtection({ exclude })` also excludes routes of the configured default version or versions. [Default version exclusions](https://github.com/nestjs/nest/pull/18601)

### Fastify request hook ordering

Source: `2026-10-nestjs-core-release-notes`.

In 12.2.0, `enableCsrfProtection()` and `useSecurityHeaders()` run ahead of Nest and `app.use()` middleware in applications created with `NestFactory.create()`, even for middleware registered earlier. CORS runs before Nest middleware in 12.3.0 and 11.2.8. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [CORS hook ordering](https://github.com/nestjs/nest/pull/18217) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

### Middleware configuration and route mounting

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.5.0 and 11.2.10, invalid `forRoutes()` or `exclude()` entries fail startup. Middleware follows the paths actually served, including routes excluded from the global prefix, and retains module ordering when `configure()` awaits. [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### Fastify middleware and existing plugins

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.6.1 and 11.2.12, `@fastify/middie` also attaches application middleware to Fastify plugins registered before it. Middleware registered through Nest and propagated by middie runs once per request. [Middleware propagation](https://github.com/nestjs/nest/pull/18644) · [11.2.12 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.12)

## HTTP responses, streams, and errors

### HTTP exceptions by status code

Source: `11.1.x-selected`.

Version 11.1.28 restores missing status-code-to-exception mappings in `HttpErrorByCode`.

### Machine-readable HTTP error codes

Source: `12.0.0`.

Set `HttpExceptionOptions.errorCode` to expose a stable identifier in the HTTP response body, for example `throw new BadRequestException('Password is too weak', { errorCode: 'WEAK_PASSWORD' })`.

### Plain errors with a status code

Source: `2026-09-nestjs-core-release-notes`.

Starting in 12.0.2, a plain `Error` with only a `statusCode` property follows the ordinary error path. Use `HttpException` to set an HTTP response status explicitly. [HTTP exception handling change](https://github.com/nestjs/nest/pull/17709)

### HTTP error responses and logging

Source: `2026-10-nestjs-core-release-notes`.

In 12.2.0 and 11.2.8, `BaseExceptionFilter` sends the standard status reason phrase when an `http-errors` error has `expose: false`, the default for 5xx errors. In 12.3.0, Express and Fastify map 4xx `http-errors` errors to `HttpException` and leave 5xx errors on the logging path. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8) · [12.3.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.3.0)

### Syntax and URI errors in HTTP middleware

Source: `2026-11-nestjs-core-release-notes-1`.

From 12.5.0, Express and Node log a middleware `SyntaxError` or `URIError` and respond with HTTP 500 unless the error carries a 400 status. The Express change is also in 11.2.10. [Node HTTP error mapping](https://github.com/nestjs/nest/commit/8d74ddcd3ac945aa500b81ce78de504e42b259fe) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### Aborted Fastify request bodies

Source: `2026-11-nestjs-core-release-notes-2`.

In 12.6.3, a Fastify request the client aborts while sending the body reaches Nest's exception handling as an HTTP 400 `HttpException`. [Aborted request mapping](https://github.com/nestjs/nest/pull/18726)

### Fastify JSON replies with content-type parameters

Source: `2026-09-nestjs-core-release-notes`.

Starting in 12.1.1, the Fastify adapter's `reply()` treats a content type such as `application/json; charset=utf-8` as JSON. [Fastify reply fix](https://github.com/nestjs/nest/pull/17867)

### Web responses and native Node streams

Source: `2026-11-nestjs-core-release-notes-1`.

Starting in 12.4.0, an HTTP handler can return a Web `Response` or `ReadableStream` directly and Nest sends it to the client. [Web response support](https://github.com/nestjs/nest/pull/18427)

```typescript
@Get('ready')
ready() {
  return new Response('ready');
}
```

Source: `2026-11-nestjs-core-release-notes-2`.

Starting in 12.6.2, `res.send(readable)` on `@nestjs/platform-node` pipes a Node.js `Readable` and defaults to `application/octet-stream` when no content type is set. A failure before any data is sent returns HTTP 500, a midstream failure aborts the response, and a client disconnect destroys the stream. [Readable response handling](https://github.com/nestjs/nest/pull/18702)

### StreamableFile errors and bodyless responses

Source: `2026-10-nestjs-core-release-notes`.

In 12.2.0, the default `StreamableFile` error response before headers are sent is HTTP 400 with the stream error message omitted. In 12.3.0 and 11.2.8, a failure after streaming starts aborts the response. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [Mid-stream failure handling](https://github.com/nestjs/nest/pull/18220) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

Source: `2026-11-nestjs-core-release-notes-2`.

In 12.6.2, Express and Node skip reading a `StreamableFile` for 204, 205, and 304 responses, and Fastify sends 205 responses without a body. In 12.6.3, Fastify also skips reading a `StreamableFile` for 304 and sends an empty body. [Express and Node streams](https://github.com/nestjs/nest/pull/18711) · [Fastify 205](https://github.com/nestjs/nest/pull/18713) · [Fastify 304 streams](https://github.com/nestjs/nest/pull/18723)

### Raw response parameters

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.6.0, a custom parameter decorator returning the native response object passes it through unmodified and bypasses pipes just like `@Res()`, including on Fastify. An overriding handler that declares plain `@Res()` uses manual response handling even if its base handler declared `@Res({ passthrough: true })`. [Custom response parameters](https://github.com/nestjs/nest/pull/18600) · [Response passthrough inheritance](https://github.com/nestjs/nest/pull/18617)

### Keyed body parameters with falsy primitives

Source: `2026-11-nestjs-core-release-notes-2`.

In 12.6.3, `@Body('key')` yields `undefined` when the request body is `""`, `0`, or `false`. [Keyed body extraction](https://github.com/nestjs/nest/pull/18720)

## Server-sent events

### POST-based SSE responses

Source: `11.1.x-selected`.

Starting in 11.1.26, POST-based SSE endpoints stream their response body.

### SSE disconnect cleanup and cancellation

Source: `11.1.x-selected`.

SSE can detect disconnects during asynchronous setup as of 11.1.25, and 11.1.27 fixes teardown for asynchronous handlers. In 11.1.28, a client disconnect also tears down the producer observable when an interceptor participated in the request.

Source: `11.2.0`.

SSE handlers can use an abort signal to stop work when the client disconnects. Pass the signal to abort-aware operations started for the stream.

### SSE comments and reconnection delay

Source: `github-releases`.

Starting in 11.1.29, `@Sse()` streams can emit SSE comments. Send a comment to keep an idle connection open without dispatching a message to the client. [SSE comment support](https://github.com/nestjs/nest/pull/17327)

Starting in 11.1.29, an SSE event with `retry: 0` sends an explicit zero-millisecond reconnection delay to the client.

### SSE pending limits and paused connections

Source: `2026-10-nestjs-core-release-notes`.

Use `@Sse({ maxPendingDataLength: 100_000 })` to cap the characters of event data queued for a slow client. In 12.2.0 the default is 4 million characters and Nest disconnects clients that exceed the cap. Set `0` or `Infinity` to disable it. The configurable cap also landed in 11.2.8. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.5.0 and 11.2.10, SSE events without data count toward the pending limit. Nest writes a `:` comment every five seconds while the client socket is paused so it can detect a disconnected client. [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### SSE response headers and errors

Source: `2026-10-nestjs-core-release-notes`.

In 12.1.3, SSE commits headers for empty streams and honors status and headers set by the handler. In 12.2.0, exceptions before the response is committed go to exception filters, and SSE error events omit internal error messages. [12.1.3 release notes](https://github.com/nestjs/nest/releases/tag/v12.1.3) · [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0)

## Request validation and response serialization

### Standard Schema request validation

Source: `12.0.0`.

Pass a Standard Schema-compatible `schema` option to `@Body()`, `@Query()`, `@Param()`, or `@RawBody()`. Register `StandardSchemaValidationPipe` to validate and transform the decorated arguments. OpenAPI generation can use the same schema metadata.

```typescript
// In the application bootstrap
app.useGlobalPipes(new StandardSchemaValidationPipe());

// In a controller
@Get(':id')
findOne(@Param('id', { schema: z.coerce.number().int().positive() }) id: number) {
  return this.usersService.findOne(id);
}
```

### Response schemas, inheritance, and streamed objects

Source: `12.0.0`.

Apply `StandardSchemaSerializerInterceptor` and supply the response schema through `@SerializeOptions()` to validate and transform outgoing values.

```typescript
@UseInterceptors(StandardSchemaSerializerInterceptor)
@SerializeOptions({ schema: userResponseSchema })
@Get(':id')
findOne(@Param('id') id: string) {
  return this.usersService.findOne(id);
}
```

Source: `2026-10-nestjs-core-release-notes`.

In 12.2.0, handler-level `@SerializeOptions({})` keeps the Standard Schema configured on the controller. An empty options object therefore leaves response validation active. [Serialization options change](https://github.com/nestjs/nest/commit/d27cb7017fd9f21dadfd078791ffe8fe5a25644c)

Source: `2026-11-nestjs-core-release-notes-1`.

Starting in 12.5.0, `ClassSerializerInterceptor` and `StandardSchemaSerializerInterceptor` process each object yielded by a streamed HTTP response. Class-transformer exclusions and groups or a response schema therefore apply to each NDJSON record. [Stream serialization](https://github.com/nestjs/nest/commit/8217f2b3b8c42390f598c3977141d2b76cdd2fa2)

### Custom pipe metadata

Source: `12.0.0`.

`ArgumentMetadata` is now generic. Update explicit `transform()` signatures in custom pipes if they no longer type-check.

### Validation errors, length limits, and targets

Source: `github-releases`.

In v12, `ValidationPipe` has an option to select the shape of its validation error responses. [v12.0.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.0.0)

Source: `2026-10-nestjs-core-release-notes`.

In 12.2.0, `ValidationPipe` caps error messages at 1,000,000 characters by default and adds a `Further validation errors were omitted` entry when it truncates the list. Both the length cap and the default of omitting `error.target` landed in 11.2.8 too. Configure the cap with `new ValidationPipe({ maxErrorMessagesLength: 20_000 })` or pass `validationError: { target: true }` if a custom `exceptionFactory` needs the validated object. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

### Validation of class inputs and array items

Source: `2026-10-nestjs-core-release-notes`.

`ValidationPipe` returns HTTP 400 for arrays and primitives passed as input for a validated class starting in 12.2.0 and 11.2.8. `ParseArrayPipe` rejects nested arrays as items starting in 12.1.3 and 11.2.8. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [Nested array validation](https://github.com/nestjs/nest/pull/18073) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

### Array inputs and aggregate validation errors

Source: `2026-09-nestjs-core-release-notes`.

`ParseArrayPipe` treats an empty string as array input starting in 12.0.2. In 12.1.1, `new ParseArrayPipe({ items: Number })` rejects non-numeric items.

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.5.0 and 11.2.10, `ParseArrayPipe` applies its validation error length limit to the aggregate errors across items. With `stopAtFirstError: false`, 12.6.1 restores collection of non-HTTP exceptions from a custom `exceptionFactory`, such as `RpcException`, after 12.5.0 began throwing the first one. [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10) · [Custom item exceptions](https://github.com/nestjs/nest/pull/18689)

### UUID version and variant validation

Source: `2026-09-nestjs-core-release-notes`.

`ParseUUIDPipe` checks the variant of v3 UUIDs starting in 12.0.2. Starting in 12.0.3, it checks both version and variant when the `version` option is omitted.

### Date options, defaults, and calendar validation

Source: `2026-09-nestjs-core-release-notes`.

Starting in 12.0.4, `new ParseDatePipe()` can omit the options argument. In 12.1.0, the pipe applies its configured default to every missing value.

Source: `2026-11-nestjs-core-release-notes-1`.

`ParseDatePipe` starts rejecting dates past the end of their month in 12.5.1. Version 12.6.1 extends the check to formats such as `2/30/2024`, `Feb 30, 2024`, `4/31/24`, and dates with a weekday prefix or alternate separators. [Calendar date validation](https://github.com/nestjs/nest/pull/18515) · [12.6.1 release notes](https://github.com/nestjs/nest/releases/tag/v12.6.1)

Source: `2026-11-nestjs-core-release-notes-2`.

`ParseDatePipe` rejects dates such as `Feb 30` in 12.6.2 and `2/30` and `Thu 2024 Sept 31` in 12.6.3. The yearless formats use 2001, so `Feb 29` and `2/29` also fail once their respective checks apply. [Yearless month names](https://github.com/nestjs/nest/pull/18699) · [Yearless numeric dates](https://github.com/nestjs/nest/pull/18724) · [Year-first dates after a weekday](https://github.com/nestjs/nest/pull/18727)

### Numeric and heterogeneous enum validation

Source: `11.2.0`.

`ParseEnumPipe` excludes TypeScript's reverse mappings when validating numeric enums. For `enum Status { Ready = 1 }`, it accepts the numeric value `1` and rejects the reverse-mapped name `'Ready'`.

Source: `2026-09-nestjs-core-release-notes`.

In 12.1.1, `ParseEnumPipe` accepts a string enum value that matches a numeric member's name. For `enum Status { Ready = 1, Queued = 'Ready' }`, `'Ready'` is accepted as the value of `Queued`.

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.6.1, `ParseEnumPipe` checks for an exact match before trying numeric coercion. For `enum Status { Numeric = 0, Text = '0' }`, passing `'0'` returns the string member. [Enum match precedence](https://github.com/nestjs/nest/pull/18649)

### Mutable pipe defaults

Source: `2026-10-nestjs-core-release-notes`.

`DefaultValuePipe` copies array and object defaults when returning them in 12.2.0 and 11.2.8, so successive calls receive separate top-level values. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

## Uploads, file validation, and multipart limits

### Fastify multipart upload interceptors

Source: `2026-09-nestjs-core-release-notes`.

Starting in 12.1.0, Fastify apps can handle file uploads with Nest interceptors backed by `@fastify/multipart`. [Upload interceptor support](https://github.com/nestjs/nest/pull/17835)

### File type matching, overrides, and errors

Source: `11.2.0`.

A string `fileType` in `FileTypeValidator` treats regex metacharacters literally, including the `+` in `'image/svg+xml'`. Pass a `RegExp` to match a pattern.

Source: `github-releases`.

In 11.1.29, `FileTypeValidator` adds a MIME-type override option for upload validation. [File validator change](https://github.com/nestjs/nest/pull/17333)

Source: `2026-10-nestjs-core-release-notes`.

Starting in 12.2.0 and 11.2.8, a string `fileType` must match through the end of the detected type. For example, `'font/woff'` rejects `'font/woff2'`. Use a `RegExp` to accept both. In 12.3.0, file type validation errors report the detected type when available. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8) · [File type error change](https://github.com/nestjs/nest/pull/18289)

### Upload limits, storage, and option inheritance

Source: `2026-09-nestjs-core-release-notes`.

Starting in 12.0.4, route-level Multer `limits` merge key by key with module-level limits. A route that sets `fileSize` still inherits a module-level `files` limit. [Multer options change](https://github.com/nestjs/nest/pull/17818)

Source: `2026-10-nestjs-core-release-notes`.

In 12.2.0, route-level `dest` takes precedence over module-level `storage` on Express and Fastify, and files uploaded for a request rejected by a pipe are removed from storage. On Fastify, `fileSize: undefined` or `null` inherits the plugin’s limit, while `fileSize: Infinity` explicitly permits unlimited size. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0)

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.5.0, a route-level upload option set to `null` or `undefined` inherits the module's value on Express, Fastify, and Node. Use `Infinity` to remove an inherited limit. The Express and Fastify change is also in 11.2.10. [Upload option merging](https://github.com/nestjs/nest/commit/7bc8d9121e2bb4392cb235aaa85fecab07a990db) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### Express upload error mapping

Source: `github-releases`.

In 11.1.29, the Express adapter maps Multer field nesting errors to Nest HTTP exceptions. [Upload error mapping](https://github.com/nestjs/nest/pull/17421)

Source: `2026-09-nestjs-core-release-notes`.

Version 11.2.6 updates Multer to 2.4.0 to fix CVE-2026-88932. The Express adapter maps Multer errors by code, restoring HTTP 400 for uploads with an unexpected file field. [11.2.6 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.6)

### Multipart field, part, and JSON limits

Source: `2026-10-nestjs-core-release-notes`.

Express and Fastify upload options gain `fieldNestingDepth` and `fieldArrayIndexLimit` in 12.1.3. Starting in 12.2.0 they default to 32 and 1,000 respectively, with `Infinity` disabling either limit. [Upload options](https://github.com/nestjs/nest/pull/18074) · [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0)

Source: `2026-11-nestjs-core-release-notes-1`.

Express and Node limit multipart requests to 1,000 parts by default in 12.5.0, with the same Express change in 11.2.10. Raise `limits.parts` if a route needs to accept more parts, even if its `fields`, `files`, or `maxCount` already exceeds 1,000. [Multipart parts limit](https://github.com/nestjs/nest/commit/b2bbc17122b8478dbdf2f6e2fe3a06ad3ef72e8d) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

Fastify's multipart `limits.jsonFieldsSize` defaults to 1 MiB starting in 12.5.0. It applies to fields sent as `application/json`. [Fastify JSON fields limit](https://github.com/nestjs/nest/commit/958316696fcbc166ee03d94fc52b873c5f5bfd2f)

## CORS, cookies, CSRF, and security headers

### Fastify CORS methods

Source: `11.0-migration`.

Fastify allows only CORS-safelisted methods by default. List the methods your app needs when enabling CORS, including any safelisted methods clients use.

```typescript
app.enableCors({ methods: ['GET', 'HEAD', 'POST', 'PUT', 'PATCH', 'DELETE'] });
```

### Adapter-agnostic cookies

Source: `2026-09-nestjs-core-release-notes`.

Version 12.1.0 adds built-in cookie support through an API shared across HTTP adapters. [Cookie support](https://github.com/nestjs/nest/pull/17834)

### Built-in CSRF protection and security headers

Source: `2026-09-nestjs-core-release-notes`.

Version 12.1.0 adds built-in CSRF protection and security-header support, including Fastify support. [CSRF and security headers](https://github.com/nestjs/nest/pull/17836)

### Undefined referrer policies

Source: `2026-11-nestjs-core-release-notes-2`.

In 12.6.3, security-header configuration rejects an `undefined` entry in `referrerPolicy.policy`. [Referrer policy validation](https://github.com/nestjs/nest/pull/18729)

## GraphQL subscriptions and IDE configuration

### GraphQL subscriptions

Source: `12.0.0`.

Migrate from `subscriptions-transport-ws` to `graphql-ws` on both the server and its clients because the protocols are wire-incompatible. Review `onConnect` callbacks when switching.

### GraphiQL defaults and options

Source: `12.0.0`.

GraphiQL is the default IDE. Replace the `playground` option with `graphiql` and pass an options object to customize it.

Source: `migration-guide`.

Set `graphiql.url` to configure the IDE endpoint. The options also support initial headers, header persistence, and an editable headers panel.

```typescript
GraphQLModule.forRoot<ApolloDriverConfig>({
  driver: ApolloDriver,
  graphiql: {
    url: '/graphql',
    headers: { authorization: 'Bearer <token>' },
    shouldPersistHeaders: true,
    isHeadersEditorEnabled: true,
  },
});
```
