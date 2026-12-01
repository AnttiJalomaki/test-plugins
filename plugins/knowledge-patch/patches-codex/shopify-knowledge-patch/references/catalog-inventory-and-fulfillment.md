# Catalog, Inventory, and Fulfillment

## Product queries, identifiers, and publication

### Product metadata query migration

*Attribution: `api-contract-2025-current`.*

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

*Attribution: `api-contract-2025-current`.*

Move `collectionSavedSearches`, `draftOrderSavedSearches`, `marketingEvents`, `orderSavedSearches`, `productByHandle`, and `productSavedSearches` from `Shop` to the query root in `2025-01`. Use the root `files` query for `Shop.uploadedImagesByIds` and `locationsCount` to replace `ShopFeatures.multiLocation`.

### Product handle collisions

*Attribution: `api-contract-2025-current`.*

In `2025-01`, product creation and updates validate explicit `ProductInput.handle` values for uniqueness. Omit the field to keep the default handle behavior.

### Single-product variant query limit

*Attribution: `api-contract-2025-current`.*

`2025-01` allows up to 2,000 variants via a single product's `ProductVariantConnection`. Use regular pagination for requests containing multiple queries or other variant access paths.

### REST product-image GraphQL IDs

*Attribution: `api-contract-2025-current`.*

REST product images in `2025-01` return a `MediaImage` GID in `admin_graphql_api_id` using the media ID. Update clients that expect a `ProductImage` GID or build one from the legacy numeric image ID.

### Multiple barcodes per variant

*Attribution: `2026-09-shopify-release-notes`.*

Read the `ProductVariant.barcodes` connection and pass `barcodes` to `productSet`, `productVariantsBulkCreate`, or `productVariantsBulkUpdate` to replace the entire list. Each variant accepts up to 20 barcodes of up to 255 characters, with format validation for `UPC`, `EAN`, `ISBN`, `GTIN`, and `ASIN` and verbatim storage for untyped values.

