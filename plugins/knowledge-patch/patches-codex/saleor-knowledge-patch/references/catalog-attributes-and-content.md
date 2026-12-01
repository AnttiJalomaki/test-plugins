# Catalog, Attributes, and Content

## Product and model schema

### Product fields and translated slugs (3.21.0)

Use `Product.productVariants` in place of the deprecated `Product.variants`. Prior prices are available on `VariantPricingInfo`, `ProductPricingInfo`, and `CheckoutLine`. Product, category, collection, and page translations now have slugs that can be used to look up those objects.

### Models in Dashboard (3.22.0)

Dashboard calls Pages Models and Page Types Model Types. The GraphQL API retains `Page` and `PageType`.

### Product type variant flag (3.23.0)

`ProductType.hasVariants` is deprecated. Products can have multiple variants regardless of the flag, and assigning variant attributes to a product type is now independent of it.

### Product variant lookup

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Replace the removed `Product.variant` field with the top-level `variant` query.

### Product rating API deprecation

The product rating API is deprecated in 3.23.34. [Change details](https://github.com/saleor/saleor/pull/19769)

## Reference attributes and model selection

### Reference attributes (3.22.0)

Use `SINGLE_REFERENCE` for an attribute that holds one referenced object. `AttributeEntityType` now accepts `CATEGORY` and `COLLECTION` as reference targets. For product and model references, configure allowed product types or model types to limit which objects can be selected.

### Model attribute filters (3.22.0)

Use `where` to filter pages by attribute values, including numbers, booleans, dates, and references. Reference filters support `containsAll` and `containsAny` for matching products, variants, categories, or collections. The new model filters are API-only in 3.22.0.

### Product and variant reference filters (3.22.0)

Product filters can match the referenced object's ID, slug, or SKU in `REFERENCE` and `SINGLE_REFERENCE` attributes. Omit the attribute slug when filtering products or variants by reference to match across reference attributes.

## Attribute permissions, presentation, and cleanup

### Attribute mutation permissions follow attribute type

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Grant `MANAGE_PRODUCT_TYPES_AND_ATTRIBUTES` for `PRODUCT_TYPE`, `MANAGE_PAGE_TYPES_AND_ATTRIBUTES` for `PAGE_TYPE`, and `MANAGE_CUSTOMER_TYPES_AND_ATTRIBUTES` for `CUSTOMER_TYPE` to staff and apps that operate on those attributes.

- `attributeValueCreate`, `attributeValueUpdate`, `attributeValueDelete`, and `attributeReorderValues` require the matching permission. For `attributeValueCreate`, this replaces its previous `MANAGE_PRODUCTS` requirement.
- `attributeBulkDelete` and `attributeValueBulkDelete` require every matching permission when the call spans multiple attribute types.
- `attributeBulkCreate` and `attributeBulkUpdate` reject attribute types that lack a permission mapping.

### Attribute presentation flags removed

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Remove `filterableInStorefront`, `filterableInDashboard`, `availableInGrid`, and `storefrontSearchPosition` from `Attribute` selections and from `AttributeCreateInput` and `AttributeUpdateInput`, including bulk mutations. Keep presentation settings in the client or in attribute metadata.

Drop the old flags from `AttributeFilterInput` where used and drop `filterableInDashboard` from `AttributeWhereInput`. Remove the `AttributeSortField` values `FILTERABLE_IN_STOREFRONT`, `FILTERABLE_IN_DASHBOARD`, `AVAILABLE_IN_GRID`, and `STOREFRONT_SEARCH_POSITION`.

### Empty attribute predicates match nothing

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

For pages, products, and product variants, `where.attributes` set to `null` or `[]` matches no objects. A predicate that builds no condition, such as `reference: { pageSlugs: {} }`, also matches nothing, so omit the attribute filter when there is no condition to apply.

### Cleanup of detached file attribute values

From 3.23.30, object update mutations delete detached `FILE` attribute values when a file is replaced or cleared. Clients can drop the separate, permission-restricted `attributeValueDelete` call for that cleanup.

## Product and variant filtering and sorting

### Product category filters include descendants (3.22.0)

Filtering products by category now also returns products assigned to its subcategories.

### Variant stock filters

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Use `stockAvailability` and `stocks` in the `productVariants` query's `where` input to filter by stock status and quantity for a channel.

### Product variant sorting by ID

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

In 3.23.41, the `products` query rejects a `sortBy` input that omits both `field` and `attributeId`. Supply `field` for field sorting or `attributeId` for attribute sorting. [Change details](https://github.com/saleor/saleor/pull/19799)

### Product filtering by external reference

From 3.23.41, filter `products` by `externalReference` to match products using identifiers from another system. [Change details](https://github.com/saleor/saleor/pull/19878)

### Product variant filtering by external reference

From 3.23.46, filter `productVariants` by `externalReference` to find variants using identifiers from another system. [Change details](https://github.com/saleor/saleor/pull/19905)

## Variant channel updates

### Duplicate channel listings in bulk variant updates

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

In `productVariantBulkUpdate`, use `channelListings.update` for a channel the variant already belongs to. Sending that channel in `channelListings.create` returns `DUPLICATED_INPUT_ITEM` and follows the selected `errorPolicy`.

### Variant availability by channel

From 3.23.42, toggle a product variant's availability separately for each channel. [Change details](https://github.com/saleor/saleor/pull/19795)

## External identifiers for catalog and discount records

### External references for catalog and discount records

Use `externalReference` to associate promotions and categories with external IDs from 3.23.38, collections from 3.23.39, and vouchers from 3.23.41. [Promotion](https://github.com/saleor/saleor/pull/19830) · [Category](https://github.com/saleor/saleor/pull/19831) · [Collection](https://github.com/saleor/saleor/pull/19793) · [Voucher](https://github.com/saleor/saleor/pull/19873)

## Media, translations, and thumbnails

### External product image availability (3.23.0)

`productMediaCreate` and `productBulkCreate` fetch images from external URLs in the background. The image URL returns HTTP 503 while the download is pending.

### Image decoding pixel limit

3.23.30 and 3.22.69 cap the number of pixels Saleor decodes per image. Keep image dimensions within the limit when preparing media.

### Product deleted during media creation

Handle `NOT_FOUND` from `productMediaCreate` if the product is deleted while the mutation is running. This error is returned from 3.23.31.

### Translatable product media alt text

3.23.35 adds translation support for product media alt text. [Change details](https://github.com/saleor/saleor/pull/19727)

### Translatable category and collection descriptions

From 3.23.42, categories and collections support translatable full descriptions. [Change details](https://github.com/saleor/saleor/pull/19850)

### Thumbnail size rounding

From 3.23.42, use the `sizeRounding` argument on thumbnail fields to control rounding of the requested size. [Change details](https://github.com/saleor/saleor/pull/19914)

## EditorJS content and links

### EditorJS payloads and rendered links (3.23.0)

EditorJS rejects unknown or extra fields. `EDITOR_JS_LINK_REL` now defaults to `noopener noreferrer` for rendered links, and `UNSAFE_EDITOR_JS_ALLOWED_URL_SCHEMES` has been removed.

### EditorJS links can open in a new tab

In 3.23.50, the default EditorJS link configuration allows `target="_blank"`. [Change details](https://github.com/saleor/saleor/pull/20029)

## Digital product migration and cleanup

### Legacy digital-content API removal (3.23.0)

Migrate legacy digital-content integrations to the supported digital products workflow. [Digital products recipe](https://docs.saleor.io/recipes/digital-products)

### Digital product type flag removed

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Remove `isDigital` from `ProductType` selections and `ProductTypeInput`, and remove `DIGITAL` from uses of `ProductTypeEnum` and `ProductTypeSortField`. Use metadata or attributes to classify digital products and `SHIPPING_REQUIRED` for shipping-based sorting.

The ORM removes `ProductType.is_digital` in 3.24, with the column drop scheduled for 3.25.

### Digital-content event and notification cleanup

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Remove references to `OrderEventsEmailsEnum.DIGITAL_LINKS` and `CustomerEventsEnum.DIGITAL_LINK_DOWNLOADED`. In fulfillment confirmation notifications, use `physical_lines` for all fulfillment lines because `digital_lines` is removed.

### Legacy digital-content data cleanup

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

The upgrade drops the `product_digitalcontent` and `product_digitalcontenturl` tables and the `automatic_fulfillment_digital_products`, `default_digital_max_downloads`, and `default_digital_url_valid_days` columns from `site_sitesettings`. Legacy uploads remain in media storage under `digital_contents/` and can be removed manually.

Source batches: `3.21.0`, `3.22.0`, `3.23.0`, `upcoming-3.24`, `2026-09-saleor-saleor-release-notes`, `2026-10-saleor-saleor-release-notes`, `2026-11-saleor-saleor-release-notes`.
