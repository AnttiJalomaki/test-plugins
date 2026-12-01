# Modules, Lifecycle, and Configuration

## Runtime requirements and project tooling

### ESM packages and Node.js requirements

Source: `12.0.0`.

Core packages ship as ESM and require Node.js 20.19+ on the 20.x line or 22.12+. Existing CommonJS applications can load the packages through Node's `require(esm)`.

### Node.js requirements for CLI schematics

Source: `migration-guide`.

`nest new`, `nest generate`, and `nest upgrade` inherit the `@nestjs/schematics` Node.js requirement. Use 22.22.3+ on the 22.x line, 24.15+ on the 24.x line, or 26+.

### Fastify runtime on the 11.x line

Source: `2026-11-nestjs-core-release-notes-1`.

`@nestjs/platform-fastify` 11.2.12 requires Node.js 20.19+ on 20.x or 22.12+ on 22.x. Earlier releases of those Node lines fail with `ERR_REQUIRE_ESM` when middie loads `path-to-regexp` 9. [11.2.12 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.12)

### RxJS peer dependency for HTTP adapters

Source: `2026-11-nestjs-core-release-notes-1`.

The Express, Fastify, and Node adapters declare `rxjs` as a peer dependency starting in 12.4.0. If you install an adapter separately, ensure the consuming package provides RxJS. [Peer dependency change](https://github.com/nestjs/nest/pull/18400)

### TypeScript settings for an opt-in ESM migration

Source: `migration-guide`.

CLI v11 scaffolds already use NodeNext, so set `"type": "module"` in `package.json` to switch the emitted module format. For older scaffolds still using `"module": "commonjs"`, also update `tsconfig.json`.

```json
{
  "compilerOptions": {
    "module": "nodenext",
    "moduleResolution": "nodenext",
    "resolvePackageJsonExports": true,
    "target": "ES2023"
  }
}
```

### CLI upgrade commands

Source: `12.0.0`.

Install the current CLI with `npm i -g @nestjs/cli@latest`, then run `nest upgrade` (alias `nest update`) from the project root. It upgrades `@nestjs/*` dependencies to compatible majors and applies mechanical migrations for CLI bundler settings, GraphQL, NATS, config validation, Jest, and Joi. Run `nest upgrade --dry-run` to preview the changes and manual follow-up.

Source: `12`.

Update the project's CLI and schematics with `npm i @nestjs/cli@latest @nestjs/schematics@latest` before running `nest upgrade`. The upgrade preserves the project's existing CommonJS or ESM format.

### Generated project defaults

Sources: `12.0.0`, `12`.

`nest new` offers CommonJS or ESM scaffolding. ESM projects use oxlint and Vitest; new CommonJS projects use ESLint by default and Jest. The CLI accepts Bun as a package manager.

### CLI schematics

Source: `12.0.0`.

The `decorator` schematic generates decorators using `Reflector.createDecorator()`. The `angular` schematic was removed.

### Bundling, parallel builds and startup, and declarations

Source: `12.0.0`.

Rspack is the default bundler for monorepos. Migrate deprecated `--webpack` and `--webpackPath` flags and the `webpack` and `webpackConfigPath` config keys to `--builder rspack` and `--rspackPath` for a custom config path. Both `nest build` and `nest start` support `--emit-declarations` with SWC, `--no-type-check`, and `--silent`.

Use `nest build --all --parallel 4` to build monorepo projects with a concurrency of four. Set `includeLibraryAssets` in `nest-cli.json` to copy library assets into application builds.

Source: `12`.

`nest start` also accepts `--parallel` when starting multiple projects.

Source: `migration-guide`.

Set `emitDeclarations` to `true` in `nest-cli.json` to emit `.d.ts` files when building with SWC.

### Deployment command

Source: `github-releases`.

Run `nest deploy` from the project directory to deploy to Mau. The v12 CLI installs `@nestjs/mau` on first use and forwards every argument to it.

### Package metadata exports

Source: `2026-10-nestjs-core-release-notes`.

Starting in 12.2.0, Nest packages expose `package.json` in their export maps, so tools can resolve paths such as `@nestjs/core/package.json`. [Package export change](https://github.com/nestjs/nest/pull/18122)

## Module identity, imports, and dependency injection

### Dynamic module identity in applications and tests

Source: `11.0-migration`.

NestJS 11 deduplicates dynamic modules by object reference. Save the result of a call such as `TypeOrmModule.forFeature([User])` and import that same object wherever the module should share an instance.

If repeated factory calls leave a test with multiple instances of a provider, use `module.get(Target, { each: true })` to retrieve them all for stubbing. To restore metadata-based deduplication for a test, call `Test.createTestingModule(metadata, { moduleIdGeneratorAlgorithm: 'deep-hash' })`.

### Promise exports removed

Source: `11.0.0`.

A module's `exports` array no longer supports promise entries. Export the provider token or module directly.

### Application context error policy

Source: `11.0.0`.

Override `abortOnError` when selecting a module context with `app.select(FeatureModule, { abortOnError: false })`.

### Provider lookup through module imports

Source: `github-releases`.

In 11.1.29, provider lookup through module imports stops at the first direct export that matches the injection token.

### Lazy module providers, imports, and load failures

Source: `11.2.0`.

A lazy-loaded module can reuse an existing singleton provider from an already-loaded module. Consumers in both modules can share the same provider instance and its state.

Nest scans dynamic modules that were already registered when a lazy-loaded module lists them in `imports`. The lazy module can inject providers exported by those imports.

Source: `2026-11-nestjs-core-release-notes-1`.

A failed lazy module load rolls back its module registrations as of 12.4.1. In 12.5.0, concurrent loads of the same lazy module build it once. Both changes are in 11.2.10. [Lazy-load rollback](https://github.com/nestjs/nest/pull/18385) · [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### Optional options in configurable modules with extras

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.6.0, a module generated with `ConfigurableModuleBuilder` can omit its registration options even when the builder defines extras. [Configurable module extras](https://github.com/nestjs/nest/pull/18571)

### Inline root module metadata

Source: `2026-11-nestjs-core-release-notes-1`.

Starting in 12.5.1, bootstrap accepts a module metadata object directly as the root module. [Inline root modules](https://github.com/nestjs/nest/pull/18523)

```typescript
const app = await NestFactory.create({ controllers: [AppController] });
await app.listen(3000);
```

### CQRS request-scoped providers

Source: `11-announcement`.

`@nestjs/cqrs` supports request-scoped providers, so CQRS handlers can depend on providers whose instances are created for each request.

### CLS proxy provider startup

Source: `github-releases`.

Core 11.2.2 fixes a bootstrap failure with `nestjs-cls` proxy providers that raised `ProxyProviderNotResolvedException` for `CLS_REQ`.

### Circular dependencies involving durable providers

Source: `github-releases`.

Core 11.2.3 fixes a circular dependency issue involving durable providers.

### Inherited optional dependencies

Source: `2026-09-nestjs-core-release-notes`.

In 12.1.0, a provider subclass that uses its base class constructor inherits the constructor's optional dependency metadata. [Optional dependency inheritance](https://github.com/nestjs/nest/pull/17838)

### Scoped provider dependency checks

Source: `2026-10-nestjs-core-release-notes`.

In 12.2.0, a missing dependency of a scoped provider fails bootstrap. `ModuleRef.create()` rejects classes whose dependencies are request-scoped. [Bootstrap dependency check](https://github.com/nestjs/nest/pull/18166) · [ModuleRef creation check](https://github.com/nestjs/nest/pull/18142)

Source: `2026-11-nestjs-core-release-notes-1`.

The request-scope check in `ModuleRef.create()` covers injected properties starting in 12.5.0 and 11.2.10. [Property dependency check](https://github.com/nestjs/nest/commit/6c5fed8b724f1fdaf8cae104b7768b5a28efe242) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### Optional and durable dependencies

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.5.0 and 11.2.10, an `@Optional()` dependency that is registered but fails to initialize at request time fails the consumer. Transient providers with durable dependencies are built per request. [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

## Lifecycle ordering and startup diagnostics

### Initialization and shutdown ordering

Source: `11.0-migration`.

`onModuleDestroy`, `beforeApplicationShutdown`, and `onApplicationShutdown` traverse modules in reverse initialization order. If A imports B and B imports C, C initializes first and A starts shutdown first. Global modules initialize first and shut down last.

Source: `12.0.0`.

Lifecycle hooks now run by component hierarchy level. Review initialization and teardown code and tests that rely on the relative ordering of providers or modules.

### Global enhancer startup and scope

Source: `2026-10-nestjs-core-release-notes`.

Transient global enhancers run on controllers starting in 12.1.3 and 11.2.8, and a class-based global enhancer registered for static resolution can fail at startup if its dependencies require request scope. In 12.2.0 and 11.2.8, a global enhancer the injector fails to instantiate aborts startup. [12.1.3 release notes](https://github.com/nestjs/nest/releases/tag/v12.1.3) · [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

### Scoped global exception filters

Source: `2026-10-nestjs-core-release-notes`.

In 12.2.0, Nest logs a startup warning for a request- or transient-scoped `APP_FILTER`, because it catches only exceptions from controllers. [Scoped filter warning](https://github.com/nestjs/nest/commit/df5275c5e18c99854efb42119496244082ebec0c)

### Startup diagnostics for enhancers and validation

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.5.0 and 11.2.10, a guard, interceptor, or pipe binding that cannot run fails bootstrap, such as a guard class registered as `useValue` for `APP_GUARD`. Nest logs warnings for unusable exception filters, filter classes attached to middleware, and `ValidationPipe` receiving no parameter types. [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### Hybrid app initialization

Source: `2026-10-nestjs-core-release-notes`.

In 12.2.0, a hybrid app owns initialization hooks and WebSocket gateway binding for its attached microservices. A standalone microservice runs its initialization hooks once when `init()` is called. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0)

### Missing metadata on decorated subclasses

Source: `2026-11-nestjs-core-release-notes-2`.

In 12.6.2, Nest warns when a decorated subclass compiled without decorator metadata would receive `undefined` for one of its own constructor parameters, even if its base class has metadata. [Subclass metadata diagnostic](https://github.com/nestjs/nest/pull/18698)

### Parameter pipes and mixins

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.5.0 and 11.2.10, parameter pipes run on controllers built with mixins or wrapped by a class decorator returning a proxy. WebSocket and microservice parameter pipes are scoped to their execution context, and `mixin()` preserves the scope declared by the source class. [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

## Metadata, discovery, decorators, and public types

### Reflector return values and inference

Source: `11.0-migration`.

`getAllAndMerge()` returns the object directly for a single object-valued metadata entry. `getAllAndOverride()` now returns `T | undefined`, and the Reflector methods infer the transformed type of a `ReflectableDecorator`.

### Discovery of factories, subclasses, and overrides

Source: `2026-09-nestjs-core-release-notes`.

Starting in 12.0.2, discovery decorators can be used to find factory providers through `DiscoveryService`. [Factory provider discovery](https://github.com/nestjs/nest/pull/17667)

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.6.0 `DiscoveryService` finds subclasses through a discovery decorator on their base class. In 12.6.1 metadata queries honor module filters and use the replacement provider's metadata after an override. [Inherited discovery metadata](https://github.com/nestjs/nest/pull/18582) · [Module filters](https://github.com/nestjs/nest/pull/18626) · [Provider overrides](https://github.com/nestjs/nest/pull/18665)

### Composed decorator behavior and type signatures

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.6.1, `applyDecorators()` honors a decorator's returned class or method descriptor. It also forwards the argument index to parameter decorators, so `@applyDecorators(Inject(TOKEN))` works on a constructor parameter. [Decorator composition](https://github.com/nestjs/nest/pull/18688)

Source: `2026-11-nestjs-core-release-notes-2`.

In 12.6.2, `applyDecorators()` type-checks as a class, method, property, or parameter decorator. The 12.6.1 return type can cause TS1270 even with `skipLibCheck`. [Decorator signatures](https://github.com/nestjs/nest/pull/18710)

### Public application, option, and host types

Source: `2026-11-nestjs-core-release-notes-1`.

Starting in 12.6.1, import `ShutdownHooksOptions` and `GlobalPrefixOptions` from `@nestjs/common`. [Public type exports](https://github.com/nestjs/nest/pull/18694)

Source: `2026-11-nestjs-core-release-notes-2`.

Starting in 12.6.2, import these types from `@nestjs/common`: `GetOrResolveOptions`, `SelectOptions`, `HttpArgumentsHost`, `RpcArgumentsHost`, `WsArgumentsHost`, `CorsOptions`, `CorsOptionsDelegate`, and `HttpsOptions`. [Public type exports](https://github.com/nestjs/nest/pull/18714)

## Testing providers and instrumentation

### Provider overrides

Source: `2026-09-nestjs-core-release-notes`.

Starting in 12.1.1, `overrideProvider(token).useClass()` and `overrideProvider(token).useFactory()` can replace an original `useValue` registration. [Provider override fix](https://github.com/nestjs/nest/pull/17860)

Source: `2026-11-nestjs-core-release-notes-1`.

Starting in 12.4.0, `overrideProvider(token).useValue(undefined)` applies the override, allowing a test to inject an explicit `undefined`. [Provider override fix](https://github.com/nestjs/nest/pull/18410)

### Test auto-mocks for scoped dependencies

Source: `2026-10-nestjs-core-release-notes`.

In 12.2.0, testing module auto-mocks can satisfy dependencies of transient and request-scoped providers. Providers that request the same mocked token share one auto-mock. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0)

### Logging options in testing modules

Source: `2026-11-nestjs-core-release-notes-1`.

In 12.6.0, `createNestApplication()` and `createNestMicroservice()` apply logging options like `NestFactory`. `logger: true` keeps logging enabled and `forceConsole: true` sends logs through `console`. [Testing logger options](https://github.com/nestjs/nest/pull/18618)

### Instrumentation in testing modules and application contexts

Source: `2026-11-nestjs-core-release-notes-2`.

In 12.6.3, pass `instrument` in the second argument to `Test.createTestingModule()`. Its `instanceDecorator` runs for providers, including overrides, and applications and microservices created from the module inherit the instrument unless they supply their own. In both testing modules and standalone application contexts, providers created by `resolve()` also pass through the decorator. [Testing instrumentation](https://github.com/nestjs/nest/pull/18743)

```typescript
import { Test } from '@nestjs/testing';

const moduleRef = await Test.createTestingModule(
  { imports: [AppModule] },
  { instrument },
).compile();
```

## Configuration validation and caching

### Config lookup precedence

Source: `11.0-migration`.

In `@nestjs/config` 4, `ConfigService.get()` checks internal configuration from namespaces or custom config files first, followed by validated environment values and then `process.env`. Set `skipProcessEnv: true` in `ConfigModule.forRoot()` to skip the direct `process.env` lookup.

### Validation of predefined environment variables

Source: `11.0-migration`.

Replace the deprecated `ignoreEnvVars` option with `ConfigModule.forRoot({ validatePredefined: false })` to exclude variables already in `process.env` when the module loads. Variables loaded by the module from a `.env` file remain eligible for validation.

### Standard Schema and Joi configuration validation

Source: `12.0.0`.

`ConfigModule.forRoot()` accepts a Standard Schema-compatible `validationSchema`, for example `ConfigModule.forRoot({ validationSchema: z.object({ PORT: z.coerce.number().default(3000) }) })`. If you use Joi, upgrade to Joi 18+ and move Joi-specific settings under `validationOptions.libraryOptions`.

Source: `migration-guide`.

For Joi schemas, `@nestjs/config` merges `validationOptions.libraryOptions` over `allowUnknown: true` and `abortEarly: false`. Setting only `allowUnknown: false` still reports multiple validation errors.

### Keyv cache stores and stored values

Source: `11.0-migration`.

Replace the singular `store` setting with a `stores` array of Keyv adapters when configuring an external cache. Keyv stores an envelope with `value` and `expires` fields and unwraps `value` on reads through its API. Account for the new format if you read the backend directly or need entries written by the previous cache manager.

```typescript
import { CacheModule } from '@nestjs/cache-manager';
import KeyvRedis from '@keyv/redis';

CacheModule.registerAsync({
  useFactory: () => ({ stores: [new KeyvRedis('redis://localhost:6379')] }),
});
```
