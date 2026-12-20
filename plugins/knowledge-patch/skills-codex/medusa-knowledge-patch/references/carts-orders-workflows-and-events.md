# Carts, orders, workflows, and events

## Checkout validation and cart operations

### Cart workflow validation hooks

*(2.3.0)*

Every cart workflow exposes a `validate` hook before the operation runs. Throw from the hook to reject the operation.

```ts
import { completeCartWorkflow } from "@medusajs/medusa/core-flows"

completeCartWorkflow.hooks.validate(({ cart }) => {
  if (!cart.metadata?.approved_at) {
    throw new Error("Cannot complete unapproved cart")
  }
})
```

### Cart customer ownership

*(2026-10-medusajs-medusa-release-notes)*

Cart operations now enforce customer ownership checks. Use the owning customer's identity when working with a customer-owned cart. [Cart ownership validation](https://github.com/medusajs/medusa/pull/17402)

### Shipping required at checkout

*(2026-11-medusajs-medusa-release-notes)*

From 2.23.1, cart completion requires a shipping method for every line item whose variant is linked to a shipping profile. Custom checkouts must collect the required shipping methods before completing the cart. [Checkout shipping validation](https://github.com/medusajs/medusa/pull/17936)

### Published products in carts

*(2.11.0)*

`addToCartWorkflow` now accepts variants only from published products. [Product status check](https://github.com/medusajs/medusa/pull/13182)

### Cart lookup status code

*(2.11.0)*

A cart lookup now returns HTTP `404` when the cart is missing. [Cart response](https://github.com/medusajs/medusa/pull/13622)

### Cart credit lines

*(2.6.0)*

The Cart Module and cart workflows now support credit lines that reduce the cart balance.

### Zero-priced custom line items

*(2.6.0)*

Pass `unit_price: 0` when adding a free custom line item. Cart workflows now accept zero as an explicit unit price.

### Custom prices for unpriced variants

*(2.13.0)*

A cart can accept an item with an explicit custom price even when no price is available for its variant. [Custom-price behavior](https://github.com/medusajs/medusa/pull/14528)

### Generated line-item titles

*(2.8.0)*

Generated line items now use the product title for `title` and the variant title for `subtitle`. Update storefront and integration code that reads those fields.

### Line item deletion query parameters

*(2.11.0)*

The JS SDK's `deleteLineItem` accepts a query argument. [SDK query support](https://github.com/medusajs/medusa/pull/13581)

## Checkout payments and recovery

### Zero-balance checkout

*(2.7.0)*

Cart completion can proceed without a payment when the remaining balance is zero. [Optional payment](https://github.com/medusajs/medusa/pull/11872)

### Captured payment sessions at checkout

*(2.13.0)*

Cart completion accepts payment sessions with status `captured`, allowing checkout to finish when the provider has already captured the payment. [Cart completion change](https://github.com/medusajs/medusa/pull/14527)

### Payment recovery during cart completion

*(2.8.0)*

Cart completion authorizes payment after the other checkout checks. On failure, compensation can void or refund an active provider payment and recreate the payment session so the customer can attach new payment details. [Payment compensation](https://github.com/medusajs/medusa/pull/12263)

### Payment webhook recovery

*(2.7.0)*

Certain payment-provider errors now leave the payment session available for webhook reconciliation. If cart completion fails in a payment webhook, the workflow attempts to cancel the payment. [Session preservation](https://github.com/medusajs/medusa/pull/11798) · [Payment cancellation](https://github.com/medusajs/medusa/pull/11832)

### Auto-capture webhooks

*(2.8.0)*

When a capture webhook arrives before a corresponding payment exists locally, the handler attempts to authorize, create, and capture the payment. This supports providers that capture the payment automatically.

### Cart completion from payment webhooks

*(2.12.0)*

The payment webhook skips cart completion when the cart already has an order. [Webhook behavior](https://github.com/medusajs/medusa/pull/14108)

## Workflow concurrency, retention, and retries

### Cart idempotency and workflow transaction IDs

*(2.8.0)*

`completeCartWorkflow` now sets `idempotent: false`, so a failed execution can be retried on the same cart after you correct the failure. Keep passing the cart ID as `transactionId` to allow only one in-flight completion for that cart.

*(2.8.0)*

A stored, non-idempotent workflow can run again with the same transaction ID once the engine considers the prior execution done. [Workflow reruns](https://github.com/medusajs/medusa/pull/12362)

*(2.10.0)*

With `idempotent: true`, the workflow engine deduplicates executions while they are in progress and retains completed executions only when you explicitly set `retentionTime`. All cart workflows now enable idempotency to prevent concurrent cart mutations.

### Workflow execution retention

*(2.5.0)*

The workflow engine deletes executions that exceed their configured `retentionTime` in an hourly job. Specify `retentionTime` in seconds. The upgrade backfills `workflow_execution.retention_time` from existing execution options. If a value configured in milliseconds causes a PostgreSQL integer-cast error, run the migration manually with the corrected value.

### Locking in sub-workflows

*(2.11.0)*

Core Flows sub-workflows skip locking by default. [Sub-workflow locking](https://github.com/medusajs/medusa/pull/13594)

### Workflow step results in context

*(2.7.0)*

Workflow steps can access results from other steps through the workflow execution context. [Step result access](https://github.com/medusajs/medusa/pull/11907)

### Workflow execution date filters

*(2.10.0)*

The TypeScript filters for workflow executions now accept `created_at`. [Workflow execution filters](https://github.com/medusajs/medusa/pull/13295)

### Redis workflow engine options type

*(2026-09-medusajs-medusa-release-notes)*

In 2.21.2, the `workflow-engine-redis` module options type expects `RedisWorkflowsOptions` under the `redis` property. [Redis workflow engine typing](https://github.com/medusajs/medusa/pull/16730)

### Retry settings for awaiting workflow steps

*(2026-10-medusajs-medusa-release-notes)*

Use `retryIntervalAwaiting` and `maxAwaitingRetries` to set the retry interval and retry limit for an asynchronous workflow step while it is awaiting completion. [Awaiting step retry settings](https://github.com/medusajs/medusa/pull/17406)

## Orders, edits, transfers, and returns

### Order fulfillment and payment filters

*(2.6.0)*

Remove `fulfillment_status` and `payment_status` from order list requests and code that builds their typed filters.

### Order items in list responses

*(2026-11-medusajs-medusa-release-notes)*

From 2.22.6, the order-list workflow returns line items only when the caller explicitly requests `items`. [Order list fields](https://github.com/medusajs/medusa/pull/17719)

### Custom order display IDs

*(2.12.0)*

Set the Order Module's `generateCustomDisplayId(order, sharedContext)` option to generate a `custom_display_id` at order creation. To display it in the Admin order table, enable `view_configurations` and add a column for the field.

```ts
// medusa-config.ts
import { randomUUID } from "node:crypto"
import { defineConfig } from "@medusajs/framework/utils"

export default defineConfig({
  featureFlags: { view_configurations: true },
  modules: [{
    resolve: "@medusajs/medusa/order",
    options: {
      generateCustomDisplayId: async () => `WEB-${randomUUID()}`,
    },
  }],
})
```

### Order credit lines

*(2.7.0)*

Order flows now support creating order credit lines and expose hooks for extending their creation. [Order credit lines](https://github.com/medusajs/medusa/pull/11569)

### Completed order cancellation

*(2.14.0)*

Cancellation now rejects completed orders. [Order cancellation guard](https://github.com/medusajs/medusa/pull/14874)

### Email updates on order transfers

*(2.14.0)*

An order customer transfer request can update the original order's `email` when transferring the order. [Order transfer email](https://github.com/medusajs/medusa/pull/14234)

### Item metadata in order changes

*(2.14.0)*

An `item_update` order change action can update the line item's `metadata`. [Item update action](https://github.com/medusajs/medusa/pull/14570)

### Line actions for repeated variants

*(2.14.0)*

Core flows consider price and metadata when resolving an action among multiple line items that share a variant. [Line action matching](https://github.com/medusajs/medusa/pull/14834)

### Versioned shipping adjustments

*(2.14.0)*

Order flows now create versioned shipping-method adjustments so shipping discounts can be recorded against the relevant order version. [Shipping adjustment versioning](https://github.com/medusajs/medusa/pull/14482)

### Shipping methods on canceled order changes

*(2026-11-medusajs-medusa-release-notes)*

Canceling an order change removes shipping methods added by that change. [Shipping method removal](https://github.com/medusajs/medusa/pull/17968)

### Return workflow result

*(2.6.0)*

Read the created return from the order-return creation workflow's result.

### Storefront return request timestamp

*(2026-09-medusajs-medusa-release-notes)*

From 2.21.1, a return created through the storefront has `requested_at` set at creation. [Return timestamp](https://github.com/medusajs/medusa/pull/16436)

### Return refund amounts

*(2026-10-medusajs-medusa-release-notes)*

Creating or completing a return now persists its `refund_amount`. [Return refund persistence](https://github.com/medusajs/medusa/pull/17448)

### Returnable quantities

*(2026-10-medusajs-medusa-release-notes)*

A return cannot include more than an item's returnable quantity. [Return quantity validation](https://github.com/medusajs/medusa/pull/17431)

### Order utility workflow exports

*(2.8.0)*

Order utility workflows are available from the public Core Flows exports for use in custom workflows. [Workflow exports](https://github.com/medusajs/medusa/pull/12380)

## Draft orders

### Draft order workflows and API

*(2.7.0)*

Draft orders have dedicated backend workflows and API endpoints, with JS SDK support. [Draft order APIs](https://github.com/medusajs/medusa/pull/11805)

### Draft Order plugin

*(2.10.0)*

The Draft Order plugin is installed by default starting in 2.10.0 and requires explicit installation and registration on 2.4.0 through 2.9.x. In Admin, you can create, edit, and finalize draft orders with custom pricing, line items, and shipping methods.

### Draft orders for customers without email

*(2026-09-medusajs-medusa-release-notes)*

From 2.21.2, the Admin draft-order form supports selecting a customer without an email address. [Draft-order customer selection](https://github.com/medusajs/medusa/pull/16952)

### Custom shipping amounts on draft orders

*(2026-10-medusajs-medusa-release-notes)*

Updating the price of a draft order shipping method sets `is_custom_amount` on that shipping method. [Draft shipping price update](https://github.com/medusajs/medusa/pull/17450)

### Draft order quantities

*(2026-11-medusajs-medusa-release-notes)*

The Draft Order plugin accepts item quantities above 100. [Draft order quantity limit](https://github.com/medusajs/medusa/pull/18012)

### Shipping promotions on draft order edits

*(2026-11-medusajs-medusa-release-notes)*

Draft order edits now apply eligible shipping promotions. [Draft order shipping promotions](https://github.com/medusajs/medusa/pull/17996)

## Events and notifications

### Nested workflow event timing

*(2.6.0)*

Events emitted by a sub-workflow stay pending while the parent workflow runs.

### Queued events on workflow compensation

*(2.10.0)*

When a workflow is compensated, `emitEventsStep` clears the workflow's queued events. If subscribers need to receive those events on rollback, use a custom emit step that omits compensation.

### Event emission requires subscribers

*(2.12.0)*

The event bus only emits or queues an event when at least one subscriber is registered for it. [Event emission change](https://github.com/medusajs/medusa/pull/14084)

### Event processing priorities

*(2.13.0)*

Lower numbers give queued events higher priority. Order placement uses priority `10`, ordinary events default to `100`, and internal system events run at the lowest priority. Set priority on the message, in the emit options, or in the event bus module configuration. [Event queue priorities](https://github.com/medusajs/medusa/pull/14476)

### Order edit events

*(2.8.0)*

Order edit workflows emit events that subscribers can use to react to order edits. [Order edit events](https://github.com/medusajs/medusa/pull/12320)

### Cart customer transfer event

*(2.8.0)*

Subscribe to the cart customer transfer event to react after a cart is transferred to a customer. [Transfer event](https://github.com/medusajs/medusa/pull/12425)

### Cart updates on line-item deletion

*(2.13.0)*

`deleteLineItemsWorkflow` emits the cart-updated event, so subscribers can react to removals. [Workflow event](https://github.com/medusajs/medusa/pull/14466)

### Shipment-created event payload

*(2.7.0)*

The shipment-created event now includes `no_notification`. Subscribers can use it to respect notification preferences for the shipment. [Event payload change](https://github.com/medusajs/medusa/pull/11836)

### Notification sender and provider data

*(2.12.0)*

Notifications can store a `from` value and provider-specific data. [Sender field](https://github.com/medusajs/medusa/pull/14102) · [Provider data](https://github.com/medusajs/medusa/pull/14104)

### SendGrid custom arguments

*(2.14.0)*

The SendGrid notification provider supports attaching custom arguments to outgoing email notifications. [Provider support](https://github.com/medusajs/medusa/pull/14879)
