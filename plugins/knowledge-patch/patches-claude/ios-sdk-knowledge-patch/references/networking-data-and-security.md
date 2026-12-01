# Networking, Data, and Security

## Core Data stores and concurrency

### Removed Core Data ubiquity options (26.0)

Remove `NSPersistentStoreUbiquitousContentNameKey`, `NSPersistentStoreUbiquitousContentURLKey`, `NSPersistentStoreUbiquitousPeerTokenOption`, `NSPersistentStoreRemoveUbiquitousMetadataOption`, `NSPersistentStoreUbiquitousContainerIdentifierKey`, and `NSPersistentStoreRebuildFromUbiquitousContentOption` from persistent-store options. Opening a store with these keys produces errors for apps rebuilt with the iOS or macOS 26 SDK and warnings for older builds. Removing the options preserves access to the local store and ends legacy sync.

### Core Data concurrency annotations (26.0)

The 26 SDK imports `NSManagedObject` as nonisolated and non-Sendable, and `NSManagedObjectContext` as nonisolated and Sendable. Context `perform` methods now require Sendable closures, so keep managed objects on their context's queue and use the context to schedule work there.

## Network protocols and HTTP loading

### IKEv2 cryptography removals (26.0)

Update IKEv2 client and server proposals to drop DES, 3DES, SHA1-96, SHA1-160, and Diffie–Hellman groups below 14. These choices are unsupported on version 26.

### SDK-linked TLS minimum (26.0)

For apps linked with the iOS or macOS 26 SDK, the default minimum for URLSession and Network framework connections rises from TLS 1.0 to 1.2. For a legacy endpoint that cannot be updated, configure the minimum explicitly with `URLSessionConfiguration.tlsMinimumSupportedProtocolVersion` or `sec_protocol_options_set_min_tls_protocol_version`.

### URLSession HTTP loading mode (18.4)

Opt in to the new HTTP loading mode on the configuration before creating the session. A future release will make this mode the default.

```swift
let configuration = URLSessionConfiguration.default
configuration.usesClassicLoadingMode = false
let session = URLSession(configuration: configuration)
```

## Push services and certificate trust

### Push to Talk entitlement removal (26.0)

Apps built with the iOS 26 SDK or later must replace `com.apple.developer.pushkit.unrestricted-voip.ptt` with the Push to Talk framework introduced in iOS 16.

### APNs server certificate trust

Add the SHA-2 `USERTrust RSA Certification Authority` root to the trust store used by your APNs provider. The APNs server certificate changed in sandbox on January 20, 2025 and in production on February 24, 2025.

## Team-scoped system resources

### Team-scoped named semaphores (26.0)

For processes with a Team ID entitlement, `sem_open` and `sem_unlink` restrict named semaphore lookup and removal to the signing team.
