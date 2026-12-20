# Carts, orders, and workflows

## Carts and checkout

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

## Draft orders

### Draft order API and workflows
Version boundary: Added in 2.7.0

Draft orders have dedicated API endpoints and core workflows, with JavaScript SDK support.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Draft Order plugin installed by default
Version boundary: Changed in 2.10.0

The Draft Order plugin is installed by default and lets merchants create, edit, and finalize draft orders with custom pricing, line items, and shipping methods in Admin. On Medusa 2.4.0 through 2.9.x, the plugin requires explicit installation and registration.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.10.0>

### Draft order shipping price overrides
Version boundary: Changed in 2.22.1

Updating a draft order's shipping method price sets `is_custom_amount` on the shipping method.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Draft order quantities above 100
Version boundary: Changed in 2.23.1

Draft orders can contain line items with quantities above 100.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>

## Order changes, returns, and refunds

### Payments on order cancellation
Version boundary: Changed in 2.2.0

Canceling an order immediately cancels its uncaptured payments. For captured payments, Medusa attempts to refund the amount captured.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.2.0>

### Order return workflow result
Version boundary: Changed in 2.6.0

The workflow that creates an order return now returns the created return.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

### Order credit-line creation
Version boundary: Added in 2.7.0

Medusa supports creating credit lines on orders and provides hooks for extending that operation.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Manual order refunds
Version boundary: Added in 2.11.0

Admin can issue an ad-hoc order refund without returned items, regardless of the order's difference due. Medusa creates a corresponding order credit line, and the refund drawer can use a custom Refund Reason managed in Admin. Run the required schema migration before using the feature.

```sh
npx medusa db:migrate
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Order line-item adjustment migration
Version boundary: Changed in 2.12.0

Run migrations after upgrading. Along with the schema changes, a data migration sets each existing order line-item adjustment's new `version` column to the latest version of its order.

```sh
npx medusa db:migrate
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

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

### Versioned shipping method adjustments
Version boundary: Changed in 2.14.0

Shipping method adjustments are versioned, and the order flows can create versioned shipping method adjustments.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Order email on customer transfers
Version boundary: Added in 2.14.0

An order customer-transfer request can also update the original order's `email`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Completed order cancellation
Version boundary: Changed in 2.14.0

The Order Module rejects cancellation of completed orders.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Order item metadata in change actions
Version boundary: Added in 2.14.0

An `item_update` order change action can update the item's metadata.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Line actions for multiple items of the same variant
Version boundary: Changed in 2.14.0

When several line items refer to the same variant, line-action resolution considers price and metadata to distinguish the items.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Return refund amount persistence
Version boundary: Changed in 2.22.1

The return workflows persist `refund_amount` when creating and completing a return.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Returnable quantities
Version boundary: Changed in 2.22.1

The Order Module and Admin prevent returns that exceed the returnable quantity.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Shipping methods on canceled order changes
Version boundary: Changed in 2.23.1

Canceling an order change removes the shipping methods added by that change.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>

## Order queries

### Order totals with paginated cross-module filters
Version boundary: Changed in 2.22.1

Paginated order queries that filter across modules count the orders matching those filters.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Line items in order lists
Version boundary: Changed in 2.22.6

Order lists omit line items by default. Request the items explicitly when listing orders that need to include them.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.6>

## Workflow execution, retries, and locking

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
