---
name: bigcommerce-knowledge-patch
description: BigCommerce
version: null
license: MIT
metadata:
  author: Nevaberry
---


# BigCommerce compatibility guidance

Load this skill when implementing or updating BigCommerce storefronts, checkout,
B2B workflows, Catalyst deployments, or app integrations. Use the references for
complete field lists, examples, and product-specific conditions.

## Reference index

| Reference | Topics |
| --- | --- |
| [B2B and pricing](references/b2b-and-pricing.md) | Company addresses, quote pricing and drafts, shopping lists, Buyer Portal, support access, promotions, price lists |
| [Customer Segmentation REST responses](references/customer-segmentation.md) | Bulk customer group assignment, control-panel password validation, Geography REST pagination |
| [Payments and checkout](references/payments-and-checkout.md) | Payment wallets, vaulting, checkout themes, cart edits, order fields, UCP, tax dates |
| [Storefront GraphQL and Stencil](references/storefront-and-stencil.md) | GraphQL orders and search, Stencil localization and failures, catalog and inventory, Catalyst, CLI and hosting, apps, MCP, labs |

## Breaking changes, migrations, and validation

### Catalyst redirects and hosting entry points

In Catalyst 1.11.0, move imports of `redirect` and `permanentRedirect` from
`~/i18n/routing` to `~/i18n/navigation-server` and await calls to both functions.
Catalyst also removes `i18n/locales.ts`.

In Catalyst CLI 1.6.0, older projects can keep using `middleware.ts`.
If `catalyst upgrade` brings back `proxy.ts` alongside it, move any custom
middleware into `proxy.ts` before accepting the deletion prompt.
The upgrade now stages removals of `middleware.ts` and `instrumentation.ts`.

### Explicit environment files

With Catalyst CLI 1.6.0, passing `--env-path` makes build and deploy use that file
as their only environment file; deploy ships its variables even with `--prebuilt`.
The usual `.env.local` and `.env` files are excluded from both the build and worker
runtime. Precedence is `--secret`, then `--env-path`, then values saved with
`catalyst env add`; the CLI lists which saved keys the file overrides.

```sh
catalyst deploy --env-path .env.production
```

### App credentials and authorization

In the app editor, use **App information → Client credentials → Client Secret**
and its refresh icon. The old secret expires immediately, so deploy the replacement
for new installs and signed-payload verification. Existing installs retain their
issued access tokens.

The Developer Portal's **Standard** Metafields Access setting omits the metafield
OAuth scope; **Full** adds `store_metafield_write_all`. Reinstall or reauthorize
apps that encountered `Invalid scope(s)` because their authorization URL included
the literal `Standard`.

### Deprecated filters, image formats, and app hosting

Use `CompanyAddressFiltersInput.searchTerm` for free-text search on
`customer.activeCompany.addresses`. If both filters are sent, `searchTerm` wins.
The deprecated `searchQuery` has no removal date yet.

Starting November 9, the API and control panel are rolling out rejection of WBMP
and XBM uploads for products and variants. Use BMP, GIF, JPEG, PNG, or WebP.

Existing apps hosted on Gadget run through March 31, 2027. New app creation on
that service is disabled, and the Developer Portal has removed its Gadget setup
and app details links.

If you copied the earlier BODL analytics example, rename `subscribeOnBodlEvents`
and its call sites to an app-specific name such as `subscribeMyAppToBodlEvents`.
The native GA4 integration uses `subscribeOnBodlEvents`.

### Order and promotion validation

Set `external_id` in `POST /v2/orders` to associate an order with an external ID.
It is read-only after creation; including it in `PUT /v2/orders/{order_id}`
returns HTTP 400.

Promotions API create and update return HTTP 422 for `start_date` at or after
`2038-01-19T03:14:07+00:00`. Later `end_date` values are saved at that cutoff.
A rule `condition` with a `customer` key returns 422 with
`Not a supported condition: customer`. Supported conditions are `cart`, `and`,
`or`, and `not`.

## Cart, checkout, and order workflows

### Cart line item changes

A REST cart `line_item` update accepts `quantity`, `list_price`, `name`, `weight`,
`dimensions`, `gift_wrapping`, and `product_options`. Send `product_options` with
`product_id` to change variant or modifier selections while retaining the line item ID.
Set `gift_wrapping` to null to remove wrapping and read it back as `giftWrapping`.
Use singular `custom_item` or `gift_certificate` objects for those updates;
plural array keys return HTTP 422.

### Payment wallet conditions

Wero is in public preview: enable it in the Stripe dashboard's payment methods.
It appears on EUR checkouts with a billing country of Belgium, France, Germany,
Luxembourg, or the Netherlands. Payment stays pending until confirmation.

