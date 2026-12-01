# API Versioning and Access

## API lifecycle and request limits

### Published stable API cutoffs

*Attribution: `api-contract-2025-current`.*

The published accessibility deadlines are January 16, 2027 for `2026-01`, April 16 for `2026-04`, July 16 for `2026-07`, October 16 for `2026-10`, and January 16, 2028 for `2027-01`, all at 15:00 UTC. Quarterly releases begin at 17:00 UTC on the first day of the quarter. With `2025-10` past its October 16, 2026 cutoff, inaccessible versions currently fall forward to `2026-01`. Check the `X-Shopify-API-Version` header on API responses and webhooks to confirm which version served the payload.

### Version pinning by surface

*Attribution: `api-contract-2025-current`.*

Catalog API, Customer Privacy API, OAuth endpoints (including `AccessScope`), Storefront Web Components, and Web Pixels API are unversioned and can change at any time. Hydrogen, Hydrogen React, and the App React Router library follow major library releases.

### UI extension deployment limits

*Attribution: `api-contract-2025-current`.*

The CLI blocks deployment of Admin, Checkout, Customer Account, and POS UI extensions targeting versions older than 12 months. Older deployed extensions continue to run, and reference docs are published for the last four stable versions.

### Unsupported-resource enforcement

*Attribution: `api-contract-2025-current`.*

Deprecations apply across all supported stable versions. Continued use of unsupported resources past the upgrade deadline can delist an app and block new installations for at least seven days. Admin warnings remain visible until seven days after the last detected use.

### Customer Account API request ceiling

*Attribution: `2026-10-shopify-release-notes-1`.*

