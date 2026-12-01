# GraphQL carts and catalog

## Execution, headers, and cookies

### GraphQL header processing (2.4.8-magento-open-source)

GraphQL header processors run once, after the header value passes validation.

### GraphQL session cookies (2.4.8-magento-open-source)

GraphQL responses omit the `private_content_version` cookie when sessions are disabled.

## Catalog queries and storefront configuration

### GraphQL execution and catalog queries (2.4.8-adobe-commerce)

GraphQL extensions can implement custom scalar types, and the default maximum query complexity increases from `300` to `1000`. Product queries support multi-field sorting and matching result sets beyond 10,000 products. `ProductInterface.quantity` returns available stock or `null` according to Admin settings, and `trackViewedProduct` is exposed to guests and signed-in customers.

### Category aggregations in GraphQL (2.4.8-magento-open-source)

When `products` is filtered by `category_uid`, set `includeDirectChildrenOnly` to limit the category aggregation to immediate children. Category aggregations also honor **Catalog > Layered Navigation > Display Category Filter**.

```graphql
{
  products(filter: { category_uid: { eq: "Mg==" } }) {
    aggregations(filter: { category: { includeDirectChildrenOnly: true } }) {
      attribute_code
      options { value }
    }
  }
}
```

### GraphQL storefront configuration (2.4.8-adobe-commerce)

`storeConfig` exposes store-view checkout terms and conditions, tax-display settings, and `grouped_product_image` and `configurable_product_image`. `recaptchaV3Config` exposes the configured `theme`.

### GraphQL customer group, segment, and cart rule identifiers (2026-05-magento-open-source-adobe-commerce-release-notes)

New GraphQL queries expose encoded `uid` values for the applied customer group, customer segments, and cart rules.

## Cart mutations, availability, and pickup

### GraphQL checkout errors and payment methods (2.4.8-adobe-commerce)

`updateCartItems` returns error details in a successful response, so clients must inspect the mutation payload. Stock feedback includes `InsufficientStockError` and `CartItemInterface.not_available_message`. Zero-total carts expose only the Free payment method. `addProductsToCart` matches SKUs case-insensitively.

### GraphQL cart item availability (2.4.8-magento-open-source)

`CartItemInterface.is_available` reflects configurable-product availability and returns false when the requested quantity exceeds salable stock.

### GraphQL in-store pickup address (2.4.8-magento-open-source)

`setShippingAddressesOnCart` accepts a pickup location without `address` or `customer_address_id`.

```graphql
mutation SetPickup($cartId: String!, $pickupCode: String!) {
  setShippingAddressesOnCart(input: {
    cart_id: $cartId
    shipping_addresses: [{ pickup_location_code: $pickupCode }]
  }) { cart { id } }
}
```

### GraphQL cart clearing in Magento Open Source (2026-05-magento-open-source-adobe-commerce-release-notes)

Magento Open Source storefronts can use the `clearCart` mutation to remove all items from a cart.

## Pricing, rules, and coupon protection

### GraphQL cart and order pricing (2.4.8-adobe-commerce)

`CartItemPrices` adds `original_item_price` (before all discounts), `original_row_total` and `row_total_including_catalog_discounts_only`. `CartItemPrices` and the new `OrderItemPrices` on `OrderItemInterface` both expose `original_price` and `original_price_including_tax`. `CartPrices` adds `grand_total_excluding_tax`, and `OrderTotal.subtotal` is deprecated in favor of `subtotal_excl_tax` and `subtotal_incl_tax`.

### GraphQL cart price rule results (2.4.8-magento-open-source)

`cart.rules` returns an empty list when no active rule applies.

### GraphQL reCAPTCHA for coupon application (2026-05-magento-open-source-adobe-commerce-release-notes)

`applyCouponsToCart` enforces reCAPTCHA when enabled for the storefront coupon form.
