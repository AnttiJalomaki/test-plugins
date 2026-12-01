# HTTP Client, Mail, Notifications, and Broadcasting

## Creating HTTP request exceptions in tests

Source: `2025-04`.

`Http::requestException('Unavailable', 503)` returns a Laravel HTTP client `RequestException` with a response you can use when stubbing a dependency that throws on HTTP errors.

## Custom Markdown extensions in mail

Source: `2026-03-laravel-12`.

Markdown mail rendering can load custom CommonMark extensions for syntax used in mail templates.

## Custom queued notification jobs

Source: `2025-06`.

Applications can replace `Illuminate\Notifications\SendQueuedNotifications`, the job class used to deliver notifications that implement `ShouldQueue`.

## Enum broadcast event names

Source: `2026-06`.

An event's `broadcastAs()` method can return an enum case, such as `BroadcastEvent::ReportReady`, as its broadcast name.

## Fluent HTTP pool promises

Source: `2025-12`.

The HTTP client's asynchronous request methods return promises. Inside an `Http::pool()` callback, `FluentPromise` lets you chain response methods before the request completes. For example, `$pool->get('https://status.example.test')->throw()` applies the HTTP error check when the response arrives.

## HTTP batches, deferral, results, and failures

Source: `2025-09`.

`Http::batch()` groups concurrent HTTP requests and supports callbacks for batch outcomes. Schedule requests in the callback and call `send()` to dispatch the batch and get its responses.

```php
$responses = Http::batch(fn ($batch) => [
    $batch->as('orders')->get('https://api.example.test/orders'),
    $batch->as('inventory')->get('https://api.example.test/inventory'),
])->send();
```

Source: `2025-10`.

Call `->defer()` on a configured HTTP batch to dispatch it after the response is sent. Use the batch callbacks to handle its results.

Source: `2025-10`.

HTTP batch results now follow the order in which the requests were added. Positional results can be matched to the input order even if requests finish in a different order.

Source: `2026-10-laravel-framework-release-notes`.

In 13.39, `Http::batch()` counts request failures from `retry()` and `throw()` as failures in the batch, so they reach batch failure handling.

## HTTP connection exceptions

Source: `2025-06`.

The HTTP client surfaces SSL certificate and connection failures as `Illuminate\Http\Client\ConnectionException`. Catch that type when handling transport failures from `Http`.

## HTTP pools and concurrency limits

Source: `2025-10`.

Pass `concurrency: 5` to `Http::pool($requests, concurrency: 5)` or call `Http::batch($requests)->concurrency(5)->send()` to keep at most five requests in flight. In both calls, `$requests` is the callback that defines the requests.

Source: `13.0.0`.

HTTP pools default to two simultaneous requests when the `concurrency` argument is omitted.

## HTTP QUERY requests

Source: `2026-07`.

Laravel 13.19 supports the HTTP `QUERY` method with a request body. Use `Http::query($url, ['status' => 'ready'])` for an outbound request and `$this->queryJson('/reports/search', ['status' => 'ready'])->assertOk()` in a feature test expecting JSON. The HTTP test client also provides `query()`.

## HTTP response callbacks

Source: `2025-12`.

Register an `afterResponse()` callback on a pending HTTP client request to inspect its response after Laravel constructs it.

```php
Http::afterResponse(function ($response) {
    logger()->info('Upstream response', ['status' => $response->status()]);

    return $response;
})->get('https://status.example.test');
```

Source: `2026-04`.

An HTTP client's `afterResponse()` callback receives the original request as its second argument. The request is available for logging or inspecting what was sent.

## HTTP response JSON decoding flags

Source: `2026-01`.

Pass PHP JSON decoding flags to `$response->json(flags: JSON_BIGINT_AS_STRING)` to preserve integers outside PHP's integer range as strings.

## HTTP response override signatures

Source: `13.0-upgrade`.

Custom subclasses of `Illuminate\Http\Client\Response` must keep their overrides compatible with `throw($callback = null)` and `throwIf($condition, $callback = null)`.

## HTTP retries and middleware exceptions

Source: `2025-04`.

When using `Http::retry()`, exceptions thrown by HTTP middleware can now trigger another attempt under the configured retry policy.

Source: `laravel-13-framework-changelog-part-001`.

In 13.25, asynchronous HTTP requests pass the HTTP method to the `retry()` callback. Retry policies can use the verb when deciding whether to repeat the request.

## Image responses and formats

Source: `laravel-13-framework-changelog-part-001`.

In 13.25, the framework's `Image` implements `Responsable`. Return the image object from a route or controller to send it as an HTTP response.

Source: `laravel-13-framework-changelog-part-001`.

Laravel 13.24 adds HEIC support and expands AVIF support in its image processing API. Laravel 13.25 makes `Image::toFormat()` public for callers choosing an output format.

## Initial database notification read timestamps

Source: `12.0.0`.

Define `initialDatabaseReadAtValue()` on a notification to set the initial `read_at` value for the database channel. Return `now()` to store the notification as already read.

## Inline attachments in the `resend` transport

Source: `2025-08`.

