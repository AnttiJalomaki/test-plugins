# Storefront and Themes

## Catalyst redirects, locale routing, and category facets

### Catalyst 1.11.0 redirect migration (batch `1.3.0`)

Move imports of `redirect` and `permanentRedirect` from `~/i18n/routing` to `~/i18n/navigation-server` and await calls to both functions. Catalyst also removes `i18n/locales.ts`.

```ts
import { redirect, permanentRedirect } from '~/i18n/navigation-server';
```

### Catalyst 1.11.0 runtime locale routing (batch `1.3.0`)

Catalyst now reads merchant-configured locale subfolders such as `/fr-fr` and `/es-es` at runtime and caches them in KV. Localized URLs can resolve without a redeploy when locale data was incomplete at build time.

### Catalyst 1.10.1 localized content after ISR (batch `1.3.0`)

Product, category, and brand pages keep their requested locale after incremental static regeneration. In customized routes, call `setRequestLocale` before fetching page data in `generateMetadata` so regeneration caches content in the correct language.

### Catalyst 1.14.0 category facets and session redirects (batch `2026-11-bigcommerce-release-notes`)

On brand and search pages, selecting a parent category facet includes products assigned only to its subcategories. Server actions such as Add to Cart now follow the sign-out redirect when the session is invalidated. [Catalyst 1.14.0 release notes](https://docs.bigcommerce.com/developer/docs/storefront/catalyst/release-notes/1-14-0)

## Catalyst cart, wallets, and account behavior

### Catalyst 1.11.0 wallet buttons on the cart (batch `1.3.0`)

The cart renders configured payment wallets such as PayPal and initializes them through the Checkout SDK.

### Catalyst payment wallet eligibility (batch `2026-11-bigcommerce-release-notes`)

For Catalyst requests, Storefront GraphQL `paymentWallets` omits Google Pay and Amazon Pay. Supported wallets such as PayPal remain available to Catalyst storefronts.

### Catalyst 1.11.0 inventory and backorder display (batch `1.3.0`)

Product pages disable Add to Cart and show an error when the requested quantity exceeds the available-to-sell quantity. The cart displays “ready to ship” only when part of a line item is backordered.

### Catalyst 1.14.0 pick list items in the cart (batch `2026-11-bigcommerce-release-notes`)

The cart nests picked products under the parent line item and shows the pick list option label and the picked product’s selected options. A nested quantity is shown only when it differs from the parent’s. [Catalyst 1.14.0 release notes](https://docs.bigcommerce.com/developer/docs/storefront/catalyst/release-notes/1-14-0)

### Catalyst 1.11.0 session and consent cookies (batch `1.3.0`)

Logout deletes session cookies. Consent-gated cookies work when store-level cookie consent is disabled.

### Catalyst 1.11.0 registration address fields (batch `1.3.0`)

Account registration hides State/Province for countries without states or provinces.

## Catalyst presentation and social metadata

### Catalyst 1.10.1 promotion callouts (batch `1.3.0`)

Promotion callouts use Storefront Kit’s built-in `warning` variant. Catalyst bumps `storefront-kit` to `^0.32.3` so its stylesheet imports under Turbopack.

### Catalyst 1.11.0 product social images (batch `1.3.0`)

Product `og:image` metadata drops the unfetchable placeholder URL.

## Catalyst security, caching, and revalidation

### Catalyst 1.10.1 Next.js security update (batch `1.3.0`)

Catalyst 1.10.1 upgrades Next.js from 16.2.6 to 16.2.11 for the July 2026 security fixes.

### Catalyst 1.14.0 Next.js dependency (batch `2026-11-bigcommerce-release-notes`)

Catalyst 1.14.0 upgrades Next.js to 16.4.3 to address the `next/og` vulnerability CVE-2026-94545. [Catalyst 1.14.0 release notes](https://docs.bigcommerce.com/developer/docs/storefront/catalyst/release-notes/1-14-0)

### Catalyst 1.11.0 in-memory KV defaults (batch `1.3.0`)

In-memory KV entries expire after 60 seconds, so subsequent reads can pick up updates from the shared KV store. The layer holds up to 4,096 entries, up from 500.

### Static asset caching on native hosting (batch `1.3.0`)

Builds ship a `_headers` file that sets `Cache-Control: public,max-age=31536000,immutable` for content-hashed files under `/_next/static/*`.

### Native hosting revalidation (batch `1.3.0`)

`revalidateTag` now invalidates tagged responses served by regional caches, and incremental static regeneration revalidation works on native hosting.

## Catalyst CLI, deployment, and observability

### Catalyst CLI 1.6.0 proxy entry point (batch `2026-11-bigcommerce-release-notes`)

Storefront Hosting setup bundles `proxy.ts` directly with `@opennextjs/cloudflare` 1.20.15, and `catalyst build` defaults to Wrangler 4.156.0. Older projects can keep using `middleware.ts`. If `catalyst upgrade` brings back `proxy.ts` alongside it, move any custom middleware into `proxy.ts` before accepting the deletion prompt. The upgrade now stages removals of `middleware.ts` and `instrumentation.ts`. [Catalyst CLI reference](https://docs.bigcommerce.com/developer/docs/storefront/catalyst/reference/cli)

### Catalyst Workers tracing (batch `2026-11-bigcommerce-release-notes`)

In Catalyst 1.14.0, `instrumentation.ts` routes spans from Next.js and `~/lib/otel/tracer` to Workers tracing on the Workers runtime. Catalyst CLI 1.6.0 preserves `instrumentation.ts` and `@vercel/otel` during Storefront Hosting setup when the hook already routes spans there. [Catalyst 1.14.0 release notes](https://docs.bigcommerce.com/developer/docs/storefront/catalyst/release-notes/1-14-0)

### Catalyst CLI 1.6.0 environment-file precedence (batch `2026-11-bigcommerce-release-notes`)

When you pass `--env-path`, build and deploy use that file as their only environment file, and deploy ships its variables even with `--prebuilt`. The usual `.env.local` and `.env` files are excluded from both the build and worker runtime. Precedence is `--secret`, then `--env-path`, then values saved with `catalyst env add`, and the CLI lists which saved keys the file overrides. [Catalyst deploy reference](https://docs.bigcommerce.com/developer/docs/storefront/catalyst/reference/cli#deploy)

```sh
catalyst deploy --env-path .env.production
```

### Catalyst CLI 1.3.0 plural resource commands (batch `1.3.0`)

Use `catalyst projects` and `catalyst channels`. Singular forms of all resource commands still work as aliases.

### Catalyst dependency upgrades (batch `1.3.0`)

`catalyst upgrade` merges changes to `@bigcommerce/catalyst*` dependency versions along with other `package.json` changes. Projects using `workspace:^` receive an opt-in prompt to switch to published versions.

### Project credentials after creation (batch `1.3.0`)

`catalyst create` now saves the initial authentication credentials to the new project’s `.bigcommerce/project.json` on every scaffold, so subsequent commands can reuse them.

### Project configuration during deployment (batch `1.3.0`)

Commerce Hosting setup in `catalyst deploy` merges into the existing `.bigcommerce/project.json`, preserving the `env` block, persisted `apiHost`, and stored credentials.

### DNS records on domain creation (batch `1.3.0`)

`catalyst domains add` prints the A and CNAME values and identifies which records to publish, including when you pass `--wait`. Save the output for DNS setup because the command returns the values only when the domain is added.

### Catalyst CLI 1.6.0 deployment status (batch `2026-11-bigcommerce-release-notes`)

`catalyst deploy` reconnects when the deployment status stream drops and reports success after deployment completes. [Catalyst CLI reference](https://docs.bigcommerce.com/developer/docs/storefront/catalyst/reference/cli)

### Catalyst CLI 1.6.0 checkout URL retention (batch `2026-11-bigcommerce-release-notes`)

`catalyst channels update` retains a channel’s custom checkout URL when the new storefront URL shares its main domain. [Catalyst CLI reference](https://docs.bigcommerce.com/developer/docs/storefront/catalyst/reference/cli)

### Request log output (batch `1.3.0`)

`catalyst logs tail --format request` includes requests that emitted no log messages. The request format for both `catalyst logs tail` and `catalyst logs query` is `[timestamp] METHOD URL (status) [LEVEL] message`.

## Stencil localization, category failures, and wallet notices

### Stencil cart option labels (batch `developer-release-notes`)

The Stencil cart page and Quick View read option and modifier labels from the cart’s saved `items[].options[].name` values. When a cart created with an explicit `locale` via `POST /v3/carts` is opened through a `redirect_urls` link in another storefront language, `{{name}}` follows the cart’s locale.

### Localized Stencil product SEO (batch `1.3.0`)

On multilingual Stencil storefronts, the shopper’s active-language `pageTitle` renders in `<title>` and the matching `metaDescription` renders in `<meta name="description">`. The phased rollout starts August 31, 2026.

### Stencil category failure handling (batch `2026-11-bigcommerce-release-notes`)

When product search fails, Stencil category pages return an uncached HTTP 503 with `Retry-After` and expose `category.search_error` so themes can render an error in the product grid. When facet data fails, the page renders products and pagination without the sidebar and still applies filters in the URL. If price or unit lookups fail, it omits unavailable prices and uses the store’s configured measurement units. [Stencil category context](https://docs.bigcommerce.com/developer/docs/storefront/stencil/themes/context/object-reference/schemas#category)

### Express wallet card-saving notice (batch `2026-11-bigcommerce-release-notes`)

Stores using Stripe’s vault-all-wallet-payments setting are receiving a card-saving notice under the affected Apple Pay or Google Pay buttons on the cart, mini cart, product page, and quick view. In custom Stencil cart and mini cart templates, treat the extra `additional_checkout_buttons` entry as notice content when counting or styling entries.

## Checkout themes, widgets, Makeswift, and analytics

### Checkout theme files for headless channels (batch `developer-release-notes`)

Hosted checkout takes its text and styling from the theme assigned to the headless channel. The guide provides the channel-specific **My Themes** URL, shows how to find the channel ID, and covers editing when the assigned marketplace theme is read-only. [Accessing Checkout Theme Files](https://developer.bigcommerce.com/developer/docs/storefront/headless/theme-files)

### Widget template development and placement (batch `2026-11-bigcommerce-release-notes`)

Widget Builder supports creating, previewing, and publishing Stencil widget templates locally. Programmatic widget placement is specific to Page Builder. [Widgets in Stencil](https://docs.bigcommerce.com/developer/learn/courses/widgets-rest-api/overview/course-overview)

### Makeswift status per storefront channel (batch `2026-11-bigcommerce-release-notes`)

`GET /stores/{store_hash}/v3/makeswift/channels/{channel_id}/enabled` returns the channel’s status in the Boolean `data.enabled`. Use the `store_v2_content_read_only` or `store_v2_content` OAuth scope. [Get Makeswift Status for a Channel](https://docs.bigcommerce.com/developer/api-reference/rest/admin/content/makeswift/get-makeswift-enabled-for-channel)

### BODL and native GA4 function names (batch `2026-11-bigcommerce-release-notes`)

If you copied the earlier BODL analytics example, rename its `subscribeOnBodlEvents` function and its call sites to an app-specific name such as `subscribeMyAppToBodlEvents`. The native GA4 integration uses `subscribeOnBodlEvents`. [Analytics with BODL](https://docs.bigcommerce.com/developer/docs/integrations/platform-solutions/analytics-with-bodl#example-script)

## Buyer Portal email and Brand Agent cart editing

### B2B transactional email translations (batch `2026-11-bigcommerce-release-notes`)

Translated transactional email templates require the new Buyer Portal. Stores on the earlier portal send all transactional email from the single-language template.

### Brand Agent cart editing (batch `2026-11-bigcommerce-release-notes`)

The merchant can enable or disable the **Edit Cart** skill at store level. It lets shoppers change a specific line’s quantity or remove the line in chat. Setting a quantity of 0 removes the item.

## Composable Core and Catalyst labs

### Composable Core lab upgrade (batch `2026-11-bigcommerce-release-notes`)

Lab repository 1.1.0 uses Next.js 16.4.6 and requires Node.js 20 or later, with Node.js 22 as the repository default. The labs use form actions with `useActionState` and generated `PageProps` and `LayoutProps` types. For customizations, mutate cookies in Server Functions or Route Handlers, use the `__Secure-` prefix for secure cookies, and mark the GraphQL client and customer or cookie helpers with `server-only`. The labs disable `cacheComponents` and `partialPrefetching`. If you enable them, use `<Suspense>` around uncached fetches and runtime data such as route params or cookies. [Composable Core course](https://docs.bigcommerce.com/developer/learn/courses/composable-core/overview/course-overview)

### Catalyst 1.15 subcategory lab (batch `2026-11-bigcommerce-release-notes`)

The revised Storefront Foundations lab installs `catalyst-makeswift@1.15.0` and streams its subcategory GraphQL query with `Streamable`, `Stream`, and a `ProductListSkeleton` fallback. Replace only the product grid to preserve Makeswift content slots and the `CategoryViewed` event, and store bare HSL values in custom color variables for use with `hsl()`. [Catalyst subcategory listing lab](https://docs.bigcommerce.com/developer/learn/courses/storefront-foundations/catalyst-architecture/lab-subcategory-list)
