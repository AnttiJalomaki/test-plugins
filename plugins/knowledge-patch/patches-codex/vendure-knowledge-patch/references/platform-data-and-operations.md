# Platform, Data, and Operations

## Package upgrades and migrations

### Coordinated package upgrades [^s] [^t] [^n]

Upgrade all `@vendure/*` packages together to the target version. Versions 3.7.3, 3.7.4, 3.8.1, and 3.8.2 use the existing database schema. Version 3.8.1 corrects false schema drift reports on 21 core junction-table foreign keys with TypeORM 1.1.2.

### Database migrations [^o]

With `DefaultCachePlugin`, upgrading to 3.2.0 requires changing the precision of `CacheItem.expiresAt` to 3. For 3.4.0, generate a migration for the Settings Store table and the `Order.orderPlacedAt` index, plus the `JobItem.createdAt` index if you use `DefaultJobQueuePlugin`.

### GraphQL dependency compatibility [^o]

Version 3.6.4 reverts the dependency change from 3.6.3 and accepts `graphql` `^16.11.0`. Remove any workaround added specifically for the 3.6.3 incompatibility.

### Migration diagnostics [^t]

In 3.7.4, read the `vendure migrate` diagnostics for migration patterns that match zero files or a schema that differs from the entities, even if the command exits successfully. Pass an `onDiagnostic` callback in `RunMigrationsOptions` to receive the same diagnostics from `runMigrations()`, for example `onDiagnostic: diagnostic => console.warn(diagnostic)`.

## Settings Store and custom-field configuration

### Settings Store [^o]

The 3.4.0 Settings Store persists global and scoped settings, with separate read and write permissions added in 3.5.0 and a Dashboard management page in 3.6.0. Version 3.4.2 adds context-first calls to `SettingsStoreService` alongside the older context-last forms.

```ts
await settingsStore.set(ctx, key, value)
const current = await settingsStore.get(ctx, key)

await settingsStore.setMany(ctx, values)
const selected = await settingsStore.getMany(ctx, keys)
```

### Custom field visibility and deprecation [^o]

Version 3.4.0 supports marking custom fields with the GraphQL `@deprecated` directive. Use the custom-field config option `dashboard: false` (3.5.6) to hide a field from the Dashboard.

### Custom fields on plugin entities [^t]

In 3.7.4, a plugin's configuration function can append custom fields to its own entities, for example `config.customFields.MyEntity.push({ name: 'externalId', type: 'string' })`.

### Localized custom fields [^t]

In 3.7.4, `localeText` custom fields support sorting and CSV translation columns. Config validation requires the entity to be translatable.

### Custom field validation [^t]

In 3.7.4, `registerCustomerAccount` validates supplied custom fields. In 3.8.1, list custom fields type the `injector` and `ctx` parameters of the `validate` callback.

## Customer and role channel assignment

### Customer channel assignment [^o]

Use `CustomerChannelAssignmentStrategy` in 3.7.0 to control automatic assignment of customers to channels.

### Roles on programmatically created channels [^s]

`ChannelService.create()` assigns the SuperAdmin and Customer roles to the new channel.

## Startup hooks and health checks

### Server startup hooks [^o]

Use `onBeforeAppListen` (3.6.0) to configure the Nest application before it starts listening, or subscribe to `BootstrappedEvent` for server readiness. In 3.7.2, a route-scoped parser installed in the pre-listen hook no longer disables normal body parsing elsewhere.

### Startup output [^t]

In 3.8.1, both server and worker emit a banner at the end of startup, displayed as a box in an interactive terminal with the default logger. CI, non-interactive environments, and custom loggers receive one `Logger.info` line per start.

### Custom health checks [^o]

External-component health checks were deprecated in 3.6.0, and 3.7.0 removes the transitive `@nestjs/terminus` dependency. Install it directly if custom health checks import it.

### Health endpoint [^t]

The `/health` endpoint skips health-check strategies, so run any dependency checks separately.

## Scheduled tasks, queues, and Redis connections

### Scheduled tasks and job cleanup [^o]

From 3.3.0, scheduled tasks receive a `RequestContext`, can be run manually, and include a task for cleaning up jobs from the database. Version 3.6.3 prevents duplicate execution of fast scheduled tasks, and 3.4.2 handles stale task locks.

### Job queue configuration [^o]

Jobs support a priority option from 3.2.0, and 3.1.8 fixes application of BullMQ `workerOptions`. BullMQ Redis keys honor a custom prefix from 3.2.1, and `RedisJobBufferStorageStrategy` honors its configured prefix from 3.5.2.

### Core job snapshots and cancellation [^t]

In 3.7.4, `InMemoryJobQueueStrategy.findOne()` and `findMany()` return snapshots so `SubscribableJob.updates()` can deliver successive updates. A job cancelled while running stays cancelled when its processor returns, and plugins can import `SubscribableJob` from `@vendure/core`.

