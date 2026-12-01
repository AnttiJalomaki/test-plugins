# Catalog, attributes, and search

## Models, attributes, and reference predicates

### Models in Dashboard

*Source batch: `3.22.0`.*

Dashboard calls Pages Models and Page Types Model Types. The GraphQL API retains `Page` and `PageType`.

### Reference attributes

*Source batch: `3.22.0`.*

Use `SINGLE_REFERENCE` for an attribute that holds one referenced object. `AttributeEntityType` now accepts `CATEGORY` and `COLLECTION` as reference targets. For product and model references, configure allowed product types or model types to limit which objects can be selected.

### Model attribute filters

*Source batch: `3.22.0`.*

Use `where` to filter pages by attribute values, including numbers, booleans, dates, and references. Reference filters support `containsAll` and `containsAny` for matching products, variants, categories, or collections. The new model filters are API-only in 3.22.0.

### Product and variant reference filters

*Source batch: `3.22.0`.*

Product filters can match the referenced object's ID, slug, or SKU in `REFERENCE` and `SINGLE_REFERENCE` attributes. Omit the attribute slug when filtering products or variants by reference to match across reference attributes.

### Empty attribute predicates match nothing

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

For pages, products, and product variants, `where.attributes` set to `null` or `[]` matches no objects. A predicate that builds no condition, such as `reference: { pageSlugs: {} }`, also matches nothing, so omit the attribute filter when there is no condition to apply.

### Attribute presentation flags removed

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Remove `filterableInStorefront`, `filterableInDashboard`, `availableInGrid`, and `storefrontSearchPosition` from `Attribute` selections and from `AttributeCreateInput` and `AttributeUpdateInput`, including bulk mutations. Keep presentation settings in the client or in attribute metadata.

Drop the old flags from `AttributeFilterInput` where used and drop `filterableInDashboard` from `AttributeWhereInput`. Remove the `AttributeSortField` values `FILTERABLE_IN_STOREFRONT`, `FILTERABLE_IN_DASHBOARD`, `AVAILABLE_IN_GRID`, and `STOREFRONT_SEARCH_POSITION`.

### Cleanup of detached file attribute values

*Source batch: `2026-09-saleor-saleor-release-notes`.*

From 3.23.30, object update mutations delete detached `FILE` attribute values when a file is replaced or cleared. Clients can drop the separate, permission-restricted `attributeValueDelete` call for that cleanup.

## Product fields, identifiers, and translations

### Product fields and translated slugs

*Source batch: `3.21.0`.*

Use `Product.productVariants` in place of the deprecated `Product.variants`. Prior prices are available on `VariantPricingInfo`, `ProductPricingInfo`, and `CheckoutLine`. Product, category, collection, and page translations now have slugs that can be used to look up those objects.

### Product variant lookup

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Replace the removed `Product.variant` field with the top-level `variant` query.

### Product type variant flag

*Source batch: `3.23.0`.*

`ProductType.hasVariants` is deprecated. Products can have multiple variants regardless of the flag, and assigning variant attributes to a product type is now independent of it.

### Digital product type flag removed

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Remove `isDigital` from `ProductType` selections and `ProductTypeInput`, and remove `DIGITAL` from uses of `ProductTypeEnum` and `ProductTypeSortField`. Use metadata or attributes to classify digital products and `SHIPPING_REQUIRED` for shipping-based sorting.

The ORM removes `ProductType.is_digital` in 3.24, with the column drop scheduled for 3.25.

### Product rating API deprecation

*Source batch: `2026-09-saleor-saleor-release-notes`.*

