---
name: bigcommerce-knowledge-patch
description: BigCommerce
version: null
license: MIT
metadata:
  author: Nevaberry
---


# BigCommerce Knowledge Patch

Load this skill when changing BigCommerce storefronts, themes, APIs, apps, or
integrations. Use the topic references for complete field lists, conditions,
examples, and product-specific behavior.

## Reference index

| Reference | Topics |
| --- | --- |
| [API Responses and Webhooks](references/api-responses-and-webhooks.md) | App starters, credentials, Gadget hosting, MCP access, REST carts and orders, UCP profiles and webhooks, payments, tax dates, geography, customer administration |
| [Catalog Pricing](references/catalog-pricing.md) | Image formats, category cleanup, backorders, inventory operations, price snapshots and deletion, B2B quotes, combo promotions and validation |
| [GraphQL Schema](references/graphql-schema.md) | Company addresses, order sorting and statuses, order prices and promotions, shopping list errors and channels, display currency, search pagination |
| [Storefront and Themes](references/storefront-and-themes.md) | Catalyst routing, runtime, hosting and CLI, Stencil localization and failures, checkout themes, wallets, widgets, Makeswift, analytics, Buyer Portal, Brand Agent, labs |

## Breaking changes, deprecations, and migrations

### Catalyst redirect imports

In Catalyst 1.11.0, move `redirect` and `permanentRedirect` imports from
`~/i18n/routing` to `~/i18n/navigation-server` and await both functions.
Catalyst also removes `i18n/locales.ts`.

```ts
import { redirect, permanentRedirect } from '~/i18n/navigation-server';
```

### Company address search

Use `CompanyAddressFiltersInput.searchTerm` for free-text search on
`customer.activeCompany.addresses`. If both filters are sent, `searchTerm`
wins. The deprecated `searchQuery` has no removal date yet.

### App credentials and hosting

In **App information → Client credentials**, the refresh icon on **Client Secret**
rotates the secret. The old secret expires immediately, so deploy the replacement
for new installs and signed-payload verification. Existing installs retain their
issued access tokens.

The Developer Portal's **Standard** Metafields Access setting omits the metafield
OAuth scope; **Full** adds `store_metafield_write_all`. Reinstall or reauthorize
apps whose authorization URL included literal `Standard` and caused `Invalid scope(s)`.

Existing Gadget-hosted apps run through March 31, 2027. New app creation on that
service is disabled, and the Developer Portal has removed its Gadget setup and
app details links.

### Analytics names and catalog image formats

If you copied the earlier BODL example, rename `subscribeOnBodlEvents` and its
call sites to an app-specific name such as `subscribeMyAppToBodlEvents`.
The native GA4 integration uses `subscribeOnBodlEvents`.

Starting November 9, the API and control panel are rolling out rejection of WBMP
and XBM uploads for products and variants. Use BMP, GIF, JPEG, PNG, or WebP.

### REST write constraints

Set `external_id` on `POST /v2/orders` to associate an external order ID.
It is read-only after creation; including it in `PUT /v2/orders/{order_id}`
returns HTTP 400.

For cart updates, send `product_options` with `product_id` to change selections
while retaining the line item ID. Set `gift_wrapping` to null to remove wrapping;
read it as `giftWrapping`. Use singular `custom_item` and `gift_certificate`
objects for those updates; plural array keys return HTTP 422.

Promotions create and update return HTTP 422 for `start_date` at or after
`2038-01-19T03:14:07+00:00`. Later `end_date` values are saved at that cutoff.
A rule `condition` with `customer` returns 422 with
`Not a supported condition: customer`; supported conditions are `cart`, `and`,
`or`, and `not`.

## Catalyst deployment and localization

### Hosting upgrades and environment files

In Catalyst CLI 1.6.0, Storefront Hosting bundles `proxy.ts` directly with
`@opennextjs/cloudflare` 1.20.15, and `catalyst build` defaults to Wrangler 4.156.0.
Older projects can keep `middleware.ts`. If `catalyst upgrade` brings back
`proxy.ts` alongside it, move custom middleware into `proxy.ts` before accepting
the deletion prompt. The upgrade stages removals of `middleware.ts` and
`instrumentation.ts`.

In Catalyst 1.14.0, `instrumentation.ts` routes spans from Next.js and
`~/lib/otel/tracer` to Workers tracing on the Workers runtime. Catalyst CLI 1.6.0
preserves `instrumentation.ts` and `@vercel/otel` during Storefront Hosting setup
when the hook already routes spans there.

When `--env-path` is passed, build and deploy use it as their only environment
file. Deploy ships its variables even with `--prebuilt`; `.env.local` and `.env`
are excluded from both build and worker runtime. Precedence is `--secret`, then
`--env-path`, then values saved with `catalyst env add`. The CLI lists saved keys
overridden by the file.

```sh
catalyst deploy --env-path .env.production
```

