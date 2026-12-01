# Storefront GraphQL and Stencil

## Storefront GraphQL orders, currency, and search

### Storefront GraphQL customer order sorting

*Source batch: `developer-release-notes`.*

The optional `sortBy` argument on `customer.orders` takes a `CustomerOrdersSortInput` enum. Use `CREATED_AT_NEWEST` or `CREATED_AT_OLDEST` to sort by creation date, or `ID_DESCENDING` to sort by descending order ID. [Storefront GraphQL Orders](https://developer.bigcommerce.com/developer/docs/storefront/guides/graphql-storefront-api/orders)

```graphql
query {
  customer {
    orders(sortBy: CREATED_AT_NEWEST) {
      __typename
    }
  }
}
```

### Promotions on Storefront GraphQL orders

*Source batch: `2026-11-bigcommerce-release-notes`.*

Select `BaseOrder.promotions` on `Order` or `OrderWithPayments` to read `entityId`, `displayName`, `priority`, any `couponCode`, and the discounts with their amounts, types (`AUTOMATIC`, `COUPON`, `MANUAL`), targets (`ORDER`, `PRODUCT`, `SHIPPING`), and allocations to line items or shipping consignments. Orders predating discount recording return an empty list. [Order promotions schema](https://docs.bigcommerce.com/developer/api-reference/graphql/storefront/queries/site#fields.body.order.promotions)

### Storefront GraphQL order line item prices

*Source batch: `2026-11-bigcommerce-release-notes`.*

Query `unitPrice` on physical or digital line items in shipping, pickup, and download consignments through `site.order` or `customer.orders`. It is the price before product-based discounts and includes or excludes tax according to the order’s tax display setting. [Order line item schema](https://docs.bigcommerce.com/developer/api-reference/graphql/storefront/queries/site#fields.body.order.consignments.shipping.edges.node.lineItems.edges.node.unitPrice)

### Localized Storefront GraphQL order statuses

*Source batch: `2026-11-bigcommerce-release-notes`.*

On stores without a multilingual storefront, `status.label` now returns the storefront-language name for default statuses as the fix rolls out. For custom statuses it returns the saved label. Use the stable `status.value` such as `COMPLETED` for logic. [Customer orders schema](https://docs.bigcommerce.com/developer/api-reference/graphql/storefront/queries/customer#fields.body.orders)

### Storefront GraphQL display currency

*Source batch: `2026-11-bigcommerce-release-notes`.*

On `POST /graphql`, `@shopperPreferences(displayCurrencyCode:)` sets the currency across the request as the fix rolls out. Prices use that currency, and the cart and shopper session receive the same canonical code.

```graphql
query @shopperPreferences(displayCurrencyCode: "EUR") {
  site {
    product(entityId: 77) {
      prices {
        price {
          value
          currencyCode
        }
      }
    }
  }
}
```

### Storefront GraphQL relevance pagination

*Source batch: `2026-11-bigcommerce-release-notes`.*

As the fix rolls out, a `searchProducts` query sorted by `RELEVANCE` and paged with `after` returns each matching product once across the result pages.

## Stencil localization, category failures, and widgets

### Localized Stencil product SEO

*Source batch: `1.3.0`.*

On multilingual Stencil storefronts, the shopper’s active-language `pageTitle` renders in `<title>` and the matching `metaDescription` renders in `<meta name="description">`. The phased rollout starts August 31, 2026.

### Stencil cart option labels

*Source batch: `developer-release-notes`.*

The Stencil cart page and Quick View read option and modifier labels from the cart’s saved `items[].options[].name` values. When a cart created with an explicit `locale` via `POST /v3/carts` is opened through a `redirect_urls` link in another storefront language, `{{name}}` follows the cart’s locale.

### Stencil category failure handling

*Source batch: `2026-11-bigcommerce-release-notes`.*

When product search fails, Stencil category pages return an uncached HTTP 503 with `Retry-After` and expose `category.search_error` so themes can render an error in the product grid. When facet data fails, the page renders products and pagination without the sidebar and still applies filters in the URL. If price or unit lookups fail, it omits unavailable prices and uses the store’s configured measurement units. [Stencil category context](https://docs.bigcommerce.com/developer/docs/storefront/stencil/themes/context/object-reference/schemas#category)

### Widget template development and placement

*Source batch: `2026-11-bigcommerce-release-notes`.*

Widget Builder supports creating, previewing, and publishing Stencil widget templates locally. Programmatic widget placement is specific to Page Builder. [Widgets in Stencil](https://docs.bigcommerce.com/developer/learn/courses/widgets-rest-api/overview/course-overview)

## Catalog, inventory, and category lifecycle

### Backorder settings and API fields

*Source batch: `developer-release-notes`.*

Backorder messaging is generally available across product pages, the cart, checkout, and order confirmation. [Backorders guide](https://developer.bigcommerce.com/developer/docs/admin/catalog-and-inventory/backorders)

- `GET` and `PUT /v3/settings/inventory` expose `show_quantity_on_backorder`, `show_backorder_message`, `show_backorder_availability_prompt`, `backorder_availability_prompt`, `show_default_shipping_expectation_prompt`, `default_shipping_expectation_prompt`, and `show_quantity_on_hand`.
- V3 Inventory item and location data expose `backorder_limit`, `backorder_message`, and `qty_backordered`. Inventory settings updates accept `backorder_limit`.
- V2 Orders line items expose `quantity_backordered`.
- Storefront Cart and Checkout REST responses expose `stockPosition` on physical and digital line items, with `quantityOnHand`, `quantityBackordered`, `quantityOutOfStock`, and `backorderMessage`.
- Storefront GraphQL exposes backorder display settings and backorder data on product and variant inventory, cart line items, and orders.

### Catalog product and variant image formats

*Source batch: `2026-11-bigcommerce-release-notes`.*

Starting November 9, the API and control panel are rolling out rejection of WBMP and XBM uploads for products and variants. Use BMP, GIF, JPEG, PNG, or WebP for these images. [Create a product image](https://docs.bigcommerce.com/developer/api-reference/rest/admin/catalog/products/images/create-product-image)

### Filtered bulk inventory edits and exports

*Source batch: `2026-11-bigcommerce-release-notes`.*

As the Unified Product List change rolls out, **Select all** with search or filters active limits **Edit inventory** and **Inventory** export to matching products. The editor saves one page at a time, and the export includes matching products’ variants. [Multi-location inventory import and export](https://support.bigcommerce.com/s/article/Importing-and-Exporting-Multi-Location-Inventory)

### Channel and category deletion cleanup

*Source batch: `developer-release-notes`.*

As the cleanup rolls out, terminating a channel deletes any category tree assigned exclusively to it, including the tree’s categories, URLs, and images. Deleting categories individually or in bulk also deletes their customer group restrictions and translation or override values.

## Catalyst navigation, locale, and cache behavior

### Catalyst 1.11.0 redirect migration

*Source batch: `1.3.0`.*

Move imports of `redirect` and `permanentRedirect` from `~/i18n/routing` to `~/i18n/navigation-server` and await calls to both functions. Catalyst also removes `i18n/locales.ts`.

```ts
import { redirect, permanentRedirect } from '~/i18n/navigation-server';
```

### Catalyst 1.10.1 localized content after ISR

*Source batch: `1.3.0`.*

Product, category, and brand pages keep their requested locale after incremental static regeneration. In customized routes, call `setRequestLocale` before fetching page data in `generateMetadata` so regeneration caches content in the correct language.

### Catalyst 1.11.0 runtime locale routing

*Source batch: `1.3.0`.*

Catalyst now reads merchant-configured locale subfolders such as `/fr-fr` and `/es-es` at runtime and caches them in KV. Localized URLs can resolve without a redeploy when locale data was incomplete at build time.

### Catalyst 1.11.0 in-memory KV defaults

*Source batch: `1.3.0`.*

In-memory KV entries expire after 60 seconds, so subsequent reads can pick up updates from the shared KV store. The layer holds up to 4,096 entries, up from 500.

## Catalyst storefront rendering and sessions

### Catalyst 1.11.0 inventory and backorder display

*Source batch: `1.3.0`.*

Product pages disable Add to Cart and show an error when the requested quantity exceeds the available-to-sell quantity. The cart displays “ready to ship” only when part of a line item is backordered.

### Catalyst 1.14.0 pick list items in the cart

*Source batch: `2026-11-bigcommerce-release-notes`.*

The cart nests picked products under the parent line item and shows the pick list option label and the picked product’s selected options. A nested quantity is shown only when it differs from the parent’s. [Catalyst 1.14.0 release notes](https://docs.bigcommerce.com/developer/docs/storefront/catalyst/release-notes/1-14-0)

### Catalyst 1.14.0 category facets and session redirects

*Source batch: `2026-11-bigcommerce-release-notes`.*

On brand and search pages, selecting a parent category facet includes products assigned only to its subcategories. Server actions such as Add to Cart now follow the sign-out redirect when the session is invalidated. [Catalyst 1.14.0 release notes](https://docs.bigcommerce.com/developer/docs/storefront/catalyst/release-notes/1-14-0)

### Catalyst 1.11.0 session and consent cookies

*Source batch: `1.3.0`.*

Logout deletes session cookies. Consent-gated cookies work when store-level cookie consent is disabled.

### Catalyst 1.11.0 registration address fields

*Source batch: `1.3.0`.*

Account registration hides State/Province for countries without states or provinces.

### Catalyst 1.11.0 product social images

*Source batch: `1.3.0`.*

Product `og:image` metadata drops the unfetchable placeholder URL.

### Catalyst 1.10.1 promotion callouts

*Source batch: `1.3.0`.*

Promotion callouts use Storefront Kit’s built-in `warning` variant. Catalyst bumps `storefront-kit` to `^0.32.3` so its stylesheet imports under Turbopack.

## Catalyst security dependencies

### Catalyst 1.10.1 Next.js security update

*Source batch: `1.3.0`.*

Catalyst 1.10.1 upgrades Next.js from 16.2.6 to 16.2.11 for the July 2026 security fixes.

### Catalyst 1.14.0 Next.js dependency

*Source batch: `2026-11-bigcommerce-release-notes`.*

Catalyst 1.14.0 upgrades Next.js to 16.4.3 to address the `next/og` vulnerability CVE-2026-94545. [Catalyst 1.14.0 release notes](https://docs.bigcommerce.com/developer/docs/storefront/catalyst/release-notes/1-14-0)

## Catalyst CLI, deployment, and hosting

### Catalyst CLI 1.6.0 proxy entry point

*Source batch: `2026-11-bigcommerce-release-notes`.*

Storefront Hosting setup bundles `proxy.ts` directly with `@opennextjs/cloudflare` 1.20.15, and `catalyst build` defaults to Wrangler 4.156.0. Older projects can keep using `middleware.ts`. If `catalyst upgrade` brings back `proxy.ts` alongside it, move any custom middleware into `proxy.ts` before accepting the deletion prompt. The upgrade now stages removals of `middleware.ts` and `instrumentation.ts`. [Catalyst CLI reference](https://docs.bigcommerce.com/developer/docs/storefront/catalyst/reference/cli)

### Catalyst CLI 1.6.0 environment-file precedence

*Source batch: `2026-11-bigcommerce-release-notes`.*

When you pass `--env-path`, build and deploy use that file as their only environment file, and deploy ships its variables even with `--prebuilt`. The usual `.env.local` and `.env` files are excluded from both the build and worker runtime. Precedence is `--secret`, then `--env-path`, then values saved with `catalyst env add`, and the CLI lists which saved keys the file overrides. [Catalyst deploy reference](https://docs.bigcommerce.com/developer/docs/storefront/catalyst/reference/cli#deploy)

```sh
catalyst deploy --env-path .env.production
```

### Catalyst dependency upgrades

*Source batch: `1.3.0`.*

`catalyst upgrade` merges changes to `@bigcommerce/catalyst*` dependency versions along with other `package.json` changes. Projects using `workspace:^` receive an opt-in prompt to switch to published versions.

### Catalyst CLI 1.3.0 plural resource commands

*Source batch: `1.3.0`.*

Use `catalyst projects` and `catalyst channels`. Singular forms of all resource commands still work as aliases.

### DNS records on domain creation

*Source batch: `1.3.0`.*

`catalyst domains add` prints the A and CNAME values and identifies which records to publish, including when you pass `--wait`. Save the output for DNS setup because the command returns the values only when the domain is added.

### Project credentials after creation

*Source batch: `1.3.0`.*

`catalyst create` now saves the initial authentication credentials to the new project’s `.bigcommerce/project.json` on every scaffold, so subsequent commands can reuse them.

### Project configuration during deployment

*Source batch: `1.3.0`.*

Commerce Hosting setup in `catalyst deploy` merges into the existing `.bigcommerce/project.json`, preserving the `env` block, persisted `apiHost`, and stored credentials.

### Catalyst CLI 1.6.0 deployment status

*Source batch: `2026-11-bigcommerce-release-notes`.*

`catalyst deploy` reconnects when the deployment status stream drops and reports success after deployment completes. [Catalyst CLI reference](https://docs.bigcommerce.com/developer/docs/storefront/catalyst/reference/cli)

### Catalyst CLI 1.6.0 checkout URL retention

*Source batch: `2026-11-bigcommerce-release-notes`.*

`catalyst channels update` retains a channel’s custom checkout URL when the new storefront URL shares its main domain. [Catalyst CLI reference](https://docs.bigcommerce.com/developer/docs/storefront/catalyst/reference/cli)

### Request log output

*Source batch: `1.3.0`.*

`catalyst logs tail --format request` includes requests that emitted no log messages. The request format for both `catalyst logs tail` and `catalyst logs query` is `[timestamp] METHOD URL (status) [LEVEL] message`.

### Catalyst Workers tracing

*Source batch: `2026-11-bigcommerce-release-notes`.*

In Catalyst 1.14.0, `instrumentation.ts` routes spans from Next.js and `~/lib/otel/tracer` to Workers tracing on the Workers runtime. Catalyst CLI 1.6.0 preserves `instrumentation.ts` and `@vercel/otel` during Storefront Hosting setup when the hook already routes spans there. [Catalyst 1.14.0 release notes](https://docs.bigcommerce.com/developer/docs/storefront/catalyst/release-notes/1-14-0)

### Static asset caching on native hosting

*Source batch: `1.3.0`.*

Builds ship a `_headers` file that sets `Cache-Control: public,max-age=31536000,immutable` for content-hashed files under `/_next/static/*`.

### Native hosting revalidation

*Source batch: `1.3.0`.*

`revalidateTag` now invalidates tagged responses served by regional caches, and incremental static regeneration revalidation works on native hosting.

## App development, credentials, and channel integrations

### Gadget app migration deadline

*Source batch: `2026-11-bigcommerce-release-notes`.*

Existing apps hosted on Gadget run through March 31, 2027. New app creation on that service is disabled, and the Developer Portal has removed its Gadget setup and app details links. [Migration options](https://gadget.dev/blog/gadget-wind-down)

### App client secret rotation

*Source batch: `2026-11-bigcommerce-release-notes`.*

In the app editor, open **App information → Client credentials** and use the refresh icon on **Client Secret**. The old secret expires immediately, so deploy the replacement for new installs and signed-payload verification. Existing installs retain their issued access tokens. [Rotate the client secret](https://docs.bigcommerce.com/developer/docs/integrations/apps/guide/managing-apps-in-dev-portal#rotate-the-client-secret)

### App metafield access scopes

*Source batch: `2026-11-bigcommerce-release-notes`.*

The Developer Portal’s **Standard** Metafields Access setting omits the metafield OAuth scope, and **Full** adds `store_metafield_write_all`. Reinstall or reauthorize apps that encountered `Invalid scope(s)` because their authorization URL included the literal `Standard`. [Store resource scopes](https://docs.bigcommerce.com/developer/docs/overview/api-fundamentals/api-accounts#store-resource-scopes)

### Single-click app starter and callbacks

*Source batch: `1.3.0`.*

The tutorial and Quick Start move from `sample-app-nodejs` to `bigcommerce-edu/starter-sc-app-next`, which uses pnpm, Node.js 24, the Next.js App Router, React 19, and BigDesign 5. Register the new starter’s callbacks under `/api/app/*` and set the app origin used for the OAuth `redirect_uri`.

### Starter data modes and credentials storage

*Source batch: `1.3.0`.*

The starter’s `MOCK`, `STATIC`, and `MULTITENANT` modes let you develop the UI before wiring up authentication. The starter creates a local SQLite credentials store automatically, encrypts stored access tokens, and includes a pluggable Postgres driver and deployment scaffolding for Vercel.

### Sales channel state on app uninstall

*Source batch: `2026-11-bigcommerce-release-notes`.*

A channel in `requires_action` can open its sales-channel app. Uninstalling that app now moves its `requires_action` channels to `disconnected`.

### Makeswift status per storefront channel

*Source batch: `2026-11-bigcommerce-release-notes`.*

`GET /stores/{store_hash}/v3/makeswift/channels/{channel_id}/enabled` returns the channel’s status in the Boolean `data.enabled`. Use the `store_v2_content_read_only` or `store_v2_content` OAuth scope. [Get Makeswift Status for a Channel](https://docs.bigcommerce.com/developer/api-reference/rest/admin/content/makeswift/get-makeswift-enabled-for-channel)

### BODL and native GA4 function names

*Source batch: `2026-11-bigcommerce-release-notes`.*

If you copied the earlier BODL analytics example, rename its `subscribeOnBodlEvents` function and its call sites to an app-specific name such as `subscribeMyAppToBodlEvents`. The native GA4 integration uses `subscribeOnBodlEvents`. [Analytics with BODL](https://docs.bigcommerce.com/developer/docs/integrations/platform-solutions/analytics-with-bodl#example-script)

## Management and Storefront MCP access

### Store Management MCP enablement

*Source batch: `2026-11-bigcommerce-release-notes`.*

Store Management MCP is available in early access for all stores. The owner enables **Management MCP** under **Settings → API and MCP → MCP** and accepts the terms. Access defaults to none, and an administrator grants the needed scopes to each connecting user. [Store Management MCP](https://docs.bigcommerce.com/developer/api-reference/mcp/store-management)

### Store Management MCP addresses and throttling

*Source batch: `2026-11-bigcommerce-release-notes`.*

Connect to `https://api.bigcommerce.com/mcp` to select a store after signing in, or use `https://api.bigcommerce.com/stores/{store_hash}/mcp` to connect directly to a store the user can access. Both addresses share an allowance per user and per store based on the store plan, and throttled responses report how many seconds to wait and carry `Retry-After`. [Server address](https://docs.bigcommerce.com/developer/api-reference/mcp/store-management#server-address) · [Rate limits](https://docs.bigcommerce.com/developer/api-reference/mcp/store-management#rate-limits)

### Storefront MCP tool availability

*Source batch: `2026-11-bigcommerce-release-notes`.*

Storefront MCP tools are available to guests, customers, and B2B buyers on every store. B2B Edition adds shopping list and quote tools. [Storefront MCP](https://docs.bigcommerce.com/developer/api-reference/mcp/storefront)

## Composable Core and Catalyst labs

### Composable Core lab upgrade

*Source batch: `2026-11-bigcommerce-release-notes`.*

Lab repository 1.1.0 uses Next.js 16.4.6 and requires Node.js 20 or later, with Node.js 22 as the repository default. The labs use form actions with `useActionState` and generated `PageProps` and `LayoutProps` types. For customizations, mutate cookies in Server Functions or Route Handlers, use the `__Secure-` prefix for secure cookies, and mark the GraphQL client and customer or cookie helpers with `server-only`. The labs disable `cacheComponents` and `partialPrefetching`. If you enable them, use `<Suspense>` around uncached fetches and runtime data such as route params or cookies. [Composable Core course](https://docs.bigcommerce.com/developer/learn/courses/composable-core/overview/course-overview)

### Catalyst 1.15 subcategory lab

*Source batch: `2026-11-bigcommerce-release-notes`.*

The revised Storefront Foundations lab installs `catalyst-makeswift@1.15.0` and streams its subcategory GraphQL query with `Streamable`, `Stream`, and a `ProductListSkeleton` fallback. Replace only the product grid to preserve Makeswift content slots and the `CategoryViewed` event, and store bare HSL values in custom color variables for use with `hsl()`. [Catalyst subcategory listing lab](https://docs.bigcommerce.com/developer/learn/courses/storefront-foundations/catalyst-architecture/lab-subcategory-list)
