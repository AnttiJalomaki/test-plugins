# Fulfillment, inventory, shipping, and tax

## Inventory API and stock locations

### Inventory location-level batch requests (2.3.0)

For `POST /admin/inventory-items/:id/location-levels/batch`, rename the request keys `creates` and `deletes` to `create` and `delete`. Use `update` to change existing levels in the same request.

```json
{"create": [], "delete": [], "update": []}
```

### Stock location address migration (2.2.0)

A stock location now has a one-to-one relationship with its address, and updating the location updates its existing address. Apply the migration when upgrading.

```sh
npx medusa db:migrate
```

### Stock location creation hook (2.6.0)

Use the hook on `createStockLocationsWorkflow` to extend stock location creation.

### Stock location metadata in Admin (2.14.0)

Edit `metadata` from the stock-location form in Admin. [Stock location metadata](https://github.com/medusajs/medusa/pull/15025)

### Product creation inventory input (2.3.0)

The `createProductsWorkflow` input type now accepts `inventory_items` on product variants.

### Variant inventory when enabling management

(2026-09-medusajs-medusa-release-notes)

From 2.21.1, enabling `manage_inventory` on a product variant creates its inventory item. [Inventory item creation](https://github.com/medusajs/medusa/pull/16269)

### Nullable Store variant inventory (2.11.0)

In `GET /store/products`, `inventory_quantity` is now `null` when the variant has no inventory levels at the locations associated with the selected sales channel. Handle that case separately from a quantity of zero. [Variant inventory response](https://github.com/medusajs/medusa/pull/13703)

## Reservations, kits, and backorders

### Fulfillment reservations for inventory kits (2.7.0)

Fulfillment workflows now support reservations for products fulfilled using inventory kits. [Inventory kit support](https://github.com/medusajs/medusa/pull/11790)

### Shipping and delivering inventory kits (2.8.0)

Mark-as-shipped and mark-as-delivered workflows now handle fulfillment items backed by inventory kits. [Kit handling](https://github.com/medusajs/medusa/pull/12269)

### Reservations on fulfillment cancellation

(2.8.0)

Canceling a fulfillment recreates the order's inventory reservations for the canceled items. [Reservation recreation](https://github.com/medusajs/medusa/pull/12447)

(2.10.0)

Canceling a fulfillment now respects the backorder flag when recreating inventory reservations. [Reservation backorder handling](https://github.com/medusajs/medusa/pull/13076)

### Backorders without stock locations (2.7.0)

A variant that allows backorders can be added to a cart even when it has no inventory locations. [Backorder behavior](https://github.com/medusajs/medusa/pull/12083)

### Reservations on draft order conversion (2.12.0)

Converting a draft order to a regular order now creates inventory reservations. [Draft order conversion](https://github.com/medusajs/medusa/pull/14010)

### Fulfillment after disabling managed inventory (2.12.0)

Existing order items remain fulfillable after inventory management is disabled on their variants. [Fulfillment behavior](https://github.com/medusajs/medusa/pull/14056)

### Moving inventory reservations

(2026-11-medusajs-medusa-release-notes)

Moving a reservation to another stock location releases the reserved quantity at the original location. [Reservation moves](https://github.com/medusajs/medusa/pull/17962)

## Shipping profiles and options

### Required product shipping profiles (2.5.0)

Assign a shipping profile when creating a product. During upgrades, the data migration assigns all products to the default shipping profile if it finds a profile with `default` in its name, ignoring case.

```sh
medusa db:migrate
```

To defer data scripts, run `medusa db:migrate --skip-scripts` first and rerun `medusa db:migrate` when ready.

### Shipping option type relation (2.12.0)

Multiple shipping options can now share one shipping option type. The many-to-one relation renames a property, so update custom queries and code that use the old relation name. [Relation change](https://github.com/medusajs/medusa/pull/14061)

### Shipping option types (2.10.0)

In Admin, open **Settings → Locations & Shipping → Shipping Option Types** to manage types by label, description, and code, then select a type when creating or editing a shipping option. The upgrade migration deletes the old `type-code` placeholder and reassigns its shipping options to a new **Default** type with code `default`. [Admin API](https://github.com/medusajs/medusa/pull/13191) · [JS SDK](https://github.com/medusajs/medusa/pull/13208)

### Shipping option API fields (2.11.0)

Shipping option endpoints support `metadata`, and `GET /store/shipping-options` forwards the requested `fields` to the underlying workflow. [Metadata support](https://github.com/medusajs/medusa/pull/13554) · [Store field selection](https://github.com/medusajs/medusa/pull/13527)

### Shipping options for an order (2.10.0)

Use the Admin API or JS SDK to list the shipping options available for an existing order. [Order shipping options](https://github.com/medusajs/medusa/pull/13242)

### Soft-deleted shipping options

(2026-11-medusajs-medusa-release-notes)

Use `GET /admin/shipping-options?with_deleted=true` to include soft-deleted shipping options in the list. [Shipping option query](https://github.com/medusajs/medusa/pull/17616)

### Shipping for returns, claims, and exchanges (2.7.0)

Return, claim, and exchange flows support calculated shipping prices. Admin also lets operators leave shipping unset in these flows. [Calculated shipping](https://github.com/medusajs/medusa/pull/11533) · [Optional shipping](https://github.com/medusajs/medusa/pull/12021)

## Fulfillment requests

### Delivery marking request body (2.4.0)

Omit the request body when marking a fulfillment as delivered. Remove the body argument from JS SDK `markAsDelivered` calls.

### Fulfillment creation requires items (2.6.0)

Include at least one item when creating a fulfillment through the Admin API or a workflow.

### Shipping option override on fulfillment creation (2.5.0)

Pass the optional `shipping_option_id` in `POST /admin/orders/:id/fulfillments` to use a different shipping option for the fulfillment. The Admin fulfillment form also supports this override.

```ts
const body = { ...fulfillmentInput, shipping_option_id: "so_1234" }
```

### Fulfillment creator propagation (2.13.0)

Core fulfillment creation forwards `created_by` in the fulfillment input when supplied. [Fulfillment input](https://github.com/medusajs/medusa/pull/14561)

## Tax providers and calculations

### Custom tax providers and region migration (2.8.0)

The Tax Module can load custom providers, and Admin lets you select a provider when creating or updating a tax region. On first startup after upgrading, the migration assigns the default system provider wherever a tax region has no custom provider. [Tax provider support](https://github.com/medusajs/medusa/pull/12297)

### Shipping option tax rates (2.10.0)

In Admin, configure tax rate overrides for individual shipping options within a tax region. [Shipping option tax overrides](https://github.com/medusajs/medusa/pull/13260)

### Product type tax rules (2.10.0)

Updating tax lines now applies tax rules based on product type. [Product type tax rules](https://github.com/medusajs/medusa/pull/13202)

### Tax lines on product items (2.7.0)

Cart and order workflows assign product tax lines only to regular product items. [Tax-line assignment](https://github.com/medusajs/medusa/pull/11994)

### Original-price taxes (2.6.0)

Product pricing now includes tax calculations for the original price.
