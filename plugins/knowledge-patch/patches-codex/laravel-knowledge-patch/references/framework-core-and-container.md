# Framework Core, Container, and Utilities

## Runtime, dependencies, and support

### PHP support and maintenance windows

(`12.0.0`)

The Laravel 12 support matrix lists PHP 8.2 through 8.5. Bug fixes run through August 13, 2026, and security fixes through February 24, 2027.

(`2026-03`)

The Laravel 13 support matrix lists PHP 8.5 as the highest supported version. Bug fixes are scheduled through Q3 2027 and security fixes through March 17, 2028.

### Composer constraints and runtime dependencies

(`13.0-upgrade`)

Set `laravel/framework` to `^13.0` in `composer.json`. For packages in use, set `laravel/boost` to `^2.0`, `laravel/tinker` to `^3.0`, `phpunit/phpunit` to `^12.0`, and `pestphp/pest` to `^4.0`.

(`13.0.0`)

Laravel 13 requires PHP 8.3 or later and supports Symfony 7.4 and 8.0 components and PHPUnit 13. The Beanstalkd driver adds support for `pda/pheanstalk` 8.0 and drops 5.x, and the framework drops `laravel/serializable-closure` 1.x.

### brick/math compatibility

(`2025-06`)

Laravel accepts `brick/math` 0.13.x, allowing applications that require that release line to upgrade the dependency.

(`laravel-13-framework-changelog-part-002`)

Laravel 13 accepts the 0.16 and 0.17 release lines of `brick/math`.

(`2026-06`)

Laravel 13.17 accepts `brick/math` 0.18.

(`2026-09-laravel-framework-release-notes`)

Laravel 13.33 accepts `brick/math` 0.20 and 1.0.

### Dependency compatibility

(`2025-11`)

Laravel 12 supports PHP 8.5, Symfony 7.4 components, and the `^1.0` line of `resend/resend-php` for the Resend mail transport.

### Guzzle 8 compatibility

(`laravel-13-framework-changelog-part-001`)

Laravel 13.26 supports Guzzle 8, so applications can adopt that major version when their other dependencies allow it.

### Horizon version requirement

(`2026-11-laravel-framework-release-notes`)

Laravel 13.43 requires Horizon 5.47.0 or later when Horizon is installed. Update the Composer constraint if it pins an older version.

## Framework and collection contracts

### Framework contract methods

(`12.0.0`)

Custom implementations of the framework contracts must now provide `ResponseFactory::streamJson()`, `CursorPaginator::hasMorePages()`, `Paginator::withQueryString()`, or `Session::flash()` for the contract they implement.

### Enumerable contract

(`laravel-13-framework-changelog-part-002`)

Custom implementations of `Illuminate\Support\Enumerable` must provide `hasSole()` and `hasMany()`.

## Container defaults and bindings

### Class defaults in constructors and container calls

(`12.0-upgrade`)

When the service container auto-resolves a class, it now honors declared defaults for class-typed constructor parameters. An optional parameter such as `?Carbon $date = null` can therefore receive `null` where Laravel 11 would have constructed a `Carbon` instance.

(`laravel-12.0.0-framework-changelog-12-part-002`)

Starting in 12.4, a contextual class binding takes precedence over a constructor parameter's default. With `app()->when(Report::class)->needs(Clock::class)->give(SystemClock::class)`, the container injects `SystemClock` into `Report` even if the constructor declares `?Clock $clock = null`.

(`13.0-upgrade`)

`Container::call()` uses the nullable class parameter's default when the class has no binding. For example, `$container->call(fn (?\Carbon\Carbon $date = null) => $date)` returns `null` in that case.

### Container bindings inferred from return types

(`12.0.0`)

Pass a typed factory as the sole argument to `bind()` to use its return type as the service identifier.

```php
$this->app->bind(fn (): Clock => new SystemClock());
```

### Container lifetimes on classes and interfaces

(`2025-07`)

Put `#[\Illuminate\Container\Attributes\Singleton]` or `#[\Illuminate\Container\Attributes\Scoped]` on a concrete class resolved by the container. `Singleton` shares one instance for the container's lifetime. `Scoped` shares one instance per request or queue job lifecycle.

(`2025-08`)

`#[Singleton]` and `#[Scoped]` also apply on interfaces. Put `#[Singleton]` alongside `#[Bind(SystemClock::class)]` on a `Clock` interface to share the instance resolved for that interface.

### Enum environments in container bindings

(`2025-08`)

The `Illuminate\Container\Attributes\Bind` attribute accepts enum cases for environment selection. For example, `#[Bind(FakeMailer::class, environments: [AppEnvironment::Testing])]` selects the implementation in the environment named by the string-backed case.

### Named bindings in Give attributes

(`2025-11`)

Use a string container key in `Illuminate\Container\Attributes\Give` to inject a named binding. For example, `#[Give('reports.storage')] Filesystem $storage` resolves the binding registered under `reports.storage`.