The deprecated `barcode` field reads or replaces the first entry. A blank legacy write removes that entry and promotes the next one. Supply only one of `barcode` and `barcodes` per variant input. The `barcode` filter on `products` and `productVariants` matches any entry. [Release note](https://shopify.dev/changelog/product-variant-barcode-is-being-replaced-by-barcodes)

### Independent variant publishing

*Attribution: `developer-api-changelog`.*

Admin GraphQL supports publishing and unpublishing a product variant independently of its product. Model publication state at the variant level where catalog integrations need that distinction. [Release note](https://shopify.dev/changelog/publish-and-unpublish-product-variants-independently-from-product)

### Contextual variant price audit trail

*Attribution: `2026-09-shopify-release-notes`.*

With `read_products` on Admin GraphQL `2026-10`, read `ProductVariantContextualPricing.auditTrail.priceAdjustments` in calculation order. Each adjustment has a `type` (`ADDITION`, `MULTIPLICATION`, or `REPLACEMENT`), a `value`, the resulting `price`, and a localized `label` for display. An empty list can indicate the complete audit trail is unavailable. [Release note](https://shopify.dev/changelog/pricing-audit-trail-for-contextual-product-variant-prices)

## Inventory quantities and measurements

### Inventory committed to drafts and transfers

*Attribution: `developer-api-changelog`.*

Inventory held for draft orders and for inventory transfers or shipments is moving from `reserved` to `committed`. Update stock reconciliation that expects those quantities in `reserved`. [Release note](https://shopify.dev/changelog/draft-order-and-transfer-shipment-inventory-is-moving-from-reserved-to-committed)

### Inactive inventory levels

*Attribution: `developer-api-changelog`.*

Pass `includeInactive: true` to `inventoryLevels` or `inventoryLevel` when you need inactive levels, and select `InventoryLevel.isActive` to distinguish them. `inventoryActivate` now preserves the existing `available` quantity. [Query argument](https://shopify.dev/changelog/add-includeinactive-argument-to-inventorylevels-and-inventorylevel-fields) · [Status field](https://shopify.dev/changelog/add-isactive-field-to-inventorylevel) · [Activation behavior](https://shopify.dev/changelog/inventoryactivate-now-preserves-available-quantity)

### Removed inventory location error

*Attribution: `developer-api-changelog`.*

Admin GraphQL removes `ITEM_NOT_STOCKED_AT_LOCATION`. Update error handling that depends on receiving that code. [Release note](https://shopify.dev/changelog/removal-of-itemnotstockedatlocation-error)

### Packed dimensions on inventory items

*Attribution: `2026-09-shopify-release-notes`.*

In Admin GraphQL `2027-01`, read `InventoryItemMeasurement.packedDimensions` and write it through `InventoryItemMeasurementInput.packedDimensions` to set the packed length, width, height, and unit. When every item in an eligible multi-item order has dimensions, package selection uses the smallest saved package that fits for checkout rates and label purchases. [Release note](https://shopify.dev/changelog/manage-packed-product-dimensions-with-the-graphql-admin-api)

## Purchase orders, transfers, and receiving shipments

### Purchase order reads and access scopes

*Attribution: `2026-09-shopify-release-notes`.*

Admin GraphQL `2026-10` exposes `inventoryPurchaseOrder` and `inventoryPurchaseOrders`, including `origin.supplierName` and the paginated `transfers` connection. Obtain `read_inventory_purchase_orders` or `write_inventory_purchase_orders`, plus `read_inventory_transfers` or its write equivalent when selecting `transfers`. Preview apps that used `read_inventory` need the purchase order scope even on `unstable` and should remove `referenceName` from selections for `2026-10`. [Release note](https://shopify.dev/changelog/purchase-order-read-api)

### Cancel units when receiving an inventory shipment

*Attribution: `2026-09-shopify-release-notes`.*

In Admin GraphQL `2026-10`, pass `reason: CANCELED` on an `inventoryShipmentReceive` line item or `bulkReceiveAction: CANCELED` to cancel every remaining unit. Use an `@idempotent` key for each receive. Canceled units contribute to `totalReceivedQuantity` and are counted in `InventoryShipment.totalCanceledQuantity` and `InventoryShipmentLineItem.canceledQuantity`.

On webhook version `2026-10` and later, `inventory_shipments/receive_items` fires for canceled-only receives and includes `old_canceled_quantity` and `new_canceled_quantity` in `items_received` entries. [Release note](https://shopify.dev/changelog/adding-a-canceled-receive-action-to-the-inventory-shipments-api)

### Inventory transfer custom data

*Attribution: `developer-api-changelog`.*

Admin GraphQL supports metafield definitions and values on inventory transfers. [Release note](https://shopify.dev/changelog/define-and-set-metafields-on-inventory-transfers-in-the-admin-graphql-api)

### Inventory transfer webhook locations

*Attribution: `developer-api-changelog`.*

Inventory transfer webhook payloads include the origin and destination location IDs, so consumers can identify both locations from the event. [Release note](https://shopify.dev/changelog/inventory-transfer-webhooks-include-origin-and-destination-location-ids-and-mutation-documentation-clarified)

### Inventory transfer IDs on shipment webhooks

*Attribution: `2026-10-shopify-release-notes-1`.*

Webhook version `2026-10` adds `inventory_transfer_id` to the `inventory_shipments/` topics for `create`, `delete`, `add_items`, `remove_items`, `update_item_quantities`, `mark_in_transit`, `receive_items`, and `update_tracking` to correlate each shipment with its transfer. [Release note](https://shopify.dev/changelog/inventory-shipment-webhooks-include-inventory-transfer-ids)

## Fulfillment access, holds, and destinations

### Fulfillment-hold access through node queries

*Attribution: `api-contract-2025-current`.*

In `2025-01`, `node` and `nodes` return `null` for a hold when the app lacks read access to its fulfillment order. Use `read_merchant_managed_fulfillment_orders` for merchant-managed locations, `read_assigned_fulfillment_orders` for the app's own locations, `read_third_party_fulfillment_orders` for third-party locations, or `read_marketplace_fulfillment_orders` for orders belonging to the app's marketplace.

### Multiple fulfillment holds

*Attribution: `api-contract-2025-current`.*

A fulfillment order can have several independently releasable holds in `2025-01`. Migrate `FulfillmentHold.heldBy` selections to `heldByApp { title }` to keep reading the holding app's title.

### Fulfillment-service SKU sharing

*Attribution: `api-contract-2025-current`.*

`fulfillmentServiceCreate` defaults `permitsSkuSharing` to `true` in `2025-01`, allowing inventory at multiple fulfillment services or merchant-managed locations. Set it to `false` explicitly when SKUs must remain exclusive.

### Unavailable orders on reverse fulfillments

*Attribution: `api-contract-2025-current`.*

`ReverseFulfillmentOrder.order` can return `null` in `2025-01` for deleted or inaccessible orders, including older orders outside the app's 60-day access window. Earlier versions returned a GraphQL error for an unavailable order.

### Fulfillment destination province codes

*Attribution: `2026-10-shopify-release-notes-2`.*

Select `FulfillmentOrderDestination.provinceCode` in Admin GraphQL `2027-01` for a code such as `ON`. It returns `null` when the destination lacks a province recognized for its country. [Release note](https://shopify.dev/changelog/fulfillment-order-destination-province-code)

### Orders with no fulfillment required

*Attribution: `developer-api-changelog`.*

Handle `FULFILLMENT_NOT_REQUIRED` in clients that consume `OrderDisplayFulfillmentStatus`. It is returned for orders with no items to fulfill. [Release note](https://shopify.dev/changelog/orderdisplayfulfillmentstatus-now-returns-fulfillmentnotrequired)

### Shipping label purchase

*Attribution: `developer-api-changelog`.*

A mutation in Admin GraphQL supports purchasing shipping labels from fulfillment integrations. [Release note](https://shopify.dev/changelog/label-purchase-mutation)

### Orders with both shipping and pickup

*Attribution: `developer-api-changelog`.*

The mixed shipping and pickup feature preview allows one order to contain both methods. Check fulfillment integrations that assume a single method per order. [Release note](https://shopify.dev/changelog/ship-and-pickup-in-one-order-feature-preview)

## Catalog MCP search and product presentation

### Global Catalog REST shutdown

*Attribution: `2026-10-shopify-release-notes-1`.*

Global Catalog REST stops serving traffic on November 2, 2026. Migrate calls to Global Catalog MCP over UCP. [Release note](https://shopify.dev/changelog/global-catalog-rest-api-stops-serving-traffic-on-november-2-2026)

### Catalog media filtering and asset responses

*Attribution: `2026-09-shopify-release-notes`.*

Set `catalog.filters.media` on `search_catalog` to an array such as `["video", "model_3d"]` to require both types. Valid types are `image`, `video`, and `model_3d`. Unknown types are ignored and reported as `not_found` in `result.messages[]`.

Declare the draft `dev.shopify.catalog.global` extension in the agent profile to receive video and 3D assets with per-format `sources` in `search_catalog`, `get_product`, and `lookup_catalog`. The stable extension honors the filter and returns image assets only. [Release note](https://shopify.dev/changelog/filter-catalog-search-results-by-media-type)

### Catalog compare-at prices

*Attribution: `2026-10-shopify-release-notes-1`.*

UCP Catalog responses can include a variant's `list_price` as `{ amount, currency }`, with the amount in minor units, plus the product's `list_price_range` with the lowest and highest variant list prices. Show the compare-at price when present. It is returned only when the merchant shares it through Catalog Mapping, it exceeds the contextual `price`, and the merchant shows it in the buyer's region. [Release note](https://shopify.dev/changelog/catalog-api-now-returns-compare-at-prices-as-list_price)

### Merchant-funded Catalog placements

*Attribution: `2026-10-shopify-release-notes-2`.*

In the Promoted Placements beta, pass the enrolled `catalog.catalog_id` to `search_catalog` and use `placement.commission.percentage.value` for the combined commission rate, which can vary by product. Use the returned variant URL as provided because products with merchant-funded commission route to Shop, and limit commission attribution to `search_catalog` results. [Release note](https://shopify.dev/changelog/promoted-placements-beta-now-includes-shop-campaigns)

### External products in Global Catalog

*Attribution: `2026-10-shopify-release-notes-2`.*

In the beta, set `sources: ["shopify", "external"]` on `search_catalog` to mix products, or `["external"]` for external products alone. Omitting `sources` returns only platform merchant products. External results are available to US shoppers, return `eligible.native_checkout: false`, and can be retrieved by ID with `get_product`. Send shoppers to the external product URL to purchase. [Release note](https://shopify.dev/changelog/search-brands-that-don-t-sell-on-shopify-in-the-catalog-api-beta)

### Catalog option image swatches

*Attribution: `2026-11-shopify-release-notes`.*

In Catalog MCP `get_product`, read the optional `product.options[].values[].swatch.image_url` and fall back to the option `label` when the swatch is missing or fails to load. Use `available` and `exists` to determine the option state. [Release note](https://shopify.dev/changelog/show-image-swatches-for-product-options-in-the-catalog-api)
