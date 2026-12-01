# Custom Data and Events

## Metafield access, deletion, and query errors

### App-owned custom-data access

*Attribution: `api-contract-2025-current`.*

In `2025-01`, migrate `PrivateMetafield` usage to app-data metafields or use an app-reserved namespace for data attached to individual resources. Remove `PRIVATE`, `PUBLIC_READ`, `PUBLIC_READ_WRITE`, and `LEGACY_LIQUID_ONLY` from app-reserved metafield and metaobject permission inputs, and omit `admin` on `MetafieldAccessInput` and `MetafieldAccessUpdateInput` when you have no override.

### Storefront access for metafield definitions

*Attribution: `api-contract-2025-current`.*

In `2025-01`, read storefront visibility from `MetafieldDefinition.access` and set it with `metafieldDefinitionUpdate`. The `metafieldStorefrontVisibility` and `metafieldStorefrontVisibilities` queries, the corresponding create and delete mutations, and `visibleToStorefrontApi` on definition outputs and inputs were removed.

### Metafield deletion by owner, namespace, and key

*Attribution: `api-contract-2025-current`.*

`2025-01` removes `metafieldDelete`. Pass the resource's GID as `ownerId` together with the metafield's `namespace` and `key` to `metafieldsDelete`.

```graphql
mutation DeleteMetafield($ownerId: ID!) {
  metafieldsDelete(metafields: [{ownerId: $ownerId, namespace: "custom", key: "external_ref"}]) {
    userErrors { field message }
  }
}
```

### Invalid Admin metafield queries

*Attribution: `developer-api-changelog`.*

