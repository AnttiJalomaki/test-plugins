# Platform, HTTP, and Lifecycle

## Runtime, adapters, and application lifecycle

### Core and Fastify runtime requirements

**ESM packages and Node.js requirements (12.0.0).** Core packages ship as ESM and require Node.js 20.19+ on the 20.x line or 22.12+. Existing CommonJS applications can load the packages through Node's `require(esm)`.

**Fastify runtime on the 11.x line (2026-11-nestjs-core-release-notes-1).** `@nestjs/platform-fastify` 11.2.12 requires Node.js 20.19+ on 20.x or 22.12+ on 22.x. Earlier releases of those Node lines fail with `ERR_REQUIRE_ESM` when middie loads `path-to-regexp` 9. [11.2.12 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.12)

### Native Node.js HTTP adapter (2026-10-nestjs-core-release-notes)

Version 12.3.0 adds `@nestjs/platform-node`, an HTTP platform adapter built on Node.js’s native HTTP server. [12.3.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.3.0)

### RxJS peer dependency for HTTP adapters (2026-11-nestjs-core-release-notes-1)

The Express, Fastify, and Node adapters declare `rxjs` as a peer dependency starting in 12.4.0. If you install an adapter separately, ensure the consuming package provides RxJS. [Peer dependency change](https://github.com/nestjs/nest/pull/18400)

### Application type inference from adapters (2026-11-nestjs-core-release-notes-1)

In 12.6.0, `await NestFactory.create(AppModule, new FastifyAdapter())` infers `NestFastifyApplication`. The Express and Node adapters also infer their application types, and custom adapters supply their application type as the fourth generic argument of `AbstractHttpAdapter`. [Adapter type inference](https://github.com/nestjs/nest/pull/18623)

### Initialization and shutdown hook ordering

**Shutdown hook order (11.0-migration).** `onModuleDestroy`, `beforeApplicationShutdown`, and `onApplicationShutdown` traverse modules in reverse initialization order. If A imports B and B imports C, C initializes first and A starts shutdown first. Global modules initialize first and shut down last.

**Lifecycle hook ordering (12.0.0).** Lifecycle hooks now run by component hierarchy level. Review initialization and teardown code and tests that rely on the relative ordering of providers or modules.

### HTTP connection shutdown

**Express request draining (12.0.0).** The Express adapter drains in-flight requests during shutdown.

**Fastify connection shutdown (2026-09-nestjs-core-release-notes).** Starting in 12.1.0, the Fastify adapter honors the Nest application option `forceCloseConnections` when initializing its HTTP server. [Fastify shutdown option](https://github.com/nestjs/nest/pull/17824)

### Hybrid app initialization (2026-10-nestjs-core-release-notes)

In 12.2.0, a hybrid app owns initialization hooks and WebSocket gateway binding for its attached microservices. A standalone microservice runs its initialization hooks once when `init()` is called. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0)

### Fastify listening options

**Fastify socket activation (2026-10-nestjs-core-release-notes).** A Fastify-backed Nest application can listen on a Unix socket with `app.listen({ path: '/tmp/nest.sock' })` in 12.1.3 and on an existing file descriptor with `app.listen({ fd: 3 })` in 12.3.0. [Socket path support](https://github.com/nestjs/nest/pull/18053) · [File descriptor support](https://github.com/nestjs/nest/pull/18226)

**Fastify listen backlog (2026-11-nestjs-core-release-notes-2).** In 12.6.3, `app.listen(port, host, backlog)` forwards the third argument as the Fastify listen backlog. [Fastify listen arguments](https://github.com/nestjs/nest/pull/18736)

### In-process HTTP tests on the Node adapter (2026-11-nestjs-core-release-notes-1)

The Node adapter adds `inject()` in 12.4.1 so tests can send requests without opening a listening socket. Starting in 12.6.0, both Node and Fastify injection return an empty body for `HEAD` requests and for 204 and 304 responses. [Node request injection](https://github.com/nestjs/nest/pull/18435) · [Injection response handling](https://github.com/nestjs/nest/pull/18570)

### View rendering

**View rendering on the Node adapter (2026-11-nestjs-core-release-notes-1).** The Node adapter supports shared view locals and rendering with Eta, LiquidJS, and art-template in 12.4.0. In 12.5.1 it renders Nunjucks views through a Nunjucks `Environment`. [Shared locals](https://github.com/nestjs/nest/pull/18396) · [Template engines](https://github.com/nestjs/nest/pull/18395) · [Nunjucks rendering](https://github.com/nestjs/nest/pull/18509)

**Fastify view rendering from middleware (2026-11-nestjs-core-release-notes-2).** In 12.6.3, `httpAdapter.render()` accepts the raw Fastify response received by middleware and its exception filters. [Raw response rendering](https://github.com/nestjs/nest/pull/18719)

### Public application and host types

**Application option type exports (2026-11-nestjs-core-release-notes-1).** Starting in 12.6.1, import `ShutdownHooksOptions` and `GlobalPrefixOptions` from `@nestjs/common`. [Public type exports](https://github.com/nestjs/nest/pull/18694)

**Public application and host types (2026-11-nestjs-core-release-notes-2).** Starting in 12.6.2, import these types from `@nestjs/common`: `GetOrResolveOptions`, `SelectOptions`, `HttpArgumentsHost`, `RpcArgumentsHost`, `WsArgumentsHost`, `CorsOptions`, `CorsOptionsDelegate`, and `HttpsOptions`. [Public type exports](https://github.com/nestjs/nest/pull/18714)

## Routes, middleware, and versioning

### Route strings and legacy wildcard conversion

**Express middleware wildcard compatibility (11.0-migration).** NestJS 11 automatically converts legacy wildcard patterns such as `@Get('users/*')` and `forRoutes('*')` for Express 5. Use `@Get('users/*splat')` for paths below `users` and `forRoutes('{*splat}')` for middleware that also runs on the root path.

**Express 5 route-string syntax (11-announcement).** Escape literal route characters such as `(`, `)`, `[`, `]`, `?`, `+`, and `!` with a backslash. Quote parameter names that are invalid JavaScript identifiers, as in `:"user-id"`.

```typescript
@Get('reports\\(draft\\)/:"user-id"')
findDraft(@Param('user-id') userId: string) {
  return userId;
}
```

**Adjacent wildcards in legacy routes (11.2.0).** Legacy route conversion handles consecutive wildcard segments, such as those in `/files/*/*/details`.

**Converted patterns in legacy-route warnings (11.1.x-selected).** Starting in 11.1.28, legacy-route warnings include the converted pattern you can use to update the original route declaration.

### Fastify middleware wildcard registration

**Fastify middleware wildcards (11.0-migration).** Fastify controller routes keep their wildcard syntax. For middleware registered through `MiddlewareConsumer`, migrate `forRoutes('(.*)')` to `forRoutes('*splat')`. NestJS 11 automatically converts the legacy middleware pattern.

**Fastify middleware wildcard at the root (2026-11-nestjs-core-release-notes-1).** On Fastify 11.2.11, use `forRoutes('{*path}')` to include `/` in a wildcard middleware registration. After the `@fastify/middie` update in this release, `*path` matches only subpaths. [11.2.11 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.11)

### HTTP methods and Fastify route declarations

**WebDAV HTTP methods (11.0.0).** The common, core, and Fastify packages recognize WebDAV HTTP methods, so Fastify applications can route requests using those methods.

**HTTP QUERY routes (11.2.0).** NestJS supports the HTTP `QUERY` method (RFC 10008) in controller routes on Fastify. Select it with `RequestMethod.QUERY`.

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

**Fastify ALL routes and special methods (2026-11-nestjs-core-release-notes-1).** Starting in 12.5.0 and 11.2.10, `@All()` on Fastify includes `SEARCH` and WebDAV methods. Declaring both `@All()` and a dedicated handler for one of those methods on the same path fails startup in either declaration order. [Fastify route methods](https://github.com/nestjs/nest/commit/a1695d18ead1fea97b204968817d281154a2f558) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### Route conflicts and resolution

**Route conflict diagnostics and resolution (12.0.0).** Set `routeConflictPolicy` to report duplicate and shadowed routes. On order-sensitive adapters, opt into `routeResolutionStrategy: 'specificity'` to prioritize static routes such as `me` over parameterized routes such as `:id`.

```typescript
const app = await NestFactory.create(AppModule, {
  routeConflictPolicy: { duplicate: 'error', shadow: 'warn' },
  routeResolutionStrategy: 'specificity',
});
```

**Host patterns in route conflict detection (2026-11-nestjs-core-release-notes-1).** In 12.6.0, route-conflict diagnostics treat string hosts as patterns and can report overlapping host-qualified routes, such as `:tenant.example.com` and `admin.example.com` on the same path. [Host overlap detection](https://github.com/nestjs/nest/pull/18609)

**Case-insensitive route conflict detection (2026-11-nestjs-core-release-notes-2).** In 12.6.3, the duplicate-route policy follows the router's case sensitivity. With default Express routing or Fastify configured with `caseSensitive: false`, `GET /users` and `GET /Users` are duplicates, and `routeConflictPolicy: { duplicate: 'error' }` stops bootstrap. [Route path comparison](https://github.com/nestjs/nest/pull/18721)

### Global module middleware runs first (11.0-migration)

Middleware registered by global modules runs before middleware from imported modules, regardless of where the global module sits in the dependency graph.

### Fastify trailing-slash matching

**Trailing slashes in Fastify request paths (11.1.25).** The Fastify adapter strips a trailing slash from the request pathname used for middleware matching. For example, it checks `/items/` using the same pathname as `/items`.

**Fastify middleware and trailing slashes (11.1.x-selected).** Version 11.1.27 fixes trailing-slash handling for Fastify middleware registered with `forRoutes()`.

### Fastify middleware root exclusions (11.0.0)

When a Fastify middleware registration excludes `/`, the middleware still runs on other matching routes.

### Middleware mounting, prefixes, and plugins

**Fastify middleware on global prefix exclusions (11.2.0).** Fastify runs registered middleware on routes excluded through the `exclude` option of `app.setGlobalPrefix()`. If `/health` is excluded from an `api` prefix, middleware registered for the health route runs on `/health`.

**Fastify inherited middleware prefixes (11.2.0).** Fastify applies the prefix only once to inherited middleware, so it runs on the intended prefixed route.

**Middleware configuration and route mounting (2026-11-nestjs-core-release-notes-1).** In 12.5.0 and 11.2.10, invalid `forRoutes()` or `exclude()` entries fail startup. Middleware follows the paths actually served, including routes excluded from the global prefix, and retains module ordering when `configure()` awaits. [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

**Fastify middleware and existing plugins (2026-11-nestjs-core-release-notes-1).** In 12.6.1 and 11.2.12, `@fastify/middie` also attaches application middleware to Fastify plugins registered before it. Middleware registered through Nest and propagated by middie runs once per request. [Middleware propagation](https://github.com/nestjs/nest/pull/18644) · [11.2.12 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.12)

### Multiple global prefixes (2026-09-nestjs-core-release-notes)

Starting in 12.1.0, pass an array to `setGlobalPrefix()` to expose application routes under multiple prefixes. [Global prefix change](https://github.com/nestjs/nest/pull/17713)

```typescript
app.setGlobalPrefix(['api', 'internal']);
```

### Request versioning and reusable options

**Fastify media-type versioning without Accept (2026-09-nestjs-core-release-notes).** Starting in 12.0.2, Fastify treats a request without an `Accept` header as version-neutral when using media-type versioning. [Version resolution change](https://github.com/nestjs/nest/pull/17705)

**Reusable versioning options (2026-11-nestjs-core-release-notes-2).** In 12.6.3, `app.enableVersioning(options)` leaves the supplied options object unchanged, so the same object can be reused across applications. [Versioning options](https://github.com/nestjs/nest/pull/18731)

### Middleware and CSRF exclusions

**Router-aware middleware exclusions (2026-10-nestjs-core-release-notes).** In 12.2.0 and 11.2.8, `MiddlewareConsumer.exclude()` follows the router’s case and trailing-slash rules. Update core and the Express or Fastify adapter together, because core matches excluded paths strictly when the adapter lacks the optional `HttpServer.getRouteMatchingOptions()` hook. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

**Versioned middleware and CSRF exclusions (2026-10-nestjs-core-release-notes).** With header, media type, or custom versioning in 12.2.0, a version-qualified `exclude({ path, method, version })` or `enableCsrfProtection({ exclude })` entry applies only to requests that ask for an excluded version. In 12.3.0, media-type exclusions also recognize quoted version parameters. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [Quoted version exclusions](https://github.com/nestjs/nest/pull/18201)

**Default versions in middleware and CSRF exclusions (2026-11-nestjs-core-release-notes-2).** Starting in 12.6.3, an entry without a version in `MiddlewareConsumer.exclude()` or `enableCsrfProtection({ exclude })` also excludes routes of the configured default version or versions. [Default version exclusions](https://github.com/nestjs/nest/pull/18601)

## CORS, cookies, CSRF, and security headers

### Fastify CORS methods (11.0-migration)

Fastify allows only CORS-safelisted methods by default. List the methods your app needs when enabling CORS, including any safelisted methods clients use.

```typescript
app.enableCors({ methods: ['GET', 'HEAD', 'POST', 'PUT', 'PATCH', 'DELETE'] });
```

### Adapter-agnostic cookies (2026-09-nestjs-core-release-notes)

Version 12.1.0 adds built-in cookie support through an API shared across HTTP adapters. [Cookie support](https://github.com/nestjs/nest/pull/17834)

### Built-in CSRF protection and security headers (2026-09-nestjs-core-release-notes)

Version 12.1.0 adds built-in CSRF protection and security-header support, including Fastify support. [CSRF and security headers](https://github.com/nestjs/nest/pull/17836)

### Fastify request hook ordering (2026-10-nestjs-core-release-notes)

In 12.2.0, `enableCsrfProtection()` and `useSecurityHeaders()` run ahead of Nest and `app.use()` middleware in applications created with `NestFactory.create()`, even for middleware registered earlier. CORS runs before Nest middleware in 12.3.0 and 11.2.8. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [CORS hook ordering](https://github.com/nestjs/nest/pull/18217) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

### Undefined referrer policies (2026-11-nestjs-core-release-notes-2)

In 12.6.3, security-header configuration rejects an `undefined` entry in `referrerPolicy.policy`. [Referrer policy validation](https://github.com/nestjs/nest/pull/18729)

## Request validation and response serialization

### Standard Schema request validation (12.0.0)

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

**Standard Schema response serialization (12.0.0).** Apply `StandardSchemaSerializerInterceptor` and supply the response schema through `@SerializeOptions()` to validate and transform outgoing values.

```typescript
@UseInterceptors(StandardSchemaSerializerInterceptor)
@SerializeOptions({ schema: userResponseSchema })
@Get(':id')
findOne(@Param('id') id: string) {
  return this.usersService.findOne(id);
}
```

**Inherited serialization schemas (2026-10-nestjs-core-release-notes).** In 12.2.0, handler-level `@SerializeOptions({})` keeps the Standard Schema configured on the controller. An empty options object therefore leaves response validation active. [Serialization options change](https://github.com/nestjs/nest/commit/d27cb7017fd9f21dadfd078791ffe8fe5a25644c)

**Serialization of streamed HTTP objects (2026-11-nestjs-core-release-notes-1).** Starting in 12.5.0, `ClassSerializerInterceptor` and `StandardSchemaSerializerInterceptor` process each object yielded by a streamed HTTP response. Class-transformer exclusions and groups or a response schema therefore apply to each NDJSON record. [Stream serialization](https://github.com/nestjs/nest/commit/8217f2b3b8c42390f598c3977141d2b76cdd2fa2)

### Validation error format, limits, and input types

**Validation error format (github-releases).** In v12, `ValidationPipe` has an option to select the shape of its validation error responses. [v12.0.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.0.0)

**Validation error length and targets (2026-10-nestjs-core-release-notes).** In 12.2.0, `ValidationPipe` caps error messages at 1,000,000 characters by default and adds a `Further validation errors were omitted` entry when it truncates the list. Both the length cap and the default of omitting `error.target` landed in 11.2.8 too. Configure the cap with `new ValidationPipe({ maxErrorMessagesLength: 20_000 })` or pass `validationError: { target: true }` if a custom `exceptionFactory` needs the validated object. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

**Validation of class inputs and array items (2026-10-nestjs-core-release-notes).** `ValidationPipe` returns HTTP 400 for arrays and primitives passed as input for a validated class starting in 12.2.0 and 11.2.8. `ParseArrayPipe` rejects nested arrays as items starting in 12.1.3 and 11.2.8. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [Nested array validation](https://github.com/nestjs/nest/pull/18073) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

### Custom pipe metadata and execution contexts

**Custom pipe metadata (12.0.0).** `ArgumentMetadata` is now generic. Update explicit `transform()` signatures in custom pipes if they no longer type-check.

**Parameter pipes and mixins (2026-11-nestjs-core-release-notes-1).** In 12.5.0 and 11.2.10, parameter pipes run on controllers built with mixins or wrapped by a class decorator returning a proxy. WebSocket and microservice parameter pipes are scoped to their execution context, and `mixin()` preserves the scope declared by the source class. [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### Array pipe inputs and aggregate errors

**Array pipe input validation (2026-09-nestjs-core-release-notes).** `ParseArrayPipe` treats an empty string as array input starting in 12.0.2. In 12.1.1, `new ParseArrayPipe({ items: Number })` rejects non-numeric items.

**Array pipe validation errors (2026-11-nestjs-core-release-notes-1).** In 12.5.0 and 11.2.10, `ParseArrayPipe` applies its validation error length limit to the aggregate errors across items. With `stopAtFirstError: false`, 12.6.1 restores collection of non-HTTP exceptions from a custom `exceptionFactory`, such as `RpcException`, after 12.5.0 began throwing the first one. [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10) · [Custom item exceptions](https://github.com/nestjs/nest/pull/18689)

### Numeric and heterogeneous enums

**Numeric enum validation (11.2.0).** `ParseEnumPipe` excludes TypeScript's reverse mappings when validating numeric enums. For `enum Status { Ready = 1 }`, it accepts the numeric value `1` and rejects the reverse-mapped name `'Ready'`.

**String values in heterogeneous enums (2026-09-nestjs-core-release-notes).** In 12.1.1, `ParseEnumPipe` accepts a string enum value that matches a numeric member's name. For `enum Status { Ready = 1, Queued = 'Ready' }`, `'Ready'` is accepted as the value of `Queued`.

**Exact enum values before coercion (2026-11-nestjs-core-release-notes-1).** In 12.6.1, `ParseEnumPipe` checks for an exact match before trying numeric coercion. For `enum Status { Numeric = 0, Text = '0' }`, passing `'0'` returns the string member. [Enum match precedence](https://github.com/nestjs/nest/pull/18649)

### UUID version and variant validation (2026-09-nestjs-core-release-notes)

`ParseUUIDPipe` checks the variant of v3 UUIDs starting in 12.0.2. Starting in 12.0.3, it checks both version and variant when the `version` option is omitted.

### Date pipe defaults and calendar validation

**Date pipe options and defaults (2026-09-nestjs-core-release-notes).** Starting in 12.0.4, `new ParseDatePipe()` can omit the options argument. In 12.1.0, the pipe applies its configured default to every missing value.

**Date pipe rejects calendar overflow (2026-11-nestjs-core-release-notes-1).** `ParseDatePipe` starts rejecting dates past the end of their month in 12.5.1. Version 12.6.1 extends the check to formats such as `2/30/2024`, `Feb 30, 2024`, `4/31/24`, and dates with a weekday prefix or alternate separators. [Calendar date validation](https://github.com/nestjs/nest/pull/18515) · [12.6.1 release notes](https://github.com/nestjs/nest/releases/tag/v12.6.1)

**Calendar validation for additional date formats (2026-11-nestjs-core-release-notes-2).** `ParseDatePipe` rejects dates such as `Feb 30` in 12.6.2 and `2/30` and `Thu 2024 Sept 31` in 12.6.3. The yearless formats use 2001, so `Feb 29` and `2/29` also fail once their respective checks apply. [Yearless month names](https://github.com/nestjs/nest/pull/18699) · [Yearless numeric dates](https://github.com/nestjs/nest/pull/18724) · [Year-first dates after a weekday](https://github.com/nestjs/nest/pull/18727)

### Mutable pipe defaults (2026-10-nestjs-core-release-notes)

`DefaultValuePipe` copies array and object defaults when returning them in 12.2.0 and 11.2.8, so successive calls receive separate top-level values. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

### Native response parameters and keyed body extraction

**Raw response parameters (2026-11-nestjs-core-release-notes-1).** In 12.6.0, a custom parameter decorator returning the native response object passes it through unmodified and bypasses pipes just like `@Res()`, including on Fastify. An overriding handler that declares plain `@Res()` uses manual response handling even if its base handler declared `@Res({ passthrough: true })`. [Custom response parameters](https://github.com/nestjs/nest/pull/18600) · [Response passthrough inheritance](https://github.com/nestjs/nest/pull/18617)

**Keyed body parameters with falsy primitives (2026-11-nestjs-core-release-notes-2).** In 12.6.3, `@Body('key')` yields `undefined` when the request body is `""`, `0`, or `false`. [Keyed body extraction](https://github.com/nestjs/nest/pull/18720)

## Multipart uploads and file validation

### Fastify multipart upload interceptors (2026-09-nestjs-core-release-notes)

Starting in 12.1.0, Fastify apps can handle file uploads with Nest interceptors backed by `@fastify/multipart`. [Upload interceptor support](https://github.com/nestjs/nest/pull/17835)

### File type matching and validation errors

**Literal file type strings (11.2.0).** A string `fileType` in `FileTypeValidator` treats regex metacharacters literally, including the `+` in `'image/svg+xml'`. Pass a `RegExp` to match a pattern.

**MIME-type override for uploads (github-releases).** In 11.1.29, `FileTypeValidator` adds a MIME-type override option for upload validation. [File validator change](https://github.com/nestjs/nest/pull/17333)

**File type matching and errors (2026-10-nestjs-core-release-notes).** Starting in 12.2.0 and 11.2.8, a string `fileType` must match through the end of the detected type. For example, `'font/woff'` rejects `'font/woff2'`. Use a `RegExp` to accept both. In 12.3.0, file type validation errors report the detected type when available. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8) · [File type error change](https://github.com/nestjs/nest/pull/18289)

### Upload option merging, storage, and inheritance

**Merging Express upload limits (2026-09-nestjs-core-release-notes).** Starting in 12.0.4, route-level Multer `limits` merge key by key with module-level limits. A route that sets `fileSize` still inherits a module-level `files` limit. [Multer options change](https://github.com/nestjs/nest/pull/17818)

**Upload storage and size overrides (2026-10-nestjs-core-release-notes).** In 12.2.0, route-level `dest` takes precedence over module-level `storage` on Express and Fastify, and files uploaded for a request rejected by a pipe are removed from storage. On Fastify, `fileSize: undefined` or `null` inherits the plugin’s limit, while `fileSize: Infinity` explicitly permits unlimited size. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0)

**Route-level upload option inheritance (2026-11-nestjs-core-release-notes-1).** In 12.5.0, a route-level upload option set to `null` or `undefined` inherits the module's value on Express, Fastify, and Node. Use `Infinity` to remove an inherited limit. The Express and Fastify change is also in 11.2.10. [Upload option merging](https://github.com/nestjs/nest/commit/7bc8d9121e2bb4392cb235aaa85fecab07a990db) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### Multipart field and part limits

**Multipart field limits (2026-10-nestjs-core-release-notes).** Express and Fastify upload options gain `fieldNestingDepth` and `fieldArrayIndexLimit` in 12.1.3. Starting in 12.2.0 they default to 32 and 1,000 respectively, with `Infinity` disabling either limit. [Upload options](https://github.com/nestjs/nest/pull/18074) · [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0)

**Multipart parts limit (2026-11-nestjs-core-release-notes-1).** Express and Node limit multipart requests to 1,000 parts by default in 12.5.0, with the same Express change in 11.2.10. Raise `limits.parts` if a route needs to accept more parts, even if its `fields`, `files`, or `maxCount` already exceeds 1,000. [Multipart parts limit](https://github.com/nestjs/nest/commit/b2bbc17122b8478dbdf2f6e2fe3a06ad3ef72e8d) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

**Fastify multipart JSON fields (2026-11-nestjs-core-release-notes-1).** Fastify's multipart `limits.jsonFieldsSize` defaults to 1 MiB starting in 12.5.0. It applies to fields sent as `application/json`. [Fastify JSON fields limit](https://github.com/nestjs/nest/commit/958316696fcbc166ee03d94fc52b873c5f5bfd2f)

### Express upload error mapping

**Express upload field nesting errors (github-releases).** In 11.1.29, the Express adapter maps Multer field nesting errors to Nest HTTP exceptions. [Upload error mapping](https://github.com/nestjs/nest/pull/17421)

**Unexpected Express upload fields on 11.x (2026-09-nestjs-core-release-notes).** Version 11.2.6 updates Multer to 2.4.0 to fix CVE-2026-88932. The Express adapter maps Multer errors by code, restoring HTTP 400 for uploads with an unexpected file field. [11.2.6 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.6)

## HTTP errors, responses, and streams

### HTTP exceptions by status code (11.1.x-selected)

Version 11.1.28 restores missing status-code-to-exception mappings in `HttpErrorByCode`.

### Machine-readable HTTP error codes (12.0.0)

Set `HttpExceptionOptions.errorCode` to expose a stable identifier in the HTTP response body, for example `throw new BadRequestException('Password is too weak', { errorCode: 'WEAK_PASSWORD' })`.

### Status properties, HTTP errors, and middleware failures

**Plain errors with a status code (2026-09-nestjs-core-release-notes).** Starting in 12.0.2, a plain `Error` with only a `statusCode` property follows the ordinary error path. Use `HttpException` to set an HTTP response status explicitly. [HTTP exception handling change](https://github.com/nestjs/nest/pull/17709)

**HTTP error responses and logging (2026-10-nestjs-core-release-notes).** In 12.2.0 and 11.2.8, `BaseExceptionFilter` sends the standard status reason phrase when an `http-errors` error has `expose: false`, the default for 5xx errors. In 12.3.0, Express and Fastify map 4xx `http-errors` errors to `HttpException` and leave 5xx errors on the logging path. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8) · [12.3.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.3.0)

**Syntax and URI errors in HTTP middleware (2026-11-nestjs-core-release-notes-1).** From 12.5.0, Express and Node log a middleware `SyntaxError` or `URIError` and respond with HTTP 500 unless the error carries a 400 status. The Express change is also in 11.2.10. [Node HTTP error mapping](https://github.com/nestjs/nest/commit/8d74ddcd3ac945aa500b81ce78de504e42b259fe) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

**Aborted Fastify request bodies (2026-11-nestjs-core-release-notes-2).** In 12.6.3, a Fastify request the client aborts while sending the body reaches Nest's exception handling as an HTTP 400 `HttpException`. [Aborted request mapping](https://github.com/nestjs/nest/pull/18726)

### Fastify JSON replies with content-type parameters (2026-09-nestjs-core-release-notes)

Starting in 12.1.1, the Fastify adapter's `reply()` treats a content type such as `application/json; charset=utf-8` as JSON. [Fastify reply fix](https://github.com/nestjs/nest/pull/17867)

### Web responses from controllers (2026-11-nestjs-core-release-notes-1)

Starting in 12.4.0, an HTTP handler can return a Web `Response` or `ReadableStream` directly and Nest sends it to the client. [Web response support](https://github.com/nestjs/nest/pull/18427)

```typescript
@Get('ready')
ready() {
  return new Response('ready');
}
```

### Node adapter streams passed to res.send() (2026-11-nestjs-core-release-notes-2)

Starting in 12.6.2, `res.send(readable)` on `@nestjs/platform-node` pipes a Node.js `Readable` and defaults to `application/octet-stream` when no content type is set. A failure before any data is sent returns HTTP 500, a midstream failure aborts the response, and a client disconnect destroys the stream. [Readable response handling](https://github.com/nestjs/nest/pull/18702)

### StreamableFile errors and bodyless responses

**StreamableFile failures (2026-10-nestjs-core-release-notes).** In 12.2.0, the default `StreamableFile` error response before headers are sent is HTTP 400 with the stream error message omitted. In 12.3.0 and 11.2.8, a failure after streaming starts aborts the response. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [Mid-stream failure handling](https://github.com/nestjs/nest/pull/18220) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

**StreamableFile with bodyless statuses (2026-11-nestjs-core-release-notes-2).** In 12.6.2, Express and Node skip reading a `StreamableFile` for 204, 205, and 304 responses, and Fastify sends 205 responses without a body. In 12.6.3, Fastify also skips reading a `StreamableFile` for 304 and sends an empty body. [Express and Node streams](https://github.com/nestjs/nest/pull/18711) · [Fastify 205](https://github.com/nestjs/nest/pull/18713) · [Fastify 304 streams](https://github.com/nestjs/nest/pull/18723)

## Server-sent events

### POST-based SSE responses (11.1.x-selected)

Starting in 11.1.26, POST-based SSE endpoints stream their response body.

### Disconnect cleanup and cancellation

**SSE cleanup on disconnect (11.1.x-selected).** SSE can detect disconnects during asynchronous setup as of 11.1.25, and 11.1.27 fixes teardown for asynchronous handlers. In 11.1.28, a client disconnect also tears down the producer observable when an interceptor participated in the request.

**SSE cancellation signal (11.2.0).** SSE handlers can use an abort signal to stop work when the client disconnects. Pass the signal to abort-aware operations started for the stream.

### Comments and reconnection delay

**SSE comments (github-releases).** Starting in 11.1.29, `@Sse()` streams can emit SSE comments. Send a comment to keep an idle connection open without dispatching a message to the client. [SSE comment support](https://github.com/nestjs/nest/pull/17327)

**Zero SSE reconnection delay (github-releases).** Starting in 11.1.29, an SSE event with `retry: 0` sends an explicit zero-millisecond reconnection delay to the client.

### Pending data limits and paused connections

**SSE pending data limit (2026-10-nestjs-core-release-notes).** Use `@Sse({ maxPendingDataLength: 100_000 })` to cap the characters of event data queued for a slow client. In 12.2.0 the default is 4 million characters and Nest disconnects clients that exceed the cap. Set `0` or `Infinity` to disable it. The configurable cap also landed in 11.2.8. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

**SSE behavior on paused connections (2026-11-nestjs-core-release-notes-1).** In 12.5.0 and 11.2.10, SSE events without data count toward the pending limit. Nest writes a `:` comment every five seconds while the client socket is paused so it can detect a disconnected client. [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### SSE response headers and errors (2026-10-nestjs-core-release-notes)

In 12.1.3, SSE commits headers for empty streams and honors status and headers set by the handler. In 12.2.0, exceptions before the response is committed go to exception filters, and SSE error events omit internal error messages. [12.1.3 release notes](https://github.com/nestjs/nest/releases/tag/v12.1.3) · [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0)

## Limit configuration across protocols

### NaN limit values (2026-11-nestjs-core-release-notes-1)

In 12.5.0 and 11.2.10, `NaN` selects the default for TCP, Kafka, WebSocket adapter, validation pipe, and `@Sse()` limits. Version 12.6.1 applies the same fallback to multipart `parts`, `fieldNestingDepth`, `fieldArrayIndexLimit`, and Fastify `jsonFieldsSize`, while a Fastify field with `maxCount: NaN` accepts zero files. [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10) · [12.6.1 release notes](https://github.com/nestjs/nest/releases/tag/v12.6.1)