### Conditional container bindings and re-evaluation

(`2026-07`)

Laravel 13.22 adds `#[BindWhen]` for declaring a container binding that applies only when its condition matches.

(`laravel-13-framework-changelog-part-001`)

Starting in 13.24, the container can re-evaluate a `#[BindWhen]` attribute after its condition failed to match. A previous miss can be followed by a match on a later resolution.

### Manager extension closure binding

(`13.0-upgrade`)

Custom driver closures registered with a manager's `extend()` now receive the manager as `$this`. Capture dependencies from the original object with `use (...)`.

## Contextual injection

### Injecting hidden context

(`2025-05`)

Use the `Illuminate\Container\Attributes\Context` parameter attribute to inject a context value. For example, `#[Context('tenant_id', hidden: true)] string $tenantId` reads a value stored with the Context facade's `addHidden()` method.

### Enum connections in database injection

(`2025-08`)

The `Illuminate\Container\Attributes\Database` parameter attribute accepts enum cases. For example, `#[Database(DatabaseConnection::Analytics)] Connection $analytics` injects the connection named by the string-backed case.

### Log channel injection

(`laravel-13-framework-changelog-part-002`)

Select a configured channel on a container-injected logger parameter with `#[\Illuminate\Container\Attributes\Log('billing')] \Psr\Log\LoggerInterface $logger`.

### Memoized cache injection

(`2026-06`)

The container's `#[Cache]` attribute can inject a memoized cache store so repeated reads can reuse values within the current request or job.

### Reflection in contextual attribute resolution

(`2026-06`)

Custom contextual attributes can receive a `ReflectionParameter` in `resolve()` to inspect the parameter being injected.

### Inferred route parameter names

(`2026-06`)

Omit the name from `#[RouteParameter]` to resolve the route parameter whose name matches the argument. For a route containing `{report}`, use `#[\Illuminate\Container\Attributes\RouteParameter] string $report` on the controller argument.

## Application initialization and concurrency

### Custom environment adapters

(`12.0.0`)

Register a custom phpdotenv adapter factory with `Illuminate\Support\Env::extend()` before the environment is loaded. For example, use `Env::extend(fn () => new CustomEnvironmentAdapter())` during bootstrap.

### Application base path from server variables

(`2025-09`)

When `Application::configure()` infers the base path, it can read `$_SERVER['APP_BASE_PATH']`. Set that server variable before bootstrap when the entry point leaves `basePath` implicit.

### Lazy objects and proxies

(`2025-12`)

The `lazy()` helper defers initializing an object until it is used. The `proxy()` helper defers constructing the underlying object through a factory, which lets the factory choose the implementation.

### Enum names in environment checks

(`2026-09-laravel-framework-release-notes`)

In 13.34, environment checks accept enum cases. For example, `app()->environment(Environment::Production)` can check a string-backed case with the value `production`.

### Keyed concurrency results

(`12.0-upgrade`)

`Concurrency::run()` preserves the keys of an associative task array in its results.

```php
use Illuminate\Support\Facades\Concurrency;

$results = Concurrency::run(['total' => fn () => 2 + 3]);
$results['total']; // 5
```

(`2026-05`)

Concurrent tasks launched with `Concurrency::run()` can be given a timeout starting in 13.9.

## Arrays, collections, and iteration

### Eloquent partition result type

(`12.0.0`)

`Eloquent\Collection::partition()` returns an `Illuminate\Support\Collection` as the outer collection. Destructure it as `[$matching, $remaining] = $models->partition($predicate)` to work with each group.

### Stepped lazy ranges

(`12.0.0`)

`LazyCollection::range(2, 8, 2)` yields `2`, `4`, `6`, and `8` using the third argument as the step.

### Reindexing collection chunks

(`2025-03`)

Pass `false` as the second argument to `Collection::chunk()` to give each chunk consecutive numeric keys starting at zero. For example, `collect([10 => 'a', 20 => 'b'])->chunk(1, false)` yields two chunks, each keyed from zero.

### Typed array getters

(`2025-04`)

`Arr::array()`, `boolean()`, `float()`, `integer()`, and `string()` retrieve values with type checks. For example, `Arr::integer($options, 'retries', 3)` uses `3` when the key is missing and throws if the resolved value has the wrong type.

### Higher-order static collection calls

(`2025-06`)

Higher-order collection operations can call static methods on items that are class names. For example, `collect([OrderStatus::class, PaymentStatus::class])->map->cases()` returns the cases of each enum.

### Lottery denominators

(`2025-06`)

The `outOf` argument to `Lottery::odds()` must be greater than zero. A zero denominator now fails validation when constructing the lottery.

### Closure selectors in collection plucks

(`2025-07`)

`Collection::pluck()` accepts a closure as either selector. For example, `collect([['id' => 7, 'name' => 'Ada']])->pluck(fn ($row) => strtoupper($row['name']), 'id')` returns the collection `[7 => 'ADA']`.

### Iterable Fluent objects

