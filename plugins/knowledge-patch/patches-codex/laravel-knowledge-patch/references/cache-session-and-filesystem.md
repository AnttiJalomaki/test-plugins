# Cache, Sessions, Redis, and Filesystems

## Cache configuration and typed values

### APC cache driver removal

(`2025-05`)

The `apc` cache driver was removed. Select another cache store if the application still uses that driver.

### Cache and session fallback names

(`13.0-upgrade`)

With framework fallback configuration and `APP_NAME="My App"`, the defaults become `my-app-cache-`, `my-app-database-`, and `my-app-session`. To preserve the previous values for that app, set `CACHE_PREFIX=my_app_cache_`, `REDIS_PREFIX=my_app_database_`, and `SESSION_COOKIE=my_app_session`.

### Allowed cached classes and object restoration defaults

(`2026-02`)

Use the cache's `serializable_classes` setting to control which PHP classes can be restored from serialized cache entries.

(`13.0-upgrade`)

The default application cache configuration sets `serializable_classes` to `false`. If you cache objects, list their classes explicitly, for example `'serializable_classes' => [App\Data\CachedDashboardStats::class]`, or use array payloads.

### Cache TTL contract

(`13.0-upgrade`)

The cache `Store` and `Repository` contracts now require a `touch` method to extend an item's TTL. Custom `Illuminate\Contracts\Cache\Store` implementations must provide `touch($key, $seconds)`.

### Typed cache reads

(`2026-02`)

Use a typed getter to retrieve a value with an expected PHP type. For example, `Cache::integer('reports.count', 0)` reads an integer and supplies zero on a cache miss.

### Wider database cache expirations

(`2026-03-laravel-12`)

The database cache table definition uses a big integer for `expiration`, allowing Unix timestamps beyond the signed 32-bit range. An existing cache table needs a migration to widen that column.

### Enum keys and selectors

(`2026-01`)

Session and cache keys accept backed enums, including session `flash()` and `now()` and cache `flexible()`. `Gate::has()` accepts a `UnitEnum` ability, and pending job batches accept an enum in `onConnection()`.

## Cache reads, failover, and locks

### Flexible caching and deferred refresh

(`2025-05`)

Call `Cache::memo()->flexible('report', [60, 300], $buildReport)` to use stale-while-revalidate through the memoized cache.

(`2025-05`)

Pass `alwaysDefer: true` to `Cache::flexible('report', [60, 300], $buildReport, alwaysDefer: true)` to run a scheduled stale-value refresh even if the request fails.

### Enum cache tags and memoized tagged reads

(`laravel-13-framework-changelog-part-002`)

On a store that supports cache tags, pass enum cases as tag names. For example, `Cache::tags([CacheTag::Orders])->get('daily-total')` reads from the orders tag.

(`2026-09-laravel-framework-release-notes`)

In 13.33, use a tagged cache through the memoized store to reuse reads during the current request or job. For example, `Cache::memo('redis')->tags(['reports'])->get('latest')` reads a tagged value through the memoized Redis store.

### Remembering a value with cache state

(`2026-06`)

Use `Cache::rememberWithState()` when the caller needs cache state alongside the remembered value.

### Cache flush events

(`2025-03`)

Listen for `Illuminate\Cache\Events\CacheFlushed` to react when a cache store is flushed.

### Cache events from failover stores

(`2025-10`)

A cache store using the `failover` driver tries the stores in its `stores` list in order when an operation throws. Cache events identify the underlying store that handled the operation, so listeners can distinguish which store was used.

### Cache lock flushing and lifetime refresh

(`13.0.0`)

On cache stores that support it, `flushLocks()` clears the store's locks and dispatches cache events for the flush.

(`2026-06`)

A held cache lock can be refreshed to extend its lifetime while retaining ownership.

### File cache lock keys

(`laravel-12.0.0-framework-changelog-12-part-001`)

Version 12.36 namespaces locks stored by the file cache driver. Workers sharing a file cache across this upgrade can use different keys for the same named lock.

### Database locks propagate transactional deadlocks

(`2026-09-laravel-framework-release-notes`)

In 13.34, a deadlock from `DatabaseLock` propagates when the lock operation runs inside a transaction, so the surrounding transaction can retry if configured to do so.

### Cache-backed concurrency limits

(`2026-02`)

`Cache::funnel()` limits how many workers can run an operation simultaneously through any cache driver. For example, `Cache::funnel('reports')->limit(3)->then($generateReport, $onBusy)` allows three concurrent executions for that key.

## Sessions

### Cache-backed sessions

(`2025-09`)

Set `SESSION_DRIVER=cache` and `SESSION_STORE=sessions` to store sessions in a cache store named `sessions` in `config/cache.php`.

### Redis session key prefix

(`2026-07`)

In 13.20, Redis-backed sessions can use a dedicated key prefix, allowing applications that share a Redis backend to use different session key namespaces.

### Session serialization default

(`laravel-13-upgrade-guide`)

The Laravel 13 application skeleton sets `'serialization' => 'json'` in `config/session.php`. Switching from `php` to `json` invalidates active sessions, so keep `php` if the upgrade must preserve them or if the application stores PHP objects in sessions.

### Manual session garbage collection

(`2026-10-laravel-framework-release-notes`)

In 13.39, run `php artisan session:garbage-collect` to collect expired sessions on demand. The command can be scheduled when session cleanup runs independently of web requests.

### Previous route name in the session

(`2025-10`)

