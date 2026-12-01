# Storefront, Checkout, and Markets

## Checkout migrations, tax fields, and branding

### Script tag display scope

*Source: `api-contract-2025-current`.*

In `2025-01`, `ONLINE_STORE` is the only valid `ScriptTagInput.displayScope` value and is the default for `scriptTagCreate`. The release notes set August 28, 2025 for Thank you and Order status script-tag deprecation and direct UI customizations to checkout extensions and tracking to web pixels.

### Online Store script tag shutdown

*Source: `developer-api-changelog`.*

Online Store script tags stop running on March 1, 2027. Replace any storefront behavior that still depends on them before that date. [Release note](https://shopify.dev/changelog/online-store-script-tags-deprecation)

### Customer Account checkout schema removal

*Source: `developer-api-changelog`.*

Customer Account API `2026-10` removes `Customer.lastIncompleteCheckout` and the `Checkout` types. Remove those references from queries and generated types before upgrading. [Release note](https://shopify.dev/changelog/customer-account-api-last-incomplete-checkout-and-checkout-types-removed)

### Localized fields in checkout

*Source: `api-contract-2025-current`.*

In `2025-01`, use `localizedFields` in place of `localizationExtensions` on `DraftOrderInput` and the input to `orderUpdate`. Checkout UI extensions can target localized tax fields for validation errors, and Functions receive `Cart.localizedFields` values only for server-side validation on `purchase.validation.run`.

### Storefront cart tax and duty estimates

*Source: `api-contract-2025-current`.*

Storefront API `2025-01` deprecates `Cart.cost.totalTaxAmount`, `totalTaxAmountEstimated`, `totalDutyAmount`, and `totalDutyAmountEstimated`. Tax and duty are calculated at checkout using the customer's full context.

### Headless checkout SSO

*Source: `developer-api-changelog`.*

Add the `sso=silent` query parameter to the checkout URL to request silent SSO for headless checkout. [Release note](https://shopify.dev/changelog/headless-checkout-sso-is-now-documented-with-ssosilent)

### Checkout thumbnail branding

*Source: `api-contract-2025-current`.*

In `2025-01`, use `CheckoutBrandingInput.merchandiseThumbnail.fit` for product thumbnail fit and `merchandiseThumbnail.badge.background` for the quantity badge's background.

### Checkout and account branding configuration

*Source: `developer-api-changelog`.*

The Checkout And Accounts Configuration API manages branding across checkout, customer accounts, and sign-in. [Release note](https://shopify.dev/changelog/checkout-and-accounts-configuration-api-for-unified-branding-across-checkout-customer-accounts-and-sign-in)

### Checkout footer visibility in branding previews

*Source: `2026-10-shopify-release-notes-2`.*

Across versions of the legacy Checkout Branding and Checkout and Accounts Configuration APIs, `HIDDEN` on the footer content hides merchant-configurable policy links and copyright copy. Branding previews and tests should allow platform-provided transaction information to remain visible on checkout and Thank you pages. [Release note](https://shopify.dev/changelog/managed-mode-for-shopify-tax-is-released)

## Cart identity, context, and availability

### Storefront channel context

*Source: `developer-api-changelog`.*

Storefront API `2026-10` accepts a channel on the operation's context directive with `@inContext(channelId: $channelId)`. [Release note](https://shopify.dev/changelog/new-channelid-argument-for-incontext-directive-in-storefront-api-2026-10)

### Cart line identity by view key

*Source: `developer-api-changelog`.*

Read `CartLine.viewKey` to obtain the cart line's view key. `cartLinesUpdate` and `cartLinesRemove` accept `view_key` identities. [View key field](https://shopify.dev/changelog/cart-line-view-key-field) · [Mutation support](https://shopify.dev/changelog/cart-line-mutations-accept-view-key)

### Cart warning for buyer location

*Source: `developer-api-changelog`.*

Storefront API `2026-07` adds `PRODUCT_UNAVAILABLE_IN_BUYER_LOCATION` to `CartWarning.code`. Handle it in cart flows that report product availability to buyers. [Schema](https://shopify.dev/docs/api/storefront/2026-07/objects/CartWarning#field-CartWarning.fields.code.PRODUCT_UNAVAILABLE_IN_BUYER_LOCATION)

### Physical storefronts in variant availability

*Source: `2026-11-shopify-release-notes`.*

In Storefront API `2027-01`, `ProductVariant.storeAvailability` defaults to pickup locations (`pickUpEnabled: true`), and `physicalStorefront: true` adds walk-in storefronts or lists only storefronts when paired with `pickUpEnabled: false`. Use the returned `pickUpEnabled` and `physicalStorefront` flags to label locations, accounting for walk-in-only locations needing to be open and able to sell the variant and sold-out pickup locations returning `available: false`. [Release note](https://shopify.dev/changelog/storefront-api-2027-01-ask-storeavailability-for-physical-storefronts-with-physicalstorefront-true)

```graphql
query {
  product(handle: "example") {
    selectedOrFirstAvailableVariant {
      storeAvailability(first: 10, physicalStorefront: true) {
        nodes {
          location { name }
          available
          pickUpEnabled
          physicalStorefront
        }
      }
    }
  }
}
```

## Market hierarchy, currency, and policies

### Market regions below country level

*Source: `developer-api-changelog`.*

Markets APIs support `MarketRegionSubdivision` when working with subnational market regions. [Release note](https://shopify.dev/changelog/markets-apis-now-support-marketregionsubdivision)

### Channel market creation

*Source: `developer-api-changelog`.*

Admin GraphQL can create channel markets, so sales channel integrations can provision them programmatically. [Release note](https://shopify.dev/changelog/create-channel-markets-with-the-graphql-admin-api)

### Market hierarchy queries

*Source: `2026-09-shopify-release-notes`.*

With `read_markets` on Admin GraphQL `2026-10`, `marketRelationships` returns `childMarket` and `parentMarket`, with a null parent for root markets. Each `Market` also exposes `parentMarkets`, `childMarkets`, `parentMarketsCount`, and `childMarketsCount`. Read `marketRelationshipsStatus.version` before a hierarchy change and poll in separate requests, then restart pagination when the version changes because a rebuild can invalidate cursors. [Release note](https://shopify.dev/changelog/market-relationships)

### Market currency mutation removal

*Source: `2026-09-shopify-release-notes`.*

Admin GraphQL `2027-01` removes `marketCurrencySettingsUpdate`, `MarketCurrencySettingsUpdatePayload`, `MarketCurrencySettingsUserError`, and `MarketCurrencySettingsUserErrorCode`. Pass currency settings directly in `marketCreate` or `marketUpdate`. [Release note](https://shopify.dev/changelog/removing-marketcurrencysettingsupdate-mutation)

### Managed tax defaults for US markets

*Source: `2026-10-shopify-release-notes-2`.*

Across Admin GraphQL versions, Shopify Tax managed mode validates supplied `currencySettings` and `priceInclusions` on `marketCreate` and `marketUpdate` for merchant-managed, non-retail markets that include the US. Omit settings your app does not manage, or use `baseCurrency: USD`, `localCurrencies: false`, and `ADD_TAXES_AT_CHECKOUT` for US-only markets, and `localCurrencies: true` with `INCLUDES_TAXES_IN_PRICE_BASED_ON_COUNTRY` for multinational markets that include the US. Handle `UNSUPPORTED_CURRENCY` for currency errors and `INCOMPATIBLE_CONFIGURATION` for tax display errors (`GENERIC_ERROR` before `2026-07`). [Release note](https://shopify.dev/changelog/managed-mode-for-shopify-tax-is-released)

### Return policy profiles by market

*Source: `2026-10-shopify-release-notes-1`.*

In Admin GraphQL `2026-10`, use `returnPolicyProfile` or `returnPolicyProfiles` with `read_legal_policies` to retrieve structured return rules. `Market.returnPolicyProfile` returns the direct assignment or null. Use the store's default profile for unassigned markets, filterable with `returnPolicyProfiles(default: true)`. Null `returnRules` means unrestricted returns, and null `editRules` means edit rules are off.

With `write_markets`, assign profiles in `marketCreate` or `marketUpdate`, or remove an assignment in `marketUpdate`. Assign and remove in separate requests, and manage profile contents in the admin. The system-managed EU profile is available to read and reserved for the EU markets it was provisioned for. [Release note](https://shopify.dev/changelog/return-policy-profiles-are-now-available-in-the-graphql-admin-api)

## Hydrogen, Oxygen, and Liquid

### Liquid block and partial composition

*Source: `developer-api-changelog`.*

A Liquid developer preview adds block and partial tags for composing pages from reusable template pieces. [Release note](https://shopify.dev/changelog/developer-preview-liquid-block-and-partial-tags)

### Oxygen store eligibility

*Source: `developer-api-changelog`.*

Oxygen deployments are available on development stores and stores on trial plans. [Development stores](https://shopify.dev/changelog/oxygen-is-now-available-on-development-stores) · [Trial plans](https://shopify.dev/changelog/oxygen-is-now-available-on-trial-plan-stores)

### UCP on Hydrogen storefront domains

*Source: `2026-09-shopify-release-notes`.*

The Hydrogen developer preview can receive Universal Commerce Protocol requests through the storefront’s own domain. [Release note](https://shopify.dev/changelog/hydrogen-developer-preview-update-september-11-2026)

### Hydrogen as a framework-agnostic library

*Source: `2026-10-shopify-release-notes-1`.*

Hydrogen `2026-10` can add commerce to an existing JavaScript framework and run on your chosen host. Run `npx @shopify/hydrogen@latest setup` to add it to a project, and run `npx @shopify/hydrogen skills sync` after upgrades to refresh the version-matched skills. React integrations import `createCartComponents` from `@shopify/hydrogen/react` and can select the count with `useCart((cart) => cart.data.totalQuantity)`. [Release note](https://shopify.dev/changelog/hydrogen-2026-10-is-now-available)

### Hydrogen preview account setup and analytics consent

*Source: `2026-10-shopify-release-notes-1`.*

The October 2 preview's React Router template includes sign-in and order history, and local HTTPS sets up the Customer Account URLs. Analytics destinations wait for consent and receive earlier events when registered. [Release note](https://shopify.dev/changelog/hydrogen-developer-preview-update-october-2-2026)

## UCP migration, carts, and checkout

### Storefront MCP and UCP

*Source: `developer-api-changelog`.*

Migrate deprecated Storefront MCP cart calls to UCP Cart MCP. Storefront Catalog MCP now implements UCP as well. [Cart migration](https://shopify.dev/changelog/storefront-mcp-cart-tools-are-being-deprecated-in-favour-of-ucp-cart-mcp) · [Catalog update](https://shopify.dev/changelog/storefront-catalog-mcp-now-implements-ucp)

### Global Catalog REST shutdown

*Source: `2026-10-shopify-release-notes-1`.*

Global Catalog REST stops serving traffic on November 2, 2026. Migrate calls to Global Catalog MCP over UCP. [Release note](https://shopify.dev/changelog/global-catalog-rest-api-stops-serving-traffic-on-november-2-2026)

### Store policies and FAQs via UCP

*Source: `2026-11-shopify-release-notes`.*

Replace `search_shop_policies_and_faqs` by January 15, 2027 with `ask_business` at `https://{shop-domain}/api/ucp/mcp`, declaring `dev.ucp.common.ask` in the agent profile and passing `meta.ucp-agent.profile` on every request. Use `tools/list` to check availability, send the question in `ask.query` with optional `ask.context`, and read the written answer at `result.structuredContent.answer.plain`. [Release note](https://shopify.dev/changelog/storefront-mcp-policies-and-faqs-tool-is-being-deprecated-in-favor-of-ucp-mcp-ask-tool)

### UCP consent in Cart and Checkout MCP

*Source: `2026-10-shopify-release-notes-1`.*

Negotiate `dev.ucp.shopping.buyer_consent` on UCP `2026-08-25` and use the purposes, descriptions, and policy links returned under `buyer.consent`. Send actual buyer choices on create, update, or complete with `source: "platform"`. When consent is omitted, the store applies its country defaults, with opt-out if the buyer’s country is unknown. On `missing_consent_data`, collect the required contact detail, such as a phone number for SMS opt-in, before retrying completion. [Release note](https://shopify.dev/changelog/checkout-mcp-and-cart-mcp-now-support-ucp-buyer-consent)

### UCP cart and checkout permalinks

*Source: `2026-10-shopify-release-notes-2`.*

For UCP `2026-08-25`, find `dev.ucp.shopping.permalink` at `/.well-known/ucp` and use its `config.endpoint` without capability negotiation. Append `token:quantity` pairs to the path and use query keys such as `buyer/email` and `discounts/codes/0`. Unusable links redirect to `continue_to` when supplied or to the storefront. Use legacy `/cart` links for selling plans, line item properties, cart notes, or cart attributes. [Release note](https://shopify.dev/changelog/cart-and-checkout-permalinks-now-support-ucp-at-buy)

### UCP retail location lookup and search

*Source: `2026-10-shopify-release-notes-2`.*

On storefront MCP with UCP `2026-08-25`, negotiate `dev.ucp.common.location.search` and `dev.ucp.common.location.lookup` when advertised at `/.well-known/ucp`. `search_locations` accepts a name or city `query`, a buyer-shared `distance.center` with `distance.max` in meters, and up to 10 variant IDs in `filters.items`, all of which must be provisionally available. Use `pagination.cursor` to page through 10 locations by default or up to 250 per request. Split `lookup_locations` into batches of up to 10 distinct IDs to avoid `batch_limit_applied`, and omit `hours`, `amenities`, custom filters, and `serves` to avoid `invalid_input`. [Release note](https://shopify.dev/changelog/discover-a-merchant-s-retail-stores-with-ucp-location-search-and-lookup)

### Browser WebMCP tools for checkout

*Source: `2026-09-shopify-release-notes`.*

Browser agents can call `navigate_to_storefront`, `get_checkout`, `update_checkout`, and `complete_checkout` against the active checkout session. Completion requires buyer confirmation, and flows requiring buyer input, such as 3D Secure or a blocking UI extension, hand control back to the buyer. [Release note](https://shopify.dev/changelog/webmcp-support-for-checkout)

### Shop MCP checkout

*Source: `2026-10-shopify-release-notes-1`.*

Connect to `https://mcp.shop.com` for catalog search without an API key, plus merchant carts and checkout. For Shop Pay completion, sign the shopper in with Shop and obtain confirmation of the total and payment method before calling `complete_checkout`. Poll `get_checkout` for `status: "completed"` with an `order`. Signed-in shoppers can also retrieve their orders and tracking with `search_orders`. [Release note](https://shopify.dev/changelog/add-shopping-and-shop-pay-checkout-to-any-agent-with-shop-mcp)

## Catalog search and product presentation

### Catalog media filtering and asset responses

*Source: `2026-09-shopify-release-notes`.*

Set `catalog.filters.media` on `search_catalog` to an array such as `["video", "model_3d"]` to require both types. Valid types are `image`, `video`, and `model_3d`. Unknown types are ignored and reported as `not_found` in `result.messages[]`.

Declare the draft `dev.shopify.catalog.global` extension in the agent profile to receive video and 3D assets with per-format `sources` in `search_catalog`, `get_product`, and `lookup_catalog`. The stable extension honors the filter and returns image assets only. [Release note](https://shopify.dev/changelog/filter-catalog-search-results-by-media-type)

### Catalog compare-at prices

*Source: `2026-10-shopify-release-notes-1`.*

UCP Catalog responses can include a variant's `list_price` as `{ amount, currency }`, with the amount in minor units, plus the product's `list_price_range` with the lowest and highest variant list prices. Show the compare-at price when present. It is returned only when the merchant shares it through Catalog Mapping, it exceeds the contextual `price`, and the merchant shows it in the buyer's region. [Release note](https://shopify.dev/changelog/catalog-api-now-returns-compare-at-prices-as-list_price)

### Catalog option image swatches

*Source: `2026-11-shopify-release-notes`.*

In Catalog MCP `get_product`, read the optional `product.options[].values[].swatch.image_url` and fall back to the option `label` when the swatch is missing or fails to load. Use `available` and `exists` to determine the option state. [Release note](https://shopify.dev/changelog/show-image-swatches-for-product-options-in-the-catalog-api)

### Merchant-funded Catalog placements

*Source: `2026-10-shopify-release-notes-2`.*

In the Promoted Placements beta, pass the enrolled `catalog.catalog_id` to `search_catalog` and use `placement.commission.percentage.value` for the combined commission rate, which can vary by product. Use the returned variant URL as provided because products with merchant-funded commission route to Shop, and limit commission attribution to `search_catalog` results. [Release note](https://shopify.dev/changelog/promoted-placements-beta-now-includes-shop-campaigns)

### External products in Global Catalog

*Source: `2026-10-shopify-release-notes-2`.*

In the beta, set `sources: ["shopify", "external"]` on `search_catalog` to mix products, or `["external"]` for external products alone. Omitting `sources` returns only platform merchant products. External results are available to US shoppers, return `eligible.native_checkout: false`, and can be retrieved by ID with `get_product`. Send shoppers to the external product URL to purchase. [Release note](https://shopify.dev/changelog/search-brands-that-don-t-sell-on-shopify-in-the-catalog-api-beta)
