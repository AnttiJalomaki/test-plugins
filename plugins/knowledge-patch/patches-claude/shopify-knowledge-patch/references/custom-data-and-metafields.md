# Custom Data and Metafields

## Access and schema migrations

### App-owned custom-data access

*Source: `api-contract-2025-current`.*

In `2025-01`, migrate `PrivateMetafield` usage to app-data metafields or use an app-reserved namespace for data attached to individual resources. Remove `PRIVATE`, `PUBLIC_READ`, `PUBLIC_READ_WRITE`, and `LEGACY_LIQUID_ONLY` from app-reserved metafield and metaobject permission inputs, and omit `admin` on `MetafieldAccessInput` and `MetafieldAccessUpdateInput` when you have no override.

### Storefront access for metafield definitions

*Source: `api-contract-2025-current`.*

In `2025-01`, read storefront visibility from `MetafieldDefinition.access` and set it with `metafieldDefinitionUpdate`. The `metafieldStorefrontVisibility` and `metafieldStorefrontVisibilities` queries, the corresponding create and delete mutations, and `visibleToStorefrontApi` on definition outputs and inputs were removed.

### Metafield deletion by owner, namespace, and key

*Source: `api-contract-2025-current`.*

`2025-01` removes `metafieldDelete`. Pass the resource's GID as `ownerId` together with the metafield's `namespace` and `key` to `metafieldsDelete`.

```graphql
mutation DeleteMetafield($ownerId: ID!) {
  metafieldsDelete(metafields: [{ownerId: $ownerId, namespace: "custom", key: "external_ref"}]) {
    userErrors { field message }
  }
}
```

### Invalid Admin metafield queries

*Source: `developer-api-changelog`.*

