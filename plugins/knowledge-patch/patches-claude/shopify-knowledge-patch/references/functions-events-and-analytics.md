# Functions, Events, and Analytics

## Function inputs and network calls

### Function metafield variables

*Source: `api-contract-2025-current`.*

Malformed metafields used as Function input-query variables now fail execution with `InvalidVariableValueError` across Function APIs in `2025-01`. Validate the stored values before running the Function.

### Function external-call response headers

*Source: `api-contract-2025-current`.*

In `2025-01`, replace the deprecated `HttpResponse.headers` list with `header(name: "content-type") { value }`. The required header name is case-insensitive.

### JSON bodies for Function network calls

*Source: `api-contract-2025-current`.*

For Function network calls in `2025-01`, `JSON_body` sets `Content-Type` to `application/json` when no header was supplied. Send one body field because `body` takes precedence when both fields are present.

### Customer creation time in Functions

*Source: `developer-api-changelog`.*

Select `Customer.createdAt` in a Function input query when rules depend on the age of a customer record. [Release note](https://shopify.dev/changelog/createdat-is-now-available-on-the-customer-object-in-shopify-functions)

### Shop User metafields in Functions

*Source: `developer-api-changelog`.*

Functions can read Shop User metafields as input data. [Release note](https://shopify.dev/changelog/shop-user-metafields-in-shopify-functions)

### Delivery option metafields in Functions

*Source: `2026-09-shopify-release-notes`.*

In Functions API `2026-10`, select `metafield(namespace: "$app:carrier", key: "priority") { jsonValue }` on `cart.deliveryGroups.deliveryOptions`. Carrier responses and delivery option generators attach these checkout-scoped values. Functions can read their own app-reserved and shared namespaces, and a different app’s reserved namespace resolves to `null`. The legacy Order Discounts and Product Discounts APIs always return empty delivery groups. [Release note](https://shopify.dev/changelog/delivery-options-in-shopify-functions-input-now-expose-their-metafields)

### Discounts Allocator Function preview removal

*Source: `2026-09-shopify-release-notes`.*

Remove extensions targeting `purchase.discounts-allocator.run` before running `shopify app deploy`, which rejects the entire deployment if the target is present. The preview functions were unregistered, and `discountsAllocatorFunctionRegister` and `discountsAllocatorFunctionUnregister` were removed from `unstable`. Use the Discount Function API to create discounts. [Release note](https://shopify.dev/changelog/discounts-allocator-function-api-developer-preview-has-ended)

## Events subscriptions and webhook delivery

### Next Generation Events setup and preview migration

*Source: `developer-api-changelog`, `2026-10-shopify-release-notes-1`.*

The developer preview added field-level and metafield triggers, custom GraphQL payloads, and query-based delivery filters for webhook-style subscriptions. [Preview](https://shopify.dev/changelog/next-generation-events-now-available-in-developer-preview) · [Metafield triggers](https://shopify.dev/changelog/metafield-triggers-and-additional-topics-are-now-available-for-events)

Events is generally available across 18 topics with API `2026-10`. Use CLI `4.83` or later for new setups, and migrate preview configs by setting `api_version = "2026-10"` under `[events]` in `shopify.app.toml` and updating subscription overrides. Classic webhooks and Events can run in the same app. For collection membership, `collection.products` supplies `$collectionId` and `$productsId`, also available in the delivery’s `query_variables`. [Release note](https://shopify.dev/changelog/next-generation-events-are-now-generally-available)

### Events payload and trigger migration

*Source: `2026-09-shopify-release-notes`.*

Parse `fields_changed` as an object of `added`, `updated`, and `removed` path arrays. A Product update that adds a variant still has `action: "update"` and reports the variant path under `fields_changed.added`. Remove dependencies on the dropped `shopify-event-id` and `shopify-resource-id` headers.

On the next `shopify.app.toml` deployment, give parent triggers a terminal wildcard such as `triggers = ["product.variants.*"]`. Leaf triggers use their exact path, and subscriptions with the `update` action require at least one trigger. [Release note](https://shopify.dev/changelog/updates-to-events-payloads-and-subscription-configuration)

### Events subscription query cost cap

*Source: `2026-09-shopify-release-notes`.*

Events limits each subscription query to 100 points, down from 250, using GraphQL selection cost and connection sizes. Split costly queries into subscriptions with their own triggers and select the changed resource directly when the trigger supplies its ID, such as `$variantsId` for a variant price change. Events query execution is outside the app’s ordinary API rate limit. [Release note](https://shopify.dev/changelog/events-subscription-query-complexity-limit-is-changing-to-100-points)

### EventBridge inline delivery limit

*Source: `2026-11-shopify-release-notes`.*

Existing EventBridge subscriptions across API versions now receive classic webhook and Events payloads inline up to 1,000,000 UTF-8 bytes. For larger payloads, keep handling the classic webhook `{"id": ...}` fallback or the Events stub with `payload_url`, `payload_size_bytes`, and `expires_at`, and check the size limits of downstream targets. [Release note](https://shopify.dev/changelog/amazon-eventbridge-webhook-payload-size-limit-increased-to-1-mb)

### Cart webhooks require a state change

*Source: `2026-10-shopify-release-notes-1`.*

`carts/update` now fires only when cart contents or properties change. A write that resubmits the current state yields no webhook, so handlers that need an acknowledgment for every request must use the cart operation's response. [Release note](https://shopify.dev/changelog/unchanged-carts-no-longer-trigger-carts-update-webhooks)

## App Events and analytics

### App Events in merchant analytics

*Source: `2026-10-shopify-release-notes-2`.*

Declare standard or custom events in an `analytics_app_events` extension, release it with `shopify app deploy`, and send matching events through the App Events API. Merchants can query processed events with ShopifyQL, for example `FROM app_events SHOW emails_sent TIMESERIES day`. [Release note](https://shopify.dev/changelog/app-events-in-analytics)

```toml
[[extensions]]
type = "analytics_app_events"
handle = "app-events"

[[extensions.events]]
name = "shopify.marketing.email_sent"
kind = "standard"
```

### App Events from UI extensions and embedded apps

*Source: `2026-10-shopify-release-notes-2`, `2026-11-shopify-release-notes`.*

In Checkout and Customer Account UI Extensions `2027-01`, use `shopify.appEvents.emit(handle, attributes)` for analytics activity without a backend, and keep sending billing events from the backend. Events wait for analytics consent and are dropped on refusal or page exit, with a burst limit of 20 followed by two events per second per extension and `{success: false, error}` on send failure. [Release note](https://shopify.dev/changelog/app-events-send-events-from-checkout-and-customer-account-ui-extensions)

```js
shopify.appEvents.emit("offer_viewed", {placement: "order_summary"});
```

`shopify.appEvents.emit(handle, attributes)` also works in Admin UI extensions from `2027-01` and in embedded App Home pages using App Bridge, where one admin tab shares a burst of 20 events and a sustained rate of two per second. Handle `{success: false, error: "Emit is unavailable."}` on extension `should-render` and data targets or where App Home lacks App Events. [Release note](https://shopify.dev/changelog/app-events-send-events-from-admin-ui-extensions-and-embedded-apps)

### Query-language version resolution

*Source: `api-contract-2025-current`.*

`shopifyqlQuery` uses the Admin GraphQL version selected for the request. When called on `unstable`, it resolves the query-language schema and API version to the release candidate.

### ShopifyQL parse warnings

*Source: `2026-10-shopify-release-notes-1`.*

On Admin GraphQL `2026-10`, select `ShopifyqlQueryResponse.parseWarnings` alongside `tableData` and `parseErrors`. Successful queries return warnings such as deprecated field usage with `tableData`, or an empty list when there are none. [Release note](https://shopify.dev/changelog/added-parsewarnings-to-shopifyqlqueryresponse)

### Shop Campaigns reporting and dimensions

*Source: `developer-api-changelog`, `2026-10-shopify-release-notes-1`.*

Query Shop Campaigns performance data through ShopifyQL in Admin GraphQL. [Release note](https://shopify.dev/changelog/shop-campaigns-shopifyql)

In ShopifyQL `2026-10`, `shop_campaign_insights` exposes the `shop_campaign_orders` metric and the `country` and `country_code` dimensions. [Release note](https://shopify.dev/changelog/new-shop-campaigns-metrics-and-dimensions-on-api-version-2026-10)

### Cumulative marketing engagement deprecation

*Source: `developer-api-changelog`.*

The Admin GraphQL changelog deprecates cumulative marketing engagements. Update reporting integrations that depend on cumulative engagement data. [Release note](https://shopify.dev/changelog/deprecation-of-cumulative-marketing-engagements)

## Flow callbacks and workflows

### Relative Flow lifecycle callback URLs

*Source: `2026-10-shopify-release-notes-1`.*

Set a Flow Trigger Lifecycle Callback URL to a path such as `/api/flow/lifecycle` to have `shopify app dev` resolve it against the development tunnel and `shopify app deploy` resolve it against an absolute HTTPS `application_url`. Use absolute HTTPS for callbacks hosted outside the app. [Release note](https://shopify.dev/changelog/shopify-flow-flow-trigger-lifecycle-callback-extensions-now-support-relative-url-paths)

### Flow workflow management

*Source: `2026-10-shopify-release-notes-2`.*

Manage your own store’s workflows through the AI Toolkit `shopify` skill or use `shopify store execute` to call the `unstable` automation workflow API. Direct API access requires the approved `write_automations` scope and is restricted from third-party apps. [Release note](https://shopify.dev/changelog/shopify-flow-manage-automations-through-admin-api)
