# Persistence, Foundation, and Commerce

## Core Data stores and concurrency

### Removed Core Data ubiquity options (26.0)

Remove `NSPersistentStoreUbiquitousContentNameKey`, `NSPersistentStoreUbiquitousContentURLKey`, `NSPersistentStoreUbiquitousPeerTokenOption`, `NSPersistentStoreRemoveUbiquitousMetadataOption`, `NSPersistentStoreUbiquitousContainerIdentifierKey`, and `NSPersistentStoreRebuildFromUbiquitousContentOption` from persistent-store options. Opening a store with these keys produces errors for apps rebuilt with the iOS or macOS 26 SDK and warnings for older builds. Removing the options preserves access to the local store and ends legacy sync.

### Core Data concurrency annotations (26.0)

The 26 SDK imports `NSManagedObject` as nonisolated and non-Sendable, and `NSManagedObjectContext` as nonisolated and Sendable. Context `perform` methods now require Sendable closures, so keep managed objects on their context's queue and use the context to schedule work there.

## Foundation strings and dates

### Localized string interpolation (26.0)

Interpolating nonlocalized types into `LocalizedStringResource`, `String(localized:)`, or `AttributedString(localized:)` now produces a deprecation warning. Interpolate a localized value, or use `String(describing: value)` when the nonlocalized representation is intentional.

### ISO 8601 fractional seconds (26.0)

`Date.ISO8601FormatStyle` parsing now accepts timestamps with or without fractional seconds regardless of the `includingFractionalSeconds` setting.

### UTF-16 byte counts (26.0)

`lengthOfBytes(using: .utf16)` can return an incorrect length for Swift strings on this release. The issue also affects `lengthOfBytesUsingEncoding:` with `NSUTF16StringEncoding` or `NSUnicodeStringEncoding` on bridged strings.

## Age range requests

### Declared Age Range onboarding (26.0)

If a parent's Always or Never choice during onboarding leaves `requestAgeRange` pending, requesting the age range again can return a result. On iOS, if the call incorrectly returns `notAvailable`, sign out and back in or retry after 24 hours.

## StoreKit entitlements, platforms, and offers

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

### StoreKit platform type (18.4)

`AppTransaction.originalPlatform` uses `AppStore.Platform`. Handle watchOS under the `iOS` case because the separate `watchOS` case was removed.

### StoreKit transaction metadata (18.4)

StoreKit adds `appTransactionID`, `originalPlatform`, and `period` metadata across `AppTransaction`, `Transaction`, `Transaction.Offer`, and `Product.SubscriptionInfo.RenewalInfo`.

### StoreKit introductory-offer overrides (18.4)

Pass a compact JWS signed by your server in `Product.PurchaseOption.introductoryOfferEligibility(compactJWS:)`. The signed payload can block redemption or apply the offer even when the customer would otherwise be ineligible.

```swift
let result = try await product.purchase(options: [
    .introductoryOfferEligibility(compactJWS: signedEligibility)
])
```

### StoreKit introductory-offer eligibility without sign-in (18.4)

`isEligibleForIntroOffer(for:)` returns `false` when the user has no signed-in App Store account. Have the user sign in before requesting eligibility again.

## Ad attribution and postback testing

### AdAttributionKit overlapping re-engagement conversions (18.4)

Multiple re-engagement conversions can run concurrently. Pass the conversion tag from the re-engagement URL parameter to `updateConversionValue` to update the matching conversion.

### AdAttributionKit development postbacks (18.4)

Use Settings → Developer → Ad Attribution Testing to create and inspect development postbacks for an Xcode-built advertised app. The test can run before marketplace distribution and without a separate publisher app to sign and display ads.