For Catalyst requests, Storefront GraphQL `paymentWallets` omits Google Pay and
Amazon Pay. Supported wallets such as PayPal remain available to Catalyst storefronts.
An Adyen iDEAL shopper cancellation returns `transaction_cancelled` to checkout;
handle that result as a shopper cancellation.

### Checkout themes and backorders

Hosted checkout takes its text and styling from the theme assigned to the headless
channel. The checkout reference links the channel-specific **My Themes** guide.

Backorder messaging is generally available across product pages, the cart,
checkout, and order confirmation. Storefront Cart and Checkout REST responses
expose `stockPosition` on physical and digital line items, with `quantityOnHand`,
`quantityBackordered`, `quantityOutOfStock`, and `backorderMessage`.
The storefront reference includes inventory settings and other backorder API fields.

### UCP versions and recorded discounts

UCP `2026-08-25` is rolling out alongside `2026-04-08`. Over REST and MCP,
checkout, cart, order, validation, and error shapes follow `ucp.version` in the
platform profile referenced by `UCP-Agent`. Order webhooks retain the checkout's
version and are signed against that version's profile. An unsupported version
returns `version_unsupported` before checkout creation.

As the discount fields roll out, UCP orders and order webhooks include negative
`discount` and `items_discount` totals. Discount totals are present only for orders
whose discount details were recorded. Carts created through UCP checkout are
excluded from abandoned-cart tracking and its reminder emails.

## B2B and customer workflows

### Catalog-priced quotes

To have `quoteCreate` calculate and save prices, omit `subtotal`, `discount`, and
`grandTotal` on `quoteData`, and `basePrice`, `discount`, and `offeredPrice` on every
`productList` item. This mode requires a nonempty list of valid catalog products
or variants and returns saved prices for the shopper's customer group, channel,
and currency, including bulk pricing and tax. Supplied prices are subject to
store-configured validation.

### Shopping list validation

Shopping list queries and mutations are rolling out `errors[].extensions.code`.
On `shoppingLists`, `customerShoppingLists`, and their `products` fields, keep
`first` and `last` within 0–50 and `offset` nonnegative, omit `offset` with `before`,
and use a nonnegative `after` cursor. When paired with `offset`, the cursor must
also be decodable. Item quantities outside 0–1,000,000 now produce a GraphQL error
with a `path` in an HTTP 200 response.

### Customer groups and geography

On the new **View Customers** page, **Add to group** applies to the full selection
in one action, including a full page of up to 100 customers.
List States, List Countries, and List Country's States default to 50 results and
return HTTP 413 when `limit` exceeds 250. Use `page` and `limit` for subsequent pages.

## Storefront and deployment workflows

### Locales and Stencil failure handling

In Catalyst 1.10.1 customized routes, call `setRequestLocale` before fetching page
data in `generateMetadata` so regeneration caches content in the correct language.
On multilingual Stencil storefronts, active-language `pageTitle` and
`metaDescription` render in the page's title and description metadata;
the phased rollout starts August 31, 2026.

When product search fails, Stencil category pages return an uncached HTTP 503 with
`Retry-After` and expose `category.search_error`. When facet data fails, the page
renders products and pagination without the sidebar and still applies URL filters.

### Storefront order queries

Use the optional `sortBy` argument on `customer.orders` with `CREATED_AT_NEWEST`,
`CREATED_AT_OLDEST`, or `ID_DESCENDING`. Select `BaseOrder.promotions` on `Order`
or `OrderWithPayments` for promotions; orders predating discount recording return
an empty list. Use the stable `status.value`, such as `COMPLETED`, for order logic.

### CLI credentials, DNS, and logs

`catalyst create` saves initial authentication credentials to `.bigcommerce/project.json`
on every scaffold. Commerce Hosting setup in `catalyst deploy` merges into that file,
preserving the `env` block, persisted `apiHost`, and stored credentials.
Save `catalyst domains add` output for DNS setup: it returns A and CNAME values
only when the domain is added, including with `--wait`.
`catalyst logs tail --format request` includes requests that emitted no log messages.

### MCP access

Store Management MCP is in early access for all stores. The owner enables
**Management MCP** under **Settings → API and MCP → MCP** and accepts the terms.
Access defaults to none; an administrator grants needed scopes to each connecting user.
Connect to `https://api.bigcommerce.com/mcp` to select a store after signing in, or
`https://api.bigcommerce.com/stores/{store_hash}/mcp` for a store the user can access.
Both addresses share an allowance per user and per store based on the store plan;
throttled responses report how many seconds to wait and carry `Retry-After`.
Storefront MCP tools are available to guests, customers, and B2B buyers on every
store; B2B Edition adds shopping list and quote tools.
