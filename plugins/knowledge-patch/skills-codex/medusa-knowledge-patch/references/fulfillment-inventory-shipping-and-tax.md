# Fulfillment, inventory, shipping, and tax

## Fulfillment and delivery

### Delivery marking request body
Version boundary: Removed in 2.4.0

Omit the request body when calling `markAsDelivered` in the JavaScript SDK.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.4.0>

### Fulfillment shipping option override
Version boundary: Added in 2.5.0

Pass the optional `shipping_option_id` to `POST /admin/orders/:id/fulfillments` to override the option selected when the order was placed. The Admin fulfillment form also supports the override.

```js
const body = { ...fulfillmentInput, shipping_option_id: "so_1234" }
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### Empty fulfillment creation
Version boundary: Changed in 2.6.0

Fulfillment creation requires at least one item in Admin, the API, and core workflows.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

### Fulfillment reservations for inventory kits
Version boundary: Added in 2.7.0

Fulfillment flows support inventory kits when handling reservations.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Shipment notification flag
Version boundary: Changed in 2.7.0

The shipment-created event includes `no_notification`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Shipping and delivering inventory kits
Version boundary: Changed in 2.8.0

The workflows for marking fulfillments shipped or delivered handle inventory kit items.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Reservations on fulfillment cancellation
Version boundary: Changed in 2.8.0

Canceling a fulfillment recreates inventory reservations.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Backorder flag on fulfillment cancellation
Version boundary: Changed in 2.10.0

Canceling a fulfillment now passes the backorder flag when recreating inventory reservations.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.10.0>

### Fulfillment after disabling managed inventory
Version boundary: Changed in 2.12.0

Variants switched from managed to unmanaged inventory can be fulfilled after the switch.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### Fulfillment creator propagation
Version boundary: Changed in 2.13.0

Core workflows pass `created_by` into the fulfillment creation input.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

### Delivery notification suppression
Version boundary: Added in 2.14.0

Pass `no_notification: true` to `markOrderFulfillmentAsDeliveredWorkflow` to suppress the delivery notification.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

## Inventory and stock locations

### Stock location address migration
Version boundary: Changed in 2.2.0

A stock location and its address now have a one-to-one relationship, and updating the location updates its existing address. Run `npx medusa db:migrate` after upgrading.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.2.0>

### Inventory location-level batch payload
Version boundary: Changed in 2.3.0

For `POST /admin/inventory-items/:id/location-levels/batch`, replace the `creates` and `deletes` request keys with `create` and `delete`. The endpoint also accepts an `update` array.

```js
const body = {
  create: levelsToCreate,
  delete: levelsToDelete,
  update: levelsToUpdate,
}
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.3.0>

### Product creation workflow inventory input
Version boundary: Changed in 2.3.0

The TypeScript input for `createProductsWorkflow` now includes `inventory_items`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.3.0>

### Inventory reservation location
Version boundary: Changed in 2.6.0

The inventory reservation workflow reserves inventory from a location with available stock.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

### Stock location creation hook
Version boundary: Added in 2.6.0

`createStockLocationsWorkflow` exposes a hook for running custom logic when stock locations are created.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

### Backorder variants without locations
Version boundary: Changed in 2.7.0

Backorder variants can be added to a cart even when they have no inventory locations.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Nullable Store variant inventory
Version boundary: Changed in 2.11.0

In `GET /store/products`, `inventory_quantity` is now `null` when the locations associated with the selected sales channel have no inventory levels for the variant. Storefront code that reads the field must handle `null` in the case that previously returned `0`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Inventory reservations on draft-order conversion
Version boundary: Changed in 2.12.0

Converting a draft order to a regular order creates inventory reservations as part of the conversion.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### Stock location metadata in Admin
Version boundary: Added in 2.14.0

Merchants can edit stock location metadata in the Admin dashboard.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Inventory item creation when enabling managed inventory
Version boundary: Changed in 2.21.1

Enabling `manage_inventory` on a product variant creates an inventory item.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.1>

### Inventory reservations restored on compensation
Version boundary: Changed in 2.23.1

On compensation, `deleteReservationsByLineItemsStep` restores only the reservations it deleted.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>

### Moving inventory reservations between locations
Version boundary: Changed in 2.23.1

Moving an inventory reservation to another stock location releases the reserved quantity at the original location.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>

## Shipping options and profiles

### Required product shipping profiles
Version boundary: Changed in 2.5.0

Product creation requires a linked shipping profile. On upgrade, `medusa db:migrate` runs a data script that assigns all products to the default profile if one exists, looking for `default` in the profile name without regard to case.

To run the schema migrations and data script separately, run these commands in order.

```sh
medusa db:migrate --skip-scripts
medusa db:migrate
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### RMA shipping
Version boundary: Added in 2.7.0

RMA workflows support calculated shipping. Admin also allows shipping to be left unset on an RMA.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Order shipping-option workflow export
Version boundary: Added in 2.7.0

The core flows package exports `fetchShippingOptionForOrderWorkflow` for use in custom workflows.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Shipping option type management and migration
Version boundary: Changed in 2.10.0

In Admin, use **Settings → Locations & Shipping → Shipping Option Types** to create and edit types by label, description, and code, then select a type when creating or editing a shipping option. The upgrade migration deletes all placeholder types with code `type-code`, creates a `Default` type with code `default`, and reassigns only the options that referenced the deleted types.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.10.0>

### Listing shipping options for an order
Version boundary: Added in 2.10.0

The Admin API, JavaScript SDK, and core workflows support listing shipping options for a specific order.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.10.0>

### Shipping option API fields
Version boundary: Changed in 2.11.0

Shipping option API endpoints expose `metadata`. The Store `/store/shipping-options` route now forwards the requested `fields` to its workflow.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Shipping option type relation
Version boundary: Changed in 2.12.0

The relation from shipping options to shipping option types changes from one-to-one to many-to-one, so several options can share a type. The relation property was renamed, making this a breaking change for code that uses the previous property name.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### Soft-deleted shipping options in Admin listings
Version boundary: Changed in 2.22.3

Use `GET /admin/shipping-options?with_deleted=true` to include soft-deleted shipping options in the Admin list.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.3>

## Tax regions and rates

### Tax region update step export
Version boundary: Added in 2.2.0

The core flows package exports `updateTaxRegionsStep` for use in custom workflows.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.2.0>

### Product tax lines
Version boundary: Changed in 2.7.0

Cart and order workflows assign tax lines only to regular products.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Custom tax providers and region migration
Version boundary: Added in 2.8.0

The Tax Module loads custom providers, and Admin can set or change the provider per tax region, with provider validation for top-level regions. On the first server start after upgrading, the migration assigns the default system provider to each tax region without a custom provider when the Tax Module is installed.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Tax rates for shipping options
Version boundary: Added in 2.10.0

Admin can create tax rates for specific shipping options within a tax region.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.10.0>
