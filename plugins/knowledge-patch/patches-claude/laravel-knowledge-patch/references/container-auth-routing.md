# Container, Authentication, Routing, and Context

## Bcrypt input length

Source: `12.0.0`.

Set `hashing.bcrypt.limit` to `72` to make the bcrypt hasher reject inputs over 72 bytes when creating a hash.

## Cache and session fallback names

Source: `13.0-upgrade`.

With framework fallback configuration and `APP_NAME="My App"`, the defaults become `my-app-cache-`, `my-app-database-`, and `my-app-session`. To preserve the previous values for that app, set `CACHE_PREFIX=my_app_cache_`, `REDIS_PREFIX=my_app_database_`, and `SESSION_COOKIE=my_app_session`.

## Cache password reset prefix removal

Source: `2025-07`.

Cache-backed password brokers no longer use the broker's `prefix` option. Set the broker's `store` option to a dedicated cache store to isolate reset tokens from other cache entries.

## Callback exclusions for signed URLs

Source: `12.0.0`.

`hasValidSignatureWhileIgnoring()` accepts a closure that receives each query parameter name. Return `true` for parameters that should be excluded from signature validation.

```php
$request->hasValidSignatureWhileIgnoring(fn (string $key) => str_starts_with($key, 'utm_'));
```

## Class parameter defaults and contextual bindings

Source: `12.0-upgrade`.

When the service container auto-resolves a class, it now honors declared defaults for class-typed constructor parameters. An optional parameter such as `?Carbon $date = null` can therefore receive `null` where Laravel 11 would have constructed a `Carbon` instance.

Source: `laravel-12.0.0-framework-changelog-12-part-002`.

Starting in 12.4, a contextual class binding takes precedence over a constructor parameter's default. With `app()->when(Report::class)->needs(Clock::class)->give(SystemClock::class)`, the container injects `SystemClock` into `Report` even if the constructor declares `?Clock $clock = null`.

Source: `13.0-upgrade`.

`Container::call()` uses the nullable class parameter's default when the class has no binding. For example, `$container->call(fn (?\Carbon\Carbon $date = null) => $date)` returns `null` in that case.

## Conditional container bindings

Source: `2026-07`.

Laravel 13.22 adds `#[BindWhen]` for declaring a container binding that applies only when its condition matches.

Source: `laravel-13-framework-changelog-part-001`.

Starting in 13.24, the container can re-evaluate a `#[BindWhen]` attribute after its condition failed to match. A previous miss can be followed by a match on a later resolution.

## Conditional CORS handling

Source: `2026-01`.

Register `HandleCors::skipWhen(fn ($request) => $request->is('internal/*'))` to bypass the middleware for matching requests.

## Container bindings inferred from return types

Source: `12.0.0`.

Pass a typed factory as the sole argument to `bind()` to use its return type as the service identifier.

```php
$this->app->bind(fn (): Clock => new SystemClock());
```

## Container lifetimes on classes and interfaces

Source: `2025-07`.

Put `#[\Illuminate\Container\Attributes\Singleton]` or `#[\Illuminate\Container\Attributes\Scoped]` on a concrete class resolved by the container. `Singleton` shares one instance for the container's lifetime. `Scoped` shares one instance per request or queue job lifecycle.

Source: `2025-08`.

`#[Singleton]` and `#[Scoped]` also apply on interfaces. Put `#[Singleton]` alongside `#[Bind(SystemClock::class)]` on a `Clock` interface to share the instance resolved for that interface.

## Context propagation to scheduled tasks

Source: `2025-11`.

Scheduled tasks inherit the scheduler's Laravel Context. For example, a scheduled command can read a correlation ID set with `Context::add()` before the task is launched.

## Controller middleware and authorization attributes

Source: `13.0.0`.

Apply `#[Middleware]` to a controller or action. An action's `#[Authorize]` policy check can reference a route parameter by name.

```php
use App\Models\Comment;
use App\Models\Post;
use Illuminate\Routing\Attributes\Controllers\Authorize;
use Illuminate\Routing\Attributes\Controllers\Middleware;

#[Middleware('auth')]
class CommentController
{
    #[Middleware('subscribed')]
    #[Authorize('create', [Comment::class, 'post'])]
    public function store(Post $post)
    {
        // Store the comment.
    }
}
```

