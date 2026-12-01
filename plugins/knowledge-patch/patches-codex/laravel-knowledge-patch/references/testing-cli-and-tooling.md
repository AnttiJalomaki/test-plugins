# Testing, CLI, and Tooling

## Test dependencies and lifecycle

### PHPUnit compatibility

(`12.0.0`)

The Laravel 12 framework supports PHPUnit 10.5, so existing test suites can keep that PHPUnit release line during the framework upgrade.

(`2025-04`)

Laravel 12.8.0 temporarily excludes PHPUnit 12.1 from dependency resolution.

(`2025-06`)

Laravel supports PHPUnit 12.2, so compatible test suites can upgrade to that release line.

(`2025-10`)

Laravel supports PHPUnit 12.4, allowing compatible test suites to install that release line.

(`2025-12`)

Laravel 12.42 supports PHPUnit 12.5.

### String factories in tests

(`13.0-upgrade`)

Test teardown resets custom UUID, ULID, and random string factories on `Str`. Register the factories in each test or its setup hook.

### Testing trait lifecycle hooks

(`13.0.0`)

Mark methods in a testing trait with `#[Setup]` and `#[TearDown]` to run fixtures at the corresponding points in the test lifecycle.

### Unit tests without application bootstrap

(`2026-04`)

Mark a test with `#[UnitTest]` to run it without booting the framework.

## Test clocks, exceptions, and assertions

### Capturing frozen time in tests

(`2025-04`)

Assign `$time = $this->freezeTime()` in a test to capture the timestamp Laravel froze and reuse it in assertions.

### Enums in JSON path assertions

(`2025-04`)

`$response->assertJsonPath('status', OrderStatus::Shipped)` compares the JSON value with the backed enum case’s value.

### Inspecting reported exceptions in tests

(`2025-06`)

After calling `Exceptions::fake()` and exercising the code under test, use `Exceptions::reported()` to retrieve all exceptions captured by the fake.

### Password confirmation during time travel

(`2025-07`)

Password-confirmation middleware uses Laravel's `Date` clock when checking the age of `auth.password_confirmed_at`. Tests can use `travel()` to exercise confirmation expiry.

### Search prompt expectations in Artisan tests

(`2025-07`)

Use `$this->artisan('users:search')->expectsSearch('Find a user', 'Ada', ['Ada Lovelace'], 'Ada Lovelace')->assertExitCode(0)` to test a Laravel Prompts search by supplying the search text, available results, and selected answer.

### Binary file response assertions

(`2026-03-laravel-12`)

HTTP test assertions support `BinaryFileResponse`, including responses produced by `response()->file($path)`.

### Database assertions for multiple rows

(`2026-04`)

`assertDatabaseHas()`, `assertDatabaseMissing()`, `assertSoftDeleted()`, and `assertNotSoftDeleted()` accept array inputs for bulk checks.

### Property matching in fake assertions

(`2026-10-laravel-framework-release-notes`)

In 13.35, fake assertions can match an object's properties using an array of expected values, such as `['orderId' => 42]`.

## HTTP and process fakes

### Recording real HTTP requests

(`2025-03`)

Call `Http::record()` to collect request and response pairs while the client continues to send requests normally.

```php
Http::record();
Http::get('https://example.test/status');
$pairs = Http::recorded();
```

### Creating HTTP request exceptions in tests

(`2025-04`)

`Http::requestException('Unavailable', 503)` returns a Laravel HTTP client `RequestException` with a response you can use when stubbing a dependency that throws on HTTP errors.

### Stray HTTP request protection and URL allowlists

(`2025-05`)

With `Http::preventStrayRequests()` enabled, `Http::pool()` now propagates the error for an unfaked request.

(`2025-08`)

Pass allowed URL patterns to `Http::preventStrayRequests(allowedUrls: ['https://status.example.test/*']);` to permit real requests to those URLs while stray-request protection is active. Fakes still handle their matching requests.

### Waiting on fake processes

(`2025-10`)

With `Process::fake()` enabled, a process returned by `Process::start()` now supports `waitUntil()`. Tests can fake subprocesses whose callers wait for a readiness message.

### Streamed HTTP fake responses

(`2026-07`)

HTTP fakes in 13.22 accept stream bodies, so a test can return a stream to client code that consumes one.

### Process fake assertions for command arrays

(`laravel-13-framework-changelog-part-001`)

Starting in 13.26, process fake assertions accept the argument-array form of a command. After `Process::fake()` and `Process::run(['php', '-v'])`, verify the call with `Process::assertRan(['php', '-v'])`.

### Faked process starts with exit codes or exceptions

(`2026-10-laravel-framework-release-notes`)

In 13.39, `Process::start()` honors exit-code and exception shorthands in fake command mappings. For example, `Process::fake(['php worker.php' => 1])` configures a failing fake process for `Process::start('php worker.php')`.

## Queue, bus, mail, and DNS fakes

### Callback-scoped queue fakes

(`2025-07`)

Use `Queue::fakeFor($callback, [ImportOrders::class])` to fake only the listed jobs inside the callback, or use `Queue::fakeExceptFor()` to let the listed jobs dispatch normally. Make assertions inside the callback. Laravel restores the original queue manager afterward, including when the callback throws.

