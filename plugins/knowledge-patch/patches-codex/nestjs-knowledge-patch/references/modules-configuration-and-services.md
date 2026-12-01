# Modules, Configuration, and Services

## CLI upgrades, scaffolding, and builds

### Global and project-local CLI upgrades

**CLI upgrade command (12.0.0).** Install the current CLI with `npm i -g @nestjs/cli@latest`, then run `nest upgrade` (alias `nest update`) from the project root. It upgrades `@nestjs/*` dependencies to compatible majors and applies mechanical migrations for CLI bundler settings, GraphQL, NATS, config validation, Jest, and Joi. Run `nest upgrade --dry-run` to preview the changes and manual follow-up.

**Upgrading with a project-local CLI (12).** Update the project's CLI and schematics with `npm i @nestjs/cli@latest @nestjs/schematics@latest` before running `nest upgrade`. The upgrade preserves the project's existing CommonJS or ESM format.

### Node.js requirements for CLI schematics (migration-guide)

`nest new`, `nest generate`, and `nest upgrade` inherit the `@nestjs/schematics` Node.js requirement. Use 22.22.3+ on the 22.x line, 24.15+ on the 24.x line, or 26+.

### Generated project defaults

**Generated project defaults (12.0.0).** `nest new` offers CommonJS or ESM scaffolding. Generated ESM projects use oxlint. Generated projects use Vitest for ESM projects and Jest for CommonJS projects. The CLI accepts Bun as a package manager.

**CommonJS scaffold linting (12).** New CommonJS projects generated with `nest new` use ESLint by default.

### CLI schematics (12.0.0)

The `decorator` schematic generates decorators using `Reflector.createDecorator()`. The `angular` schematic was removed.

### Bundling, declarations, assets, and parallel commands

**Rspack and CLI build options (12.0.0).** Rspack is the default bundler for monorepos. Migrate deprecated `--webpack` and `--webpackPath` flags and the `webpack` and `webpackConfigPath` config keys to `--builder rspack` and `--rspackPath` for a custom config path. Both `nest build` and `nest start` support `--emit-declarations` with SWC, `--no-type-check`, and `--silent`.

Use `nest build --all --parallel 4` to build monorepo projects with a concurrency of four. Set `includeLibraryAssets` in `nest-cli.json` to copy library assets into application builds.

**SWC declaration setting (migration-guide).** Set `emitDeclarations` to `true` in `nest-cli.json` to emit `.d.ts` files when building with SWC.

**Parallel startup (12).** `nest start` also accepts `--parallel` when starting multiple projects.

### TypeScript settings for an opt-in ESM migration (migration-guide)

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

### Deployment command (github-releases)

Run `nest deploy` from the project directory to deploy to Mau. The v12 CLI installs `@nestjs/mau` on first use and forwards every argument to it.

### Package metadata exports (2026-10-nestjs-core-release-notes)