Source: `laravel-13-framework-changelog-part-002`.

Use `middleware` as the named argument to the controller attribute, for example `#[Middleware(middleware: 'auth')]`.

Source: `2026-04`.

Child controllers inherit middleware declared with `#[Middleware]` on their parent controller.

Source: `2026-05`.

Middleware declared with `#[Middleware]` now combines with existing controller middleware, so existing declarations still apply when you add attributes.

Source: `2026-07`.

Use `#[WithoutMiddleware]` on a controller action to remove route middleware that would otherwise apply to that action.

```php
#[\Illuminate\Routing\Attributes\Controllers\WithoutMiddleware('throttle:api')]
public function index(): array
{
    return ['reports' => []];
}
```

## Database password reset token expiry

Source: `12.0-upgrade`.

The `Illuminate\Auth\Passwords\DatabaseTokenRepository` constructor now takes `$expires` in seconds. If you instantiate it directly, pass `3600` for a one-hour lifetime.

## Disabling guest redirects

Source: `2026-04`.

Pass `$middleware->redirectGuestsTo(null)` in middleware configuration to disable redirects for unauthenticated requests.

## Distinct rate limit keys

Source: `laravel-13-framework-changelog-part-002`.

When a rate limiter returns several limits with distinct `by()` keys, `ThrottleRequests` applies each limit independently.

## Domain route priority

Source: `13.0-upgrade`.

Routes with an explicit domain take matching precedence over routes without a domain, even if the non-domain routes were registered first.

## Duplicate route names

Source: `12.0-upgrade`.

When multiple routes share a name, uncached name lookup now selects the first registered route, matching cached routing. This changes which route calls such as `route('dashboard')` resolve to if they relied on a later registration.

## EncodedParameter backport

Source: `2026-10-laravel-framework-release-notes`.

Laravel 12.70 backports `EncodedParameter`, making it available to applications that also support Laravel 12.

## Enum connections in database injection

Source: `2025-08`.

The `Illuminate\Container\Attributes\Database` parameter attribute accepts enum cases. For example, `#[Database(DatabaseConnection::Analytics)] Connection $analytics` injects the connection named by the string-backed case.

## Enum environments in container bindings

Source: `2025-08`.

The `Illuminate\Container\Attributes\Bind` attribute accepts enum cases for environment selection. For example, `#[Bind(FakeMailer::class, environments: [AppEnvironment::Testing])]` selects the implementation in the environment named by the string-backed case.

## Enum names in environment checks

Source: `2026-09-laravel-framework-release-notes`.

In 13.34, environment checks accept enum cases. For example, `app()->environment(Environment::Production)` can check a string-backed case with the value `production`.

## Filtering route listings by middleware

Source: `2025-11`.

Run `php artisan route:list --middleware=auth` to list routes that use the specified middleware.

## Inbound QUERY routes

Source: `2026-10-laravel-framework-release-notes`.

In 13.35, the router accepts the HTTP `QUERY` method. For example, `Route::match(['QUERY'], '/reports/search', SearchReportsController::class)` registers a search endpoint that accepts `QUERY` requests.

## Inferred route parameter names

Source: `2026-06`.

Omit the name from `#[RouteParameter]` to resolve the route parameter whose name matches the argument. For a route containing `{report}`, use `#[\Illuminate\Container\Attributes\RouteParameter] string $report` on the controller argument.

## Injecting hidden context

Source: `2025-05`.

Use the `Illuminate\Container\Attributes\Context` parameter attribute to inject a context value. For example, `#[Context('tenant_id', hidden: true)] string $tenantId` reads a value stored with the Context facade's `addHidden()` method.

## JSON health checks

Source: `2026-04`.

The built-in health route supports JSON responses. Send `Accept: application/json` from the health check client.

## JSON response preference during bootstrap

Source: `2026-04`.

Call `->prefersJsonResponses()` on the application builder in `bootstrap/app.php` to prefer JSON responses.

## Log channel injection

Source: `laravel-13-framework-changelog-part-002`.

Select a configured channel on a container-injected logger parameter with `#[\Illuminate\Container\Attributes\Log('billing')] \Psr\Log\LoggerInterface $logger`.

## Middleware replacements and placement

Source: `2026-11-laravel-framework-release-notes`.

In 13.40, the application middleware configurator's `$middleware->replace()` accepts an array of replacements.

