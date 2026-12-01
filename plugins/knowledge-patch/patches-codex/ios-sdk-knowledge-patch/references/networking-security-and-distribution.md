# Networking, Security, and Distribution

## Network protocols and HTTP loading

### SDK-linked TLS minimum (26.0)

For apps linked with the iOS or macOS 26 SDK, the default minimum for URLSession and Network framework connections rises from TLS 1.0 to 1.2. For a legacy endpoint that cannot be updated, configure the minimum explicitly with `URLSessionConfiguration.tlsMinimumSupportedProtocolVersion` or `sec_protocol_options_set_min_tls_protocol_version`.

### IKEv2 cryptography removals (26.0)

Update IKEv2 client and server proposals to drop DES, 3DES, SHA1-96, SHA1-160, and Diffie–Hellman groups below 14. These choices are unsupported on version 26.

### URLSession HTTP loading mode (18.4)

Opt in to the new HTTP loading mode on the configuration before creating the session. A future release will make this mode the default.

```swift
let configuration = URLSessionConfiguration.default
configuration.usesClassicLoadingMode = false
let session = URLSession(configuration: configuration)
```

## Team-scoped resources and Push to Talk

### Team-scoped named semaphores (26.0)

For processes with a Team ID entitlement, `sem_open` and `sem_unlink` restrict named semaphore lookup and removal to the signing team.

### Push to Talk entitlement removal (26.0)

Apps built with the iOS 26 SDK or later must replace `com.apple.developer.pushkit.unrestricted-voip.ptt` with the Push to Talk framework introduced in iOS 16.

## App Store submissions and availability

### Minimum toolchain for App Store Connect uploads

Since April 28, 2026, App Store Connect uploads for iOS, iPadOS, tvOS, visionOS, and watchOS require Xcode 26 or later and at least the version 26 SDK for the app's platform.

### Age-rating questionnaire for app updates

Since January 31, 2026, submitting updates requires answering the revised age-rating questions for each app under **App Information** in App Store Connect.

### Quarantine attribute on macOS uploads

Since February 18, 2025, uploading a macOS app for TestFlight or App Store distribution requires removing the `com.apple.quarantine` extended attribute from all files in the app bundle.

### EU trader status for submissions and distribution

App updates for EU distribution have required trader status since October 16, 2024. Since February 17, 2025, an app can stay available in EU storefronts only after its trader status is provided and verified.

### Game Center submission requirements

Since August 16, 2023, new iOS, iPadOS, and tvOS apps and updates that offer Game Center features must include the Game Center entitlement in the entitlements plist and configure those features in App Store Connect before submission.

## Provider trust and receipt validation

### APNs server certificate trust

Add the SHA-2 `USERTrust RSA Certification Authority` root to the trust store used by your APNs provider. The APNs server certificate changed in sandbox on January 20, 2025 and in production on February 24, 2025.

### Receipt-signing intermediate certificate

On-device receipt validation must support the SHA-256 intermediate used for new submissions, updates, and sandbox receipts since August 16, 2023. The SHA-1 intermediate expired on January 24, 2025, and verification through StoreKit `AppTransaction` and `Transaction` or the existing `verifyReceipt` endpoint already handles the transition.

## App Store automation and reporting

### XML feed migration to the REST API

Use the App Store Connect REST API for workflows that managed in-app purchases, subscriptions, app metadata, or pricing through the XML feed before support ended on November 9, 2022. Game Center management moved off the XML feed on July 15, 2024.

### Subscription report version

Subscription report version 1.2 was retired on March 1, 2023. Set the report version parameter to `1.3` for automated downloads through the App Store Connect API or Reporter.

## Enterprise distribution recovery

### Enterprise app launch recovery (18.5)

If enterprise apps failed to launch on a device running iOS 18 or later, uninstall all enterprise apps from the affected device and reinstall them.