The `resend` mail transport supports embedded images. In an HTML mail view, reference the content ID returned by `embed()` to display an attached image inline.

```blade
<img src="{{ $message->embed(public_path('images/logo.png')) }}" alt="Logo">
```

## Mail attachment URL schemes

Source: `2026-05`.

Versions 12.59 and 13.9 restrict the URL schemes accepted by `Attachment::fromUrl()`. Use an HTTPS URL for a remote attachment and `Attachment::fromPath()` for a local file.

## Mail transport retry period

Source: `laravel-12.0.0-framework-changelog-12-part-002`.

Starting in 12.5, set `'retry_after' => 30` on a `failover` or `roundrobin` mailer in `config/mail.php` to wait 30 seconds before a failed transport is eligible for another attempt.

## Mercure broadcasting

Source: `2026-09-laravel-framework-release-notes`.

Laravel 13.32 adds a Mercure broadcasting driver and supports setting it up through `php artisan install:broadcasting`. Starting in 13.33, the Mercure hub URL can be relative.

Source: `2026-10-laravel-framework-release-notes`.

In 13.36, Mercure events broadcast synchronously by default, and the FrankenPHP Mercure hub works from the CLI.

## Missing models in queued notifications

Source: `13.0-upgrade`.

Use `#[DeleteWhenMissingModels]` or set `$deleteWhenMissingModels = true` on a queued notification class to discard its job when a model is missing.

## Named server-sent events

Source: `2025-03`.

Yield an `Illuminate\Http\StreamedEvent` from the `eventStream()` callback to set the event name that the client listens for. Yield it first to send an initial event.

```php
return response()->eventStream(function () {
    yield new \Illuminate\Http\StreamedEvent(event: 'ready', data: 'Import started');
});
```

## Notification failure events and transport exceptions

Source: `2025-04`.

Listen for `Illuminate\Notifications\Events\NotificationFailed` to observe errors when sending notifications.

Source: `2025-07`.

When a mail transport fails, a `NotificationFailed` listener can inspect the transport exception in `$event->data['exception']`.

## Notification post-send hooks

Source: `2026-02`.

Define `afterSending($notifiable, $channel, $response)` on a notification to act on the channel's response after sending.

## Package scripts in broadcasting setup

Source: `2026-04`.

`php artisan install:broadcasting` suppresses package install scripts, including `postinstall`. This also applies when it uses Yarn.

## Per-request HTTP exception truncation

Source: `2025-06`.

Set the response-body excerpt length for one request with `Http::truncateExceptionsAt(300)->get($url)->throw()`. This controls the message of the resulting `Illuminate\Http\Client\RequestException`.

## Pooled HTTP requests with stray-request protection

Source: `2025-05`.

With `Http::preventStrayRequests()` enabled, `Http::pool()` now propagates the error for an unfaked request.

## PSR-18 HTTP client

Source: `2026-06`.

Laravel's HTTP client can serve as a `Psr\Http\Client\ClientInterface` for libraries that accept a PSR-18 client.

## Queue attributes on mailables

Source: `2026-06`.

`Mailable::queue()` and `Mailable::later()` honor the mailable's `#[Queue]` and `#[Connection]` attributes.

## Queued notification channel defaults

Source: `2025-11`.

When `viaConnections()` or `viaQueues()` specifies overrides for only some channels, other channels fall back to the notification's configured connection or queue.

## Raw attachments with Resend

Source: `2025-05`.

The Resend mail transport accepts raw attachment bytes. For example, a mailable can use `Attachment::fromData(fn () => $pdfBytes, 'invoice.pdf')->withMime('application/pdf')`.

## Raw mail calls under MailFake

Source: `2026-10-laravel-framework-release-notes`.

In 13.39, `Mail::fake()` also intercepts `Mail::html()` and `Mail::plain()` calls.

## Recording real HTTP requests

Source: `2025-03`.

Call `Http::record()` to collect request and response pairs while the client continues to send requests normally.

```php
Http::record();
Http::get('https://example.test/status');
$pairs = Http::recorded();
```

## Redis Cluster broadcasting

Source: `2025-08`.

Laravel can broadcast events through a Redis Cluster connection. Use a named cluster from `database.redis.clusters` as the broadcaster's Redis backend.

## SES v2 tenant support

Source: `2026-07`.

The SES v2 mail transport in 13.23 can send messages under a configured SES tenant.

## Streamed HTTP fake responses

Source: `2026-07`.

HTTP fakes in 13.22 accept stream bodies, so a test can return a stream to client code that consumes one.

## Unnamed HTTP pool and batch requests

Source: `2025-12`.

Call `newRequest()` inside a pool or batch callback to configure an unnamed pending request before choosing the HTTP method. For example, `$pool->newRequest()->acceptJson()->get('https://status.example.test')` sets headers on that request.

## URL allowlists for stray HTTP requests

Source: `2025-08`.

Pass allowed URL patterns to `Http::preventStrayRequests(allowedUrls: ['https://status.example.test/*']);` to permit real requests to those URLs while stray-request protection is active. Fakes still handle their matching requests.