The Customer Account API caps traffic at 3,000 requests per minute for each customer on each store, shared across apps and enforced alongside the cost-based limit. On HTTP `429` with `THROTTLED`, wait for the `Retry-After` duration before retrying. [Release note](https://shopify.dev/changelog/per-customer-request-limit-for-the-customer-account-api)

### Exclusive timestamp filters skip the whole second

*Attribution: `2026-10-shopify-release-notes-1`.*

Starting in Admin GraphQL `2026-10`, a second-precision bound such as `created_at:>'2026-09-15T12:00:02Z'` excludes records throughout that second, including one created at `12:00:02.500`. Use `created_at:>='2026-09-15T12:00:02Z'` and deduplicate by ID when syncing from a returned timestamp to avoid skipping records in the same second. [Release note](https://shopify.dev/changelog/exclusive-timestamp-filters)

## Offline tokens and credential recovery

### Public app offline token migration and enforcement

*Attribution: `developer-api-changelog`.*

All public apps must use expiring offline access tokens starting January 1, 2027. Migrate background jobs that use non-expiring tokens and ensure they can refresh credentials. [Release note](https://shopify.dev/changelog/expiring-offline-access-tokens-required-for-all-public-apps-as-of-january-1-2027)

*Attribution: `2026-10-shopify-release-notes-2`.*

Noncompliant existing public apps are delisted and blocked from new installs on January 1, 2027, trigger merchant warnings on January 15, and receive Admin API HTTP `403` on affected requests starting April 1. If your backend loses the refresh token, it can recover a short-lived access token with a client credentials request signed by the app’s private key. [Release note](https://shopify.dev/changelog/migrate-to-expiring-offline-access-tokens-before-january-2027)

### Expiring offline tokens for new custom apps

*Attribution: `2026-11-shopify-release-notes`.*

Partner-created and merchant-created custom apps created from December 1, 2026 must use expiring offline tokens for GraphQL and REST Admin API calls, while earlier apps can keep using their existing offline tokens. Send `expiring=1` with the authorization code grant or token exchange and store the returned refresh token, or use client credentials or application-only access, which already issue expiring tokens. [Release note](https://shopify.dev/changelog/expiring-offline-access-tokens-required-for-new-custom-apps-as-of-december-1-2026)

### Recovering a lost offline-token migration response

*Attribution: `2026-09-shopify-release-notes`.*

Retry the same sessionless migration exchange with the original non-expiring token and client credentials within seven days to recover the same access and refresh tokens. Recovery ends early if the pair is refreshed or replaced, and a retry can extend the access token’s expiry while keeping the refresh token’s original expiry.

Persist both tokens with their expiry values, then discard the original token. On `invalid_subject_token`, acquire a fresh token through ID-token exchange or the authorization code grant. [Release note](https://shopify.dev/changelog/more-resilient-token-exchanges-when-migrating-tokens-without-a-user-session)

### Opt-in Admin API token expiry enforcement

*Attribution: `2026-11-shopify-release-notes`.*

Turn on **Admin API token expiry** under the app's Dev Dashboard **Settings** to reject GraphQL and REST Admin API calls across all its installations that use non-expiring offline tokens or delegate tokens with over 24 hours left. Enforcement can take up to 30 minutes, and you can filter API logs by token type to find affected requests or turn off the setting in the same card. [Setting](https://shopify.dev/changelog/opt-in-to-admin-api-token-expiry-in-the-dev-dashboard) · [Log filter](https://shopify.dev/changelog/app-security-updates-ip-allowlist-is-now-required)

## IP allowlists and storefront network declarations

### Admin API IP and ASN allowlists

*Attribution: `2026-10-shopify-release-notes-2`.*

In the app’s Dev Dashboard **Settings**, enter server IPs or CIDR ranges under **IP allowlist**, test against recent traffic, and enable enforcement. GraphQL and REST Admin API requests using the app’s tokens that do not match the allowlist then return HTTP `403`. [Release note](https://shopify.dev/changelog/restrict-admin-api-access-to-your-app-with-an-ip-allowlist)

*Attribution: `2026-11-shopify-release-notes`.*

An app allowlist can contain up to 250 IP addresses or CIDR ranges and up to 10 autonomous system numbers (ASNs). Requests can match either kind of entry, and the optional limit of up to 10 countries applies only to ASN matches. [Release note](https://shopify.dev/changelog/app-ip-allowlists-now-support-ip-addresses-and-asns-together)

### Public app IP allowlist deadlines

*Attribution: `2026-11-shopify-release-notes`.*

Public apps needed an enabled allowlist for bulk queries and mutations by November 12, 2026 at 11:59 p.m. ET and to avoid delisting and blocked new installs by November 20 at 11:59 p.m. ET. Existing installs without an allowlist keep working until April 1, 2027, and apps are relisted automatically when they enable an allowlist. [Requirement](https://shopify.dev/changelog/ip-allowlists-are-now-required-for-public-apps) · [Enforcement timeline](https://shopify.dev/changelog/app-security-updates-ip-allowlist-is-now-required) · [Relisting](https://shopify.dev/changelog/app-security-updates-thank-you-plus-what-s-required-next)

### IP allowlists for external custom app installs

*Attribution: `2026-11-shopify-release-notes`.*

Partner custom apps installed outside their owning organization require an enabled allowlist for new installs from November 20, 2026 at 11:59 p.m. ET and for existing installs from January 1, 2027 at 11:59 p.m. ET. From January 1, an in-scope app without an allowlist blocks the partner's external installs for all their apps. [Release note](https://shopify.dev/changelog/ip-allowlists-are-now-required-for-custom-apps-installed-outside-your-organization)

### Network declarations, testing, and enforcement

*Attribution: `2026-10-shopify-release-notes-2`.*

In `shopify.app.toml`, declare up to 20 exact navigation hostnames to skip the off-storefront warning for links to those hosts. Declare up to 20 HTTPS origins in `allowed_sources` for resources loaded or contacted by app code on storefront, checkout, and admin pages, then release with `shopify app deploy`. [Release note](https://shopify.dev/changelog/secure-your-app-with-network-access-hosts-in-shopify-app-toml)

```toml
[network_access]
allowed_navigation_hosts = ["app.example.com"]
allowed_sources = ["https://api.app.example.com"]
```

*Attribution: `2026-11-shopify-release-notes`.*

Create a dev store with the `network_access_testing` feature preview to exercise exit warnings for undeclared navigation hosts and see browser console warnings for storefront requests to undeclared sources. Those requests still run in the preview. [Release note](https://shopify.dev/changelog/test-app-network-access-configuration-on-dev-stores)

*Attribution: `2026-11-shopify-release-notes`.*

Public apps and custom apps installed outside the owning organization must declare `[network_access].allowed_sources` if they use theme app blocks or embeds, Online Store script tags, an app proxy, `write_themes`, or a web pixel with `write_open_pixels`, using `allowed_sources = []` if the app contacts no external servers. Missing declarations block deploys and public App Store submissions on December 8, 2026. Starting January 1, 2027, they cause public app delisting and block new public installs, and all external custom app installs are blocked until every in-scope app complies. [Release note](https://shopify.dev/changelog/network-access-declarations-are-now-required-for-apps-that-run-on-the-online-store)

## Operation access and permissions

### Bulk operation access

*Attribution: `2026-11-shopify-release-notes`.*

Across Admin GraphQL versions, partner-built public and custom apps must enable `bulkOperationRunQuery` and `bulkOperationRunMutation` separately under **Partner Dashboard → Apps → app → API access requests → Run bulk operations**, and re-enable a type after 31 days without use. As of November 19, merchant-created custom apps also have to enable each type in their Dev Dashboard **Settings**. [Partner apps](https://shopify.dev/changelog/partner-apps-must-enable-bulk-operations-before-use) · [Merchant apps](https://shopify.dev/changelog/app-security-updates-ip-allowlist-due-tomorrow)

### Bulk query errors

*Attribution: `api-contract-2025-current`.*

Select `userErrors { code field message }` on `bulkOperationRunQuery` for typed error handling. `2025-01` makes `BulkOperationUserError` public and adds `code`.

### Downgrade optional write scopes

*Attribution: `2026-10-shopify-release-notes-1`.*

With managed installation and Admin GraphQL `2027-01`, pass write scopes declared in `optional_scopes` to `appDowngradeAccessScopes` to retain their corresponding read access. The mutation skips eligible write scopes that are ungranted and rejects the whole request if any submitted scope is invalid, such as a required scope. [Release note](https://shopify.dev/changelog/downgrade-app-access-scopes-from-write-to-read)

```graphql
mutation {
  appDowngradeAccessScopes(scopes: ["write_products"]) {
    downgraded { handle }
    userErrors { field message }
  }
}
```

### Protected access to abandoned checkout recovery URLs

*Attribution: `2026-11-shopify-release-notes`.*

Across all supported Admin API versions and `unstable`, `AbandonedCheckout.abandonedCheckoutUrl` in GraphQL and `abandoned_checkout_url` in REST require level 2 approval for all four protected fields (name, email, phone, and address). Request approval before December 1, 2026 for public apps or January 1, 2027 for partner custom apps if you use the URL. [Requirement](https://shopify.dev/changelog/abandonedcheckouturl-now-requires-level-2-protected-customer-data-access) · [Partner app timeline](https://shopify.dev/changelog/app-security-updates-ip-allowlist-due-tomorrow)

### User access for server pixel updates

*Attribution: `2026-11-shopify-release-notes`.*

Since November 20, 2026, `eventBridgeServerPixelUpdate` and `pubSubServerPixelUpdate` require an offline token or an online token for a user with access to the app across all Admin GraphQL versions. A missing user grant produces the same access-denied error as a missing scope and returns no payload. [Release note](https://shopify.dev/changelog/eventbridgeserverpixelupdate-and-pubsubserverpixelupdate-now-require-user-access-to-the-app)

## App management, identity, and distribution

### Identity verification for test-store installs

*Attribution: `2026-10-shopify-release-notes-2`.*

Installing apps on development and client-transfer stores now requires identity verification. [Release note](https://shopify.dev/changelog/app-security-updates-october-2026)

### Partner account MFA

*Attribution: `2026-11-shopify-release-notes`.*

As of November 19, multi-factor authentication is required on every partner account. [Release note](https://shopify.dev/changelog/app-security-updates-ip-allowlist-due-tomorrow)

### Admin-created custom app management

*Attribution: `2026-11-shopify-release-notes`.*

Manage credentials, API and webhook logs, and optional IP restrictions for admin-created custom apps, including transferred apps, in the merchant's Dev Dashboard. Their existing tokens, scopes, and webhook subscriptions carry over. [Release note](https://shopify.dev/changelog/admin-created-custom-apps-are-now-built-and-managed-in-the-dev-dashboard)

### Per-store app installation details

*Attribution: `2026-10-shopify-release-notes-2`.*

In the Dev Dashboard, open **Apps → app → Overview → Installs → store** to inspect installation and billing activity, the current subscription, and links to that store’s logs. Open **Stores → store** for the organization’s apps, collaborators, and earnings on that store. [Release note](https://shopify.dev/changelog/store-and-app-install-details-in-the-dev-dashboard)

### App Store submission and listing requirements

*Attribution: `2026-11-shopify-release-notes`.*

Since November 10, developers submitting new apps must verify their identity, and each existing app needs at least 10 installs on full-priced stores before the developer can list another app. Repeated rejections lengthen the cooldown before resubmission, and listings with zero installs after six months are automatically removed. [Release note](https://shopify.dev/changelog/shopify-app-store-submission-requirements-build-grow-then-expand)

### Self-service App Store removal

*Attribution: `2026-11-shopify-release-notes`.*

In **Partner Dashboard → Apps → app → Distribution → Remove from App Store**, choose a sunset date at least 30 days out to remove the listing immediately, with a new review required to relist. Before the sunset date, notify existing merchants, cancel subscriptions with `appSubscriptionCancel`, and uninstall remaining installations with `appUninstall`. [Release note](https://shopify.dev/changelog/remove-your-app-from-the-shopify-app-store-yourself)