### BullMQ job IDs and cancellation [^t]

In 3.8.1, the Admin API `job`, `jobsById`, and `cancelJob` operations accept custom BullMQ job IDs. Cancellation is scoped to the queue prefix when multiple installations share Redis.

### Redis connection ownership [^t]

In 3.8.1, `BullMQJobQueueStrategy` accepts a `Redis` or `Cluster` instance as its `connection`. The strategy and `RedisJobBufferStorageStrategy` close the connections they open on shutdown, while the caller owns the connections it supplies.

### Polling job queue shutdown [^n]

The polling queue waits for an in-flight job claim before it stops, so shutdown during the claim no longer leaves the job stranded in `RUNNING`.

### BullMQ cancellation at startup [^n]

`BullMQJobQueueStrategy` subscribes to cancellations once Redis is ready, so cancellation of running jobs works even if the Redis connection was still opening during startup.

## Redis cache tags and rolling upgrades

### Redis cache tags [^n]

`RedisCacheStrategy` stores tags in expiring sorted sets at `<namespace>:ztag:<tag>`. Tagged writes use `EVAL`, so grant the Redis ACL user `@scripting` and use Redis 3.2 or a compatible server such as Valkey. `invalidateTags()` processes entries in batches of 1,000, throws on Redis command errors, and still clears legacy `<namespace>:tag:<tag>` sets. During a rolling upgrade, invalidations from older instances leave entries tagged by upgraded instances cached until their TTL expires or an upgraded instance invalidates them.

## CLI development, Console, and Platform

### CLI project commands [^o]

Version 3.4.0 adds non-interactive CLI operation, and 3.5.0 adds the `schema` command and makes code generation use a schema file. Version 3.7.0 adds `dev`, `build`, and `start` lifecycle commands and a `doctor` project check.

```sh
npx vendure doctor
npx vendure dev
```

### CLI support for monorepo dependencies [^s]

The CLI resolves hoisted dependencies in monorepos, including workspaces without a local `node_modules`.

### Development watch options [^t]

In 3.7.4, `vendure dev` keeps watching after TypeScript compile errors in the server or worker. CLI plugins can use `DevOptions.reloadIgnorePaths` to exclude generated paths from restart triggers.

### Non-interactive Console project linking [^n]

Pass `--console-project <id|slug>` to skip the project picker. With `--non-interactive`, the command uses the login stored by `vendure auth login`.

```sh
vendure console link --console-project my-project --non-interactive
```

### Console login renewal [^n]

`vendure auth login` and `vendure auth status` check whether the stored login can be renewed, and `vendure console link` reports expired or revoked logins. `vendure auth status` exits with code 1 when renewal is unavailable, and its `--json` output includes `renewable` and `renewalError`.

### Platform trial command [^t]

In 3.8.1, `vendure add --platform` opens the same trial setup as the Platform entry in `vendure add` and the trial prompt in `@vendure/create`.

### Console linking and telemetry [^t]

In 3.8.1, `vendure console link` sends the telemetry installation ID when telemetry is enabled so Console can attribute the installation to the linked project.

## Scaffolding and runtime compatibility

### Project scaffolding [^o]

New projects include the Dashboard starting in 3.5.0, with a Next.js storefront option added in 3.5.2. The 3.7.2 scaffold reads the server port from `VENDURE_SERVER_PORT`.

### TanStack Start storefront scaffolding [^s]

`@vendure/create` offers TanStack Start as a storefront option.

### Node compatibility [^s]

Version 3.7.3 updates `better-sqlite3` for Node 24 and fixes a scaffold startup crash with Yarn PnP on Node 22.

### Scaffolded runtime and native dependencies [^t]

The 3.8.1 scaffold uses `node:24` in its Dockerfile, and the release lists Node.js 22, 24, and 26 as supported. When scaffolding with npm 12, the project allowlists native install scripts for `bcrypt`, `better-sqlite3`, `esbuild`, and `re2`.

### Scaffolded email and environment files [^t]

In 3.8.1, the scaffold enables EmailPlugin `devMode` only with `APP_ENV=dev`, sets `NODE_ENV=production` in the Dockerfile, and excludes `.env` from Git and the Docker build context. EmailPlugin warns at startup if `devMode` is enabled in production.

### Project scaffolding failures [^n]

`@vendure/create` times out after 10 seconds when checking the Docker daemon and after 5 minutes when running `docker compose up`. It exits with code 1 if Docker fails to respond or email templates cannot be copied.

[^o]: Source: `official-changelog-2025-current`. Versions are stated in the individual guidance.
[^s]: Source: `2026-09-vendure-core-release-notes` (3.7.3).
[^t]: Source: `2026-10-vendure-core-release-notes`. Version-specific guidance identifies 3.7.4 or 3.8.1 where supplied.
[^n]: Source: `2026-11-vendure-core-release-notes` (3.8.2).
