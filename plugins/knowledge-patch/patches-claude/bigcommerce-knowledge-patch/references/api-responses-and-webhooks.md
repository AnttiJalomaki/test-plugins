# API Responses and Webhooks

## App setup, credentials, and hosting

### Gadget app migration deadline (batch `2026-11-bigcommerce-release-notes`)

Existing apps hosted on Gadget run through March 31, 2027. New app creation on that service is disabled, and the Developer Portal has removed its Gadget setup and app details links. [Migration options](https://gadget.dev/blog/gadget-wind-down)

### App client secret rotation (batch `2026-11-bigcommerce-release-notes`)

In the app editor, open **App information → Client credentials** and use the refresh icon on **Client Secret**. The old secret expires immediately, so deploy the replacement for new installs and signed-payload verification. Existing installs retain their issued access tokens. [Rotate the client secret](https://docs.bigcommerce.com/developer/docs/integrations/apps/guide/managing-apps-in-dev-portal#rotate-the-client-secret)

### App metafield access scopes (batch `2026-11-bigcommerce-release-notes`)

The Developer Portal’s **Standard** Metafields Access setting omits the metafield OAuth scope, and **Full** adds `store_metafield_write_all`. Reinstall or reauthorize apps that encountered `Invalid scope(s)` because their authorization URL included the literal `Standard`. [Store resource scopes](https://docs.bigcommerce.com/developer/docs/overview/api-fundamentals/api-accounts#store-resource-scopes)

### Single-click app starter and callbacks (batch `1.3.0`)

The tutorial and Quick Start move from `sample-app-nodejs` to `bigcommerce-edu/starter-sc-app-next`, which uses pnpm, Node.js 24, the Next.js App Router, React 19, and BigDesign 5. Register the new starter’s callbacks under `/api/app/*` and set the app origin used for the OAuth `redirect_uri`.

### Starter data modes and credentials storage (batch `1.3.0`)

The starter’s `MOCK`, `STATIC`, and `MULTITENANT` modes let you develop the UI before wiring up authentication. The starter creates a local SQLite credentials store automatically, encrypts stored access tokens, and includes a pluggable Postgres driver and deployment scaffolding for Vercel.

## MCP access and throttling

### Store Management MCP enablement (batch `2026-11-bigcommerce-release-notes`)

Store Management MCP is available in early access for all stores. The owner enables **Management MCP** under **Settings → API and MCP → MCP** and accepts the terms. Access defaults to none, and an administrator grants the needed scopes to each connecting user. [Store Management MCP](https://docs.bigcommerce.com/developer/api-reference/mcp/store-management)

### Store Management MCP addresses and throttling (batch `2026-11-bigcommerce-release-notes`)

Connect to `https://api.bigcommerce.com/mcp` to select a store after signing in, or use `https://api.bigcommerce.com/stores/{store_hash}/mcp` to connect directly to a store the user can access. Both addresses share an allowance per user and per store based on the store plan, and throttled responses report how many seconds to wait and carry `Retry-After`. [Server address](https://docs.bigcommerce.com/developer/api-reference/mcp/store-management#server-address) · [Rate limits](https://docs.bigcommerce.com/developer/api-reference/mcp/store-management#rate-limits)

### Storefront MCP tool availability (batch `2026-11-bigcommerce-release-notes`)

Storefront MCP tools are available to guests, customers, and B2B buyers on every store. B2B Edition adds shopping list and quote tools. [Storefront MCP](https://docs.bigcommerce.com/developer/api-reference/mcp/storefront)

## Cart updates and order management

### External IDs on V2 order creation (batch `2026-11-bigcommerce-release-notes`)

Set `external_id` in the body of `POST /v2/orders` to associate an order with its ID in another system. The field is read-only after creation and including it in `PUT /v2/orders/{order_id}` returns HTTP 400. [Create an Order](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/orders/create-order)

### Cart line item update fields (batch `2026-11-bigcommerce-release-notes`)

A REST cart `line_item` update accepts `quantity`, `list_price`, `name`, `weight`, `dimensions`, `gift_wrapping`, and `product_options`. Send `product_options` with `product_id` to change variant or modifier selections while retaining the line item ID. Set `gift_wrapping` to null to remove wrapping and read it back as `giftWrapping`. Update custom items and gift certificates using singular `custom_item` or `gift_certificate` objects. Plural array keys return HTTP 422. [Update Cart Line Item](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/carts/items/update-cart-line-item)

### Pick list quantities after manual order edits (batch `2026-11-bigcommerce-release-notes`)

Changing a parent product’s quantity in the control panel now applies the resulting quantity once to its picked product. Read the corrected `quantity` from `GET /v2/orders/{order_id}/products`, and account for previously edited orders retaining their saved quantities.

### No shipping method on manual orders (batch `2026-11-bigcommerce-release-notes`)

Select **None** in the new manual order experience to add a zero-cost custom method named `No Shipping Method`. The order still requires a shipping address. For a draft order, the shopper sees that method at checkout and on the resulting order.

## UCP profiles, discounts, and webhooks

### UCP version negotiation and webhook profiles (batch `2026-11-bigcommerce-release-notes`)

UCP `2026-08-25` is rolling out alongside `2026-04-08`. Over REST and MCP, checkout, cart, order, validation, and error shapes follow `ucp.version` in the platform profile referenced by the `UCP-Agent` header. The newer profile uses `keys` for signing keys and includes `multi_destination` and `method_combinations` in fulfillment configuration.

Where the new version is served, `/.well-known/ucp` describes it and lists the earlier profile under `ucp.supported_versions`. Fetch either profile via `/.well-known/ucp/<version>`. Order webhooks retain the checkout’s version and are signed against that version’s profile. A version the store cannot serve returns `version_unsupported` before checkout creation. [UCP specification](https://ucp.dev/2026-08-25/specification/overview/)

### UCP order and completed checkout discounts (batch `2026-11-bigcommerce-release-notes`)

As the discount fields roll out, UCP orders and order webhooks include negative `discount` and `items_discount` totals for order-level and item-level discounts. `fulfillment` is reported before shipping discounts, which are counted in discount totals, and completing a checkout preserves its `discounts` and line-item `items_discount` totals. Discount totals are present only for orders whose discount details were recorded.

### UCP abandoned cart eligibility (batch `2026-11-bigcommerce-release-notes`)

Carts created through UCP checkout are excluded from abandoned-cart tracking and its reminder emails.

## Payment methods and stored instruments

### Wero checkout (batch `2026-11-bigcommerce-release-notes`)

Enable Wero in the Stripe dashboard’s payment methods during its public preview. It appears on EUR checkouts with a billing country of Belgium, France, Germany, Luxembourg, or the Netherlands. Shoppers approve via their banking app, the payment stays pending until confirmation, and full and partial refunds are supported. [Wero documentation](https://docs.stripe.com/payments/wero)

### Apple Pay with Worldpay Access (batch `2026-11-bigcommerce-release-notes`)

Configure Apple Pay on the Worldpay Access profile in the control panel to offer it on the cart, quick cart, and checkout. Disconnecting the profile also disables Apple Pay.

### Google Pay eligibility for Croatian Stripe stores (batch `2026-11-bigcommerce-release-notes`)

Stores with Croatia as their default country can enable Google Pay on the Stripe OCS and Stripe UPE integrations.

### Adyen iDEAL cancellation code (batch `2026-11-bigcommerce-release-notes`)

When the shopper cancels an iDEAL payment processed through Adyen, checkout receives `transaction_cancelled`. Handle that result as a shopper cancellation.

### Stored instrument type errors (batch `2026-11-bigcommerce-release-notes`)

As the change rolls out, a vault request with an instrument type the payment method cannot store returns HTTP 422 with `unsupported_instrument_type`. The message identifies the payment method, submitted type, and supported types. [Stored instruments](https://docs.bigcommerce.com/developer/docs/admin/checkout-and-cart/payments/stored-instruments)

## Tax integration dates

### Tax Provider API operation date (batch `2026-11-bigcommerce-release-notes`)

Use `operation_date` for the ISO 8601 date when an estimate, commit, adjust, or void was triggered. Estimate, commit, and adjust expose it in `QuoteRequest`, and void now sends a `VoidRequest` body carrying it. Both `operation_date` and `transaction_date` use UTC or the store timezone depending on provider preference. [Adjust tax quote](https://docs.bigcommerce.com/developer/api-reference/rest/integrations/tax-provider/adjust-tax-quote) · [Void tax quote](https://docs.bigcommerce.com/developer/api-reference/rest/integrations/tax-provider/void-tax-quote)

### Store timezone for Avalara transaction dates (batch `2026-11-bigcommerce-release-notes`)

Since November 9, the Avalara integration sends order transaction dates in the configured store timezone, so tax-rule effective dates apply using the store’s local date and time.

## Channels, geography, and customer administration

### Sales channel state on app uninstall (batch `2026-11-bigcommerce-release-notes`)

A channel in `requires_action` can open its sales-channel app. Uninstalling that app now moves its `requires_action` channels to `disconnected`.

### Geography API pagination (batch `2026-11-bigcommerce-release-notes`)

List States, List Countries, and List Country’s States default to 50 results and return HTTP 413 when `limit` exceeds 250. List States covers all countries in ID order, so its first default page contains only US states. Use `page` and `limit` to retrieve subsequent pages. [List States](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/geography/states/get-states)

### Bulk customer group assignment (batch `2026-11-bigcommerce-release-notes`)

On the new **View Customers** page, **Add to group** applies to the full selection in one action, including a full page of up to 100 customers. [Modern Customer Management](https://support.bigcommerce.com/s/article/Modern-Customer-Management)

### Customer password validation in the control panel (batch `2026-11-bigcommerce-release-notes`)

As the change rolls out, **Add Customer** and **Edit Customer** block saves when the password fails the store’s shopper complexity rules under **Settings → Security & Privacy**.

### B2B Edition staff support access (batch `2026-11-bigcommerce-release-notes`)

As the change rolls out, platform support staff who open B2B Edition receive a dedicated support role independent of **Default Role for New System Users** and are excluded from the System Users and Roles lists and the system user limit. Previously created staff system users retain their existing records.
