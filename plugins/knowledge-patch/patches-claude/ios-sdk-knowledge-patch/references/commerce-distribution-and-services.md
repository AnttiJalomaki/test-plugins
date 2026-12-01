# Commerce, Distribution, and Platform Services

## App Store submissions and distribution

### Minimum toolchain for App Store Connect uploads

Since April 28, 2026, App Store Connect uploads for iOS, iPadOS, tvOS, visionOS, and watchOS require Xcode 26 or later and at least the version 26 SDK for the app's platform.

### Age-rating questionnaire for app updates

Since January 31, 2026, submitting updates requires answering the revised age-rating questions for each app under **App Information** in App Store Connect.

### EU trader status for submissions and distribution

App updates for EU distribution have required trader status since October 16, 2024. Since February 17, 2025, an app can stay available in EU storefronts only after its trader status is provided and verified.

### Quarantine attribute on macOS uploads

Since February 18, 2025, uploading a macOS app for TestFlight or App Store distribution requires removing the `com.apple.quarantine` extended attribute from all files in the app bundle.

### Game Center submission requirements

Since August 16, 2023, new iOS, iPadOS, and tvOS apps and updates that offer Game Center features must include the Game Center entitlement in the entitlements plist and configure those features in App Store Connect before submission.

## StoreKit purchases and entitlements

### StoreKit product entitlement enumeration (18.4)

Replace the deprecated `Transaction.currentEntitlement(for:)` with `Transaction.currentEntitlements(for:)` to get all transactions that entitle the user to the product, including Family Sharing transactions the single-result API can miss.

```swift
var verifiedEntitlements: [Transaction] = []
for await result in Transaction.currentEntitlements(for: product.id) {
    if case .verified(let transaction) = result {
        verifiedEntitlements.append(transaction)
    }
}
```

### StoreKit introductory-offer overrides (18.4)

Pass a compact JWS signed by your server in `Product.PurchaseOption.introductoryOfferEligibility(compactJWS:)`. The signed payload can block redemption or apply the offer even when the customer would otherwise be ineligible.

```swift
let result = try await product.purchase(options: [
    .introductoryOfferEligibility(compactJWS: signedEligibility)
])
```

### StoreKit introductory-offer eligibility without sign-in (18.4)

`isEligibleForIntroOffer(for:)` returns `false` when the user has no signed-in App Store account. Have the user sign in before requesting eligibility again.

### StoreKit transaction metadata (18.4)

StoreKit adds `appTransactionID`, `originalPlatform`, and `period` metadata across `AppTransaction`, `Transaction`, `Transaction.Offer`, and `Product.SubscriptionInfo.RenewalInfo`.

### StoreKit platform type (18.4)

`AppTransaction.originalPlatform` uses `AppStore.Platform`. Handle watchOS under the `iOS` case because the separate `watchOS` case was removed.

### Receipt-signing intermediate certificate

On-device receipt validation must support the SHA-256 intermediate used for new submissions, updates, and sandbox receipts since August 16, 2023. The SHA-1 intermediate expired on January 24, 2025, and verification through StoreKit `AppTransaction` and `Transaction` or the existing `verifyReceipt` endpoint already handles the transition.

## App Store Connect automation

### XML feed migration to the REST API

Use the App Store Connect REST API for workflows that managed in-app purchases, subscriptions, app metadata, or pricing through the XML feed before support ended on November 9, 2022. Game Center management moved off the XML feed on July 15, 2024.

### Subscription report version

Subscription report version 1.2 was retired on March 1, 2023. Set the report version parameter to `1.3` for automated downloads through the App Store Connect API or Reporter.

## Ad attribution and development testing

### AdAttributionKit overlapping re-engagement conversions (18.4)

Multiple re-engagement conversions can run concurrently. Pass the conversion tag from the re-engagement URL parameter to `updateConversionValue` to update the matching conversion.

### AdAttributionKit development postbacks (18.4)

Use Settings → Developer → Ad Attribution Testing to create and inspect development postbacks for an Xcode-built advertised app. The test can run before marketplace distribution and without a separate publisher app to sign and display ads.

## Platform services and device support

### Declared Age Range onboarding (26.0)

If a parent's Always or Never choice during onboarding leaves `requestAgeRange` pending, requesting the age range again can return a result. On iOS, if the call incorrectly returns `notAvailable`, sign out and back in or retry after 24 hours.

### Background Nearby Interaction (18.4)

An app with an active Live Activity can perform Ultra Wideband ranging with Nearby Interaction while in the background.

### Broadcast extension memory limit (18.5)

Broadcast extensions have a higher per-process memory limit, allowing higher-quality capture and streaming when system resources are available.

### RealityKit device support (26.0)

On tvOS, exclude the fourth-generation Apple TV HD from RealityKit-dependent features.

### Enterprise app launch recovery (18.5)

If enterprise apps failed to launch on a device running iOS 18 or later, uninstall all enterprise apps from the affected device and reinstall them.
