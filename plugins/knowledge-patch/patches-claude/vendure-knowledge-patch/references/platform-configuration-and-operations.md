# Platform configuration and operations

## Package upgrades and database migrations

### Package alignment and database schema

*Source: `2026-09-vendure-core-release-notes`; `2026-10-vendure-core-release-notes`; `2026-11-vendure-core-release-notes`.*

Upgrade all `@vendure/*` packages together to the target version. The upgrades to 3.7.3, 3.7.4, 3.8.1, and 3.8.2 use the existing database schema. Version 3.8.1 corrects false schema drift reports on 21 core junction-table foreign keys with TypeORM 1.1.2.

### Database migrations

*Source: `official-changelog-2025-current`.*

With `DefaultCachePlugin`, upgrading to 3.2.0 requires changing the precision of `CacheItem.expiresAt` to 3. For 3.4.0, generate a migration for the Settings Store table and the `Order.orderPlacedAt` index, plus the `JobItem.createdAt` index if you use `DefaultJobQueuePlugin`.

### Migration diagnostics

*Source: `2026-10-vendure-core-release-notes`.*

In 3.7.4, read the `vendure migrate` diagnostics for migration patterns that match zero files or a schema that differs from the entities, even if the command exits successfully. Pass an `onDiagnostic` callback in `RunMigrationsOptions` to receive the same diagnostics from `runMigrations()`, for example `onDiagnostic: diagnostic => console.warn(diagnostic)`.

### GraphQL dependency compatibility

*Source: `official-changelog-2025-current`.*

Version 3.6.4 reverts the dependency change from 3.6.3 and accepts `graphql` `^16.11.0`. Remove any workaround added specifically for the 3.6.3 incompatibility.

## Settings, custom fields, and region services

### Settings Store

*Source: `official-changelog-2025-current`.*

The 3.4.0 Settings Store persists global and scoped settings, with separate read and write permissions added in 3.5.0 and a Dashboard management page in 3.6.0. Version 3.4.2 adds context-first calls to `SettingsStoreService` alongside the older context-last forms.

```ts
await settingsStore.set(ctx, key, value)
const current = await settingsStore.get(ctx, key)

await settingsStore.setMany(ctx, values)
const selected = await settingsStore.getMany(ctx, keys)
```

### Custom field visibility and deprecation

*Source: `official-changelog-2025-current`.*

Version 3.4.0 supports marking custom fields with the GraphQL `@deprecated` directive. Use the custom-field config option `dashboard: false` (3.5.6) to hide a field from the Dashboard.

### Custom fields on plugin entities

*Source: `2026-10-vendure-core-release-notes`.*

In 3.7.4, a plugin's configuration function can append custom fields to its own entities, for example `config.customFields.MyEntity.push({ name: 'externalId', type: 'string' })`.

### Localized custom fields

*Source: `2026-10-vendure-core-release-notes`.*

In 3.7.4, `localeText` custom fields support sorting and CSV translation columns. Config validation requires the entity to be translatable.

### Custom field validation

*Source: `2026-10-vendure-core-release-notes`.*

In 3.7.4, `registerCustomerAccount` validates supplied custom fields. In 3.8.1, list custom fields type the `injector` and `ctx` parameters of the `validate` callback.

### Province entity and service

*Source: `official-changelog-2025-current`.*

From 3.7.1, plugins can import `Province` and `ProvinceService` from `@vendure/core` for province data and operations.

```ts
import { Province, ProvinceService } from '@vendure/core'
```

## Startup and blocking events

### Server startup hooks

*Source: `official-changelog-2025-current`.*

Use `onBeforeAppListen` (3.6.0) to configure the Nest application before it starts listening, or subscribe to `BootstrappedEvent` for server readiness. In 3.7.2, a route-scoped parser installed in the pre-listen hook no longer disables normal body parsing elsewhere.

### Startup output

*Source: `2026-10-vendure-core-release-notes`.*

In 3.8.1, both server and worker emit a banner at the end of startup, displayed as a box in an interactive terminal with the default logger. CI, non-interactive environments, and custom loggers receive one `Logger.info` line per start.

### Blocking event handler ordering

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

Two handlers can declare the same ordering constraint using `after` on one and `before` on the other. A cycle spanning three or more handlers raises `Circular dependency detected`, names the handlers, and leaves the rejected handler unregistered.

## Scheduled tasks and job lifecycle

### Scheduled tasks and job cleanup

*Source: `official-changelog-2025-current`.*

From 3.3.0, scheduled tasks receive a `RequestContext`, can be run manually, and include a task for cleaning up jobs from the database. Version 3.6.3 prevents duplicate execution of fast scheduled tasks, and 3.4.2 handles stale task locks.

### Job queue configuration

*Source: `official-changelog-2025-current`.*

Jobs support a priority option from 3.2.0, and 3.1.8 fixes application of BullMQ `workerOptions`. BullMQ Redis keys honor a custom prefix from 3.2.1, and `RedisJobBufferStorageStrategy` honors its configured prefix from 3.5.2.

### Core job snapshots and cancellation

*Source: `2026-10-vendure-core-release-notes`.*

In 3.7.4, `InMemoryJobQueueStrategy.findOne()` and `findMany()` return snapshots so `SubscribableJob.updates()` can deliver successive updates. A job cancelled while running stays cancelled when its processor returns, and plugins can import `SubscribableJob` from `@vendure/core`.

### Polling job queue shutdown

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

The polling queue waits for an in-flight job claim before it stops, so shutdown during the claim no longer leaves the job stranded in `RUNNING`.

### BullMQ job IDs and cancellation

*Source: `2026-10-vendure-core-release-notes`.*

In 3.8.1, the Admin API `job`, `jobsById`, and `cancelJob` operations accept custom BullMQ job IDs. Cancellation is scoped to the queue prefix when multiple installations share Redis.

### BullMQ cancellation at startup

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

`BullMQJobQueueStrategy` subscribes to cancellations once Redis is ready, so cancellation of running jobs works even if the Redis connection was still opening during startup.

### Redis connection ownership

*Source: `2026-10-vendure-core-release-notes`.*

In 3.8.1, `BullMQJobQueueStrategy` accepts a `Redis` or `Cluster` instance as its `connection`. The strategy and `RedisJobBufferStorageStrategy` close the connections they open on shutdown, while the caller owns the connections it supplies.

## Redis cache tags

### Redis cache tags

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

`RedisCacheStrategy` stores tags in expiring sorted sets at `<namespace>:ztag:<tag>`. Tagged writes use `EVAL`, so grant the Redis ACL user `@scripting` and use Redis 3.2 or a compatible server such as Valkey. `invalidateTags()` processes entries in batches of 1,000, throws on Redis command errors, and still clears legacy `<namespace>:tag:<tag>` sets. During a rolling upgrade, invalidations from older instances leave entries tagged by upgraded instances cached until their TTL expires or an upgraded instance invalidates them.
