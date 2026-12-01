# Events, notifications, and files

## Event dispatch and workflow timing

### Event emission requires subscribers (2.12.0)

The event bus only emits or queues an event when at least one subscriber is registered for it. [Event emission change](https://github.com/medusajs/medusa/pull/14084)

### Event processing priorities (2.13.0)

Lower numbers give queued events higher priority. Order placement uses priority `10`, ordinary events default to `100`, and internal system events run at the lowest priority. Set priority on the message, in the emit options, or in the event bus module configuration. [Event queue priorities](https://github.com/medusajs/medusa/pull/14476)

### Nested workflow event timing (2.6.0)

Events emitted by a sub-workflow stay pending while the parent workflow runs.

### Queued events on workflow compensation (2.10.0)

When a workflow is compensated, `emitEventsStep` clears the workflow's queued events. If subscribers need to receive those events on rollback, use a custom emit step that omits compensation.

## Commerce events

### Order edit events (2.8.0)

Order edit workflows emit events that subscribers can use to react to order edits. [Order edit events](https://github.com/medusajs/medusa/pull/12320)

### Cart customer transfer event (2.8.0)

Subscribe to the cart customer transfer event to react after a cart is transferred to a customer. [Transfer event](https://github.com/medusajs/medusa/pull/12425)

### Cart updates on line-item deletion (2.13.0)

`deleteLineItemsWorkflow` emits the cart-updated event, so subscribers can react to removals. [Workflow event](https://github.com/medusajs/medusa/pull/14466)

### Shipment-created event payload (2.7.0)

The shipment-created event now includes `no_notification`. Subscribers can use it to respect notification preferences for the shipment. [Event payload change](https://github.com/medusajs/medusa/pull/11836)

## Notification content and delivery

### Admin notification channel (2.13.0)

The Admin notification drawer fetches notifications with `channel=feed`. Custom notifications intended for the drawer must use the `feed` channel and supply content in the format it expects. [Drawer filter](https://github.com/medusajs/medusa/pull/14549)

### Notification sender and provider data (2.12.0)

Notifications can store a `from` value and provider-specific data. [Sender field](https://github.com/medusajs/medusa/pull/14102) · [Provider data](https://github.com/medusajs/medusa/pull/14104)

### SendGrid custom arguments (2.14.0)

The SendGrid notification provider supports attaching custom arguments to outgoing email notifications. [Provider support](https://github.com/medusajs/medusa/pull/14879)

### Delivery notification suppression (2.14.0)

Pass `no_notification: true` to `markOrderFulfillmentAsDeliveredWorkflow` to suppress the delivery notification. [Delivery workflow input](https://github.com/medusajs/medusa/pull/15106)

## Uploads and file providers

### Direct file uploads (2.8.0)

The File Module and its provider interface now support direct client uploads to storage. [Provider methods](https://github.com/medusajs/medusa/pull/12325) · [Direct upload](https://github.com/medusajs/medusa/pull/12328)

### Base64 payloads for Admin uploads (2.11.0)

`/admin/uploads` now passes base64-encoded content to file providers. Decode it in custom providers and retain binary handling if the provider also receives binary uploads. The built-in Local Storage and S3 providers already handle the new encoding. [Provider example](https://github.com/medusajs/medusa/blob/febf3c173342ac8e1e5b81101176dbc32f64cf56/packages/modules/providers/file-s3/src/services/s3-file.ts#L124-L134)

### File size in S3 presigned uploads

(2026-11-medusajs-medusa-release-notes)

Request the presigned upload URL with the actual file size and upload exactly that many bytes. The S3 provider signs the size into the URL, and S3 rejects uploads with a different content length. [Presigned upload size](https://github.com/medusajs/medusa/pull/17923)

### Admin upload size limit (2.12.0)

The Admin dashboard limits file uploads to 1 MB per file. [Dashboard upload limit](https://github.com/medusajs/medusa/pull/13981)
