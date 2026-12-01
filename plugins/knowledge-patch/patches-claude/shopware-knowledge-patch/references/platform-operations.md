# Platform, Builds, and Operations

[Installation, dependencies and branch security](#installation-dependencies-and-branch-security) | [Builds, runtimes and feature modes](#builds-runtimes-and-feature-modes) | [Caches, Redis and reverse proxies](#caches-redis-and-reverse-proxies) | [Workers, scheduled tasks and Services](#workers-scheduled-tasks-and-services) | [Database maintenance and validation](#database-maintenance-and-validation) | [Filesystem deployment and access](#filesystem-deployment-and-access) | [Logging and telemetry](#logging-and-telemetry)

## Installation, dependencies and branch security

### Administration update availability

(2026-10-shopware-shopware-release-notes)

The update wizard recommends `shopware-cli project upgrade` and also offers the web installer. With `shopware.deployment.cluster_setup: true`, web recovery is disabled and `GET /api/_action/update/download-recovery` returns HTTP 403 with `FRAMEWORK__UPDATE_CLUSTER_SETUP_NOT_SUPPORTED`. Set `shopware.auto_update.hide_module: true` or `SHOPWARE_AUTO_UPDATE_HIDE_MODULE=1` to hide the wizard and notifications and make GET update actions return HTTP 403 with `FRAMEWORK__UPDATE_MODULE_HIDDEN`. `GET /api/_info/config` exposes this as `settings.hideUpdateModule`. When `shopware.auto_update.enabled` is false, `download-recovery` and `deactivate-plugins` return HTTP 403 with `FRAMEWORK__AUTO_UPDATE_DISABLED`.

### Composer installation and updates

(2026-11-shopware-shopware-release-notes-3)

Use 6.7.16.2 for Composer installs and updates on the 6.7 line. Composer's Twig security filtering and the cap in `shopware/conflicts` 0.6.3 leave 6.7.15.0 through 6.7.16.1 without an installable Twig version. 6.7.16.2 resolves this with `shopware/conflicts` 0.6.4 and `twig/twig` `^3.31.1`.

### Composer polyfill resolution

(2026-09-shopware-shopware-release-notes-1)

`shopware/core` and `shopware/platform` no longer declare that they replace Symfony polyfills or `paragonie/random_compat`, so Composer installs them when dependencies require them. Keep `symfony/polyfill-mbstring` available on PHP 8.2 and 8.3, where Core uses its `mb_ltrim()`.

### Database test coverage

(2026-09-shopware-shopware-release-notes-1)

6.7.14.0 was tested on MySQL 9.7 and MariaDB 12 in addition to MySQL 8 and MariaDB 11.

### Deprecated Composer dependencies

(6.7.13.0)

Declare `doctrine/inflector`, `symfony/monolog-bridge` or `symfony/proxy-manager-bridge` in your extension's `composer.json` if you use their classes. These packages will be dropped as core dependencies in the next major version.

### Local setup with Shopware CLI

(developer-release-notes-index)

With Docker and Shopware CLI installed, create a project interactively, then start the local environment and initialize the shop and its database.

```sh
shopware-cli project create mystore
cd mystore && make up
make setup
```

Open `http://127.0.0.1:8000` for the Storefront or `http://127.0.0.1:8000/admin` for the Administration. The local Admin login is `admin` with password `shopware`.

### PDF rendering security update

(6.6.10.21)

The PDF renderer now uses dompdf 3.1.6 to address open security advisories.

### PHP 8.5 testing

(6.7.12.2)

6.7.12.2 was tested on PHP 8.5.

### Read-only deployments

(upgrade-guide-6.7)

On a read-only filesystem such as Shopware PaaS, set `SHOPWARE_SKIP_WEBINSTALLER=1` to bypass web installer and `install.lock` checks without creating `install.lock` or public `.htaccess`. Any non-empty value enables the bypass.

### Security update for 6.6

(2026-09-shopware-shopware-release-notes-2)

6.6.10.25 fixes webhook access control and sensitive payload exposure, unsafe range aggregation inputs, privilege enforcement in user and Sync API integration administration, and newsletter double opt-in enforcement.

### Security update for the 6.6 branch

(2026-11-shopware-shopware-release-notes-3)

Upgrade 6.6 installations to 6.6.10.32 for the November security fixes and consult that release's `UPGRADE-6.6.md` for branch-specific technical changes.

### System install completion

(2026-10-shopware-shopware-release-notes)

Subscribe to `Shopware\Core\Framework\Event\SystemInstallCompletedEvent` for the CLI `Context` after a successful `bin/console system:install`. If Elasticsearch indexing is enabled and reachable, install creates empty Storefront indices and aliases. Populate them with `es:index`.

### Tested platform versions

(6.6.10.21)

6.6.10.21 was tested on PHP 8.2 and 8.4, and on MySQL 8 and MariaDB 11.

### Twig compatibility

(2026-09-shopware-shopware-release-notes-2)

6.6.10.27 is compatible with Twig 3.29.

## Builds, runtimes and feature modes

### Administration plugin builds

(upgrade-guide-6.7)

Migrate Administration build customizations from `webpack.config.js` to `vite.config.js` and publish a separate Administration plugin build for 6.7.

### Asset replacement on delayed-delete storage

(2026-11-shopware-shopware-release-notes-2)

Forced asset installs and installs with a missing manifest overwrite current files before cleaning obsolete files. Plugin deactivation drops the manifest entry and keeps public files until uninstall. Theme compilation likewise uploads replacement images and fonts before deleting obsolete assets.

### Long-running request runtimes

(upgrade-guide-6.7)

FrankenPHP and RoadRunner deployments reset services implementing Symfony's `ResetInterface` between requests without additional configuration.

### Major feature flags and individual previews

(2026-11-shopware-shopware-release-notes-2)

`V6_8_0_0=1` enables its subfeatures, including `JSON_LD_DATA` and `CACHE_REWORK`. Preview encoded media URL paths with `MEDIA_URL_PATH_ENCODING=1`, proportional taxes on percentage prices and split line items with `PROPORTIONAL_CART_TAXES=1`, or earlier persisted-cart deletion with `DELETE_CART_AFTER_ORDER_CREATION=1`. An explicit per-feature value overrides the major flag, for example `CACHE_REWORK=0`. Set `major` only on a subfeature and name its version-shaped parent. Any truthy `FEATURE_ALL` now enables every registered feature.

### Production JavaScript sourcemaps

(6.7.13.0)

Set `GENERATE_SOURCEMAPS=true` when building with `NODE_ENV=production` to emit sourcemaps for the Storefront webpack build and the Vite builds for Administration, extensions and Storefront components. Production sourcemaps default to off, and non-production builds always emit them.

```sh
GENERATE_SOURCEMAPS=true NODE_ENV=production composer build:js:admin
GENERATE_SOURCEMAPS=true NODE_ENV=production composer build:js:storefront
```

### Read replica connections between requests

(2026-10-shopware-shopware-release-notes)

With `DATABASE_REPLICA_*_URL` configured, workers switch back to the replica between HTTP requests and Messenger messages and may hold both replica and primary connections open. Add `?keepReplica=0` to `DATABASE_URL` to restore the earlier behavior.

### Service definitions gated by a major flag

(2026-11-shopware-shopware-release-notes-2)

Tag services scheduled for removal with `shopware.inactiveFeature` to remove them from the container when the flag is active. Deprecated aliases with an announced removal version are also removed in that mode. With a custom `APP_BUILD_DIR`, give each major mode its own directory. Restart workers or reboot the kernel after changing the flag.

```xml
<tag name="shopware.inactiveFeature" flag="v6.8.0.0"/>
```

## Caches, Redis and reverse proxies

### Cache compression configuration compatibility

(6.7.12.2)

Existing setups that rely on the legacy cache compression keys continue to work when only the new keys are configured.

### Cache indexer metadata

(2026-09-shopware-shopware-release-notes-1)

`GET /api/_action/cache_info` returns an `indexers` map for normal refreshes, including optional child updaters. The map excludes post-update-only indexers.

### Cache policy query parameters

(2026-10-shopware-shopware-release-notes)

With `CACHE_REWORK`, cacheable Storefront and Store API responses default to `No-Vary-Search: key-order`. Override it per policy with `headers.no_vary_search`, for example `'key-order, params=("gclid")'`. Specify only a single line of printable ASCII and exclude content-changing parameters from the ignored set. A policy without the key removes the header, including any earlier controller value.

### Cache-control hooks deprecated

(6.7.13.0)

`Shopware\Core\Framework\Adapter\Cache\Http\Event\BeforeCacheControlEvent` and `AdministrationController::CACHE_ID_HEADER` and `AdministrationController::CACHE_ID_ADMINISTRATION` are scheduled for removal in 6.8. Under `CACHE_REWORK`, which becomes the default in 6.8, the response exposes its `Cache-Control` header to the client.

### Delayed cache invalidation

(upgrade-guide-6.7)

Cache invalidation is delayed by default and `shopware.cache.invalidation.delay` is removed. Adjust the five-minute default through the `shopware.invalidate_cache` scheduled task. Send `sw-force-cache-invalidate: 1` with an API write that requires immediate invalidation.
Flush the delayed queue with `bin/console cache:clear:delayed` or `DELETE /api/_action/cache-delayed`. Inspect queued tags with `bin/console cache:watch:delayed`.

### Named Redis connections

(upgrade-guide-6.7)

Define each distinct Redis DSN as a named connection and reference that name under `shopware.cache.invalidation.delay_options.connection`, `shopware.increment.<increment_name>.config.connection`, `shopware.number_range.config.connection` or `cart.storage.config.connection`. The corresponding legacy DSN and URL keys are deprecated.

### Removed cache tagging and SQL settings

(upgrade-guide-6.7)

Remove `shopware.cache.tagging.each_config`, `shopware.cache.tagging.each_snippet` and `shopware.cache.tagging.each_theme_config`. The `SQL_SET_DEFAULT_SESSION_VARIABLES` environment setting is obsolete because the MySQL connection setup applies the session tweaks directly.

### Rule-dependent Storefront cache keys

(upgrade-guide-6.7)

With `CACHE_REWORK` enabled in 6.7 and by default in 6.8, `sw-cache-hash` includes only rules relevant to product prices in the default setup. If extension output varies with another rule, add the rule ID or append its area to `$extension->ruleAreas` in the `.pre` event of `ResolveCacheRelevantRuleIdsExtension`. Use the DAL `RuleAreas` flag on the custom rule association to assign its area.

### Store API route cache

(upgrade-guide-6.7)

The separate Store API route cache and its `Cached*Route` classes were removed. Update decorators and services that referenced those classes to work with the underlying routes.

### Varnish cache tags

(upgrade-guide-6.7)

Enable the Varnish XKeys module. Remove `shopware.http_cache.reverse_proxy.use_varnish_xkey` and `shopware.http_cache.reverse_proxy.redis_url`, since the Varnish path now requires XKeys for tag invalidation.

## Workers, scheduled tasks and Services

### Daily service revision, activation and permissions reconciliation

(6.7.13.0)

On shops with Services enabled, the daily `services.install` task now updates installed services to the latest revision advertised by the registry as well as installing newly registered services. This catches up shops that missed a push to `POST /api/services/trigger-update`.

(2026-10-shopware-shopware-release-notes)

The daily `services.install` task repairs activation and permissions even when no new revision is available. Account-bound services stay active while permissions follow the current account state. The task respects permitted manual deactivation.

### Dedicated webhook transport

(upgrade-guide-6.7)

When opting in with `WEBHOOKS_REWORK` in 6.7, or upgrading to its default in 6.8, explicitly consume `webhook` in worker deployments and prepend it to any overridden `shopware.admin_worker.transports` list. Without a consumer, `webhook_delivery` rows accumulate.

```sh
bin/console messenger:consume webhook async low_priority
```

To roll back in 6.7, disable the flag, remove `webhook` from worker commands and custom Admin worker configuration, stop the dedicated workers gracefully, and run `bin/console webhook:drain-to-async` once they have exited. The drain can republish pending events, so deduplicate by `X-Shopware-Event-Id` or body `eventId`. Pending rows left in `running` by a crashed worker need to be reset to `queued` before draining them.

### Production service registry host

(2026-09-shopware-shopware-release-notes-1)

With `APP_ENV=prod`, `SERVICE_REGISTRY_URL` accepts only `shopware.io` and its subdomains. Other hosts fall back to `https://registry.services.shopware.io`. Other environments can still use a custom registry.

### Queue message size limit

(upgrade-guide-6.7)

Queue messages larger than 256 KB are rejected by default. Pass entity IDs to message handlers or turn off the limit with `shopware.messenger.enforce_message_size: false`.

### Scheduled task handler migration

(6.7.13.0)

Handlers tagged `messenger.message_handler` receive a `ScheduledTaskExecutor` from the container. Call `setScheduledTaskExecutor()` if you instantiate a handler manually, such as in tests. The inline fallback and the protected `markTaskRunning()`, `markTaskFailed()` and `rescheduleTask()` methods are deprecated for removal in 6.8. For custom timing, implement `Shopware\Core\Framework\MessageQueue\ScheduledTask\DynamicallyScheduledTaskHandler` with `getNextExecutionTime(ScheduledTask $task, ScheduledTaskEntity $taskEntity): ?\DateTimeInterface`. Return `null` to use the normal `now + runInterval` schedule.

```php
$handler = new MyScheduledTaskHandler($scheduledTaskRepository, $logger);
$handler->setScheduledTaskExecutor(new ScheduledTaskExecutor($scheduledTaskRepository, $logger, $clock));
$handler($task);
```

### Services bundle registration

(upgrade-guide-6.7)

Projects with a manually maintained `config/bundles.php` must register `Shopware\Core\Service\Service::class => ['all' => true]` to enable Services. The Symfony Flex recipe applies the change during upgrade.

## Database maintenance and validation

### DAL validation of attribute entities

(2026-11-shopware-shopware-release-notes-2)

`bin/console dal:validate` now validates attribute entities under the same rules as `EntityDefinition` classes, including rejecting many-to-one cascade deletes. Diagnostics name the entity class, so update CI filters that assumed `AttributeEntityDefinition`. Validation also checks for inheritance helper columns on associations.

### Migration command option alias

(2026-09-shopware-shopware-release-notes-2)

Use `-a` as the short alias for the migration command's `all` option in 6.7.14.0.

### MySQL 8.4 foreign-key validation

(6.7.13.0)

`bin/console dal:validate` flags foreign keys that reference anything other than a complete primary or unique key, which MySQL 8.4 rejects with `restrict_fk_on_non_standard_key=ON`. Reference every column of the target key, often including `version_id`. To temporarily exempt a specific constraint, run `bin/console dal:validate --tolerate-foreign-key=<constraint_name>`.

### MySQL 8.4 migration DDL

(2026-09-shopware-shopware-release-notes-1)

Use `MigrationStep::executeDdlStatement()` for raw DDL in extension migrations to get the same one-time retry as built-in DDL helpers when MySQL bug 118151 triggers the non-standard foreign-key guard. The retry relaxes `restrict_fk_on_non_standard_key`. The helper is marked `@internal` pending the upstream fix.

## Filesystem deployment and access

### Apache policy for static media

(2026-11-shopware-shopware-release-notes-2)

Deploy the updated Shopware section from `.htaccess.dist`. Merge it manually if the deployed `.htaccess` lacks the Shopware update markers. The new Content Security Policy blocks scripts, objects, frames, base URL overrides and form submissions in served SVG files and existing HTML under `public/media` and `public/thumbnail`.

### Filesystem visibility

(upgrade-guide-6.7)

Set `filesystems.<name>.visibility` at the same level as `type`. Adapter-level `config.visibility` is deprecated.

### Private S3 media

(2026-09-shopware-shopware-release-notes-2)

6.7.14.0 supports storing private media on S3.

### S3 write batch size

(upgrade-guide-6.7)

Set `shopware.filesystem.batch_write_size` in `config/packages/shopware.yaml` to lower the number of files per batch if S3 writes hit the system's open-file limit. The default is 250 files per batch.

### Sales channel maintenance IP allowlist

(6.7.13.0)

Migrate DAL data and entity accessors to `maintenanceIpAllowlist` and `getMaintenanceIpAllowlist()` / `setMaintenanceIpAllowlist()`. Use `SalesChannelRequest::ATTRIBUTE_SALES_CHANNEL_MAINTENANCE_IP_ALLOWLIST` and `HttpCacheKernel::MAINTENANCE_ALLOWLIST_HEADER` for request handling. The new `sales_channel.maintenance_ip_allowlist` column syncs with `maintenance_ip_whitelist` until the legacy field and column are removed in 6.8.

## Logging and telemetry

### Sensitive email content in logs

(2026-11-shopware-shopware-release-notes-1)

Mail logs now omit sensitive email content.

### System activity logging

(2026-11-shopware-shopware-release-notes-2)

System activities emit Monolog records at `info` on the `system_activity` channel. The buffered business-event handler writes them to `log_entry` by default. Configure a Monolog handler for that channel to route activity to another destination.

### Telemetry metrics

(2026-11-shopware-shopware-release-notes-2)

With `TELEMETRY_METRICS` enabled, update dashboards for the `shopware.platform` prefix and the `result=success|failed` label of `cart.calculation.duration`. `http.server.request.duration` now measures client-facing latency. `Telemetry::instrument()` records failed callbacks, and `Telemetry::isMetricEnabled()` and `Meter::isEnabled()` can guard costly label computation.