The product rating API is deprecated in 3.23.34. [Change details](https://github.com/saleor/saleor/pull/19769)

### External references for catalog and discount records

*Source batch: `2026-10-saleor-saleor-release-notes`.*

Use `externalReference` to associate promotions and categories with external IDs from 3.23.38, collections from 3.23.39, and vouchers from 3.23.41. [Promotion](https://github.com/saleor/saleor/pull/19830) · [Category](https://github.com/saleor/saleor/pull/19831) · [Collection](https://github.com/saleor/saleor/pull/19793) · [Voucher](https://github.com/saleor/saleor/pull/19873)

### Translatable category and collection descriptions

*Source batch: `2026-10-saleor-saleor-release-notes`.*

From 3.23.42, categories and collections support translatable full descriptions. [Change details](https://github.com/saleor/saleor/pull/19850)

## Search, filtering, and sorting

### Search syntax and ranking

*Source batch: `3.23.0`.*

Product, order, gift card, checkout, page, and user search support prefix matching, accent-insensitive matching, `AND`, `OR`, unary `-`, and quoted phrases such as `"dark roast" OR espresso`. Exact matches rank ahead of prefixes by default. Override the order with `sortBy` or select `RANK` to sort search results by relevance.

### Page and checkout search

*Source batch: `3.23.0`.*

Page search matches slugs, titles, content, attribute values, and page type information. Checkout search reflects indexed edits after a background task processes changed checkouts each minute, oldest first.

### Product category filters include descendants

*Source batch: `3.22.0`.*

Filtering products by category now also returns products assigned to its subcategories.

### Product variant sorting by ID

*Source batch: `2026-09-saleor-saleor-release-notes`.*

From 3.23.32, use `ProductVariantSortField.ID` to order variant results by ID.

```graphql
query {
  productVariants(first: 10, sortBy: { field: ID, direction: ASC }) {
    edges {
      node { id }
    }
  }
}
```

### Product sort validation

*Source batch: `2026-10-saleor-saleor-release-notes`.*

In 3.23.41, the `products` query rejects a `sortBy` input that omits both `field` and `attributeId`. Supply `field` for field sorting or `attributeId` for attribute sorting. [Change details](https://github.com/saleor/saleor/pull/19799)

### Product filtering by external reference

*Source batch: `2026-10-saleor-saleor-release-notes`.*

From 3.23.41, filter `products` by `externalReference` to match products using identifiers from another system. [Change details](https://github.com/saleor/saleor/pull/19878)

### Product variant filtering by external reference

*Source batch: `2026-11-saleor-saleor-release-notes`.*

From 3.23.46, filter `productVariants` by `externalReference` to find variants using identifiers from another system. [Change details](https://github.com/saleor/saleor/pull/19905)

## Stock, warehouse links, and channel listings

### Direct warehouse-channel stock availability

*Source batch: `3.23.0`.*

Set `useLegacyShippingZoneStockAvailability: false` in `ShopSettingsInput` to resolve stock through direct warehouse-channel links. The setting is exposed on `Shop` and defaults to `true` for existing installations, which continue to filter stock by shipping zone and destination. It affects checkout stock validation and reservations, order and fulfillment allocation, product availability filters, and warehouse selection in checkout and fulfillment webhook payloads. The `address` argument on `ProductVariant.stocks`, `ProductVariant.quantityAvailable`, and `Product.isAvailable` is deprecated and ignored in direct-link mode.

### Stock deallocation

*Source batch: `3.21.0`.*

Deallocation handles multiple lines in an order that share a variant and reduces existing allocations even when inventory tracking has since been disabled.

### Variant stock filters

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Use `stockAvailability` and `stocks` in the `productVariants` query's `where` input to filter by stock status and quantity for a channel.

### Duplicate channel listings in bulk variant updates

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

In `productVariantBulkUpdate`, use `channelListings.update` for a channel the variant already belongs to. Sending that channel in `channelListings.create` returns `DUPLICATED_INPUT_ITEM` and follows the selected `errorPolicy`.

### Stock quantities shared by multiple warehouses

*Source batch: `2026-10-saleor-saleor-release-notes`.*

From 3.23.39, availability calculations count stock from each warehouse even when multiple warehouses hold the same quantity. This prevents false out-of-stock errors in that case. [Change details](https://github.com/saleor/saleor/pull/19877)

### Variant availability by channel

*Source batch: `2026-10-saleor-saleor-release-notes`.*

From 3.23.42, toggle a product variant's availability separately for each channel. [Change details](https://github.com/saleor/saleor/pull/19795)

## Images, thumbnails, and rich text

### External product image availability

*Source batch: `3.23.0`.*

`productMediaCreate` and `productBulkCreate` fetch images from external URLs in the background. The image URL returns HTTP 503 while the download is pending.

### Image decoding pixel limit

*Source batch: `2026-09-saleor-saleor-release-notes`.*

3.23.30 and 3.22.69 cap the number of pixels Saleor decodes per image. Keep image dimensions within the limit when preparing media.

### Product deleted during media creation

*Source batch: `2026-09-saleor-saleor-release-notes`.*

Handle `NOT_FOUND` from `productMediaCreate` if the product is deleted while the mutation is running. This error is returned from 3.23.31.

### Translatable product media alt text

*Source batch: `2026-09-saleor-saleor-release-notes`.*

3.23.35 adds translation support for product media alt text. [Change details](https://github.com/saleor/saleor/pull/19727)

### Thumbnail size rounding

*Source batch: `2026-10-saleor-saleor-release-notes`.*

From 3.23.42, use the `sizeRounding` argument on thumbnail fields to control rounding of the requested size. [Change details](https://github.com/saleor/saleor/pull/19914)

### EditorJS payloads and rendered links

*Source batch: `3.23.0`.*

EditorJS rejects unknown or extra fields. `EDITOR_JS_LINK_REL` now defaults to `noopener noreferrer` for rendered links, and `UNSAFE_EDITOR_JS_ALLOWED_URL_SCHEMES` has been removed.

### EditorJS links can open in a new tab

*Source batch: `2026-11-saleor-saleor-release-notes`.*

In 3.23.50, the default EditorJS link configuration allows `target="_blank"`. [Change details](https://github.com/saleor/saleor/pull/20029)
