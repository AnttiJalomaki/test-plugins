# Products, Inventory, and Fulfillment

## Product and variant query migrations

### Product metadata query migration

*Source: `api-contract-2025-current`.*

In Admin GraphQL `2025-01`, move `shop.productTags`, `shop.productTypes`, and `shop.productVendors` to root queries. They return cursor-paginated string connections.

```graphql
query {
  productTags(first: 20) {
    nodes
    pageInfo { endCursor hasNextPage }
  }
}
```

### Shop field removals

*Source: `api-contract-2025-current`.*

Move `collectionSavedSearches`, `draftOrderSavedSearches`, `marketingEvents`, `orderSavedSearches`, `productByHandle`, and `productSavedSearches` from `Shop` to the query root in `2025-01`. Use the root `files` query for `Shop.uploadedImagesByIds` and `locationsCount` to replace `ShopFeatures.multiLocation`.

### REST product-image GraphQL IDs

*Source: `api-contract-2025-current`.*

REST product images in `2025-01` return a `MediaImage` GID in `admin_graphql_api_id` using the media ID. Update clients that expect a `ProductImage` GID or build one from the legacy numeric image ID.

### Product handle collisions

*Source: `api-contract-2025-current`.*

In `2025-01`, product creation and updates validate explicit `ProductInput.handle` values for uniqueness. Omit the field to keep the default handle behavior.

### Single-product variant query limit

*Source: `api-contract-2025-current`.*

`2025-01` allows up to 2,000 variants via a single product's `ProductVariantConnection`. Use regular pagination for requests containing multiple queries or other variant access paths.

### Multiple barcodes per variant

*Source: `2026-09-shopify-release-notes`.*

Read the `ProductVariant.barcodes` connection and pass `barcodes` to `productSet`, `productVariantsBulkCreate`, or `productVariantsBulkUpdate` to replace the entire list. Each variant accepts up to 20 barcodes of up to 255 characters, with format validation for `UPC`, `EAN`, `ISBN`, `GTIN`, and `ASIN` and verbatim storage for untyped values.