Starting in 12.2.0, Nest packages expose `package.json` in their export maps, so tools can resolve paths such as `@nestjs/core/package.json`. [Package export change](https://github.com/nestjs/nest/pull/18122)

## Configuration, cache, and health checks

### Config lookup precedence (11.0-migration)

In `@nestjs/config` 4, `ConfigService.get()` checks internal configuration from namespaces or custom config files first, followed by validated environment values and then `process.env`. Set `skipProcessEnv: true` in `ConfigModule.forRoot()` to skip the direct `process.env` lookup.

### Validation of predefined environment variables (11.0-migration)

Replace the deprecated `ignoreEnvVars` option with `ConfigModule.forRoot({ validatePredefined: false })` to exclude variables already in `process.env` when the module loads. Variables loaded by the module from a `.env` file remain eligible for validation.

### Schema validation and Joi options

**Config validation through Standard Schema (12.0.0).** `ConfigModule.forRoot()` accepts a Standard Schema-compatible `validationSchema`, for example `ConfigModule.forRoot({ validationSchema: z.object({ PORT: z.coerce.number().default(3000) }) })`. If you use Joi, upgrade to Joi 18+ and move Joi-specific settings under `validationOptions.libraryOptions`.

**Joi defaults with library options (migration-guide).** For Joi schemas, `@nestjs/config` merges `validationOptions.libraryOptions` over `allowUnknown: true` and `abortEarly: false`. Setting only `allowUnknown: false` still reports multiple validation errors.

### Keyv cache stores and stored values (11.0-migration)

Replace the singular `store` setting with a `stores` array of Keyv adapters when configuring an external cache. Keyv stores an envelope with `value` and `expires` fields and unwraps `value` on reads through its API. Account for the new format if you read the backend directly or need entries written by the previous cache manager.

```typescript
import { CacheModule } from '@nestjs/cache-manager';
import KeyvRedis from '@keyv/redis';

CacheModule.registerAsync({
  useFactory: () => ({ stores: [new KeyvRedis('redis://localhost:6379')] }),
});
```

### Custom health indicators and snapshot construction

**Terminus custom health indicator results (11.0-migration).** Inject `HealthIndicatorService` from `TerminusModule` and return the result of `check(key).up()` or `check(key).down()`. A down result can carry a metadata object or a message string. The legacy `HealthIndicator` and `HealthCheckError` are deprecated and scheduled for removal in the next major version.

```typescript
import { Injectable } from '@nestjs/common';
import { HealthIndicatorService } from '@nestjs/terminus';

@Injectable()
export class QueueIndicator {
  constructor(private readonly health: HealthIndicatorService) {}

  check(key: string, pending: number) {
    const indicator = this.health.check(key);
    if (pending > 100) {
      return indicator.down({ pending });
    }
    return indicator.up();
  }
}
```

**Transient Terminus indicators in snapshot mode (11.1.x-selected).** Version 11.1.23 restores lazy construction of transient Terminus health indicators in snapshot mode. Versions 11.1.20 through 11.1.22 eagerly constructed them.

## Module identity, exports, and lazy loading

### Dynamic module identity in applications and tests (11.0-migration)

NestJS 11 deduplicates dynamic modules by object reference. Save the result of a call such as `TypeOrmModule.forFeature([User])` and import that same object wherever the module should share an instance.

If repeated factory calls leave a test with multiple instances of a provider, use `module.get(Target, { each: true })` to retrieve them all for stubbing. To restore metadata-based deduplication for a test, call `Test.createTestingModule(metadata, { moduleIdGeneratorAlgorithm: 'deep-hash' })`.

### Promise exports removed (11.0.0)

A module's `exports` array no longer supports promise entries. Export the provider token or module directly.

### Application context error policy (11.0.0)

Override `abortOnError` when selecting a module context with `app.select(FeatureModule, { abortOnError: false })`.

### Lazy module providers, imports, and load failures

**Singleton reuse in lazy modules (11.2.0).** A lazy-loaded module can reuse an existing singleton provider from an already-loaded module. Consumers in both modules can share the same provider instance and its state.

**Pre-registered dynamic imports in lazy modules (11.2.0).** Nest scans dynamic modules that were already registered when a lazy-loaded module lists them in `imports`. The lazy module can inject providers exported by those imports.

**Failed and concurrent lazy module loads (2026-11-nestjs-core-release-notes-1).** A failed lazy module load rolls back its module registrations as of 12.4.1. In 12.5.0, concurrent loads of the same lazy module build it once. Both changes are in 11.2.10. [Lazy-load rollback](https://github.com/nestjs/nest/pull/18385) · [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### Provider lookup through module imports (github-releases)

In 11.1.29, provider lookup through module imports stops at the first direct export that matches the injection token.

### Inline root module metadata (2026-11-nestjs-core-release-notes-1)

Starting in 12.5.1, bootstrap accepts a module metadata object directly as the root module. [Inline root modules](https://github.com/nestjs/nest/pull/18523)

```typescript
const app = await NestFactory.create({ controllers: [AppController] });
await app.listen(3000);
```

### Optional options in configurable modules with extras (2026-11-nestjs-core-release-notes-1)

In 12.6.0, a module generated with `ConfigurableModuleBuilder` can omit its registration options even when the builder defines extras. [Configurable module extras](https://github.com/nestjs/nest/pull/18571)

## Provider scopes, dependencies, and discovery

### Optional dependency inheritance and initialization

**Inherited optional dependencies (2026-09-nestjs-core-release-notes).** In 12.1.0, a provider subclass that uses its base class constructor inherits the constructor's optional dependency metadata. [Optional dependency inheritance](https://github.com/nestjs/nest/pull/17838)

**Optional and durable dependencies (2026-11-nestjs-core-release-notes-1).** In 12.5.0 and 11.2.10, an `@Optional()` dependency that is registered but fails to initialize at request time fails the consumer. Transient providers with durable dependencies are built per request. [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### Circular dependencies involving durable providers (github-releases)

Core 11.2.3 fixes a circular dependency issue involving durable providers.

### CLS proxy provider startup (github-releases)

Core 11.2.2 fixes a bootstrap failure with `nestjs-cls` proxy providers that raised `ProxyProviderNotResolvedException` for `CLS_REQ`.

### Scoped dependencies and ModuleRef.create

**Scoped provider dependency checks (2026-10-nestjs-core-release-notes).** In 12.2.0, a missing dependency of a scoped provider fails bootstrap. `ModuleRef.create()` rejects classes whose dependencies are request-scoped. [Bootstrap dependency check](https://github.com/nestjs/nest/pull/18166) · [ModuleRef creation check](https://github.com/nestjs/nest/pull/18142)

**Request-scoped property injection with ModuleRef.create (2026-11-nestjs-core-release-notes-1).** The request-scope check in `ModuleRef.create()` covers injected properties starting in 12.5.0 and 11.2.10. [Property dependency check](https://github.com/nestjs/nest/commit/6c5fed8b724f1fdaf8cae104b7768b5a28efe242) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

### Factory and inherited provider discovery

**Discovering factory providers (2026-09-nestjs-core-release-notes).** Starting in 12.0.2, discovery decorators can be used to find factory providers through `DiscoveryService`. [Factory provider discovery](https://github.com/nestjs/nest/pull/17667)

**Discovery metadata and provider overrides (2026-11-nestjs-core-release-notes-1).** In 12.6.0 `DiscoveryService` finds subclasses through a discovery decorator on their base class. In 12.6.1 metadata queries honor module filters and use the replacement provider's metadata after an override. [Inherited discovery metadata](https://github.com/nestjs/nest/pull/18582) · [Module filters](https://github.com/nestjs/nest/pull/18626) · [Provider overrides](https://github.com/nestjs/nest/pull/18665)

### CQRS request-scoped providers (11-announcement)

`@nestjs/cqrs` supports request-scoped providers, so CQRS handlers can depend on providers whose instances are created for each request.

## Metadata, decorators, and startup diagnostics

### Reflector return values and inference (11.0-migration)

`getAllAndMerge()` returns the object directly for a single object-valued metadata entry. `getAllAndOverride()` now returns `T | undefined`, and the Reflector methods infer the transformed type of a `ReflectableDecorator`.

### Composed decorator behavior and type signatures

**Composed decorator return values and parameters (2026-11-nestjs-core-release-notes-1).** In 12.6.1, `applyDecorators()` honors a decorator's returned class or method descriptor. It also forwards the argument index to parameter decorators, so `@applyDecorators(Inject(TOKEN))` works on a constructor parameter. [Decorator composition](https://github.com/nestjs/nest/pull/18688)

**Composed decorator type signatures (2026-11-nestjs-core-release-notes-2).** In 12.6.2, `applyDecorators()` type-checks as a class, method, property, or parameter decorator. The 12.6.1 return type can cause TS1270 even with `skipLibCheck`. [Decorator signatures](https://github.com/nestjs/nest/pull/18710)

### Missing metadata on decorated subclasses (2026-11-nestjs-core-release-notes-2)

In 12.6.2, Nest warns when a decorated subclass compiled without decorator metadata would receive `undefined` for one of its own constructor parameters, even if its base class has metadata. [Subclass metadata diagnostic](https://github.com/nestjs/nest/pull/18698)

### Global enhancers, scoped filters, and unusable bindings

**Global enhancer startup and scope (2026-10-nestjs-core-release-notes).** Transient global enhancers run on controllers starting in 12.1.3 and 11.2.8, and a class-based global enhancer registered for static resolution can fail at startup if its dependencies require request scope. In 12.2.0 and 11.2.8, a global enhancer the injector fails to instantiate aborts startup. [12.1.3 release notes](https://github.com/nestjs/nest/releases/tag/v12.1.3) · [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0) · [11.2.8 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.8)

**Scoped global exception filters (2026-10-nestjs-core-release-notes).** In 12.2.0, Nest logs a startup warning for a request- or transient-scoped `APP_FILTER`, because it catches only exceptions from controllers. [Scoped filter warning](https://github.com/nestjs/nest/commit/df5275c5e18c99854efb42119496244082ebec0c)

**Startup diagnostics for enhancers and validation (2026-11-nestjs-core-release-notes-1).** In 12.5.0 and 11.2.10, a guard, interceptor, or pipe binding that cannot run fails bootstrap, such as a guard class registered as `useValue` for `APP_GUARD`. Nest logs warnings for unusable exception filters, filter classes attached to middleware, and `ValidationPipe` receiving no parameter types. [12.5.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.5.0) · [11.2.10 release notes](https://github.com/nestjs/nest/releases/tag/v11.2.10)

## Testing providers and logging

### Provider overrides for values, classes, and factories

**Test overrides for value providers (2026-09-nestjs-core-release-notes).** Starting in 12.1.1, `overrideProvider(token).useClass()` and `overrideProvider(token).useFactory()` can replace an original `useValue` registration. [Provider override fix](https://github.com/nestjs/nest/pull/17860)

**Testing provider overrides with undefined (2026-11-nestjs-core-release-notes-1).** Starting in 12.4.0, `overrideProvider(token).useValue(undefined)` applies the override, allowing a test to inject an explicit `undefined`. [Provider override fix](https://github.com/nestjs/nest/pull/18410)

### Test auto-mocks for scoped dependencies (2026-10-nestjs-core-release-notes)

In 12.2.0, testing module auto-mocks can satisfy dependencies of transient and request-scoped providers. Providers that request the same mocked token share one auto-mock. [12.2.0 release notes](https://github.com/nestjs/nest/releases/tag/v12.2.0)

### Logging options in testing modules (2026-11-nestjs-core-release-notes-1)

In 12.6.0, `createNestApplication()` and `createNestMicroservice()` apply logging options like `NestFactory`. `logger: true` keeps logging enabled and `forceConsole: true` sends logs through `console`. [Testing logger options](https://github.com/nestjs/nest/pull/18618)

## GraphQL subscriptions and IDE configuration

### GraphQL subscriptions (12.0.0)

Migrate from `subscriptions-transport-ws` to `graphql-ws` on both the server and its clients because the protocols are wire-incompatible. Review `onConnect` callbacks when switching.

### GraphiQL defaults and options

**GraphQL IDE default (12.0.0).** GraphiQL is the default IDE. Replace the `playground` option with `graphiql` and pass an options object to customize it.

**GraphiQL endpoint and header options (migration-guide).** Set `graphiql.url` to configure the IDE endpoint. The options also support initial headers, header persistence, and an editable headers panel.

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