(`2025-07`)

`Illuminate\Support\Fluent` objects can be passed to parameters typed as `iterable`. A `foreach` loop yields the stored attribute keys and values.

### Lazy collection heartbeats

(`2025-08`)

Use `withHeartbeat()` to run a callback periodically while consuming a lazy collection. For example, `$orders->withHeartbeat(30, fn () => Log::info('Import running'))->each($importOrder);` checks for the next 30-second heartbeat as iteration advances.

### Enum collection keys

(`2025-08`)

`Collection::keyBy()` uses the value of a backed enum or the name of a pure enum when the key selector returns a case. For example, `$orders->keyBy('status')` works when `status` is an Eloquent enum cast.

### Lazy collection timeout callbacks

(`2025-09`)

Pass a callback as the second argument to `takeUntilTimeout()` to handle the deadline being reached during iteration. For example, `$rows->takeUntilTimeout(now()->addSeconds(30), fn () => Log::warning('Import timed out'))->each($importRow)` logs when consumption is cut short.

### Depth-limited dot notation

(`2026-03-laravel-12`)

Pass `depth` to `Arr::dot()` to limit how far it descends when converting nested keys to dot notation. For example, use `Arr::dot($payload, depth: 1)` when deeper values should stay nested.

### Sort direction enums

(`2026-04`)

Collections and `Arr` accept `SortDirection` enum cases for sort direction.

### Chunking collections by consecutive values

(`2026-09-laravel-framework-release-notes`)

In 13.30, `chunkBy()` starts a new chunk each time the grouping value changes. For example, `collect(['open', 'open', 'closed', 'open'])->chunkBy(fn ($status) => $status)` produces three chunks.

### Mismatched lengths in lazy collection combinations

(`2026-09-laravel-framework-release-notes`)

In 13.34, iterating the result of `LazyCollection::combine()` throws `ValueError` if the keys and values have different lengths.

## Strings, numbers, and helpers

### Multiline string patterns

(`12.0.0`)

The `*` wildcard in `Str::is()` now spans line breaks. `Str::is('build-*', "build-first\nsecond")` returns `true`.

### Closure conditions in `when()`

(`12.0.0`)

The `when()` helper evaluates a closure passed as its condition. `when(fn () => $count > 0, 'ready', 'empty')` selects the value based on the closure’s return value.

### Locale-aware number parsing and failures

(`2025-05`)

Use `Number::parseInt()` or `Number::parseFloat()` with the locale of the input. For example, `\Illuminate\Support\Number::parseFloat('1.234,5', locale: 'de')` returns `1234.5`.

(`laravel-12.0.0-framework-changelog-12-part-001`)

Starting in 12.31, `Number::parseInt()` and `Number::parseFloat()` can return `false` on parsing failure. Check `=== false` so a valid zero still counts as a successful parse.

### JSON serialization of URIs

(`2025-07`)

`Illuminate\Support\Uri` implements `JsonSerializable`. Including a URI in a JSON response now encodes it as the URI string.

### Lazy exceptions in `throw_if()`

(`2025-10`)

Pass a closure as the exception argument to build the exception only when the condition is true.

```php
throw_if($order->isLocked(), fn () => new \RuntimeException("Order {$order->id} is locked."));
```

### Carbon intervals for retry delays

(`2026-03-laravel-12`)

The `retry()` helper accepts a `CarbonInterval` for the delay between attempts. For example, `retry(3, $send, \Carbon\CarbonInterval::milliseconds(250))` sets a quarter-second delay.

### Global array helper conflicts

(`13.0-upgrade`)

On PHP versions below 8.5, `symfony/polyfill-php85` can define `array_first()` and `array_last()` before legacy helpers load. Use `\Illuminate\Support\Arr::first($items, fn ($item) => $item->active)` for the legacy callback-based lookup.

### Case normalization

(`2026-05`)

Pass `normalize: true` to request normalization with `Str::studly()` or `Str::pascal()`, for example `Str::pascal('API_response', normalize: true)`.

### Capitalization of initials

(`2026-07`)

In 12.64 and 13.20, use `str('ada lovelace')->initials(capitalize: false)` to preserve the input's capitalization.

### Empty needles in `Str::containsAll()`

(`2026-07`)

`Str::containsAll($text, [])` returns `false` in 13.20. If an empty list means no filter in your application, handle it before calling the method.

## AI SDK generation

### AI SDK text, image, and audio generation

(`13.0.0`)

Call `make()->prompt()` on an application agent and cast the response to a string to get its generated text. Use `\Laravel\Ai\Image::of($prompt)->generate()` for images and `\Laravel\Ai\Audio::of($text)->generate()` for spoken audio.

```php
use App\Ai\Agents\SalesCoach;

return (string) SalesCoach::make()->prompt('Analyze this sales transcript.');
```

(`laravel-13-release-notes`)

To read the raw image or audio content returned by the AI SDK's `generate()` call, use `$rawContent = (string) $response;`.