Invalid metafield queries now return Admin GraphQL errors. Handle these errors separately from a successful query with no matching data. [Release note](https://shopify.dev/changelog/invalid-metafield-queries-now-return-errors-in-the-graphql-admin-api)

## Definition capabilities, constraints, and identifiers

### Metafield definition capabilities

*Attribution: `api-contract-2025-current`.*

Move `useAsCollectionCondition` to `capabilities.smartCollectionCondition` in `2025-01`. The `standardMetafieldDefinitionEnable` and `standardMetafieldDefinitionsEnable` mutations also accept `capabilities`.

### Conditional metafield definitions

*Attribution: `api-contract-2025-current`.*

Use `constraints` on definition creation and `constraintsUpdates` on update in `2025-01`. Constraints are limited to product categories on product metafield definitions. Set `ProductUpdateInput.deleteConflictingConstrainedMetafields` when the product update should delete conflicting values.

### Unique metafield values

*Attribution: `api-contract-2025-current`.*

In `2025-01`, enable the unique-values capability before creating any metafields for the definition. It applies to `single_line_text_field`, `number_integer`, `url`, and `id`.

### Custom IDs and upsert limits

*Attribution: `api-contract-2025-current`.*

Define a metafield of type `id` to store an external key on a resource that supports metafields. In `2025-01`, lookup by `identifier.customId` with `namespace`, `key`, and `value` is available only for products and customers. Use a supported matching key with `productSet` or `customerSet` for upserts because custom IDs cannot serve as upsert keys in this release.

### Metafield translation eligibility

*Attribution: `2026-09-shopify-release-notes`.*

In Admin GraphQL `2026-10`, select `Metafield.translatable` (`Boolean!`) for the platform’s translation eligibility decision. Migrate discovery logic that calls `translatableResources` with the deprecated `TranslatableResourceType.METAFIELD` value to check individual metafields. [Release note](https://shopify.dev/changelog/is-translatable-metafield-field)

### Integer metafield collection conditions

*Attribution: `2026-10-shopify-release-notes-1`.*

Admin GraphQL `2027-01` removes `metafieldInteger` from collection source condition inputs and removes its object and relation enum. Switch writes to `metafieldInt` with string values and switch read fragments to `CollectionSourceInclusionConditionMetafieldInt`. Both replacements are available in `2026-10`. [Release note](https://shopify.dev/changelog/metafieldinteger-collection-condition-removed-in-api-version-2027-01)

```graphql
conditionsToCreate: [{
  metafieldInt: {definitionId: "gid://shopify/MetafieldDefinition/1", relation: GREATER_THAN, value: "2000"}
}]
```

### Owner-based rate limit cost for metafield writes

*Attribution: `2026-09-shopify-release-notes`.*

`metafieldsSet` costs 10 points plus the sum of each owner type’s weight multiplied by its distinct owner count in the request. Multiple writes to the same owner add its weight once per request. [Release note](https://shopify.dev/changelog/dynamic-complexity-cost-for-metafieldsset-mutation)

## Analytics and ShopifyQL

### Analytics capabilities in app TOML

*Attribution: `2026-10-shopify-release-notes-2`.*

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

*Attribution: `2026-10-shopify-release-notes-2`.*

In `2027-01`, select `capabilities { analyticsQueryable { eligible enabled } }` on a metaobject definition. For definitions managed through the API, set `capabilities: {analyticsQueryable: {enabled: true}}` in `metaobjectDefinitionCreate` or `metaobjectDefinitionUpdate`, and handle `CAPABILITY_NOT_ELIGIBLE` in user errors. [Release note](https://shopify.dev/changelog/metaobject-analytics-queryable-capability-available-in-the-admin-api)

### Query-language version resolution

*Attribution: `api-contract-2025-current`.*

`shopifyqlQuery` uses the Admin GraphQL version selected for the request. When called on `unstable`, it resolves the query-language schema and API version to the release candidate.

### ShopifyQL parse warnings

*Attribution: `2026-10-shopify-release-notes-1`.*

On Admin GraphQL `2026-10`, select `ShopifyqlQueryResponse.parseWarnings` alongside `tableData` and `parseErrors`. Successful queries return warnings such as deprecated field usage with `tableData`, or an empty list when there are none. [Release note](https://shopify.dev/changelog/added-parsewarnings-to-shopifyqlqueryresponse)

### Cumulative marketing engagement deprecation

*Attribution: `developer-api-changelog`.*

The Admin GraphQL changelog deprecates cumulative marketing engagements. Update reporting integrations that depend on cumulative engagement data. [Release note](https://shopify.dev/changelog/deprecation-of-cumulative-marketing-engagements)

### Shop Campaigns reporting and dimensions

*Attribution: `developer-api-changelog`.*

Query Shop Campaigns performance data through ShopifyQL in Admin GraphQL. [Release note](https://shopify.dev/changelog/shop-campaigns-shopifyql)

*Attribution: `2026-10-shopify-release-notes-1`.*

In ShopifyQL `2026-10`, `shop_campaign_insights` exposes the `shop_campaign_orders` metric and the `country` and `country_code` dimensions. [Release note](https://shopify.dev/changelog/new-shop-campaigns-metrics-and-dimensions-on-api-version-2026-10)

## Events subscriptions and webhook payloads

### Next Generation Events preview and stable setup

*Attribution: `developer-api-changelog`.*

The developer preview adds field-level and metafield triggers, custom GraphQL payloads, and query-based delivery filters for webhook-style subscriptions. [Preview](https://shopify.dev/changelog/next-generation-events-now-available-in-developer-preview) · [Metafield triggers](https://shopify.dev/changelog/metafield-triggers-and-additional-topics-are-now-available-for-events)

*Attribution: `2026-10-shopify-release-notes-1`.*

Events is generally available across 18 topics with API `2026-10`. Use CLI `4.83` or later for new setups, and migrate preview configs by setting `api_version = "2026-10"` under `[events]` in `shopify.app.toml` and updating subscription overrides. Classic webhooks and Events can run in the same app. For collection membership, `collection.products` supplies `$collectionId` and `$productsId`, also available in the delivery’s `query_variables`. [Release note](https://shopify.dev/changelog/next-generation-events-are-now-generally-available)

### Events payload and trigger migration

*Attribution: `2026-09-shopify-release-notes`.*

Parse `fields_changed` as an object of `added`, `updated`, and `removed` path arrays. A Product update that adds a variant still has `action: "update"` and reports the variant path under `fields_changed.added`. Remove dependencies on the dropped `shopify-event-id` and `shopify-resource-id` headers.

On the next `shopify.app.toml` deployment, give parent triggers a terminal wildcard such as `triggers = ["product.variants.*"]`. Leaf triggers use their exact path, and subscriptions with the `update` action require at least one trigger. [Release note](https://shopify.dev/changelog/updates-to-events-payloads-and-subscription-configuration)

### Events subscription query cost cap

*Attribution: `2026-09-shopify-release-notes`.*

Events limits each subscription query to 100 points, down from 250, using GraphQL selection cost and connection sizes. Split costly queries into subscriptions with their own triggers and select the changed resource directly when the trigger supplies its ID, such as `$variantsId` for a variant price change. Events query execution is outside the app’s ordinary API rate limit. [Release note](https://shopify.dev/changelog/events-subscription-query-complexity-limit-is-changing-to-100-points)

### Cart webhooks require a state change

*Attribution: `2026-10-shopify-release-notes-1`.*

`carts/update` now fires only when cart contents or properties change. A write that resubmits the current state yields no webhook, so handlers that need an acknowledgment for every request must use the cart operation's response. [Release note](https://shopify.dev/changelog/unchanged-carts-no-longer-trigger-carts-update-webhooks)

### EventBridge inline delivery limit

*Attribution: `2026-11-shopify-release-notes`.*

Existing EventBridge subscriptions across API versions now receive classic webhook and Events payloads inline up to 1,000,000 UTF-8 bytes. For larger payloads, keep handling the classic webhook `{"id": ...}` fallback or the Events stub with `payload_url`, `payload_size_bytes`, and `expires_at`, and check the size limits of downstream targets. [Release note](https://shopify.dev/changelog/amazon-eventbridge-webhook-payload-size-limit-increased-to-1-mb)

### Customer fields removed from webhooks

*Attribution: `api-contract-2025-current`.*

In `2025-01`, customer objects in customer, checkout, draft-order, and order webhooks lose `tags`, `email_marketing_consent`, `sms_marketing_consent`, `last_order_id`, `last_order_name`, `total_spent`, and `orders_count`. Subscribe to `CUSTOMER_TAGS_ADDED` and `CUSTOMER_TAGS_REMOVED` for tags, `CUSTOMERS_EMAIL_MARKETING_CONSENT_UPDATE` for email, `CUSTOMERS_MARKETING_CONSENT_UPDATE` for SMS, and `CUSTOMERS_PURCHASING_SUMMARY` for order history fields.

## App Events emission and merchant analytics

### App Events in merchant analytics

*Attribution: `2026-10-shopify-release-notes-2`.*

Declare standard or custom events in an `analytics_app_events` extension, release it with `shopify app deploy`, and send matching events through the App Events API. Merchants can query processed events with ShopifyQL, for example `FROM app_events SHOW emails_sent TIMESERIES day`. [Release note](https://shopify.dev/changelog/app-events-in-analytics)

```toml
[[extensions]]
type = "analytics_app_events"
handle = "app-events"

[[extensions.events]]
name = "shopify.marketing.email_sent"
kind = "standard"
```

### App Events from UI extensions

*Attribution: `2026-10-shopify-release-notes-2`.*

In Checkout and Customer Account UI Extensions `2027-01`, use `shopify.appEvents.emit(handle, attributes)` for analytics activity without a backend, and keep sending billing events from the backend. Events wait for analytics consent and are dropped on refusal or page exit, with a burst limit of 20 followed by two events per second per extension and `{success: false, error}` on send failure. [Release note](https://shopify.dev/changelog/app-events-send-events-from-checkout-and-customer-account-ui-extensions)

```js
shopify.appEvents.emit("offer_viewed", {placement: "order_summary"});
```

### App Events in Admin UI extensions and embedded apps

*Attribution: `2026-11-shopify-release-notes`.*

`shopify.appEvents.emit(handle, attributes)` also works in Admin UI extensions from `2027-01` and in embedded App Home pages using App Bridge, where one admin tab shares a burst of 20 events and a sustained rate of two per second. Handle `{success: false, error: "Emit is unavailable."}` on extension `should-render` and data targets or where App Home lacks App Events. [Release note](https://shopify.dev/changelog/app-events-send-events-from-admin-ui-extensions-and-embedded-apps)

## Rollout reach and application results

### Rollout queries and webhooks

*Attribution: `2026-10-shopify-release-notes-1`.*

In Admin GraphQL `2026-10`, request `read_rollouts` for root `rollouts` and `rollout(id:)` queries, plus the relevant scopes for underlying resources. Use `effectiveTrafficAllocation` and treatment splits to determine current reach, and refetch after lifecycle, allocation, or resource-change webhooks. [Release note](https://shopify.dev/changelog/read_rollouts)

### Discounts in Rollouts

*Attribution: `2026-10-shopify-release-notes-1`.*

In Admin GraphQL `2026-10`, read the discount's `rollouts` connection and combine schedule, effective traffic allocation, treatment splits, and activation or expiration changes with `startsAt` and `endsAt`. Activation at 100% effective traffic applies across eligible sales channels, while partial-traffic activation applies only to the Online Store. Earlier API versions hide active discounts that may reach only some buyers, as well as discounts whose status differs from what their native dates imply. [Release note](https://shopify.dev/changelog/discounts-can-now-be-included-in-rollouts)

### Per-change rollout application results

*Attribution: `2026-11-shopify-release-notes`.*

In Admin GraphQL `2027-01`, select `applyResult { status completedAt errorCode }` on `RolloutChange` to see whether the latest attempt to make the treatment's change permanent is `IN_PROGRESS`, `SUCCESS`, or `FAILURE`. Treat `null` as no attempt yet or, for online tokens, as possible lack of staff read access to the changed resource. [Release note](https://shopify.dev/changelog/rolloutchange-now-includes-applyresult)