Source: `2026-11-laravel-framework-release-notes`.

In 13.40, use `$middleware->insertBefore()` or `$middleware->insertAfter()` to place middleware relative to an existing entry.

## Named bindings in Give attributes

Source: `2025-11`.

Use a string container key in `Illuminate\Container\Attributes\Give` to inject a named binding. For example, `#[Give('reports.storage')] Filesystem $storage` resolves the binding registered under `reports.storage`.

## Nested policy discovery

Source: `12.0.0`.

Automatic policy discovery recognizes parallel namespaces under `Models` and `Policies`. A policy at `App\Policies\Admin\PostPolicy` can be discovered for `App\Models\Admin\Post`.

## Password confirmation during time travel

Source: `2025-07`.

Password-confirmation middleware uses Laravel's `Date` clock when checking the age of `auth.password_confirmed_at`. Tests can use `travel()` to exercise confirmation expiry.

## Password reset email subject

Source: `13.0-upgrade`.

The default subject is now `Reset your password`. Update assertions and translation overrides that refer to `Reset Password Notification`.

## Previous route name in the session

Source: `2025-10`.

When the session middleware records the previous URL for a named route, it also records the route name in the session.

## Rate limiter expiry with custom increments

Source: `2026-04`.

Incrementing a rate limit counter by a custom amount preserves its expiry. The fix is also in Laravel 12.57.

## Reflection in contextual attribute resolution

Source: `2026-06`.

Custom contextual attributes can receive a `ReflectionParameter` in `resolve()` to inspect the parameter being injected.

## Remember-me cookie format and password changes

Source: `2026-01`.

The remember-me cookie stores a message authentication code derived from the user's password hash. Custom guards that read the cookie payload need to account for the new field format.

Source: `laravel-12.0.0-framework-changelog-12-part-001`.

Starting in 12.69, the session guard verifies the remember-me cookie against the current password hash before authenticating the user. A password change invalidates previously issued remember-me cookies.

## Remembered context values

Source: `2025-07`.

`Context::remember('tenant_id', fn () => $tenant->id)` retrieves the context entry or computes and stores it if missing. Use `Context::rememberHidden()` for hidden context.

## Request forgery middleware and token verification

Source: `13.0-upgrade`.

`Illuminate\Foundation\Http\Middleware\PreventRequestForgery` uses `Sec-Fetch-Site` to verify the request origin. Update exclusions for the deprecated `VerifyCsrfToken` and `ValidateCsrfToken` aliases to `->withoutMiddleware([PreventRequestForgery::class])` and use `preventRequestForgery()` for middleware configuration.

Source: `laravel-13-release-notes`.

With `PreventRequestForgery`, clients that rely on token-based CSRF verification can continue sending their CSRF tokens.

## Response-based rate limiting

Source: `2025-09`.

Attach `after()` to a rate limit to count a request only when its response matches a predicate. Apply the limiter below with `throttle:missing-orders` to count only 404 responses.

```php
RateLimiter::for('missing-orders', function ($request) {
    return Limit::perMinute(10)
        ->by($request->ip())
        ->after(fn ($response) => $response->getStatusCode() === 404);
});
```

Source: `2026-03-laravel-12`.

The Redis throttle middleware honors a rate limit's `after()` predicate. A response that fails the predicate leaves the limit's request count unchanged.

## Route binding fields in Artisan

Source: `13.0.0`.

`php artisan route:list` displays custom binding fields for routes with parameters such as `{post:slug}`.

## Route metadata

Source: `2026-06`.

Routes can carry application-defined metadata that code handling the route can read.

## Same-origin redirects

Source: `2025-10`.

Call `redirect($destination)->enforceSameOrigin()` to restrict the redirect to the current request's origin.

## Scoped context

Source: `2025-03`.

Use `Context::scope()` for context that should apply only during a callback. When the callback exits, Laravel restores the surrounding context.

```php
Context::scope(function () {
    Context::add('tenant_id', 42);
    Log::info('Import started');
});
```

## Session regeneration on login

Source: `2025-10`.

`Auth::login($user)` regenerates the session ID and CSRF token when using the session guard. A client that submits the previous CSRF token after login must refresh it.

## Source locations for closure routes

Source: `2026-03-laravel-12`.

`php artisan route:list` shows the source file and line number for closure routes.