The deprecated `barcode` field reads or replaces the first entry. A blank legacy write removes that entry and promotes the next one. Supply only one of `barcode` and `barcodes` per variant input. The `barcode` filter on `products` and `productVariants` matches any entry. [Release note](https://shopify.dev/changelog/product-variant-barcode-is-being-replaced-by-barcodes)

### Contextual variant price audit trail

*Source: `2026-09-shopify-release-notes`.*

With `read_products` on Admin GraphQL `2026-10`, read `ProductVariantContextualPricing.auditTrail.priceAdjustments` in calculation order. Each adjustment has a `type` (`ADDITION`, `MULTIPLICATION`, or `REPLACEMENT`), a `value`, the resulting `price`, and a localized `label` for display. An empty list can indicate the complete audit trail is unavailable. [Release note](https://shopify.dev/changelog/pricing-audit-trail-for-contextual-product-variant-prices)

## Publishing and package dimensions

### Independent variant publishing

*Source: `developer-api-changelog`.*

Admin GraphQL supports publishing and unpublishing a product variant independently of its product. Model publication state at the variant level where catalog integrations need that distinction. [Release note](https://shopify.dev/changelog/publish-and-unpublish-product-variants-independently-from-product)

### Shop publication required in managed tax mode

*Source: `2026-10-shopify-release-notes-2`.*

In Shopify Tax managed mode, include Shop when publishing to Online Store, Headless, Hydrogen, or Buy Button, including for scheduled or draft assignments and replacement publication lists in `productUpdate`. Remove dependent publications when unpublishing from Shop, and enable Shop `autoPublish` before enabling it on a dependent publication. Dated API versions can repair requests automatically, including by publishing to Shop immediately for a scheduled publication, while `unstable` rejects invalid requests atomically. To create an active product through REST with explicit publication, send `"published": false` and then publish to Shop and the desired channel with `publishablePublish`. [Release note](https://shopify.dev/changelog/managed-mode-for-shopify-tax-is-released)

### Packed dimensions on inventory items

*Source: `2026-09-shopify-release-notes`.*

In Admin GraphQL `2027-01`, read `InventoryItemMeasurement.packedDimensions` and write it through `InventoryItemMeasurementInput.packedDimensions` to set the packed length, width, height, and unit. When every item in an eligible multi-item order has dimensions, package selection uses the smallest saved package that fits for checkout rates and label purchases. [Release note](https://shopify.dev/changelog/manage-packed-product-dimensions-with-the-graphql-admin-api)

## Inventory quantities, transfers, and purchase orders

### Inventory committed to drafts and transfers

*Source: `developer-api-changelog`.*

Inventory held for draft orders and for inventory transfers or shipments is moving from `reserved` to `committed`. Update stock reconciliation that expects those quantities in `reserved`. [Release note](https://shopify.dev/changelog/draft-order-and-transfer-shipment-inventory-is-moving-from-reserved-to-committed)

### Inactive inventory levels

*Source: `developer-api-changelog`.*

Pass `includeInactive: true` to `inventoryLevels` or `inventoryLevel` when you need inactive levels, and select `InventoryLevel.isActive` to distinguish them. `inventoryActivate` now preserves the existing `available` quantity. [Query argument](https://shopify.dev/changelog/add-includeinactive-argument-to-inventorylevels-and-inventorylevel-fields) · [Status field](https://shopify.dev/changelog/add-isactive-field-to-inventorylevel) · [Activation behavior](https://shopify.dev/changelog/inventoryactivate-now-preserves-available-quantity)

### Removed inventory location error

*Source: `developer-api-changelog`.*

Admin GraphQL removes `ITEM_NOT_STOCKED_AT_LOCATION`. Update error handling that depends on receiving that code. [Release note](https://shopify.dev/changelog/removal-of-itemnotstockedatlocation-error)

### Inventory transfer webhook locations

*Source: `developer-api-changelog`.*

Inventory transfer webhook payloads include the origin and destination location IDs, so consumers can identify both locations from the event. [Release note](https://shopify.dev/changelog/inventory-transfer-webhooks-include-origin-and-destination-location-ids-and-mutation-documentation-clarified)

### Inventory transfer IDs on shipment webhooks

*Source: `2026-10-shopify-release-notes-1`.*

Webhook version `2026-10` adds `inventory_transfer_id` to the `inventory_shipments/` topics for `create`, `delete`, `add_items`, `remove_items`, `update_item_quantities`, `mark_in_transit`, `receive_items`, and `update_tracking` to correlate each shipment with its transfer. [Release note](https://shopify.dev/changelog/inventory-shipment-webhooks-include-inventory-transfer-ids)

### Cancel units when receiving an inventory shipment

*Source: `2026-09-shopify-release-notes`.*

In Admin GraphQL `2026-10`, pass `reason: CANCELED` on an `inventoryShipmentReceive` line item or `bulkReceiveAction: CANCELED` to cancel every remaining unit. Use an `@idempotent` key for each receive. Canceled units contribute to `totalReceivedQuantity` and are counted in `InventoryShipment.totalCanceledQuantity` and `InventoryShipmentLineItem.canceledQuantity`.

On webhook version `2026-10` and later, `inventory_shipments/receive_items` fires for canceled-only receives and includes `old_canceled_quantity` and `new_canceled_quantity` in `items_received` entries. [Release note](https://shopify.dev/changelog/adding-a-canceled-receive-action-to-the-inventory-shipments-api)

### Purchase order reads and access scopes

*Source: `2026-09-shopify-release-notes`.*

Admin GraphQL `2026-10` exposes `inventoryPurchaseOrder` and `inventoryPurchaseOrders`, including `origin.supplierName` and the paginated `transfers` connection. Obtain `read_inventory_purchase_orders` or `write_inventory_purchase_orders`, plus `read_inventory_transfers` or its write equivalent when selecting `transfers`. Preview apps that used `read_inventory` need the purchase order scope even on `unstable` and should remove `referenceName` from selections for `2026-10`. [Release note](https://shopify.dev/changelog/purchase-order-read-api)

## Fulfillment holds and destinations

### Fulfillment-hold access through node queries

*Source: `api-contract-2025-current`.*

In `2025-01`, `node` and `nodes` return `null` for a hold when the app lacks read access to its fulfillment order. Use `read_merchant_managed_fulfillment_orders` for merchant-managed locations, `read_assigned_fulfillment_orders` for the app's own locations, `read_third_party_fulfillment_orders` for third-party locations, or `read_marketplace_fulfillment_orders` for orders belonging to the app's marketplace.

### Multiple fulfillment holds

*Source: `api-contract-2025-current`.*

A fulfillment order can have several independently releasable holds in `2025-01`. Migrate `FulfillmentHold.heldBy` selections to `heldByApp { title }` to keep reading the holding app's title.

### Fulfillment-service SKU sharing

*Source: `api-contract-2025-current`.*

`fulfillmentServiceCreate` defaults `permitsSkuSharing` to `true` in `2025-01`, allowing inventory at multiple fulfillment services or merchant-managed locations. Set it to `false` explicitly when SKUs must remain exclusive.

### Unavailable orders on reverse fulfillments

*Source: `api-contract-2025-current`.*

`ReverseFulfillmentOrder.order` can return `null` in `2025-01` for deleted or inaccessible orders, including older orders outside the app's 60-day access window. Earlier versions returned a GraphQL error for an unavailable order.

### Fulfillment destination province codes

*Source: `2026-10-shopify-release-notes-2`.*

Select `FulfillmentOrderDestination.provinceCode` in Admin GraphQL `2027-01` for a code such as `ON`. It returns `null` when the destination lacks a province recognized for its country. [Release note](https://shopify.dev/changelog/fulfillment-order-destination-province-code)

## Delivery profiles, promises, and labels

### Delivery-promise settings

*Source: `api-contract-2025-current`.*

In `2025-01`, query `deliveryPromiseSettings`, update participants with `deliveryPromiseParticipantsUpdate`, and subscribe to `delivery_promise_settings/update` for setting changes.

### Market-driven shipping preview

*Source: `developer-api-changelog`.*

The market-driven shipping preview has its own Admin API. Merchant-owned delivery profile APIs are deprecated for market-driven shipping, so use the new API when integrating with the preview. [Admin API](https://shopify.dev/changelog/market-driven-delivery-profiles-admin-api) · [Delivery profile deprecation](https://shopify.dev/changelog/merchant-owned-delivery-profile-apis-are-deprecated-for-market-driven-shipping)

### App-owned delivery profiles

*Source: `developer-api-changelog`.*

Admin GraphQL supports app-owned delivery profiles that cover all shippable items. [Release note](https://shopify.dev/changelog/admin-graphql-api-now-supports-app-owned-delivery-profiles-that-cover-all-shippable-items)

### Carrier service profile assignment

*Source: `developer-api-changelog`.*

Carrier services are no longer added automatically to the default shipping profile. Update setup flows that rely on automatic assignment. [Release note](https://shopify.dev/changelog/carrier-services-will-no-longer-be-automatically-added-to-the-default-shipping-profile)

### Orders with both shipping and pickup

*Source: `developer-api-changelog`.*

The mixed shipping and pickup feature preview allows one order to contain both methods. Check fulfillment integrations that assume a single method per order. [Release note](https://shopify.dev/changelog/ship-and-pickup-in-one-order-feature-preview)

### Shipping label purchase

*Source: `developer-api-changelog`.*

A mutation in Admin GraphQL supports purchasing shipping labels from fulfillment integrations. [Release note](https://shopify.dev/changelog/label-purchase-mutation)
