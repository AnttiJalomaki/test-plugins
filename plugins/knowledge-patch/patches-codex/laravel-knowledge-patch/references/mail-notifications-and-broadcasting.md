# Mail, Notifications, and Broadcasting

## Mail contracts, transports, and attachments

### Mailer contract

(`laravel-13-framework-changelog-part-002`)

Custom implementations of `Illuminate\Contracts\Mail\Mailer` must provide `cc()`.

### Raw and inline attachments with Resend

(`2025-05`)

The Resend mail transport accepts raw attachment bytes. For example, a mailable can use `Attachment::fromData(fn () => $pdfBytes, 'invoice.pdf')->withMime('application/pdf')`.

(`2025-08`)

The `resend` mail transport supports embedded images. In an HTML mail view, reference the content ID returned by `embed()` to display an attached image inline.

```blade
<img src="{{ $message->embed(public_path('images/logo.png')) }}" alt="Logo">
```

### Custom Markdown extensions in mail

(`2026-03-laravel-12`)

Markdown mail rendering can load custom CommonMark extensions for syntax used in mail templates.

### Mail attachment URL schemes

(`2026-05`)

Versions 12.59 and 13.9 restrict the URL schemes accepted by `Attachment::fromUrl()`. Use an HTTPS URL for a remote attachment and `Attachment::fromPath()` for a local file.

### SES v2 tenant support

(`2026-07`)

The SES v2 mail transport in 13.23 can send messages under a configured SES tenant.

### Mail transport retry period

(`laravel-12.0.0-framework-changelog-12-part-002`)

Starting in 12.5, set `'retry_after' => 30` on a `failover` or `roundrobin` mailer in `config/mail.php` to wait 30 seconds before a failed transport is eligible for another attempt.

## Notification storage and delivery

### Initial database notification read timestamps

(`12.0.0`)

Define `initialDatabaseReadAtValue()` on a notification to set the initial `read_at` value for the database channel. Return `now()` to store the notification as already read.

### Notification failures and transport exceptions

(`2025-04`)

Listen for `Illuminate\Notifications\Events\NotificationFailed` to observe errors when sending notifications.

(`2025-07`)

When a mail transport fails, a `NotificationFailed` listener can inspect the transport exception in `$event->data['exception']`.

### Custom queued notification jobs

(`2025-06`)

Applications can replace `Illuminate\Notifications\SendQueuedNotifications`, the job class used to deliver notifications that implement `ShouldQueue`.

### Queued notification channel defaults

(`2025-11`)

When `viaConnections()` or `viaQueues()` specifies overrides for only some channels, other channels fall back to the notification's configured connection or queue.

### Notification post-send hooks

(`2026-02`)

Define `afterSending($notifiable, $channel, $response)` on a notification to act on the channel's response after sending.

### Missing models in queued notifications

(`13.0-upgrade`)

Use `#[DeleteWhenMissingModels]` or set `$deleteWhenMissingModels = true` on a queued notification class to discard its job when a model is missing.

## Queued mailables

### Queue attributes on mailables

(`2026-06`)

`Mailable::queue()` and `Mailable::later()` honor the mailable's `#[Queue]` and `#[Connection]` attributes.

### Queue failure attributes on mailables

(`2026-10-laravel-framework-release-notes`)

In 13.36, a queued mailable can use `#[DeleteWhenMissingModels]` to discard the job if a serialized model is missing and `#[FailOnTimeout]` to fail the job if it times out.

## Broadcast drivers and event names

### Redis Cluster broadcasting

(`2025-08`)

Laravel can broadcast events through a Redis Cluster connection. Use a named cluster from `database.redis.clusters` as the broadcaster's Redis backend.

### Package scripts in broadcasting setup

(`2026-04`)

`php artisan install:broadcasting` suppresses package install scripts, including `postinstall`. This also applies when it uses Yarn.

### Enum broadcast event names

(`2026-06`)

An event's `broadcastAs()` method can return an enum case, such as `BroadcastEvent::ReportReady`, as its broadcast name.

### Mercure setup and synchronous broadcasting

(`2026-09-laravel-framework-release-notes`)

Laravel 13.32 adds a Mercure broadcasting driver and supports setting it up through `php artisan install:broadcasting`. Starting in 13.33, the Mercure hub URL can be relative.

(`2026-10-laravel-framework-release-notes`)

In 13.36, Mercure events broadcast synchronously by default, and the FrankenPHP Mercure hub works from the CLI.

### Skipped unique broadcasts

(`2026-10-laravel-framework-release-notes`)

In 13.38, Laravel dispatches `UniqueJobSkipped` when a unique broadcast event is skipped. Existing listeners for skipped jobs can observe skipped broadcasts as well.
