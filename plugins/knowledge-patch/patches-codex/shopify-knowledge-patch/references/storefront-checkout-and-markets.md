# Storefront, Checkout, and Markets

## Checkout schema, cart identity, and buyer context

### Localized fields in checkout

*Attribution: `api-contract-2025-current`.*

In `2025-01`, use `localizedFields` in place of `localizationExtensions` on `DraftOrderInput` and the input to `orderUpdate`. Checkout UI extensions can target localized tax fields for validation errors, and Functions receive `Cart.localizedFields` values only for server-side validation on `purchase.validation.run`.

### Storefront cart tax and duty estimates

*Attribution: `api-contract-2025-current`.*

Storefront API `2025-01` deprecates `Cart.cost.totalTaxAmount`, `totalTaxAmountEstimated`, `totalDutyAmount`, and `totalDutyAmountEstimated`. Tax and duty are calculated at checkout using the customer's full context.

### Customer Account checkout schema removal

*Attribution: `developer-api-changelog`.*

Customer Account API `2026-10` removes `Customer.lastIncompleteCheckout` and the `Checkout` types. Remove those references from queries and generated types before upgrading. [Release note](https://shopify.dev/changelog/customer-account-api-last-incomplete-checkout-and-checkout-types-removed)

### Headless checkout SSO

*Attribution: `developer-api-changelog`.*

Add the `sso=silent` query parameter to the checkout URL to request silent SSO for headless checkout. [Release note](https://shopify.dev/changelog/headless-checkout-sso-is-now-documented-with-ssosilent)

### Storefront channel context

*Attribution: `developer-api-changelog`.*

Storefront API `2026-10` accepts a channel on the operation's context directive with `@inContext(channelId: $channelId)`. [Release note](https://shopify.dev/changelog/new-channelid-argument-for-incontext-directive-in-storefront-api-2026-10)

### Cart line identity by view key

*Attribution: `developer-api-changelog`.*

Read `CartLine.viewKey` to obtain the cart line's view key. `cartLinesUpdate` and `cartLinesRemove` accept `view_key` identities. [View key field](https://shopify.dev/changelog/cart-line-view-key-field) · [Mutation support](https://shopify.dev/changelog/cart-line-mutations-accept-view-key)

### Cart warning for buyer location

*Attribution: `developer-api-changelog`.*

Storefront API `2026-07` adds `PRODUCT_UNAVAILABLE_IN_BUYER_LOCATION` to `CartWarning.code`. Handle it in cart flows that report product availability to buyers. [Schema](https://shopify.dev/docs/api/storefront/2026-07/objects/CartWarning#field-CartWarning.fields.code.PRODUCT_UNAVAILABLE_IN_BUYER_LOCATION)

### Browser WebMCP tools for checkout

*Attribution: `2026-09-shopify-release-notes`.*

Browser agents can call `navigate_to_storefront`, `get_checkout`, `update_checkout`, and `complete_checkout` against the active checkout session. Completion requires buyer confirmation, and flows requiring buyer input, such as 3D Secure or a blocking UI extension, hand control back to the buyer. [Release note](https://shopify.dev/changelog/webmcp-support-for-checkout)

## Checkout and account branding

### Checkout thumbnail branding

*Attribution: `api-contract-2025-current`.*

In `2025-01`, use `CheckoutBrandingInput.merchandiseThumbnail.fit` for product thumbnail fit and `merchandiseThumbnail.badge.background` for the quantity badge's background.

### Checkout and account branding configuration

*Attribution: `developer-api-changelog`.*

The Checkout And Accounts Configuration API manages branding across checkout, customer accounts, and sign-in. [Release note](https://shopify.dev/changelog/checkout-and-accounts-configuration-api-for-unified-branding-across-checkout-customer-accounts-and-sign-in)

### Checkout footer visibility in branding previews

*Attribution: `2026-10-shopify-release-notes-2`.*

Across versions of the legacy Checkout Branding and Checkout and Accounts Configuration APIs, `HIDDEN` on the footer content hides merchant-configurable policy links and copyright copy. Branding previews and tests should allow platform-provided transaction information to remain visible on checkout and Thank you pages. [Release note](https://shopify.dev/changelog/managed-mode-for-shopify-tax-is-released)

## Market structure, policies, publication, and metafields

### Market regions below country level

*Attribution: `developer-api-changelog`.*

Markets APIs support `MarketRegionSubdivision` when working with subnational market regions. [Release note](https://shopify.dev/changelog/markets-apis-now-support-marketregionsubdivision)

### Channel market creation

*Attribution: `developer-api-changelog`.*

Admin GraphQL can create channel markets, so sales channel integrations can provision them programmatically. [Release note](https://shopify.dev/changelog/create-channel-markets-with-the-graphql-admin-api)

### Market hierarchy queries

*Attribution: `2026-09-shopify-release-notes`.*

With `read_markets` on Admin GraphQL `2026-10`, `marketRelationships` returns `childMarket` and `parentMarket`, with a null parent for root markets. Each `Market` also exposes `parentMarkets`, `childMarkets`, `parentMarketsCount`, and `childMarketsCount`. Read `marketRelationshipsStatus.version` before a hierarchy change and poll in separate requests, then restart pagination when the version changes because a rebuild can invalidate cursors. [Release note](https://shopify.dev/changelog/market-relationships)

### Market currency mutation removal

*Attribution: `2026-09-shopify-release-notes`.*

Admin GraphQL `2027-01` removes `marketCurrencySettingsUpdate`, `MarketCurrencySettingsUpdatePayload`, `MarketCurrencySettingsUserError`, and `MarketCurrencySettingsUserErrorCode`. Pass currency settings directly in `marketCreate` or `marketUpdate`. [Release note](https://shopify.dev/changelog/removing-marketcurrencysettingsupdate-mutation)

### Return policy profiles by market

*Attribution: `2026-10-shopify-release-notes-1`.*

In Admin GraphQL `2026-10`, use `returnPolicyProfile` or `returnPolicyProfiles` with `read_legal_policies` to retrieve structured return rules. `Market.returnPolicyProfile` returns the direct assignment or null. Use the store's default profile for unassigned markets, filterable with `returnPolicyProfiles(default: true)`. Null `returnRules` means unrestricted returns, and null `editRules` means edit rules are off.

With `write_markets`, assign profiles in `marketCreate` or `marketUpdate`, or remove an assignment in `marketUpdate`. Assign and remove in separate requests, and manage profile contents in the admin. The system-managed EU profile is available to read and reserved for the EU markets it was provisioned for. [Release note](https://shopify.dev/changelog/return-policy-profiles-are-now-available-in-the-graphql-admin-api)

### Shop publication required in managed tax mode

*Attribution: `2026-10-shopify-release-notes-2`.*

In Shopify Tax managed mode, include Shop when publishing to Online Store, Headless, Hydrogen, or Buy Button, including for scheduled or draft assignments and replacement publication lists in `productUpdate`. Remove dependent publications when unpublishing from Shop, and enable Shop `autoPublish` before enabling it on a dependent publication. Dated API versions can repair requests automatically, including by publishing to Shop immediately for a scheduled publication, while `unstable` rejects invalid requests atomically. To create an active product through REST with explicit publication, send `"published": false` and then publish to Shop and the desired channel with `publishablePublish`. [Release note](https://shopify.dev/changelog/managed-mode-for-shopify-tax-is-released)

### Market metafield tie breaking

*Attribution: `2026-11-shopify-release-notes`.*

Across API versions, Storefront API, Liquid, and Functions now resolve a shared metafield from equally specific matching markets using the lowest market handle. Check overlapping markets that relied on the most recently updated value. [Release note](https://shopify.dev/changelog/market-metafields-break-ties-between-equally-specific-markets-by-market-handle)

### Case-insensitive Market.metafields keys

*Attribution: `2026-11-shopify-release-notes`.*

Storefront API `2027-01` makes `Market.metafields(identifiers: ...)` match keys case-insensitively, so requesting `Colour` can now return the stored `colour` key. Compare with `Market.metafield` on your current version before upgrading and use consistent key casing across overlapping markets. [Release note](https://shopify.dev/changelog/market-metafields-matches-keys-in-any-case-as-of-storefront-api-version-2027-01)

## Hydrogen and Oxygen

### Oxygen store eligibility

*Attribution: `developer-api-changelog`.*

Oxygen deployments are available on development stores and stores on trial plans. [Development stores](https://shopify.dev/changelog/oxygen-is-now-available-on-development-stores) · [Trial plans](https://shopify.dev/changelog/oxygen-is-now-available-on-trial-plan-stores)

### UCP on Hydrogen storefront domains

*Attribution: `2026-09-shopify-release-notes`.*

The Hydrogen developer preview can receive Universal Commerce Protocol requests through the storefront’s own domain. [Release note](https://shopify.dev/changelog/hydrogen-developer-preview-update-september-11-2026)

### Hydrogen as a framework-agnostic library

*Attribution: `2026-10-shopify-release-notes-1`.*

Hydrogen `2026-10` can add commerce to an existing JavaScript framework and run on your chosen host. Run `npx @shopify/hydrogen@latest setup` to add it to a project, and run `npx @shopify/hydrogen skills sync` after upgrades to refresh the version-matched skills. React integrations import `createCartComponents` from `@shopify/hydrogen/react` and can select the count with `useCart((cart) => cart.data.totalQuantity)`. [Release note](https://shopify.dev/changelog/hydrogen-2026-10-is-now-available)

### Hydrogen preview account setup and analytics consent

*Attribution: `2026-10-shopify-release-notes-1`.*

The October 2 preview's React Router template includes sign-in and order history, and local HTTPS sets up the Customer Account URLs. Analytics destinations wait for consent and receive earlier events when registered. [Release note](https://shopify.dev/changelog/hydrogen-developer-preview-update-october-2-2026)

## Themes, Liquid, and script tag migration

### Script tag scope and shutdown

*Attribution: `api-contract-2025-current`.*

In `2025-01`, `ONLINE_STORE` is the only valid `ScriptTagInput.displayScope` value and is the default for `scriptTagCreate`. The release notes set August 28, 2025 for Thank you and Order status script-tag deprecation and direct UI customizations to checkout extensions and tracking to web pixels.

*Attribution: `developer-api-changelog`.*

Online Store script tags stop running on March 1, 2027. Replace any storefront behavior that still depends on them before that date. [Release note](https://shopify.dev/changelog/online-store-script-tags-deprecation)

### Liquid block and partial composition

*Attribution: `developer-api-changelog`.*

A Liquid developer preview adds block and partial tags for composing pages from reusable template pieces. [Release note](https://shopify.dev/changelog/developer-preview-liquid-block-and-partial-tags)

### Theme app add-ons

*Attribution: `2026-10-shopify-release-notes-2`.*

In the Partner Dashboard, add a published storefront app built with theme app extensions to a Theme Store listing so merchants can install it with the theme. The same organization must own the app and listing, and each theme can use one listed or unlisted app add-on. [Release note](https://shopify.dev/changelog/introducing-theme-app-add-ons-build-and-bundle-apps-with-your-themes)

## UCP carts, checkout, policies, and retail locations

### Storefront MCP and UCP

*Attribution: `developer-api-changelog`.*

Migrate deprecated Storefront MCP cart calls to UCP Cart MCP. Storefront Catalog MCP now implements UCP as well. [Cart migration](https://shopify.dev/changelog/storefront-mcp-cart-tools-are-being-deprecated-in-favour-of-ucp-cart-mcp) · [Catalog update](https://shopify.dev/changelog/storefront-catalog-mcp-now-implements-ucp)

### Shop MCP checkout

*Attribution: `2026-10-shopify-release-notes-1`.*

Connect to `https://mcp.shop.com` for catalog search without an API key, plus merchant carts and checkout. For Shop Pay completion, sign the shopper in with Shop and obtain confirmation of the total and payment method before calling `complete_checkout`. Poll `get_checkout` for `status: "completed"` with an `order`. Signed-in shoppers can also retrieve their orders and tracking with `search_orders`. [Release note](https://shopify.dev/changelog/add-shopping-and-shop-pay-checkout-to-any-agent-with-shop-mcp)

### UCP consent in Cart and Checkout MCP

*Attribution: `2026-10-shopify-release-notes-1`.*

Negotiate `dev.ucp.shopping.buyer_consent` on UCP `2026-08-25` and use the purposes, descriptions, and policy links returned under `buyer.consent`. Send actual buyer choices on create, update, or complete with `source: "platform"`. When consent is omitted, the store applies its country defaults, with opt-out if the buyer’s country is unknown. On `missing_consent_data`, collect the required contact detail, such as a phone number for SMS opt-in, before retrying completion. [Release note](https://shopify.dev/changelog/checkout-mcp-and-cart-mcp-now-support-ucp-buyer-consent)

### UCP retail location lookup and search

*Attribution: `2026-10-shopify-release-notes-2`.*

On storefront MCP with UCP `2026-08-25`, negotiate `dev.ucp.common.location.search` and `dev.ucp.common.location.lookup` when advertised at `/.well-known/ucp`. `search_locations` accepts a name or city `query`, a buyer-shared `distance.center` with `distance.max` in meters, and up to 10 variant IDs in `filters.items`, all of which must be provisionally available. Use `pagination.cursor` to page through 10 locations by default or up to 250 per request. Split `lookup_locations` into batches of up to 10 distinct IDs to avoid `batch_limit_applied`, and omit `hours`, `amenities`, custom filters, and `serves` to avoid `invalid_input`. [Release note](https://shopify.dev/changelog/discover-a-merchant-s-retail-stores-with-ucp-location-search-and-lookup)

### UCP cart and checkout permalinks

*Attribution: `2026-10-shopify-release-notes-2`.*

For UCP `2026-08-25`, find `dev.ucp.shopping.permalink` at `/.well-known/ucp` and use its `config.endpoint` without capability negotiation. Append `token:quantity` pairs to the path and use query keys such as `buyer/email` and `discounts/codes/0`. Unusable links redirect to `continue_to` when supplied or to the storefront. Use legacy `/cart` links for selling plans, line item properties, cart notes, or cart attributes. [Release note](https://shopify.dev/changelog/cart-and-checkout-permalinks-now-support-ucp-at-buy)

### Store policies and FAQs via UCP

*Attribution: `2026-11-shopify-release-notes`.*

Replace `search_shop_policies_and_faqs` by January 15, 2027 with `ask_business` at `https://{shop-domain}/api/ucp/mcp`, declaring `dev.ucp.common.ask` in the agent profile and passing `meta.ucp-agent.profile` on every request. Use `tools/list` to check availability, send the question in `ask.query` with optional `ask.context`, and read the written answer at `result.structuredContent.answer.plain`. [Release note](https://shopify.dev/changelog/storefront-mcp-policies-and-faqs-tool-is-being-deprecated-in-favor-of-ucp-mcp-ask-tool)

### Physical storefronts in variant availability

*Attribution: `2026-11-shopify-release-notes`.*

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
