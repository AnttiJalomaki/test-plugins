# HTTP, Routing, Requests, and Processes

## Route matching, bindings, and listings

### Duplicate route names

(`12.0-upgrade`)

When multiple routes share a name, uncached name lookup now selects the first registered route, matching cached routing. This changes which route calls such as `route('dashboard')` resolve to if they relied on a later registration.

### Domain route priority

(`13.0-upgrade`)

Routes with an explicit domain take matching precedence over routes without a domain, even if the non-domain routes were registered first.

### Filtering route listings by middleware

(`2025-11`)

Run `php artisan route:list --middleware=auth` to list routes that use the specified middleware.

### Source locations for closure routes

(`2026-03-laravel-12`)

`php artisan route:list` shows the source file and line number for closure routes.

### Route binding fields in Artisan

(`13.0.0`)

`php artisan route:list` displays custom binding fields for routes with parameters such as `{post:slug}`.

### Route metadata

(`2026-06`)

Routes can carry application-defined metadata that code handling the route can read.

### EncodedParameter backport

(`2026-10-laravel-framework-release-notes`)

Laravel 12.70 backports `EncodedParameter`, making it available to applications that also support Laravel 12.

## Controller and application middleware

### Controller middleware and authorization attributes

(`13.0.0`)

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

(`laravel-13-framework-changelog-part-002`)

Use `middleware` as the named argument to the controller attribute, for example `#[Middleware(middleware: 'auth')]`.

(`2026-04`)

Child controllers inherit middleware declared with `#[Middleware]` on their parent controller.

(`2026-05`)

Middleware declared with `#[Middleware]` now combines with existing controller middleware, so existing declarations still apply when you add attributes.

### Controller middleware exclusions

(`2026-07`)

Use `#[WithoutMiddleware]` on a controller action to remove route middleware that would otherwise apply to that action.

```php
#[\Illuminate\Routing\Attributes\Controllers\WithoutMiddleware('throttle:api')]
public function index(): array
{
    return ['reports' => []];
}
```

### Disabling guest redirects

(`2026-04`)

Pass `$middleware->redirectGuestsTo(null)` in middleware configuration to disable redirects for unauthenticated requests.

### Conditional CORS handling

(`2026-01`)

Register `HandleCors::skipWhen(fn ($request) => $request->is('internal/*'))` to bypass the middleware for matching requests.

### JSON response preference during bootstrap

(`2026-04`)

Call `->prefersJsonResponses()` on the application builder in `bootstrap/app.php` to prefer JSON responses.

### Middleware for stale database reads

(`2026-10-laravel-framework-release-notes`)

In 13.38, apply `PreventStaleDatabaseReads` middleware where reads need protection from replica lag in a read/write database setup.

### Middleware replacement and relative placement

(`2026-11-laravel-framework-release-notes`)

In 13.40, the application middleware configurator's `$middleware->replace()` accepts an array of replacements.

(`2026-11-laravel-framework-release-notes`)

In 13.40, use `$middleware->insertBefore()` or `$middleware->insertAfter()` to place middleware relative to an existing entry.

## Input access and merging

### Nested keys in request merging

(`12.0-upgrade`)

`mergeIfMissing()` now treats dotted keys as nested paths. The following fills `last_name` inside `user` only when that field is missing.

```php
$request->mergeIfMissing(['user.last_name' => 'Otwell']);
```

### Default enum values for request input

(`2025-05`)

Pass the fallback enum case as the third argument to `enum()`. For example, `$request->enum('status', OrderStatus::class, OrderStatus::Pending)` falls back to `Pending` when the input cannot resolve to a case.

### Defaults for fluent request input

(`2025-11`)

Pass a default as the second argument to `Request::fluent()`. For example, `$request->fluent('filters', ['sort' => 'created_at'])` wraps the default array in a `Fluent` object when `filters` is absent.

### Wildcard exclusions from input trimming

(`2025-12`)

Pass wildcard field paths to the `TrimStrings` exclusions. In the middleware configuration callback in `bootstrap/app.php`, `$middleware->trimStrings(except: ['lines.*.text']);` preserves whitespace in every line's `text` field.

### Request::get() deprecation

(`2026-02`)

Use `$request->input('status')` for submitted input or `$request->query('status')` for query parameters. `Request::get()` is deprecated.

### Reading intervals from request data

(`2026-03-laravel-12`)

Use `$request->interval('duration')` to read duration input as a `CarbonInterval`.

### Literal asterisks in merged input

(`laravel-13-framework-changelog-part-001`)

Starting in 13.27, asterisks in keys are literal when merging request input or URI query parameters. Merging a key containing `*` updates that literal key.

### Strict input access

(`2026-11-laravel-framework-release-notes`)

In 13.40, `InteractsWithData` adds a `strict` flag for callers that need stricter type handling when retrieving input.

## Responses and redirects

### Named server-sent events

(`2025-03`)

Yield an `Illuminate\Http\StreamedEvent` from the `eventStream()` callback to set the event name that the client listens for. Yield it first to send an initial event.

```php
return response()->eventStream(function () {
    yield new \Illuminate\Http\StreamedEvent(event: 'ready', data: 'Import started');
});
```

