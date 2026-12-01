# Apps, Extensions, and POS

## Deployment and diagnostics

### UI extension deployment limits

*Source: `api-contract-2025-current`.*

The CLI blocks deployment of Admin, Checkout, Customer Account, and POS UI extensions targeting versions older than 12 months. Older deployed extensions continue to run, and reference docs are published for the last four stable versions.

### UI extension bundle size exceptions

*Source: `2026-09-shopify-release-notes`.*

UI extensions on API `2025-10` or later have a compressed JavaScript limit of 64 KB per extension, with 128 KB for full-page customer account extensions. To request an exception for an existing extension after optimizing, run `shopify app build` and submit the minified bundle and esbuild metafile through the exception form. [Release note and form](https://shopify.dev/changelog/request-a-bundle-size-exception-for-existing-ui-extensions)

### UI extension locale file limits

*Source: `2026-10-shopify-release-notes-2`.*

UI extension deploys across all API versions can exceed 256 KB total in `locales/`. Keep each file within 30 KB. [Release note](https://shopify.dev/changelog/ui-extensions-now-support-a-larger-number-of-locales)

### UI extension mount failure logs

*Source: `2026-11-shopify-release-notes`.*

For Checkout and Customer Account UI extensions, open **Operations** on the app's Dev Dashboard home page to see app-caused mount failure rates and ranked installations with at least 10 loads, or filter failed **UI extension** events in **Logs** by store, extension, target, or result. Upcoming merchant health ratings use seven days of loads and require at least 10 loads, with Warning based on more than 5% failing for three days and Critical based on more than 50% failing for two days. [Release note](https://shopify.dev/changelog/you-can-now-see-how-often-your-checkout-and-customer-account-ui-extensions-fail-to-load-because-of-your-app-and-on-which-stores-in-the-dev-dashboard)

### App security check

*Source: `2026-10-shopify-release-notes-1`.*

Run `shopify app security check` for the local check’s prompts and context. The Toolkit review covers app code, extension configuration, and dependencies and reports file locations, severity, and suggested fixes. [Release note](https://shopify.dev/changelog/build-more-secure-apps-with-shopify-s-ai-toolkit-security-check)

### CLI commands for development stores

*Source: `2026-09-shopify-release-notes`.*

CLI 4.8 adds `shopify store create dev`, `shopify store list`, `shopify store info`, and `shopify store delete`. Deletion requires a store owner, organization owner, or organization administrator, and the 250-store organization limit counts development stores only. [Release note](https://shopify.dev/changelog/create-and-delete-dev-stores-in-shopify-cli)

### Consolidated AI Toolkit skill

*Source: `2026-09-shopify-release-notes`.*

Update the agent plugin or use `npx skills remove -y` with the installed legacy `shopify-` skill names, then install the unified skill with `npx skills add Shopify/shopify-ai-toolkit --skill shopify`. Use `-g` when managing a global installation. [Release note](https://shopify.dev/changelog/ai-toolkit-skills-have-been-consolidated)

## App Home, Polaris, and navigation

### Primary actions in mobile App Bridge

*Source: `developer-api-changelog`.*

Mobile App Bridge removes `ActionBar`. Use the `TitleBar` primary action, which renders as an icon button on mobile. [Release note](https://shopify.dev/changelog/primary-action-icon-replaces-actionbar-on-mobile)

### Hosted App Home extensions

*Source: `developer-api-changelog`.*

Custom-distribution apps can build a hosted App Home with Preact and Polaris web components. Target `admin.app.home.render`. [Release note](https://shopify.dev/changelog/build-app-home-as-a-ui-extension)

### Polaris CDN 1.1 components and event behavior

*Source: `2026-09-shopify-release-notes`.*

`polaris.js` and `polaris-1.js` now serve 1.1, and `polaris-1.1.js` pins the minor version. New components include `EmptyState`, `Number` (replacing the deprecated `fontVariantNumeric` property), and `Progress`. Set `fontSize` on `Heading`, `Paragraph`, and `Text`, `visibleMonths` to `auto`, `1`, or `2` on `DatePicker`, and `supplementalStart` on `Page`.

Listen for `show`, `hide`, `aftershow`, `afterhide`, and `aftertoggle` directly on the overlay or use its corresponding `on*` properties. Setting a `DatePicker` to its current value suppresses duplicate `input` and `change` events, and `NumberField` accepts scientific notation. [Release note](https://shopify.dev/changelog/polaris-cdn-1-1-is-now-stable)

### Polaris 2.0 release candidate for embedded App Home

*Source: `2026-09-shopify-release-notes`.*

Load the release candidate explicitly for embedded App Home. It matches each store’s active admin design and uses the new design outside the admin. Admin UI and App Home UI extensions pick up the design automatically.

Use `--shopify-safe-area-inset-bottom` for sticky or fixed bottom content near the floating Sidekick bar. Built for Shopify apps with an embedded App Home have until May 1, 2027 to match the admin style. [Release note](https://shopify.dev/changelog/polaris-2-0-release-candidate)

```html
<script src="https://cdn.shopify.com/shopifycloud/polaris-2.0-rc.js"></script>
```

### Polaris 2.0.0-rc.1 slots and events

*Source: `2026-10-shopify-release-notes-1`.*

In this release candidate, a `Section` accepts a `Tooltip` in its supplemental slot and supports equal-height cards in the same `Grid`. Modal actions with `commandFor` emit a bubbling click, and `TextField` accessory clicks reach React `onClick` handlers. [Release note](https://shopify.dev/changelog/what-s-new-in-polaris-2-0-0-rc-1)

### Stable Polaris 2.0 CDN

*Source: `2026-10-shopify-release-notes-2`.*

Switch the script to `polaris-2.js` to track 2.x or `polaris-2.0.js` to pin the minor release. With `@shopify/shopify-app-react-router` 2.1.0 or later, set the same `polarisUrl` on `AppProvider` and in the server’s `shopifyApp` configuration, and use `@shopify/polaris-types@^2.0.0` for TypeScript. [Release note](https://shopify.dev/changelog/polaris-cdn-2-0-is-now-stable)

```html
<script src="https://cdn.shopify.com/shopifycloud/polaris-2.js"></script>
```

### Customer Account navigation event origin

*Source: `2026-10-shopify-release-notes-2`.*

In `2027-01` on `customer-account.page.render` and `customer-account.order.page.render`, `currententrychange` supplies the previous entry in `event.from`. Read `shopify.navigation.currentEntry.url` for the destination on `2025-10` and later, so you can migrate before upgrading. [Release note](https://shopify.dev/changelog/currententrychange-now-returns-the-previous-page-in-event-from-for-customer-account-full-page-extensions)

```js
shopify.navigation.addEventListener("currententrychange", () => {
  setPath(new URL(shopify.navigation.currentEntry.url).pathname);
});
```

## POS discounts and cart writes

### POS fixed-amount line-item discounts

*Source: `11.5`, `developer-api-changelog`.*

POS 11.5 applies custom fixed-amount line-item discounts per unit, so rounding can change the total discount. For example, a $5.00 discount across three units becomes $1.67 per unit, totaling $5.01.

POS UI extensions on API version `2026-04` or earlier should pass the total line discount to Cart API methods `setLineItemDiscount` and `bulkSetLineItemDiscounts` when using `FixedAmount`. POS converts the amount automatically.

Starting with POS UI Extensions API `2026-07`, pass the per-unit amount for a `FixedAmount` line-item discount to `setLineItemDiscount` or `bulkSetLineItemDiscounts`. [Release note](https://shopify.dev/changelog/pos-ui-extensions-2026-07-uses-per-unit-fixed-amount-line-item-discounts)

### POS percentage discount amounts

*Source: `2026-10-shopify-release-notes-1`.*

POS 11.15 returns the percentage in `Discount.amount` for `type: 'Percentage'` on every POS extension API version. A 25% discount on $200 returns `25` in 11.15 and `50` through 11.14. Branch on `Discount.type` so percentage-based discount codes exposed as `Code` follow the code path. [Release note](https://shopify.dev/changelog/pos-ui-extensions-now-return-percentage-values-for-percentage-discounts)

### POS bundle component discount allocations

*Source: `developer-api-changelog`.*

POS UI Extensions API `2026-07` exposes discount allocations on individual bundle components, allowing extensions to account for discounts at the component level. [Release note](https://shopify.dev/changelog/pos-ui-extensions-2026-07-adds-discount-allocations-to-bundle-components)

### POS cart write rejections

*Source: `2026-10-shopify-release-notes-1`.*

In POS UI Extensions `2026-10`, mutations such as `bulkCartUpdate`, `applyCartDiscount`, and the new `updateLineItemQuantity` reject unless POS confirms the write. On `POS refused the cart update. The cart was not changed.`, retry when cart editing resumes. On `POS could not confirm the cart update.`, reread the cart before retrying because some changes may already have applied. [Release note](https://shopify.dev/changelog/cart-mutations-reject-unconfirmed-writes-in-pos-ui-extensions-2026-10)

## POS session, storage, and hardware

### Reactive POS staff member

*Source: `2026-09-shopify-release-notes`.*

POS UI Extensions `2026-10` removes `session.currentSession.staffMemberId`. Read `session.staffMember.value?.id` and use `session.staffMember.subscribe(callback)` to react to staff changes, or import `@shopify/ui-extensions/preact` and read `.value` during render. Receipt targets expose their staff ID through `BaseData.session.staffMemberId`. [Release note](https://shopify.dev/changelog/removed-session-currentsession-staffmemberid-from-pos-ui-extensions-2026-10)

### Reactive POS storage

*Source: `2026-10-shopify-release-notes-2`.*

In POS UI Extensions `2026-10`, `shopify.storage.current` exposes read-only signals for storage keys, including changes made by other targets of the same extension on the same device. Handle `undefined` while a key loads and for missing keys, and use the existing Storage API methods to write or remove values. [Release note](https://shopify.dev/changelog/pos-ui-extensions-now-support-reactive-storage-access)

### POS navigation transition completion

*Source: `2026-10-shopify-release-notes-1`.*

With POS UI Extensions `2026-10` on supported POS builds, listen for `navigatesuccess` to run code after the native transition. Register on the screen that will reappear for back navigation. The `navigate()` promise and `currententrychange` can complete before the transition ends. [Release note](https://shopify.dev/changelog/detect-when-a-pos-extension-screen-finishes-navigating)

### Published POS extension version

*Source: `2026-10-shopify-release-notes-1`.*

In POS UI Extensions `2026-10`, `shopify.extension.version` is the published deployment name shown in the Dev Dashboard, or `undefined` under a local development server. Compare names for equality because they are opaque. [Release note](https://shopify.dev/changelog/identify-the-published-version-running-in-a-pos-extension)

### Virtualized POS lists

*Source: `2026-10-shopify-release-notes-2`.*

POS UI Extensions `2026-10` on POS 11.17.0 or later can migrate the legacy `List` from `2025-07` to `s-pos-list`. Pass rows as plain data and provide a web component template for each row type. [Release note](https://shopify.dev/changelog/pos-ui-extensions-2026-10-adds-s-pos-list-a-virtualized-list-with-custom-row-templates)

### POS background extensions

*Source: `developer-api-changelog`.*

POS UI extensions support a background target for work that needs to run outside a visible extension interface. [Release note](https://shopify.dev/changelog/pos-extensions-now-supports-a-background-extension-target)

### POS receipt printing

*Source: `developer-api-changelog`.*

POS UI extensions can print directly to connected hardware receipt printers. [Release note](https://shopify.dev/changelog/pos-ui-extensions-can-now-print-directly-to-hardware-receipt-printers)

### POS fiscal register identifier

*Source: `2026-10-shopify-release-notes-1`.*

In Admin GraphQL `2026-10`, select `fiscalDeviceIdentifier` on `pointOfSaleDevice(id: ...)` using the POS extension's `session.deviceId` (available since `2026-04`). The identifier stays stable for the life of the device’s fiscal registration. Expect null for devices at locations without a fiscal registration requirement. Sweden is the first supported country. [Release note](https://shopify.dev/changelog/new-fiscaldeviceidentifier-field-on-pointofsaledevice)

## Intents, Sidekick, and Function settings

### Sidekick discovery for intent-only extensions

*Source: `2026-09-shopify-release-notes`.*

`[[extensions.targeting.intents]]` alone makes `admin.app.intent.link` and `admin.app.intent.render` extensions eligible for Sidekick. Add an `extensions_summary` under `[sidekick]` in `shopify.app.toml` before deploying an intent-only extension to pass validation. [Release note](https://shopify.dev/changelog/sidekick-can-now-invoke-app-intents-without-tools)

```toml
[sidekick]
extensions_summary = "Search product reviews and manage review display settings"
```

### Start Sidekick from an embedded app

*Source: `2026-10-shopify-release-notes-2`.*

Call `shopify.sidekick.launch({ message })` from an embedded app in the admin to open Sidekick and send the supplied prompt as the merchant’s message. [Release note](https://shopify.dev/changelog/start-sidekick-conversations-from-your-app)

### App intents for Function-backed discounts

*Source: `2026-09-shopify-release-notes`.*

Register `shopify/Discount` `create` and `edit` actions with the `shopify-intent.json` meta-schema and `shopify/discount.json` baseline. Use a `matchValue` on `functionId` to select the Function implementation and use the edit intent’s `value` schema to carry the discount GID.

Use `admin.app.intent.link` to open a React Router flow in web admin or `admin.app.intent.render` on API `2026-04` or later for an inline extension. Discounts UI extensions targeting `admin.discount-details.function-settings.render` are promoted automatically. [Release note](https://shopify.dev/changelog/use-app-intents-for-your-discount-app)

### Purchase types in discount UI extensions

*Source: `developer-api-changelog`.*

Discount UI extensions can access `purchaseType` and `recurringCycleLimit` through the discounts API. [Release note](https://shopify.dev/changelog/new-purchasetype-and-recurringcyclelimit-fields-available-in-the-discount-ui-extension-api)

### Multiple Function settings validation errors

*Source: `2026-11-shopify-release-notes`.*

On discount and checkout rule pages from UI Extensions `2025-10` onward, reject the promise passed to `event.waitUntil()` in the `s-function-settings` submit handler with an `AggregateError` and read entries in `onError` at `event.error.errors`. The admin shows up to 10 distinct messages, trimmed to 300 characters each, and a missing, empty, or over-64-character code defaults to `UNKNOWN` on discount pages or `EXTENSION_ERROR` on checkout rule pages. [Release note](https://shopify.dev/changelog/function-settings-extensions-can-now-report-several-errors-at-once)

```jsx
async function saveSettings({minimumQuantity, percentage}) {
  const errors = [];
  if (!minimumQuantity) errors.push(new Error("Enter a minimum quantity."));
  if (percentage > 100) errors.push(new Error("Enter a percentage up to 100."));

  if (errors.length) throw new AggregateError(errors);
  // Save the validated settings here.
}

function SettingsForm({settings}) {
  return (
    <s-function-settings
      onSubmit={(event) => event.waitUntil(saveSettings(settings))}
      onError={(event) => console.error(event.error.errors)}
    />
  );
}
```

## Installation, distribution, and billing

### Identity verification for test-store installs

*Source: `2026-10-shopify-release-notes-2`.*

Installing apps on development and client-transfer stores now requires identity verification. [Release note](https://shopify.dev/changelog/app-security-updates-october-2026)

### Per-store app installation details

*Source: `2026-10-shopify-release-notes-2`.*

In the Dev Dashboard, open **Apps → app → Overview → Installs → store** to inspect installation and billing activity, the current subscription, and links to that store’s logs. Open **Stores → store** for the organization’s apps, collaborators, and earnings on that store. [Release note](https://shopify.dev/changelog/store-and-app-install-details-in-the-dev-dashboard)

### Admin-created custom app management

*Source: `2026-11-shopify-release-notes`.*

Manage credentials, API and webhook logs, and optional IP restrictions for admin-created custom apps, including transferred apps, in the merchant's Dev Dashboard. Their existing tokens, scopes, and webhook subscriptions carry over. [Release note](https://shopify.dev/changelog/admin-created-custom-apps-are-now-built-and-managed-in-the-dev-dashboard)

### App Store submission and listing requirements

*Source: `2026-11-shopify-release-notes`.*

Since November 10, developers submitting new apps must verify their identity, and each existing app needs at least 10 installs on full-priced stores before the developer can list another app. Repeated rejections lengthen the cooldown before resubmission, and listings with zero installs after six months are automatically removed. [Release note](https://shopify.dev/changelog/shopify-app-store-submission-requirements-build-grow-then-expand)

### Self-service App Store removal

*Source: `2026-11-shopify-release-notes`.*

In **Partner Dashboard → Apps → app → Distribution → Remove from App Store**, choose a sunset date at least 30 days out to remove the listing immediately, with a new review required to relist. Before the sunset date, notify existing merchants, cancel subscriptions with `appSubscriptionCancel`, and uninstall remaining installations with `appUninstall`. [Release note](https://shopify.dev/changelog/remove-your-app-from-the-shopify-app-store-yourself)

### Theme app add-ons

*Source: `2026-10-shopify-release-notes-2`.*

In the Partner Dashboard, add a published storefront app built with theme app extensions to a Theme Store listing so merchants can install it with the theme. The same organization must own the app and listing, and each theme can use one listed or unlisted app add-on. [Release note](https://shopify.dev/changelog/introducing-theme-app-add-ons-build-and-bundle-apps-with-your-themes)

### Migrating Billing API subscriptions to App Pricing

*Source: `2026-09-shopify-release-notes`.*

Use the Partner Dashboard to map and migrate simple subscriptions to App Pricing, or `shopify app subscription-migrations` to list status, schedule bulk moves for usage-based or private plans and price adjustments, and cancel pending moves scheduled through either interface. Subscriptions move at the start of the next billing cycle without new merchant approval. [Release note](https://shopify.dev/changelog/move-existing-subscriptions-to-shopify-app-pricing)

### Public plan feature requirements

*Source: `2026-10-shopify-release-notes-2`.*

In the App Pricing public plan editor, use **Store requirements** to require all-page checkout UI extensions and branding customizations, direct company catalogs for B2B, or both. The platform checks eligibility at plan selection and charge approval, and existing subscriptions retain the plan until canceled. [Release note](https://shopify.dev/changelog/plan-feature-targeting)

### Partner API subscription cancellation

*Source: `developer-api-changelog`.*

Use `appSubscriptionCancel` in the Partner API to cancel an app subscription. [Release note](https://shopify.dev/changelog/new-appsubscriptioncancel-mutation-in-the-partner-api)
