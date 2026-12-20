# Events, notifications, and files

## Event emission and processing

### Password reset event actor type
Version boundary: Removed in 2.6.0

The password reset event drops the deprecated `actorType` property. Use `actor_type` in event subscribers.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

### Order edit events
Version boundary: Added in 2.8.0

Core flows emit order edit events that custom subscribers can listen for.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Cart customer transfer event
Version boundary: Added in 2.8.0

The cart transfer workflow emits an event when a cart is transferred to a customer.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Queued events during workflow compensation
Version boundary: Changed in 2.10.0

Compensating a workflow clears all events queued by its event steps. To retain the previous behavior of emitting a queued event during compensation, you can implement your own event step without a compensation handler.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.10.0>

### Event emission requires subscribers
Version boundary: Changed in 2.12.0

Medusa emits an event and adds it to event queues only when the event has subscribers.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### Event processing priorities
Version boundary: Changed in 2.13.0

Lower numbers have higher priority. Critical business events such as order placement use priority `10`, internal events receive the lowest priority, and other events default to `100`. You can set priority at the message, emit, or module level.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

### Cart updates on line-item deletion
Version boundary: Changed in 2.13.0

`deleteLineItemsWorkflow` emits the cart updated event.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

### Selective clearing of grouped Redis events
Version boundary: Changed in 2.22.3

The Redis event bus preserves the events selected to keep when `clearGroupedEvents` clears a group.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.3>

## Notification delivery

### Shipment notification flag
Version boundary: Changed in 2.7.0

The shipment-created event includes `no_notification`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Notification sender and provider data
Version boundary: Added in 2.12.0

The notification model can store a `from` value and provider-specific data.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### Admin notification channel
Version boundary: Changed in 2.13.0

The Admin notification drawer fetches notifications with a fixed `channel=feed` filter. Use the `feed` channel for notifications intended for the drawer.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

### Delivery notification suppression
Version boundary: Added in 2.14.0

Pass `no_notification: true` to `markOrderFulfillmentAsDeliveredWorkflow` to suppress the delivery notification.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### SendGrid notification arguments
Version boundary: Added in 2.14.0

The SendGrid notification provider supports custom arguments on email notifications.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

## File uploads and providers

### Direct file uploads
Version boundary: Added in 2.8.0

The File Module and its providers add methods for direct uploads, allowing clients to upload directly to a supported file provider.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Base64 payloads for Admin uploads
Version boundary: Changed in 2.11.0

`/admin/uploads` now passes base64-encoded file contents to file providers. The bundled local and S3 providers handle the change. Custom providers must accept base64, and the release recommends supporting both base64 and the previous binary encoding.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Admin upload size limit
Version boundary: Changed in 2.12.0

The Admin dashboard limits file uploads to 1 MB.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### File size in S3 presigned upload URLs
Version boundary: Changed in 2.23.1

The S3 file provider signs the file size into the presigned upload URL. S3 rejects uploads whose content length differs from the signed size.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>
