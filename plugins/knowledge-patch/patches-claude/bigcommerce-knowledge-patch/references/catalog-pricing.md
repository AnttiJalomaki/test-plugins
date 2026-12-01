# Catalog Pricing

## Catalog images and deletion cleanup

### Catalog product and variant image formats (batch `2026-11-bigcommerce-release-notes`)

Starting November 9, the API and control panel are rolling out rejection of WBMP and XBM uploads for products and variants. Use BMP, GIF, JPEG, PNG, or WebP for these images. [Create a product image](https://docs.bigcommerce.com/developer/api-reference/rest/admin/catalog/products/images/create-product-image)

### Channel and category deletion cleanup (batch `developer-release-notes`)

As the cleanup rolls out, terminating a channel deletes any category tree assigned exclusively to it, including the tree’s categories, URLs, and images. Deleting categories individually or in bulk also deletes their customer group restrictions and translation or override values.

## Inventory, backorders, and bulk operations

### Backorder settings and API fields (batch `developer-release-notes`)

Backorder messaging is generally available across product pages, the cart, checkout, and order confirmation. [Backorders guide](https://developer.bigcommerce.com/developer/docs/admin/catalog-and-inventory/backorders)

- `GET` and `PUT /v3/settings/inventory` expose `show_quantity_on_backorder`, `show_backorder_message`, `show_backorder_availability_prompt`, `backorder_availability_prompt`, `show_default_shipping_expectation_prompt`, `default_shipping_expectation_prompt`, and `show_quantity_on_hand`.
- V3 Inventory item and location data expose `backorder_limit`, `backorder_message`, and `qty_backordered`. Inventory settings updates accept `backorder_limit`.
- V2 Orders line items expose `quantity_backordered`.
- Storefront Cart and Checkout REST responses expose `stockPosition` on physical and digital line items, with `quantityOnHand`, `quantityBackordered`, `quantityOutOfStock`, and `backorderMessage`.
- Storefront GraphQL exposes backorder display settings and backorder data on product and variant inventory, cart line items, and orders.

### Filtered bulk inventory edits and exports (batch `2026-11-bigcommerce-release-notes`)

As the Unified Product List change rolls out, **Select all** with search or filters active limits **Edit inventory** and **Inventory** export to matching products. The editor saves one page at a time, and the export includes matching products’ variants. [Multi-location inventory import and export](https://support.bigcommerce.com/s/article/Importing-and-Exporting-Multi-Location-Inventory)

### Inventory on order cancellation (batch `2026-11-bigcommerce-release-notes`)

As the cancellation change rolls out, cancelling a mixed order preserves the `inventory_level` of products or variants configured without inventory tracking.

## Order price snapshots and price list deletion

### Original unit price on V2 order products (batch `2026-11-bigcommerce-release-notes`)

Read the read-only `original_price` decimal string from the V2 order product list or detail, or from order consignment line items via `include=consignments.line_items`. It snapshots the cart line’s `original_price` at checkout, including for pick list items, or the catalog or price-list unit price when a product is added in an order edit. The snapshot survives later edits and is null for older orders, custom products, gift certificates, and orders created by `POST /v2/orders`. [Get order products](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/orders/order-products/get-order-products)

### Price list deletion and assignments (batch `2026-11-bigcommerce-release-notes`)

A successful price list deletion has already removed its assignments and published the delete notification by the time the request returns.

## B2B quotes, prices, and drafts

### Catalog pricing in B2B GraphQL quote creation (batch `2026-11-bigcommerce-release-notes`)

To have `quoteCreate` calculate and save prices, omit `subtotal`, `discount`, and `grandTotal` on `quoteData`, and `basePrice`, `discount`, and `offeredPrice` on every `productList` item. This mode requires a nonempty list of valid catalog products or variants and returns the saved prices for the shopper’s customer group, channel, and currency, including bulk pricing and tax. Supplied prices are subject to store-configured validation. [Quote creation arguments](https://docs.bigcommerce.com/developer/api-reference/graphql/b2b/b2b-graphql/mutations/quote-create#arguments.body.quoteData)

### B2B GraphQL quote line notes (batch `2026-11-bigcommerce-release-notes`)

`quoteCreate` accepts an optional `notes` string on each `productList` item (`ProductInputType`). The saved note is returned with the quote product and defaults to an empty string. [Quote creation mutation](https://docs.bigcommerce.com/developer/api-reference/graphql/b2b/b2b-graphql/mutations/quote-create)

### B2B quote drafts on company changes (batch `2026-11-bigcommerce-release-notes`)

For super admins and parent-company buyers, switching companies or starting or ending a masquerade clears the draft quote, including the buyer and company details. The cart-refresh confirmation appears when the draft quote contains items and covers both the cart and the quote.

## Combo promotions and validation

### Promotions API validation (batch `2026-11-bigcommerce-release-notes`)

Create and update return HTTP 422 for `start_date` at or after `2038-01-19T03:14:07+00:00`. Later `end_date` values are saved at that cutoff. A rule `condition` with a `customer` key also returns 422 with `Not a supported condition: customer`. Supported rule conditions are `cart`, `and`, `or`, and `not`. [Create a promotion](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/promotions/promotions-single/create-promotion)

### Excluding sale items from combo promotions (batch `2026-11-bigcommerce-release-notes`)

Set `exclude_items_on_sale` to `true` on the Promotions API `combo` condition, or clear **Including products already on sale** in the control panel. The default is `false`, a branch with too few eligible items prevents the deal from applying, and featured promotions require sale items to be included. [Create a promotion](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/promotions/promotions-single/create-promotion)

### Variant targeting in combo promotions (batch `2026-11-bigcommerce-release-notes`)

As variant targeting rolls out, a branch of a `combo` condition can target a `variants` array of variant IDs as its single target, alongside the existing choice of `products`, `categories`, or `brands`. The promotion response includes the selected variants, and the control panel exposes **Individual variants** for each combo item. [Create a promotion](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/promotions/promotions-single/create-promotion)