Invalid metafield queries now return Admin GraphQL errors. Handle these errors separately from a successful query with no matching data. [Release note](https://shopify.dev/changelog/invalid-metafield-queries-now-return-errors-in-the-graphql-admin-api)

### Owner-based rate limit cost for metafield writes

*Source: `2026-09-shopify-release-notes`.*

`metafieldsSet` costs 10 points plus the sum of each owner type’s weight multiplied by its distinct owner count in the request. Multiple writes to the same owner add its weight once per request. [Release note](https://shopify.dev/changelog/dynamic-complexity-cost-for-metafieldsset-mutation)

## Definition capabilities and constraints

### Metafield definition capabilities

*Source: `api-contract-2025-current`.*

Move `useAsCollectionCondition` to `capabilities.smartCollectionCondition` in `2025-01`. The `standardMetafieldDefinitionEnable` and `standardMetafieldDefinitionsEnable` mutations also accept `capabilities`.

### Conditional metafield definitions

*Source: `api-contract-2025-current`.*

Use `constraints` on definition creation and `constraintsUpdates` on update in `2025-01`. Constraints are limited to product categories on product metafield definitions. Set `ProductUpdateInput.deleteConflictingConstrainedMetafields` when the product update should delete conflicting values.

### Unique metafield values

*Source: `api-contract-2025-current`.*

In `2025-01`, enable the unique-values capability before creating any metafields for the definition. It applies to `single_line_text_field`, `number_integer`, `url`, and `id`.

### Custom IDs and upsert limits

*Source: `api-contract-2025-current`.*

Define a metafield of type `id` to store an external key on a resource that supports metafields. In `2025-01`, lookup by `identifier.customId` with `namespace`, `key`, and `value` is available only for products and customers. Use a supported matching key with `productSet` or `customerSet` for upserts because custom IDs cannot serve as upsert keys in this release.

### Integer metafield collection conditions

*Source: `2026-10-shopify-release-notes-1`.*

Admin GraphQL `2027-01` removes `metafieldInteger` from collection source condition inputs and removes its object and relation enum. Switch writes to `metafieldInt` with string values and switch read fragments to `CollectionSourceInclusionConditionMetafieldInt`. Both replacements are available in `2026-10`. [Release note](https://shopify.dev/changelog/metafieldinteger-collection-condition-removed-in-api-version-2027-01)

```graphql
conditionsToCreate: [{
  metafieldInt: {definitionId: "gid://shopify/MetafieldDefinition/1", relation: GREATER_THAN, value: "2000"}
}]
```

### Metafield translation eligibility

*Source: `2026-09-shopify-release-notes`.*

In Admin GraphQL `2026-10`, select `Metafield.translatable` (`Boolean!`) for the platform’s translation eligibility decision. Migrate discovery logic that calls `translatableResources` with the deprecated `TranslatableResourceType.METAFIELD` value to check individual metafields. [Release note](https://shopify.dev/changelog/is-translatable-metafield-field)

## Analytics and inventory transfer data

### Analytics capabilities in app TOML

*Source: `2026-10-shopify-release-notes-2`.*

Set `capabilities.analytics_queryable = true` in `shopify.app.toml` for eligible customer, order, product, or product variant metafield definitions and for app-owned metaobject definitions, then release with `shopify app deploy`. Check `analyticsQueryable.eligible` for metafield eligibility. For metaobjects, deployment requires at least one compatible field, and Analytics and ShopifyQL expose compatible fields through a referencing metafield on one of those four resource types. [Metafields and metaobjects](https://shopify.dev/changelog/make-metafield-definitions-analytics-queryable-from-app-s-toml) · [Metaobject validation](https://shopify.dev/changelog/analytics-queryable-capability-is-configurable-in-shopify-app-toml-for-metaobject-definitions)

```toml
[customer.metafields.app.membership_level]
name = "Membership level"
type = "single_line_text_field"
capabilities.analytics_queryable = true

[metaobjects.app.designer]
name = "Designer"
capabilities.analytics_queryable = true

[metaobjects.app.designer.fields.country]
name = "Country"
type = "single_line_text_field"
```

### Metaobject analytics in Admin GraphQL

*Source: `2026-10-shopify-release-notes-2`.*

In `2027-01`, select `capabilities { analyticsQueryable { eligible enabled } }` on a metaobject definition. For definitions managed through the API, set `capabilities: {analyticsQueryable: {enabled: true}}` in `metaobjectDefinitionCreate` or `metaobjectDefinitionUpdate`, and handle `CAPABILITY_NOT_ELIGIBLE` in user errors. [Release note](https://shopify.dev/changelog/metaobject-analytics-queryable-capability-available-in-the-admin-api)

### Inventory transfer custom data

*Source: `developer-api-changelog`.*

Admin GraphQL supports metafield definitions and values on inventory transfers. [Release note](https://shopify.dev/changelog/define-and-set-metafields-on-inventory-transfers-in-the-admin-graphql-api)

## UI extension declarations and market resolution

### Checkout metafields in UI extensions

*Source: `developer-api-changelog`.*

Checkout metafields are deprecated in both Checkout and Customer Account UI extensions. Update extensions that depend on this source of metafield data. [Release note](https://shopify.dev/changelog/deprecation-of-checkout-metafields-in-checkout-and-customer-account-ui-extensions)

### Metafield owner types in UI extension configuration

*Source: `2026-10-shopify-release-notes-1`.*

Checkout and Customer Account extensions can declare `owner_type` in `[[extensions.metafields]]` or `[[extensions.targeting.metafields]]` on `2026-10`. Deploys targeting `2027-01` or later require it on every declaration. Repeat a namespace and key in a separate declaration for each owner type you use. [Release note](https://shopify.dev/changelog/metafield-owner-types-required-for-checkout-and-customer-account-ui-extensions)

```toml
[[extensions.metafields]]
namespace = "custom"
key = "care_instructions"
owner_type = "PRODUCT"
```

### Market metafield tie breaking

*Source: `2026-11-shopify-release-notes`.*

Across API versions, Storefront API, Liquid, and Functions now resolve a shared metafield from equally specific matching markets using the lowest market handle. Check overlapping markets that relied on the most recently updated value. [Release note](https://shopify.dev/changelog/market-metafields-break-ties-between-equally-specific-markets-by-market-handle)

### Case-insensitive Market.metafields keys

*Source: `2026-11-shopify-release-notes`.*

Storefront API `2027-01` makes `Market.metafields(identifiers: ...)` match keys case-insensitively, so requesting `Colour` can now return the stored `colour` key. Compare with `Market.metafield` on your current version before upgrading and use consistent key casing across overlapping markets. [Release note](https://shopify.dev/changelog/market-metafields-matches-keys-in-any-case-as-of-storefront-api-version-2027-01)
