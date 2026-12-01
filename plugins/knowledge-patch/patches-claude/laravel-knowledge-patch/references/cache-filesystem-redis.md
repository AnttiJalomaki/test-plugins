# Cache, Filesystems, Redis, Sessions, and Locks

## Allowed classes in serialized cache values

Source: `2026-02`.

Use the cache's `serializable_classes` setting to control which PHP classes can be restored from serialized cache entries.

Source: `13.0-upgrade`.

The default application cache configuration sets `serializable_classes` to `false`. If you cache objects, list their classes explicitly, for example `'serializable_classes' => [App\Data\CachedDashboardStats::class]`, or use array payloads.

## APC cache driver removal

Source: `2025-05`.

The `apc` cache driver was removed. Select another cache store if the application still uses that driver.

## Bounded filesystem traversal

Source: `2025-11`.

Pass `depth:` to `File::files()` or `File::directories()` to limit traversal below the given directory. For example, `File::files($path, depth: 1)` includes files in the directory and its immediate subdirectories.

## Cache clearing failure status

Source: `2025-12`.

`php artisan cache:clear` now exits with a nonzero status if clearing the store fails, so a deployment script can detect the failure.

## Cache events from failover stores

Source: `2025-10`.

A cache store using the `failover` driver tries the stores in its `stores` list in order when an operation throws. Cache events identify the underlying store that handled the operation, so listeners can distinguish which store was used.

## Cache flush events

Source: `2025-03`.

Listen for `Illuminate\Cache\Events\CacheFlushed` to react when a cache store is flushed.

## Cache lock flushing

Source: `13.0.0`.

On cache stores that support it, `flushLocks()` clears the store's locks and dispatches cache events for the flush.

## Cache TTL contract

Source: `13.0-upgrade`.

The cache `Store` and `Repository` contracts now require a `touch` method to extend an item's TTL. Custom `Illuminate\Contracts\Cache\Store` implementations must provide `touch($key, $seconds)`.

## Cache-backed sessions

Source: `2025-09`.

Set `SESSION_DRIVER=cache` and `SESSION_STORE=sessions` to store sessions in a cache store named `sessions` in `config/cache.php`.

## Database locks propagate transactional deadlocks

Source: `2026-09-laravel-framework-release-notes`.

In 13.34, a deadlock from `DatabaseLock` propagates when the lock operation runs inside a transaction, so the surrounding transaction can retry if configured to do so.

## Deferred cache refresh after a failed request

Source: `2025-05`.

Pass `alwaysDefer: true` to `Cache::flexible('report', [60, 300], $buildReport, alwaysDefer: true)` to run a scheduled stale-value refresh even if the request fails.

## Deferred creation of local disk roots

Source: `2026-10-laravel-framework-release-notes`.

In 13.35, set `'lazy_root_creation' => true` on a `local` disk in `config/filesystems.php` to defer creating its root directory until needed.

## Enum cache tags

Source: `laravel-13-framework-changelog-part-002`.

On a store that supports cache tags, pass enum cases as tag names. For example, `Cache::tags([CacheTag::Orders])->get('daily-total')` reads from the orders tag.

## Enum keys and selectors

Source: `2026-01`.

Session and cache keys accept backed enums, including session `flash()` and `now()` and cache `flexible()`. `Gate::has()` accepts a `UnitEnum` ability, and pending job batches accept an enum in `onConnection()`.

## Exceptions from scoped disks

Source: `2025-09`.

Set `'throw' => true` on a scoped disk to have its underlying disk throw on filesystem errors that would otherwise return failure. For example, `['driver' => 'scoped', 'disk' => 's3', 'prefix' => 'reports', 'throw' => true]` applies that behavior to the scoped `reports` disk.

## File cache lock keys

Source: `laravel-12.0.0-framework-changelog-12-part-001`.

Version 12.36 namespaces locks stored by the file cache driver. Workers sharing a file cache across this upgrade can use different keys for the same named lock.

## Filesystem path confinement

Source: `laravel-13-framework-changelog-part-001`.

Starting in 13.30, `Storage::path()` confines resolved paths to the configured disk root.

## Implicit local disk root

Source: `12.0-upgrade`.

If `config/filesystems.php` omits the `local` disk, `Storage::disk('local')` now uses `storage/app/private`. To keep using files in the previous default location, explicitly define the `local` disk with its `root` set to `storage_path('app')`.

## Key lookups on Predis clusters

Source: `2025-11`.

Named Redis Cluster connections using Predis support `keys()`, as in `Redis::connection('cluster')->keys('reports:*')`.

## Manual session garbage collection

Source: `2026-10-laravel-framework-release-notes`.

In 13.39, run `php artisan session:garbage-collect` to collect expired sessions on demand. The command can be scheduled when session cleanup runs independently of web requests.

## Memoized cache reads and injection

Source: `2025-05`.

Call `Cache::memo()->flexible('report', [60, 300], $buildReport)` to use stale-while-revalidate through the memoized cache.

Source: `2026-06`.

The container's `#[Cache]` attribute can inject a memoized cache store so repeated reads can reuse values within the current request or job.

Source: `2026-09-laravel-framework-release-notes`.

In 13.33, use a tagged cache through the memoized store to reuse reads during the current request or job. For example, `Cache::memo('redis')->tags(['reports'])->get('latest')` reads a tagged value through the memoized Redis store.

## Moving or copying files across disks

Source: `2026-09-laravel-framework-release-notes`.

