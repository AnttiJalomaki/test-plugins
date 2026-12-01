# Events, Observability, and Operations

## Context and logging

### Scoped context

(`2025-03`)

Use `Context::scope()` for context that should apply only during a callback. When the callback exits, Laravel restores the surrounding context.

```php
Context::scope(function () {
    Context::add('tenant_id', 42);
    Log::info('Import started');
});
```

### Selective log context removal

(`2025-03`)

Use `Log::withoutContext(['tenant_id'])` to remove specific keys from the context attached to subsequent log entries.

### Remembered context values

(`2025-07`)

`Context::remember('tenant_id', fn () => $tenant->id)` retrieves the context entry or computes and stores it if missing. Use `Context::rememberHidden()` for hidden context.

### Logger helper return type

(`laravel-12.0.0-framework-changelog-12-part-001`)

In 12.31, `logger()` is typed against `Psr\Log\LoggerInterface`. Use the `Log` facade for manager-specific operations such as selecting a channel with `Log::channel('billing')`.

### Monthly log rotation

(`2026-07`)

In 13.23, use `'driver' => 'monthly'` with a log file `path` in `config/logging.php` to rotate a channel's files by month. Select the provided channel with `Log::channel('monthly')`.

## Event discovery and diagnostics

### JSON event listings

(`2025-04`)

Run `php artisan event:list --json` to get the event and listener list in JSON for scripts.

### Database reconnection events

(`2025-12`)

`Illuminate\Database\Events\ConnectionEstablished` now fires on reconnection as well as on the initial connection. Listeners can use it to reapply settings that belong to each database session.

### Skipped migration events

(`2025-12`)

Listen for `Illuminate\Database\Events\MigrationSkipped` to observe migrations that Laravel skips, such as when a migration's `shouldRun()` returns `false`.

### Previous locale on locale updates

(`2025-12`)

Read `$event->previousLocale` in a `LocaleUpdated` listener to access the outgoing locale alongside the new locale.

### Redis command failures

(`2026-01`)

Register a listener with `Redis::connection()->listenForFailures($listener)` to receive `CommandFailed` events from that connection.

### Failover event frequency

(`2026-01`)

`CacheFailedOver` and `QueueFailedOver` fire only on the first failure.

### Named event arguments

(`2026-02`)

Event dispatch and broadcast methods accept named constructor arguments. For example, use `OrderPlaced::dispatch(order: $order)` when the event constructor takes an `$order` parameter.

### Migration names in events

(`2026-05`)

`MigrationStarted` and `MigrationEnded` carry the migration name, so listeners can identify which migration ran.

### Listener discovery opt-out

(`2026-05`)

An event listener can opt out of automatic discovery in 13.12, allowing the application to register it explicitly when needed.

## Exception reporting

### Conditional exception report suppression

(`2025-07`)

In `bootstrap/app.php`'s `withExceptions()` callback, register `$exceptions->dontReportUsing(fn (\Throwable $e) => $e instanceof ImportException && $e->isExpected())`. A predicate that returns `true` suppresses reporting for that exception.

### Reporting multiple records from `sole()`

(`2026-06`)

Laravel reports `MultipleRecordsFoundException` from `sole()` through its exception handler, so duplicate matches can appear in application error reporting.

## Maintenance and deployment

### Custom maintenance mode drivers

(`2025-07`)

Register a driver in a service provider with `MaintenanceMode::extend('custom', fn ($app) => $app->make(CustomMaintenanceMode::class))`. The driver implements `Illuminate\Contracts\Foundation\MaintenanceMode`. Select it with `APP_MAINTENANCE_DRIVER=custom` if `config/app.php` reads that environment variable.

### Reloading services and interrupting schedules

(`2025-12`)

Run `php artisan reload` after deploying to signal registered long-running services to reload. Services can register their own reload commands, and a process monitor can restart services that exit.

(`2026-02`)

`php artisan reload` also signals the scheduler to interrupt its current loop. A deployment that uses sub-minute schedules can use the same reload command to signal that loop.

### Maintenance retry times and option updates

(`2026-01`)

`php artisan down --retry="2026-02-01 03:00:00 UTC"` sets the maintenance response's `Retry-After` using an absolute time.

(`2026-02`)

Run `php artisan down` again to update maintenance settings while the app is already down. For example, `php artisan down --retry=60` refreshes the retry interval.

### JSON maintenance responses

(`2026-07`)

Laravel 13.18.1 extends `php artisan down` maintenance response handling to API and JSON requests.

### Cache clearing failure status

(`2025-12`)

`php artisan cache:clear` now exits with a nonzero status if clearing the store fails, so a deployment script can detect the failure.

### JSON health checks

(`2026-04`)

The built-in health route supports JSON responses. Send `Accept: application/json` from the health check client.

## Prohibiting operational commands

### Prohibiting database seeding

(`2025-04`)

In a service provider’s `boot()` method, call `\Illuminate\Database\Console\Seeds\SeedCommand::prohibit($this->app->isProduction())` to prevent `db:seed` from running in production.

### Prohibiting schema dumps

(`2025-11`)

Call `\Illuminate\Database\Console\DumpCommand::prohibit($this->app->isProduction())` in a service provider's `boot()` method to block `schema:dump` in production.

### Prohibiting key generation

(`2026-05`)

Call `\Illuminate\Foundation\Console\KeyGenerateCommand::prohibit($this->app->isProduction())` in a service provider's `boot()` method to block `key:generate` in production.

### Prohibiting cache clearing and failed-job flushing

(`2026-06`)

In a service provider's `boot()` method, call `\Illuminate\Cache\Console\ClearCommand::prohibit($this->app->isProduction())` to block `cache:clear` in production. Apply the same call to `\Illuminate\Queue\Console\FlushFailedCommand` to block `queue:flush`.
