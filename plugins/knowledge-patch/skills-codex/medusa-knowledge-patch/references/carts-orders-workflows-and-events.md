# Carts, orders, workflows, and events

## Cart and checkout

### Cart workflow validation hooks
Version boundary: Added in 2.3.0

Every cart workflow has a `validate` hook for running custom validation before the operation.

```ts
import { completeCartWorkflow } from "@medusajs/medusa/core-flows"

completeCartWorkflow.hooks.validate(({ cart }) => {
  if (!cart.metadata?.approved_at) {
    throw new Error("Cannot complete unapproved cart")
  }
})
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.3.0>

### Cart credit lines
Version boundary: Added in 2.6.0

The Cart Module, cart types, and core workflows support cart credit lines.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

### Zero-priced custom line items
Version boundary: Changed in 2.6.0

Core workflows accept `0` as the unit price for a custom line item.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

### Checkout with a zero balance
Version boundary: Changed in 2.7.0

Checkout workflows allow a cart with a balance of `0` to complete without a payment.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Retryable cart completion
Version boundary: Changed in 2.8.0

`completeCartWorkflow` sets `idempotent: false`, so a failed completion can be retried on the same cart after correcting it. The cart ID is still passed as `transactionId` to allow only one workflow execution at a time for that cart.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Cart completion payment compensation
Version boundary: Changed in 2.8.0

`completeCartWorkflow` runs all first-party checks before authorizing payment. If completion fails with an active session, compensation recreates the Medusa payment session so new payment details can be attached, and can void an off-band authorization or refund a payment.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Generated line-item titles and subtitles
Version boundary: Changed in 2.8.0

Generated line items now take `title` from the product title and `subtitle` from the variant title.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Published products in carts
Version boundary: Changed in 2.11.0

`addToCartWorkflow` only accepts items from published products.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Cart lookup status
Version boundary: Changed in 2.11.0

A cart lookup returns HTTP `404` when the cart is missing.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Query parameters for SDK line-item deletion
Version boundary: Added in 2.11.0

The JavaScript SDK's `deleteLineItem` accepts query parameters for the delete request.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Captured payment sessions at checkout
Version boundary: Changed in 2.13.0

Cart completion can process payment sessions that already have status `captured`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

### Custom prices for unpriced variants
Version boundary: Changed in 2.13.0

You can add a variant to a cart at a custom price even when the variant has no prices.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

### Shipping required at checkout
Version boundary: Changed in 2.23.1

Cart completion requires shipping for every line item whose variant is linked to a shipping profile. Checkout fails if the cart lacks a shipping method for those items.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>

## Orders and returns

### Fulfillment and payment status filters
Version boundary: Removed in 2.6.0

The fulfillment status and payment status filters were removed from request validation and the HTTP types.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

### Order return workflow result
Version boundary: Changed in 2.6.0

The workflow that creates an order return now returns the created return.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

### Order credit-line creation
Version boundary: Added in 2.7.0

Medusa supports creating credit lines on orders and provides hooks for extending that operation.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Unused order IDs in HTTP request types
Version boundary: Removed in 2.9.0

APIs whose handlers ignore `order_id` now omit it from their HTTP request types.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.9.0>

### Custom order display IDs
Version boundary: Added in 2.12.0

Orders can have a `custom_display_id` alongside their auto-incrementing integer `display_id`. The Order Module's `generateCustomDisplayId(order, sharedContext)` callback receives an `OrderTypes.CreateOrderDTO` and a `Context` at order creation. To display the generated field in Admin, enable `view_configurations` and add it as a column in the order table.

```ts
// medusa-config.ts
defineConfig({
  modules: [
    {
      resolve: "@medusajs/medusa/order",
      options: {
        generateCustomDisplayId: async () => `WEB-${crypto.randomUUID()}`,
      },
    },
  ],
  featureFlags: {
    view_configurations: true,
  },
})
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### Admin order version query validation
Version boundary: Changed in 2.12.0

The `AdminGetOrdersOrderParams` validator converts the `version` query parameter to a number before validation.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### Order email on customer transfers
Version boundary: Added in 2.14.0

An order customer-transfer request can also update the original order's `email`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Completed order cancellation
Version boundary: Changed in 2.14.0

The Order Module rejects cancellation of completed orders.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Return refund amount persistence
Version boundary: Changed in 2.22.1

The return workflows persist `refund_amount` when creating and completing a return.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Returnable quantities
Version boundary: Changed in 2.22.1

The Order Module and Admin prevent returns that exceed the returnable quantity.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Line items in order lists
Version boundary: Changed in 2.22.6

Order lists omit line items by default. Request the items explicitly when listing orders that need to include them.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.6>

## Draft orders and order edits

### Draft order API and workflows
Version boundary: Added in 2.7.0

Draft orders have dedicated API endpoints and core workflows, with JavaScript SDK support.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Draft Order plugin installed by default
Version boundary: Changed in 2.10.0

The Draft Order plugin is installed by default and lets merchants create, edit, and finalize draft orders with custom pricing, line items, and shipping methods in Admin. On Medusa 2.4.0 through 2.9.x, the plugin requires explicit installation and registration.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.10.0>

### Versioned shipping method adjustments
Version boundary: Changed in 2.14.0

Shipping method adjustments are versioned, and the order flows can create versioned shipping method adjustments.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Order item metadata in change actions
Version boundary: Added in 2.14.0

An `item_update` order change action can update the item's metadata.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Line actions for multiple items of the same variant
Version boundary: Changed in 2.14.0

When several line items refer to the same variant, line-action resolution considers price and metadata to distinguish the items.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Draft order shipping price overrides
Version boundary: Changed in 2.22.1

Updating a draft order's shipping method price sets `is_custom_amount` on the shipping method.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Draft order quantities above 100
Version boundary: Changed in 2.23.1

Draft orders can contain line items with quantities above 100.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>

### Shipping methods on canceled order changes
Version boundary: Changed in 2.23.1

Canceling an order change removes the shipping methods added by that change.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>

## Workflow execution and recovery

### Workflow execution retention
Version boundary: Changed in 2.5.0

An hourly job deletes workflow executions past their configured retention time, and the migration backfills existing executions that already have that option set. Set `retentionTime` in seconds. Values supplied in milliseconds can cause a PostgreSQL integer cast error during the upgrade, in which case you can run the migration manually with the correct retention time.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### Accessing workflow step results
Version boundary: Added in 2.7.0

Workflow code can access step results through the execution context.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Reusing workflow transaction IDs
Version boundary: Changed in 2.8.0

A stored, non-idempotent workflow can run again with the same `transactionId` once the previous execution is considered done.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Workflow idempotency and execution retention
Version boundary: Changed in 2.10.0

For workflows with `idempotent: true`, Medusa retains completed executions in the database only when a retention time is explicitly configured. All cart workflows now enable `idempotent` to prevent concurrent cart mutations.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.10.0>

### Locking in sub-workflows
Version boundary: Changed in 2.11.0

Core workflows skip locking by default when run as sub-workflows.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Redis workflow engine options type
Version boundary: Changed in 2.21.2

In the workflow engine module's options type, `RedisWorkflowsOptions` belongs under the `redis` property.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.2>

### Retries while an asynchronous workflow step is awaiting
Version boundary: unversioned, documented as of 2026-10-23

Use `retryIntervalAwaiting` and `maxAwaitingRetries` to control the retry interval and limit for an awaiting asynchronous workflow step.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

## Events and subscribers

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