### Asserting jobs in a fake batch

(`2026-02`)

Pass the expected jobs directly to `Bus::assertBatched([ImportCustomers::class, ImportOrders::class])`. In a callback assertion, `PendingBatchFake::assertJobs()` can check the jobs in the matched batch.

### Bus dispatch assertions

(`13.0.0`)

After `Bus::fake()`, `Bus::assertNothingDispatched()` also checks synchronous and after-response dispatches.

### Enum queue names in tests

(`2026-05`)

After `Queue::fake()`, pass a backed enum case as the queue name, for example `Queue::assertPushedOn(QueueName::Emails, SendReceipt::class)`.

### Inspecting jobs on a fake queue

(`2026-07`)

After `Queue::fake()`, queue inspection can include delayed jobs in 13.18.1 and reserved jobs in 13.19. In 13.22, the fake also implements `creationTimeOfOldestPendingJob()`.

### Queue fake push callbacks

(`2026-07`)

`QueueFake` supports `beforePushing()` and `afterPushing()` in 13.20, so code can register the same push hooks when the queue is faked.

### Faked DNS validation

(`2026-07`)

Laravel 13.22 allows tests to fake DNS lookups made by validation rules, so assertions can use controlled DNS results.

### Synchronous after-response jobs and bus fakes

(`laravel-12.0.0-framework-changelog-12-part-002`)

In 12.11, call `Bus::withoutDispatchingAfterResponses()` before exercising code that calls `dispatchAfterResponse()`. The jobs run synchronously, so the test can assert their effects immediately.

(`2026-10-laravel-framework-release-notes`)

In 13.39, `Bus::withoutDispatchingAfterResponses()` is also available after `Bus::fake()` has been installed.

### Raw mail calls under MailFake

(`2026-10-laravel-framework-release-notes`)

In 13.39, `Mail::fake()` also intercepts `Mail::html()` and `Mail::plain()` calls.

## Cached and parallel test applications

### Testing with cached routes and config

(`2025-11`)

Apply `Illuminate\Foundation\Testing\WithCachedRoutes` or `Illuminate\Foundation\Testing\WithCachedConfig` to a test class to boot the test application with cached routes or configuration. `WithCachedConfig` also supports parallel test runs.

### Parallel test setup before migrations

(`2025-12`)

Register a callback with `ParallelTesting::setUpTestDatabaseBeforeMigrating()` in a service provider to prepare each parallel test database before migrations run. Use it for prerequisites such as enabling a database extension required by a migration.

### Compiled views in parallel tests

(`2026-01`)

Each parallel test process uses its own compiled views, which are cleaned up after the test run.

### Parallel test cache prefixes

(`2026-02`)

Parallel test processes use separate cache prefixes, so the same key can be used independently by each worker. Tests can opt out of prefix isolation when workers need to share entries.

### In-memory maintenance mode for tests

(`2026-06`)

Set `app.maintenance.driver` to `array` to keep maintenance mode state in memory and isolate it in parallel tests.

### Multiple in-memory databases in tests

(`laravel-12.0.0-framework-changelog-12-part-002`)

In 12.0, `RefreshDatabase` preserves in-memory SQLite databases separately for each test connection. List the connections in the test class's `$connectionsToTransact` property, for example `protected $connectionsToTransact = ['sqlite', 'audit'];`.

## Generators and command discovery

### Batchable job generation

(`2025-06`)

Run `php artisan make:job ImportOrders --batch` to generate a queued job that already uses the `Illuminate\Bus\Batchable` trait.

### Config file generation

(`2025-08`)

Run `php artisan make:config billing` to create `config/billing.php`.

### Force flag on generated tests

(`2025-11`)

Artisan generators that accept `--test` now pass `--force` through to `make:test`. Using both flags can overwrite an existing test file.

### Artisan command discovery

(`2025-12`)

Override `commandFileFinder()` on the console kernel to customize how Artisan finds command files. Default discovery skips test files while still discovering valid command classes with names ending in `Test` as of 12.43.1.

### Artisan command attributes

(`13.0.0`)

A command's `#[Signature]` attribute can declare aliases. Command usage, help, and hidden status can also be declared with attributes.

### Migration filename ordering

(`2026-07`)

Starting in 13.20, `php artisan make:migration` assigns distinct, ordered timestamp prefixes to migrations generated in quick succession.

## Development commands and upgrades

### Development process commands and runner

(`2026-06`)

Run `php artisan dev` to start the registered development processes, and `php artisan dev:list` to see the registered commands and their sources. Starting in 13.18, command registration supports priorities and a failing process stops the other processes.

(`laravel-13-framework-changelog-part-001`)

Starting in 13.25, `php artisan dev` runs its processes through `@laravel/multiplex`. In 13.30, an application can opt out of vendor and default development commands.

### Guided upgrade with Laravel Boost

(`laravel-13-upgrade-guide`)

With `laravel/boost` at `^2.0` installed in a Laravel 12 application, run `/upgrade-laravel-v13` in a supported coding assistant to start the guided upgrade.

### Laravel installer compatibility

(`laravel-13-upgrade-guide`)

Update the installer before using it to create Laravel 13 applications. Run `composer global update laravel/installer` for a Composer global installation, or update Laravel Herd if you use its bundled installer.
