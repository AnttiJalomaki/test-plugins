# Catalog APIs and GraphQL Runtime

## Catalog configuration and attribute data

### Product URL configuration

*Source: `2.4.8-adobe-commerce`.*

Under **Stores > Configuration > Catalog > Catalog > Search Engine Optimization**, **Apply transliteration for product URL** controls transliteration. **Product URL Rewrite Scope** lets merchants choose **Store view** or **Website** when product edits generate rewrites.

### Catalog layouts and attribute data

*Source: `2.4.8-adobe-commerce`.*

Product layouts can be customized by attribute set. `eav_attribute_option_value` now enforces a unique `(option_id, store_id)` pair. Enabling Single-Store Mode synchronizes the default store view's product, category and design values with website scope.

## Product and customer CSV data

### CSV value handling

*Source: `2.4.8-adobe-commerce`.*

Product CSV export preserves the time component of datetime attributes, and import can update it. With **Fields Enclosure** enabled, values in `additional_attributes` are double-quoted. Product import enforces attribute uniqueness, and stock-source CSV imports reject nonnumeric quantities that previously became zero.

### Global customer account CSV imports

*Source: `2.4.8-magento-open-source`.*

With **Share Customer Accounts** set to **Global**, importing a customer updates the existing account for that email address. CSV exports render customer `created_at` values in the store timezone.

## REST and SOAP contracts

### REST request scope and validation

*Source: `2.4.8-adobe-commerce`.*

`Magento_Sales` endpoints honor the website access assigned to the REST admin token's user. `/V1/customers/password` enforces the Admin reset constraints, and order comments can set a status belonging to the order's current state. The tier-price API rejects duplicate website and customer-group price entries that Admin would reject.

### REST product lookups with slash-containing SKUs

*Source: `2.4.8-magento-open-source`.*

OAuth 1.0 REST product GET requests can look up SKUs containing a forward slash.

### Category writes through web APIs

*Source: `2.4.8-magento-open-source`.*

REST and SOAP can set a category's `default_sort_by`. Category URL keys created via REST can preserve special characters.

### REST product gallery inheritance

*Source: `2026-05-magento-open-source-adobe-commerce-release-notes`.*

In a store-view product update, omitting `media_gallery_entries` or passing `{"media_gallery_entries": null}` in the product data preserves the gallery's current inheritance. Set an individual field such as `label`, `position`, `disabled`, `video_title`, or `video_description` to `null` within its gallery entry to restore that field's inheritance from global scope.

## GraphQL catalog queries and storefront configuration

### GraphQL execution and catalog queries

*Source: `2.4.8-adobe-commerce`.*

GraphQL extensions can implement custom scalar types, and the default maximum query complexity increases from `300` to `1000`. Product queries support multi-field sorting and matching result sets beyond 10,000 products. `ProductInterface.quantity` returns available stock or `null` according to Admin settings, and `trackViewedProduct` is exposed to guests and signed-in customers.

### Category aggregations in GraphQL

*Source: `2.4.8-magento-open-source`.*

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

### GraphQL storefront configuration

*Source: `2.4.8-adobe-commerce`.*

`storeConfig` exposes store-view checkout terms and conditions, tax-display settings, and `grouped_product_image` and `configurable_product_image`. `recaptchaV3Config` exposes the configured `theme`.

## GraphQL request processing and identifiers

### GraphQL header processing

*Source: `2.4.8-magento-open-source`.*

GraphQL header processors run once, after the header value passes validation.

### GraphQL session cookies

*Source: `2.4.8-magento-open-source`.*

GraphQL responses omit the `private_content_version` cookie when sessions are disabled.

### GraphQL customer group, segment, and cart rule identifiers

*Source: `2026-05-magento-open-source-adobe-commerce-release-notes`.*

New GraphQL queries expose encoded `uid` values for the applied customer group, customer segments, and cart rules.

## Commerce B2B catalog and company APIs

### Commerce B2B catalog and purchase-order behavior

*Source: `2.4.8-adobe-commerce`.*

Sitemap generation respects public shared-catalog and category permissions. Shared-catalog assignments made via REST appear after partial indexing, and `sales_clean_quotes` preserves quotes used in purchase orders. GraphQL company creation accepts `custom_attributes` for the company administrator.

### B2B GraphQL customer IDs

*Source: `2026-05-magento-open-source-adobe-commerce-release-notes`.*

The restored `customer_id` field returns the customer ID in company management queries and mutations.