When the session middleware records the previous URL for a named route, it also records the route name in the session.

## Redis clients and connections

### Predis 3 compatibility

(`2025-05`)

Applications using the Predis Redis client can install `predis/predis` 3.x.

### Named PhpRedis backoff algorithms

(`2025-08`)

Set a Redis connection's `backoff_algorithm` to a name such as `'decorrelated_jitter'` in `config/database.php`. Laravel maps the name to the PhpRedis constant used for connection retries.

### PhpRedis numeric packing

(`2025-09`)

Set `'pack_ignore_numbers' => true` in `database.redis.options` for PhpRedis to leave numbers unpacked when serialization or compression is enabled. This keeps numeric values available to Redis arithmetic commands.

### Key lookups on Predis clusters

(`2025-11`)

Named Redis Cluster connections using Predis support `keys()`, as in `Redis::connection('cluster')->keys('reports:*')`.

### PhpRedis TCP keepalive

(`2026-03-laravel-12`)

Set `tcp_keepalive` in the PhpRedis connection configuration to set the TCP keepalive interval in seconds, for example `'tcp_keepalive' => 60`.

### Predis retry configuration

(`2026-07`)

Predis retry settings can use scalar values in Laravel 13.18.1, so a connection with retries configured can be used with `php artisan config:cache`.

### Scanning PhpRedis clusters

(`laravel-13-framework-changelog-part-001`)

Starting in 13.26, a scan on a PhpRedis cluster connection visits every master node. Code that scans keys can cover the cluster through the connection.

### PhpRedis Cluster command retries

(`2026-09-laravel-framework-release-notes`)

In 13.31, PhpRedis Cluster connections honor `command_retries` from the connection configuration.

### Valkey connection URLs

(`2026-09-laravel-framework-release-notes`)

In 13.33, Redis connection configuration accepts `valkey://` and `valkeys://` URLs. For example, set the connection's `url` to `valkeys://cache.example.com:6379` for a TLS connection.

### Predis retries after disconnects

(`2026-11-laravel-framework-release-notes`)

In 13.43, Predis connections can retry idempotent commands after losing the connection. The retryable commands include `DEL`.

## Filesystem configuration and traversal

### Implicit local disk root

(`12.0-upgrade`)

If `config/filesystems.php` omits the `local` disk, `Storage::disk('local')` now uses `storage/app/private`. To keep using files in the previous default location, explicitly define the `local` disk with its `root` set to `storage_path('app')`.

### Nested scoped filesystem disks

(`12.0.0`)

A scoped disk can use another scoped disk as its `disk` setting. The prefixes compose, so a disk with prefix `reports` scoped to a disk with prefix `private` stores files under `private/reports` on the underlying disk.

### Exceptions from scoped disks

(`2025-09`)

Set `'throw' => true` on a scoped disk to have its underlying disk throw on filesystem errors that would otherwise return failure. For example, `['driver' => 'scoped', 'disk' => 's3', 'prefix' => 'reports', 'throw' => true]` applies that behavior to the scoped `reports` disk.

### Bounded filesystem traversal

(`2025-11`)

Pass `depth:` to `File::files()` or `File::directories()` to limit traversal below the given directory. For example, `File::files($path, depth: 1)` includes files in the directory and its immediate subdirectories.

### Unique URIs for served disks

(`13.0.0`)

Give each served filesystem disk its own URI. Laravel throws an exception if two served disks share one.

### Filesystem path confinement

(`laravel-13-framework-changelog-part-001`)

Starting in 13.30, `Storage::path()` confines resolved paths to the configured disk root.

### Read-through filesystem disks

(`laravel-13-framework-changelog-part-001`)

A read-through disk in 13.26 reads from a fallback when a file is missing on the primary disk. Copying fallback files to the primary disk is optional. Version 13.27 also handles moves and copies of fallback-only files, and 13.30 supports setting their visibility.

### Moving or copying files across disks

(`2026-09-laravel-framework-release-notes`)

In 13.32, call `copyToDisk()` or `moveToDisk()` on the source filesystem adapter when transferring a file between disks. The destination can be a named disk or a filesystem instance.

### Deferred creation of local disk roots

(`2026-10-laravel-framework-release-notes`)

In 13.35, set `'lazy_root_creation' => true` on a `local` disk in `config/filesystems.php` to defer creating its root directory until needed.

### Path-based MIME detection for remote disks

(`2026-10-laravel-framework-release-notes`)

In 13.37, set `'detect_mime_type_using_path' => true` on an FTP or SFTP disk to derive the MIME type from the file path.

### Named credentials for S3 disks

(`2026-09-laravel-framework-release-notes`)

Laravel 12.69.3 and 13.34 support named S3 credential providers and Laravel Cloud IAM disks.

## Temporary uploads

### Temporary local uploads and signed query parameters

(`2026-02`)

A local filesystem disk can generate a temporary URL for an upload. For example, `Storage::disk('local')->temporaryUploadUrl('imports/orders.csv', now()->addMinutes(10))` creates upload details for that path.

(`laravel-12.0.0-framework-changelog-12-part-001`)

Starting in 12.67, the local signed-upload route reads `upload` exclusively from the URL query string. Send the generated URL with its query string intact when uploading.

### Temporary upload URL detection on S3

(`2026-07`)

`Storage::disk('s3')->providesTemporaryUploadUrls()` returns `true` in 13.20, so capability checks can enable uploads using temporary URLs.