In 13.32, call `copyToDisk()` or `moveToDisk()` on the source filesystem adapter when transferring a file between disks. The destination can be a named disk or a filesystem instance.

## Named credentials for S3 disks

Source: `2026-09-laravel-framework-release-notes`.

Laravel 12.69.3 and 13.34 support named S3 credential providers and Laravel Cloud IAM disks.

## Named PhpRedis backoff algorithms

Source: `2025-08`.

Set a Redis connection's `backoff_algorithm` to a name such as `'decorrelated_jitter'` in `config/database.php`. Laravel maps the name to the PhpRedis constant used for connection retries.

## Nested scoped filesystem disks

Source: `12.0.0`.

A scoped disk can use another scoped disk as its `disk` setting. The prefixes compose, so a disk with prefix `reports` scoped to a disk with prefix `private` stores files under `private/reports` on the underlying disk.

## Path-based MIME detection for remote disks

Source: `2026-10-laravel-framework-release-notes`.

In 13.37, set `'detect_mime_type_using_path' => true` on an FTP or SFTP disk to derive the MIME type from the file path.

## PhpRedis Cluster command retries

Source: `2026-09-laravel-framework-release-notes`.

In 13.31, PhpRedis Cluster connections honor `command_retries` from the connection configuration.

## PhpRedis numeric packing

Source: `2025-09`.

Set `'pack_ignore_numbers' => true` in `database.redis.options` for PhpRedis to leave numbers unpacked when serialization or compression is enabled. This keeps numeric values available to Redis arithmetic commands.

## PhpRedis TCP keepalive

Source: `2026-03-laravel-12`.

Set `tcp_keepalive` in the PhpRedis connection configuration to set the TCP keepalive interval in seconds, for example `'tcp_keepalive' => 60`.

## Predis 3 compatibility

Source: `2025-05`.

Applications using the Predis Redis client can install `predis/predis` 3.x.

## Predis retries and configuration caching

Source: `2026-07`.

Predis retry settings can use scalar values in Laravel 13.18.1, so a connection with retries configured can be used with `php artisan config:cache`.

Source: `2026-11-laravel-framework-release-notes`.

In 13.43, Predis connections can retry idempotent commands after losing the connection. The retryable commands include `DEL`.

## Prohibiting cache clearing and failed-job flushing

Source: `2026-06`.

In a service provider's `boot()` method, call `\Illuminate\Cache\Console\ClearCommand::prohibit($this->app->isProduction())` to block `cache:clear` in production. Apply the same call to `\Illuminate\Queue\Console\FlushFailedCommand` to block `queue:flush`.

## Read-through filesystem disks

Source: `laravel-13-framework-changelog-part-001`.

A read-through disk in 13.26 reads from a fallback when a file is missing on the primary disk. Copying fallback files to the primary disk is optional. Version 13.27 also handles moves and copies of fallback-only files, and 13.30 supports setting their visibility.

## Redis command failures

Source: `2026-01`.

Register a listener with `Redis::connection()->listenForFailures($listener)` to receive `CommandFailed` events from that connection.

## Redis session key prefix

Source: `2026-07`.

In 13.20, Redis-backed sessions can use a dedicated key prefix, allowing applications that share a Redis backend to use different session key namespaces.

## Refreshing cache locks

Source: `2026-06`.

A held cache lock can be refreshed to extend its lifetime while retaining ownership.

## Remembering a value with cache state

Source: `2026-06`.

Use `Cache::rememberWithState()` when the caller needs cache state alongside the remembered value.

## Scanning PhpRedis clusters

Source: `laravel-13-framework-changelog-part-001`.

Starting in 13.26, a scan on a PhpRedis cluster connection visits every master node. Code that scans keys can cover the cluster through the connection.

## Session serialization default

Source: `laravel-13-upgrade-guide`.

The Laravel 13 application skeleton sets `'serialization' => 'json'` in `config/session.php`. Switching from `php` to `json` invalidates active sessions, so keep `php` if the upgrade must preserve them or if the application stores PHP objects in sessions.

## Temporary upload URLs and their query strings

Source: `2026-02`.

A local filesystem disk can generate a temporary URL for an upload. For example, `Storage::disk('local')->temporaryUploadUrl('imports/orders.csv', now()->addMinutes(10))` creates upload details for that path.

Source: `laravel-12.0.0-framework-changelog-12-part-001`.

Starting in 12.67, the local signed-upload route reads `upload` exclusively from the URL query string. Send the generated URL with its query string intact when uploading.

Source: `2026-07`.

`Storage::disk('s3')->providesTemporaryUploadUrls()` returns `true` in 13.20, so capability checks can enable uploads using temporary URLs.

## Typed cache reads

Source: `2026-02`.

Use a typed getter to retrieve a value with an expected PHP type. For example, `Cache::integer('reports.count', 0)` reads an integer and supplies zero on a cache miss.

## Unique URIs for served disks

Source: `13.0.0`.

Give each served filesystem disk its own URI. Laravel throws an exception if two served disks share one.

## Valkey connection URLs

Source: `2026-09-laravel-framework-release-notes`.

In 13.33, Redis connection configuration accepts `valkey://` and `valkeys://` URLs. For example, set the connection's `url` to `valkeys://cache.example.com:6379` for a TLS connection.

## Wider database cache expirations

Source: `2026-03-laravel-12`.

The database cache table definition uses a big integer for `expiration`, allowing Unix timestamps beyond the signed 32-bit range. An existing cache table needs a migration to widen that column.
