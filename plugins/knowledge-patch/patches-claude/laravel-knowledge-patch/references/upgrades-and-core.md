# Upgrades and Core Lifecycle

## Application base path from server variables

Source: `2025-09`.

When `Application::configure()` infers the base path, it can read `$_SERVER['APP_BASE_PATH']`. Set that server variable before bootstrap when the entry point leaves `basePath` implicit.

## Beanstalkd client compatibility

Source: `2025-04`.

The Beanstalkd queue driver supports version 7 of `pda/pheanstalk`.

## brick/math compatibility

Source: `2025-06`.

Laravel accepts `brick/math` 0.13.x, allowing applications that require that release line to upgrade the dependency.

Source: `laravel-13-framework-changelog-part-002`.

Laravel 13 accepts the 0.16 and 0.17 release lines of `brick/math`.

Source: `2026-06`.

Laravel 13.17 accepts `brick/math` 0.18.

Source: `2026-09-laravel-framework-release-notes`.

Laravel 13.33 accepts `brick/math` 0.20 and 1.0.

## Bus dispatcher contract

Source: `13.0-upgrade`.

Custom implementations of `Illuminate\Contracts\Bus\Dispatcher` must add `dispatchAfterResponse($command, $handler = null)`.

## Composer constraints

Source: `13.0-upgrade`.

Set `laravel/framework` to `^13.0` in `composer.json`. For packages in use, set `laravel/boost` to `^2.0`, `laravel/tinker` to `^3.0`, `phpunit/phpunit` to `^12.0`, and `pestphp/pest` to `^4.0`.

## Custom environment adapters

Source: `12.0.0`.

Register a custom phpdotenv adapter factory with `Illuminate\Support\Env::extend()` before the environment is loaded. For example, use `Env::extend(fn () => new CustomEnvironmentAdapter())` during bootstrap.

## Custom maintenance mode drivers

Source: `2025-07`.

Register a driver in a service provider with `MaintenanceMode::extend('custom', fn ($app) => $app->make(CustomMaintenanceMode::class))`. The driver implements `Illuminate\Contracts\Foundation\MaintenanceMode`. Select it with `APP_MAINTENANCE_DRIVER=custom` if `config/app.php` reads that environment variable.

## Datetime maintenance retries

Source: `2026-01`.

`php artisan down --retry="2026-02-01 03:00:00 UTC"` sets the maintenance response's `Retry-After` using an absolute time.

## Dependency compatibility

Source: `2025-11`.

Laravel 12 supports Symfony 7.4 components and the `^1.0` line of `resend/resend-php` for the Resend mail transport.

## Email verification contract

Source: `13.0-upgrade`.

Custom implementations of `Illuminate\Contracts\Auth\MustVerifyEmail` must add `markEmailAsUnverified()`.

## Enumerable contract

Source: `laravel-13-framework-changelog-part-002`.

Custom implementations of `Illuminate\Support\Enumerable` must provide `hasSole()` and `hasMany()`.

## Framework contract methods

Source: `12.0.0`.

Custom implementations of the framework contracts must now provide `ResponseFactory::streamJson()`, `CursorPaginator::hasMorePages()`, `Paginator::withQueryString()`, or `Session::flash()` for the contract they implement.

## Guided upgrade with Laravel Boost

Source: `laravel-13-upgrade-guide`.

With `laravel/boost` at `^2.0` installed in a Laravel 12 application, run `/upgrade-laravel-v13` in a supported coding assistant to start the guided upgrade.

## Guzzle 8 compatibility

Source: `laravel-13-framework-changelog-part-001`.

Laravel 13.26 supports Guzzle 8, so applications can adopt that major version when their other dependencies allow it.

## Horizon version requirement

Source: `2026-11-laravel-framework-release-notes`.

Laravel 13.43 requires Horizon 5.47.0 or later when Horizon is installed. Update the Composer constraint if it pins an older version.

## In-memory maintenance mode for tests

Source: `2026-06`.

Set `app.maintenance.driver` to `array` to keep maintenance mode state in memory and isolate it in parallel tests.

## JSON maintenance responses

Source: `2026-07`.

Laravel 13.18.1 extends `php artisan down` maintenance response handling to API and JSON requests.

## Laravel 13 support window

Source: `2026-03`.

The Laravel 13 support matrix lists PHP 8.5 as the highest supported version. Bug fixes are scheduled through Q3 2027 and security fixes through March 17, 2028.

## Laravel installer compatibility

Source: `laravel-13-upgrade-guide`.

Update the installer before using it to create Laravel 13 applications. Run `composer global update laravel/installer` for a Composer global installation, or update Laravel Herd if you use its bundled installer.

## Lazy objects and proxies

Source: `2025-12`.

The `lazy()` helper defers initializing an object until it is used. The `proxy()` helper defers constructing the underlying object through a factory, which lets the factory choose the implementation.

## Mailer contract

Source: `laravel-13-framework-changelog-part-002`.

Custom implementations of `Illuminate\Contracts\Mail\Mailer` must provide `cc()`.

## Manager extension closure binding

Source: `13.0-upgrade`.

Custom driver closures registered with a manager's `extend()` now receive the manager as `$this`. Capture dependencies from the original object with `use (...)`.

## Passport installer version

Source: `2025-05`.

`php artisan install:api --passport` installs Passport 13.x.

## PHP support window

Source: `12.0.0`.

The Laravel 12 support matrix lists PHP 8.2 through 8.5. Bug fixes run through August 13, 2026, and security fixes through February 24, 2027.

## PHPUnit 10.5 compatibility

Source: `12.0.0`.

The Laravel 12 framework supports PHPUnit 10.5, so existing test suites can keep that PHPUnit release line during the framework upgrade.

## PHPUnit 12.1 compatibility

Source: `2025-04`.

Laravel 12.8.0 temporarily excludes PHPUnit 12.1 from dependency resolution.

## PHPUnit 12.2 compatibility

Source: `2025-06`.

Laravel supports PHPUnit 12.2, so compatible test suites can upgrade to that release line.

## PHPUnit 12.4 compatibility

Source: `2025-10`.

Laravel supports PHPUnit 12.4, allowing compatible test suites to install that release line.

## PHPUnit 12.5 compatibility

Source: `2025-12`.

Laravel 12.42 supports PHPUnit 12.5.

## Prohibiting key generation

Source: `2026-05`.

Call `\Illuminate\Foundation\Console\KeyGenerateCommand::prohibit($this->app->isProduction())` in a service provider's `boot()` method to block `key:generate` in production.

## Queue monitor contract

Source: `laravel-13-framework-changelog-part-002`.

Custom implementations of `Illuminate\Contracts\Queue\Monitor` must provide `starting()` to register worker-start callbacks.

## Refreshing maintenance mode options

Source: `2026-02`.

Run `php artisan down` again to update maintenance settings while the app is already down. For example, `php artisan down --retry=60` refreshes the retry interval.

## Reloading long-running services

Source: `2025-12`.

Run `php artisan reload` after deploying to signal registered long-running services to reload. Services can register their own reload commands, and a process monitor can restart services that exit.

## Response factory contract

Source: `13.0-upgrade`.

Custom implementations of `Illuminate\Contracts\Routing\ResponseFactory` must now provide the `eventStream` method.

## Runtime and dependency compatibility

Source: `13.0.0`.

Laravel 13 requires PHP 8.3 or later and supports Symfony 7.4 and 8.0 components and PHPUnit 13. The Beanstalkd driver adds support for `pda/pheanstalk` 8.0 and drops 5.x, and the framework drops `laravel/serializable-closure` 1.x.