`catalyst domains add` prints A and CNAME values, including with `--wait`.
Save the output for DNS setup: the command returns the values only when adding
the domain. `catalyst deploy` reconnects when the status stream drops and reports
success after deployment completes.

### Locale caching and security

In Catalyst 1.10.1 customized routes, call `setRequestLocale` before fetching
page data in `generateMetadata` so regeneration caches the correct language.
Product, category, and brand pages keep their requested locale after incremental
static regeneration.

Catalyst 1.11.0 reads merchant-configured locale subfolders at runtime and caches
them in KV. Localized URLs can resolve without redeployment when build-time
locale data was incomplete. Its in-memory KV entries expire after 60 seconds,
allowing later reads to pick up shared KV updates; capacity is 4,096 entries.

Catalyst 1.14.0 upgrades Next.js to 16.4.3 to address the `next/og` vulnerability
CVE-2026-94545. Native hosting supports incremental static regeneration
revalidation, and `revalidateTag` invalidates tagged regional-cache responses.

## Pricing, inventory, and GraphQL

### Catalog-priced B2B quotes

For `quoteCreate` to calculate and save prices, omit `subtotal`, `discount`, and
`grandTotal` on `quoteData`, and `basePrice`, `discount`, and `offeredPrice` on
every `productList` item. This requires a nonempty list of valid catalog products
or variants. Saved prices reflect the shopper's customer group, channel, and
currency, including bulk pricing and tax. Supplied prices are subject to
store-configured validation.

### Backorders and order prices

Backorder messaging is generally available on product pages, the cart, checkout,
and order confirmation. Storefront Cart and Checkout REST responses expose
`stockPosition` on physical and digital line items, with `quantityOnHand`,
`quantityBackordered`, `quantityOutOfStock`, and `backorderMessage`.

Storefront GraphQL `unitPrice` on physical and digital order line items is before
product-based discounts. Tax inclusion follows the order's tax display setting.
Use `status.value`, such as `COMPLETED`, for logic. On stores without a
multilingual storefront, `status.label` returns the storefront-language name for
default statuses as the fix rolls out; custom statuses use the saved label.

### Shopping list validation and channel assignment

B2B shopping list queries and mutations are rolling out `errors[].extensions.code`
with codes `400`, `403`, `404`, `429`, and `500`. A missing list on a single-list
query returns `null`. Item quantities outside 0–1,000,000 produce a GraphQL error
with a `path` in an HTTP 200 response.

On `shoppingLists`, `customerShoppingLists`, and their `products` fields, keep
`first` and `last` within 0–50 and `offset` nonnegative. Omit `offset` with `before`;
use a nonnegative `after` cursor, also decodable when paired with `offset`.

As the change rolls out, `customerShoppingListsCreate` uses the default channel
when `channelId` is omitted, null, or 0. Single-channel stores always use the
default. Multi-storefront stores use the specified enabled channel or create an
unassigned list when the supplied ID is unknown or disabled.

## Storefront themes and wallets

Stencil cart and Quick View option labels use saved `items[].options[].name`.
If a cart created with explicit `locale` via `POST /v3/carts` is opened through a
`redirect_urls` link in another language, `{{name}}` follows the cart's locale.
Hosted checkout takes its text and styling from the headless channel's assigned
theme; the storefront reference links the channel-specific theme-file guide.

When Stencil category product search fails, the page returns an uncached HTTP 503
with `Retry-After` and exposes `category.search_error`. Facet failure still renders
products and pagination without the sidebar and still applies URL filters.

For Catalyst requests, Storefront GraphQL `paymentWallets` omits Google Pay and
Amazon Pay; supported wallets such as PayPal remain available. For stores using
Stripe's vault-all-wallet-payments setting, affected Apple Pay or Google Pay
buttons are receiving a card-saving notice. In custom Stencil cart and mini cart
templates, treat the extra `additional_checkout_buttons` entry as notice content
when counting or styling entries.

## MCP access and UCP webhooks

Store Management MCP is in early access for all stores. The owner enables
**Management MCP** under **Settings → API and MCP → MCP** and accepts the terms.
Access defaults to none; an administrator grants needed scopes to each user.

Use `https://api.bigcommerce.com/mcp` to select a store after signing in, or
`https://api.bigcommerce.com/stores/{store_hash}/mcp` to connect directly to a
store the user can access.
Both share an allowance per user and per store based on the store plan;
throttled responses report seconds to wait and carry `Retry-After`.
Storefront MCP is available to guests, customers, and B2B buyers on every store;
B2B Edition adds shopping list and quote tools.

Over REST and MCP, UCP checkout, cart, order, validation, and error shapes follow
`ucp.version` in the platform profile referenced by `UCP-Agent`. Order webhooks
retain the checkout's version and are signed against that version's profile.
An unserved version returns `version_unsupported` before checkout creation.
Carts created through UCP checkout are excluded from abandoned-cart tracking
and its reminder emails.
