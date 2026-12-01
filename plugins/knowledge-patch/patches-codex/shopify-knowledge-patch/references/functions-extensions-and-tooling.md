# Functions, Extensions, and Tooling

## Function execution, input data, and network calls

### Discounts Allocator Function preview removal

*Attribution: `2026-09-shopify-release-notes`.*

Remove extensions targeting `purchase.discounts-allocator.run` before running `shopify app deploy`, which rejects the entire deployment if the target is present. The preview functions were unregistered, and `discountsAllocatorFunctionRegister` and `discountsAllocatorFunctionUnregister` were removed from `unstable`. Use the Discount Function API to create discounts. [Release note](https://shopify.dev/changelog/discounts-allocator-function-api-developer-preview-has-ended)

### Function metafield variables

*Attribution: `api-contract-2025-current`.*

Malformed metafields used as Function input-query variables now fail execution with `InvalidVariableValueError` across Function APIs in `2025-01`. Validate the stored values before running the Function.

### Function external-call response headers

*Attribution: `api-contract-2025-current`.*

In `2025-01`, replace the deprecated `HttpResponse.headers` list with `header(name: "content-type") { value }`. The required header name is case-insensitive.

### JSON bodies for Function network calls

*Attribution: `api-contract-2025-current`.*

For Function network calls in `2025-01`, `JSON_body` sets `Content-Type` to `application/json` when no header was supplied. Send one body field because `body` takes precedence when both fields are present.

### Customer creation time in Functions

*Attribution: `developer-api-changelog`.*

Select `Customer.createdAt` in a Function input query when rules depend on the age of a customer record. [Release note](https://shopify.dev/changelog/createdat-is-now-available-on-the-customer-object-in-shopify-functions)

### Shop User metafields in Functions

*Attribution: `developer-api-changelog`.*

Functions can read Shop User metafields as input data. [Release note](https://shopify.dev/changelog/shop-user-metafields-in-shopify-functions)

### Delivery option metafields in Functions

*Attribution: `2026-09-shopify-release-notes`.*

In Functions API `2026-10`, select `metafield(namespace: "$app:carrier", key: "priority") { jsonValue }` on `cart.deliveryGroups.deliveryOptions`. Carrier responses and delivery option generators attach these checkout-scoped values. Functions can read their own app-reserved and shared namespaces, and a different app’s reserved namespace resolves to `null`. The legacy Order Discounts and Product Discounts APIs always return empty delivery groups. [Release note](https://shopify.dev/changelog/delivery-options-in-shopify-functions-input-now-expose-their-metafields)

## UI extension configuration, navigation, and diagnostics

### UI extension bundle size exceptions

*Attribution: `2026-09-shopify-release-notes`.*

UI extensions on API `2025-10` or later have a compressed JavaScript limit of 64 KB per extension, with 128 KB for full-page customer account extensions. To request an exception for an existing extension after optimizing, run `shopify app build` and submit the minified bundle and esbuild metafile through the exception form. [Release note and form](https://shopify.dev/changelog/request-a-bundle-size-exception-for-existing-ui-extensions)

### UI extension locale file limits

*Attribution: `2026-10-shopify-release-notes-2`.*

UI extension deploys across all API versions can exceed 256 KB total in `locales/`. Keep each file within 30 KB. [Release note](https://shopify.dev/changelog/ui-extensions-now-support-a-larger-number-of-locales)

### Checkout metafields in UI extensions

*Attribution: `developer-api-changelog`.*

Checkout metafields are deprecated in both Checkout and Customer Account UI extensions. Update extensions that depend on this source of metafield data. [Release note](https://shopify.dev/changelog/deprecation-of-checkout-metafields-in-checkout-and-customer-account-ui-extensions)

### Metafield owner types in UI extension configuration

*Attribution: `2026-10-shopify-release-notes-1`.*

Checkout and Customer Account extensions can declare `owner_type` in `[[extensions.metafields]]` or `[[extensions.targeting.metafields]]` on `2026-10`. Deploys targeting `2027-01` or later require it on every declaration. Repeat a namespace and key in a separate declaration for each owner type you use. [Release note](https://shopify.dev/changelog/metafield-owner-types-required-for-checkout-and-customer-account-ui-extensions)

```toml
[[extensions.metafields]]
namespace = "custom"
key = "care_instructions"
owner_type = "PRODUCT"
```

### Customer Account navigation event origin

*Attribution: `2026-10-shopify-release-notes-2`.*

In `2027-01` on `customer-account.page.render` and `customer-account.order.page.render`, `currententrychange` supplies the previous entry in `event.from`. Read `shopify.navigation.currentEntry.url` for the destination on `2025-10` and later, so you can migrate before upgrading. [Release note](https://shopify.dev/changelog/currententrychange-now-returns-the-previous-page-in-event-from-for-customer-account-full-page-extensions)

```js
shopify.navigation.addEventListener("currententrychange", () => {
  setPath(new URL(shopify.navigation.currentEntry.url).pathname);
});
```

### UI extension mount failure logs

*Attribution: `2026-11-shopify-release-notes`.*

For Checkout and Customer Account UI extensions, open **Operations** on the app's Dev Dashboard home page to see app-caused mount failure rates and ranked installations with at least 10 loads, or filter failed **UI extension** events in **Logs** by store, extension, target, or result. Upcoming merchant health ratings use seven days of loads and require at least 10 loads, with Warning based on more than 5% failing for three days and Critical based on more than 50% failing for two days. [Release note](https://shopify.dev/changelog/you-can-now-see-how-often-your-checkout-and-customer-account-ui-extensions-fail-to-load-because-of-your-app-and-on-which-stores-in-the-dev-dashboard)

## Discount intents and Function settings

### App intents for Function-backed discounts

*Attribution: `2026-09-shopify-release-notes`.*

Register `shopify/Discount` `create` and `edit` actions with the `shopify-intent.json` meta-schema and `shopify/discount.json` baseline. Use a `matchValue` on `functionId` to select the Function implementation and use the edit intent’s `value` schema to carry the discount GID.

Use `admin.app.intent.link` to open a React Router flow in web admin or `admin.app.intent.render` on API `2026-04` or later for an inline extension. Discounts UI extensions targeting `admin.discount-details.function-settings.render` are promoted automatically. [Release note](https://shopify.dev/changelog/use-app-intents-for-your-discount-app)

### Purchase types in discount UI extensions

*Attribution: `developer-api-changelog`.*

Discount UI extensions can access `purchaseType` and `recurringCycleLimit` through the discounts API. [Release note](https://shopify.dev/changelog/new-purchasetype-and-recurringcyclelimit-fields-available-in-the-discount-ui-extension-api)

### Multiple Function settings validation errors

*Attribution: `2026-11-shopify-release-notes`.*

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

## POS state, writes, navigation, and hardware

### Reactive POS staff member

*Attribution: `2026-09-shopify-release-notes`.*

POS UI Extensions `2026-10` removes `session.currentSession.staffMemberId`. Read `session.staffMember.value?.id` and use `session.staffMember.subscribe(callback)` to react to staff changes, or import `@shopify/ui-extensions/preact` and read `.value` during render. Receipt targets expose their staff ID through `BaseData.session.staffMemberId`. [Release note](https://shopify.dev/changelog/removed-session-currentsession-staffmemberid-from-pos-ui-extensions-2026-10)

### POS cart write rejections

*Attribution: `2026-10-shopify-release-notes-1`.*

In POS UI Extensions `2026-10`, mutations such as `bulkCartUpdate`, `applyCartDiscount`, and the new `updateLineItemQuantity` reject unless POS confirms the write. On `POS refused the cart update. The cart was not changed.`, retry when cart editing resumes. On `POS could not confirm the cart update.`, reread the cart before retrying because some changes may already have applied. [Release note](https://shopify.dev/changelog/cart-mutations-reject-unconfirmed-writes-in-pos-ui-extensions-2026-10)

### POS navigation transition completion

*Attribution: `2026-10-shopify-release-notes-1`.*

With POS UI Extensions `2026-10` on supported POS builds, listen for `navigatesuccess` to run code after the native transition. Register on the screen that will reappear for back navigation. The `navigate()` promise and `currententrychange` can complete before the transition ends. [Release note](https://shopify.dev/changelog/detect-when-a-pos-extension-screen-finishes-navigating)

### Published POS extension version

*Attribution: `2026-10-shopify-release-notes-1`.*

In POS UI Extensions `2026-10`, `shopify.extension.version` is the published deployment name shown in the Dev Dashboard, or `undefined` under a local development server. Compare names for equality because they are opaque. [Release note](https://shopify.dev/changelog/identify-the-published-version-running-in-a-pos-extension)

### POS fiscal register identifier

*Attribution: `2026-10-shopify-release-notes-1`.*

In Admin GraphQL `2026-10`, select `fiscalDeviceIdentifier` on `pointOfSaleDevice(id: ...)` using the POS extension's `session.deviceId` (available since `2026-04`). The identifier stays stable for the life of the device’s fiscal registration. Expect null for devices at locations without a fiscal registration requirement. Sweden is the first supported country. [Release note](https://shopify.dev/changelog/new-fiscaldeviceidentifier-field-on-pointofsaledevice)

### Virtualized POS lists

*Attribution: `2026-10-shopify-release-notes-2`.*

POS UI Extensions `2026-10` on POS 11.17.0 or later can migrate the legacy `List` from `2025-07` to `s-pos-list`. Pass rows as plain data and provide a web component template for each row type. [Release note](https://shopify.dev/changelog/pos-ui-extensions-2026-10-adds-s-pos-list-a-virtualized-list-with-custom-row-templates)

### Reactive POS storage

*Attribution: `2026-10-shopify-release-notes-2`.*

In POS UI Extensions `2026-10`, `shopify.storage.current` exposes read-only signals for storage keys, including changes made by other targets of the same extension on the same device. Handle `undefined` while a key loads and for missing keys, and use the existing Storage API methods to write or remove values. [Release note](https://shopify.dev/changelog/pos-ui-extensions-now-support-reactive-storage-access)

### POS background extensions

*Attribution: `developer-api-changelog`.*

POS UI extensions support a background target for work that needs to run outside a visible extension interface. [Release note](https://shopify.dev/changelog/pos-extensions-now-supports-a-background-extension-target)

### POS receipt printing

*Attribution: `developer-api-changelog`.*

POS UI extensions can print directly to connected hardware receipt printers. [Release note](https://shopify.dev/changelog/pos-ui-extensions-can-now-print-directly-to-hardware-receipt-printers)

## App Home, App Bridge, Polaris, and Sidekick

### Hosted App Home extensions

*Attribution: `developer-api-changelog`.*

Custom-distribution apps can build a hosted App Home with Preact and Polaris web components. Target `admin.app.home.render`. [Release note](https://shopify.dev/changelog/build-app-home-as-a-ui-extension)

### Primary actions in mobile App Bridge

*Attribution: `developer-api-changelog`.*

Mobile App Bridge removes `ActionBar`. Use the `TitleBar` primary action, which renders as an icon button on mobile. [Release note](https://shopify.dev/changelog/primary-action-icon-replaces-actionbar-on-mobile)

### Polaris CDN 1.1 components and event behavior

*Attribution: `2026-09-shopify-release-notes`.*

`polaris.js` and `polaris-1.js` now serve 1.1, and `polaris-1.1.js` pins the minor version. New components include `EmptyState`, `Number` (replacing the deprecated `fontVariantNumeric` property), and `Progress`. Set `fontSize` on `Heading`, `Paragraph`, and `Text`, `visibleMonths` to `auto`, `1`, or `2` on `DatePicker`, and `supplementalStart` on `Page`.

Listen for `show`, `hide`, `aftershow`, `afterhide`, and `aftertoggle` directly on the overlay or use its corresponding `on*` properties. Setting a `DatePicker` to its current value suppresses duplicate `input` and `change` events, and `NumberField` accepts scientific notation. [Release note](https://shopify.dev/changelog/polaris-cdn-1-1-is-now-stable)

### Polaris 2.0 release candidate for embedded App Home

*Attribution: `2026-09-shopify-release-notes`.*

Load the release candidate explicitly for embedded App Home. It matches each store’s active admin design and uses the new design outside the admin. Admin UI and App Home UI extensions pick up the design automatically.

Use `--shopify-safe-area-inset-bottom` for sticky or fixed bottom content near the floating Sidekick bar. Built for Shopify apps with an embedded App Home have until May 1, 2027 to match the admin style. [Release note](https://shopify.dev/changelog/polaris-2-0-release-candidate)

```html
<script src="https://cdn.shopify.com/shopifycloud/polaris-2.0-rc.js"></script>
```

### Polaris 2.0.0-rc.1 slots and events

*Attribution: `2026-10-shopify-release-notes-1`.*

In this release candidate, a `Section` accepts a `Tooltip` in its supplemental slot and supports equal-height cards in the same `Grid`. Modal actions with `commandFor` emit a bubbling click, and `TextField` accessory clicks reach React `onClick` handlers. [Release note](https://shopify.dev/changelog/what-s-new-in-polaris-2-0-0-rc-1)

### Stable Polaris 2.0 CDN

*Attribution: `2026-10-shopify-release-notes-2`.*

Switch the script to `polaris-2.js` to track 2.x or `polaris-2.0.js` to pin the minor release. With `@shopify/shopify-app-react-router` 2.1.0 or later, set the same `polarisUrl` on `AppProvider` and in the server’s `shopifyApp` configuration, and use `@shopify/polaris-types@^2.0.0` for TypeScript. [Release note](https://shopify.dev/changelog/polaris-cdn-2-0-is-now-stable)

```html
<script src="https://cdn.shopify.com/shopifycloud/polaris-2.js"></script>
```

### Sidekick discovery for intent-only extensions

*Attribution: `2026-09-shopify-release-notes`.*

`[[extensions.targeting.intents]]` alone makes `admin.app.intent.link` and `admin.app.intent.render` extensions eligible for Sidekick. Add an `extensions_summary` under `[sidekick]` in `shopify.app.toml` before deploying an intent-only extension to pass validation. [Release note](https://shopify.dev/changelog/sidekick-can-now-invoke-app-intents-without-tools)

```toml
[sidekick]
extensions_summary = "Search product reviews and manage review display settings"
```

### Start Sidekick from an embedded app

*Attribution: `2026-10-shopify-release-notes-2`.*

Call `shopify.sidekick.launch({ message })` from an embedded app in the admin to open Sidekick and send the supplied prompt as the merchant’s message. [Release note](https://shopify.dev/changelog/start-sidekick-conversations-from-your-app)

## CLI, Toolkit, and Flow

### CLI commands for development stores

*Attribution: `2026-09-shopify-release-notes`.*

CLI 4.8 adds `shopify store create dev`, `shopify store list`, `shopify store info`, and `shopify store delete`. Deletion requires a store owner, organization owner, or organization administrator, and the 250-store organization limit counts development stores only. [Release note](https://shopify.dev/changelog/create-and-delete-dev-stores-in-shopify-cli)

### Consolidated AI Toolkit skill

*Attribution: `2026-09-shopify-release-notes`.*

Update the agent plugin or use `npx skills remove -y` with the installed legacy `shopify-` skill names, then install the unified skill with `npx skills add Shopify/shopify-ai-toolkit --skill shopify`. Use `-g` when managing a global installation. [Release note](https://shopify.dev/changelog/ai-toolkit-skills-have-been-consolidated)

### App security check

*Attribution: `2026-10-shopify-release-notes-1`.*

Run `shopify app security check` for the local check’s prompts and context. The Toolkit review covers app code, extension configuration, and dependencies and reports file locations, severity, and suggested fixes. [Release note](https://shopify.dev/changelog/build-more-secure-apps-with-shopify-s-ai-toolkit-security-check)

### Relative Flow lifecycle callback URLs

*Attribution: `2026-10-shopify-release-notes-1`.*

Set a Flow Trigger Lifecycle Callback URL to a path such as `/api/flow/lifecycle` to have `shopify app dev` resolve it against the development tunnel and `shopify app deploy` resolve it against an absolute HTTPS `application_url`. Use absolute HTTPS for callbacks hosted outside the app. [Release note](https://shopify.dev/changelog/shopify-flow-flow-trigger-lifecycle-callback-extensions-now-support-relative-url-paths)

### Flow workflow management

*Attribution: `2026-10-shopify-release-notes-2`.*

Manage your own store’s workflows through the AI Toolkit `shopify` skill or use `shopify store execute` to call the `unstable` automation workflow API. Direct API access requires the approved `write_automations` scope and is restricted from third-party apps. [Release note](https://shopify.dev/changelog/shopify-flow-manage-automations-through-admin-api)