### Response factory contract

(`13.0-upgrade`)

Custom implementations of `Illuminate\Contracts\Routing\ResponseFactory` must now provide the `eventStream` method.

### Same-origin redirects

(`2025-10`)

Call `redirect($destination)->enforceSameOrigin()` to restrict the redirect to the current request's origin.

## HTTP methods and transport compatibility

### PSR-18 HTTP client

(`2026-06`)

Laravel's HTTP client can serve as a `Psr\Http\Client\ClientInterface` for libraries that accept a PSR-18 client.

### Outbound, test, and inbound HTTP QUERY requests

(`2026-07`)

Laravel 13.19 supports the HTTP `QUERY` method with a request body. Use `Http::query($url, ['status' => 'ready'])` for an outbound request and `$this->queryJson('/reports/search', ['status' => 'ready'])->assertOk()` in a feature test expecting JSON. The HTTP test client also provides `query()`.

(`2026-10-laravel-framework-release-notes`)

In 13.35, the router accepts the HTTP `QUERY` method. For example, `Route::match(['QUERY'], '/reports/search', SearchReportsController::class)` registers a search endpoint that accepts `QUERY` requests.

### HTTP connection exceptions

(`2025-06`)

The HTTP client surfaces SSL certificate and connection failures as `Illuminate\Http\Client\ConnectionException`. Catch that type when handling transport failures from `Http`.

### HTTP response override signatures

(`13.0-upgrade`)

Custom subclasses of `Illuminate\Http\Client\Response` must keep their overrides compatible with `throw($callback = null)` and `throwIf($condition, $callback = null)`.

## HTTP callbacks, errors, and retries

### Retries for HTTP middleware exceptions

(`2025-04`)

When using `Http::retry()`, exceptions thrown by HTTP middleware can now trigger another attempt under the configured retry policy.

### Per-request HTTP exception truncation

(`2025-06`)

Set the response-body excerpt length for one request with `Http::truncateExceptionsAt(300)->get($url)->throw()`. This controls the message of the resulting `Illuminate\Http\Client\RequestException`.

### Outgoing HTTP response callbacks and request access

(`2025-12`)

Register an `afterResponse()` callback on a pending HTTP client request to inspect its response after Laravel constructs it.

```php
Http::afterResponse(function ($response) {
    logger()->info('Upstream response', ['status' => $response->status()]);

    return $response;
})->get('https://status.example.test');
```

(`2026-04`)

An HTTP client's `afterResponse()` callback receives the original request as its second argument. The request is available for logging or inspecting what was sent.

### HTTP response JSON decoding flags

(`2026-01`)

Pass PHP JSON decoding flags to `$response->json(flags: JSON_BIGINT_AS_STRING)` to preserve integers outside PHP's integer range as strings.

### HTTP method in asynchronous retry callbacks

(`laravel-13-framework-changelog-part-001`)

In 13.25, asynchronous HTTP requests pass the HTTP method to the `retry()` callback. Retry policies can use the verb when deciding whether to repeat the request.

## HTTP pools and batches

### HTTP batch dispatch, deferral, and result ordering

(`2025-09`)

`Http::batch()` groups concurrent HTTP requests and supports callbacks for batch outcomes. Schedule requests in the callback and call `send()` to dispatch the batch and get its responses.

```php
$responses = Http::batch(fn ($batch) => [
    $batch->as('orders')->get('https://api.example.test/orders'),
    $batch->as('inventory')->get('https://api.example.test/inventory'),
])->send();
```

(`2025-10`)

Call `->defer()` on a configured HTTP batch to dispatch it after the response is sent. Use the batch callbacks to handle its results.

(`2025-10`)

HTTP batch results now follow the order in which the requests were added. Positional results can be matched to the input order even if requests finish in a different order.

### HTTP pool and batch concurrency

(`2025-10`)

Pass `concurrency: 5` to `Http::pool($requests, concurrency: 5)` or call `Http::batch($requests)->concurrency(5)->send()` to keep at most five requests in flight. In both calls, `$requests` is the callback that defines the requests.

(`13.0.0`)

HTTP pools default to two simultaneous requests when the `concurrency` argument is omitted.

### Fluent HTTP pool promises

(`2025-12`)

The HTTP client's asynchronous request methods return promises. Inside an `Http::pool()` callback, `FluentPromise` lets you chain response methods before the request completes. For example, `$pool->get('https://status.example.test')->throw()` applies the HTTP error check when the response arrives.

### Unnamed HTTP pool and batch requests

(`2025-12`)

Call `newRequest()` inside a pool or batch callback to configure an unnamed pending request before choosing the HTTP method. For example, `$pool->newRequest()->acceptJson()->get('https://status.example.test')` sets headers on that request.

### HTTP batch failure handling

(`2026-10-laravel-framework-release-notes`)

In 13.39, `Http::batch()` counts request failures from `retry()` and `throw()` as failures in the batch, so they reach batch failure handling.

## Processes and timeouts

### Carbon interval process timeouts

(`laravel-13-framework-changelog-part-002`)

Pass a `CarbonInterval` to set a process timeout, for example `Process::timeout(\Carbon\CarbonInterval::minutes(2))->run('php -v')`.
