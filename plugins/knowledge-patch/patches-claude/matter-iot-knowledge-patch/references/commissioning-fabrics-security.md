# Commissioning, Fabrics, and Security

## Setup payloads, consent, and certification

### Enhanced Setup Flow (1.4.1)

The commissioner displays localized manufacturer terms and conditions and returns the user's consent decision to the device, which can adjust its functionality based on the response. Preserve the Custom Commissioning Flow through the manufacturer's app for commissioners without Enhanced Setup Flow support.

### Terms-and-conditions update deadline (1.4.2.0)

The General Commissioning cluster XML adds terms-and-conditions feature definitions and the provisional `TCUpdateDeadline` attribute.

### Multi-device setup QR codes (1.4.1)

A compatible commissioner can scan a single QR code containing onboarding information for several devices and use it to set up a multipack.

### Concatenated QR payload inspection (1.5.0.0)

The `chip-tool` command `parse-setup-payload` accepts concatenated QR setup payloads. In Matter.framework, `MTRSetupPayload` exposes `concatenated` and `subPayloads` for detecting and inspecting a combined payload.

### Android onboarding QR-code generation (sdk-v1.4.2.0)

The Android SDK adds Matter onboarding QR-code generation, so Android apps can generate a setup QR code from an onboarding payload.

### Certification scope (1.4.1)

Matter 1.4.1 brings Enhanced Setup Flow and NFC onboarding tags into the certification program.

## NFC and commissioning without power

### NFC onboarding tags (1.4.1)

Manufacturers can store the same onboarding payload used by Matter QR codes on an NFC tag, giving users another way to retrieve setup information when the printed code is hard to reach. After reading the tag, the commissioner completes setup over the usual commissioning transport.

### Full commissioning over NFC (1.6)

Matter 1.6 supports the full commissioning exchange over bidirectional NFC. Compatible fixtures and in-wall devices can be provisioned before mounting or full power-up.

### NFC commissioning in the SDK (1.5.0.0)

`SetupPayload`, `SetUpCodePairer`, and `AutoCommissioner` support the NFC commissioning path. Android controllers can start it through the `CHIPDeviceController` JNI method `pairDeviceThroughNfc()`.

### NFC commissioning backport reverted (sdk-1.5.1.0)

The final tag reverts the NFC commissioning change cherry-picked in PR #71378. Check NFC commissioning behavior against the tagged SDK before relying on that cherry-pick.

### Commissioning without power (sdk-1.5.0.0)

Use the SDK's `IsCommissioningWithoutPower` predicate to identify the commissioning-without-power case.

## Pairing sessions and commissioning callbacks

### PASE verifier migration (1.5.0.0)

`RendezvousParameters` no longer carries PASE verifier fields. Remove references to those fields when migrating code that constructs or inspects rendezvous parameters.

### Commissioning revocation tears down PASE (1.5.0.1)

`RevokeCommissioning` now tears down the PASE session. Establish a new PASE session before retrying commissioning after revocation.

### Scan timing and early pairing cancellation (1.5.0.0)

When the commissioner requests a network scan, it allows the commissionee at least `ScanMaxTimeSeconds`. Calling `StopPairing` before PASE is established now reports an error.

### FailSafe duration (2026-09-project-chip-connectedhomeip-release-notes)

The default FailSafe duration increases from 1 second to 20 seconds. Set an explicit duration in commissioning flows or tests that rely on fast expiration.

### Commissioning progress callbacks (1.5.0.0)

`DevicePairingDelegate` can report the start of a commissioning stage, the rendezvous parameters that succeeded for PASE, and the setup payload used when available. Android exposes the stage-start notification as `onCommissioningStageStart`.

### Endpoint information during commissioning (1.4.2.0)

Commissioners can request additional attribute reads during commissioning. Darwin exposes the endpoint-information option as `MTRCommissioningParameters.readEndpointInformation`.

### Android commissioning entry points (1.4.2.0)

Android supports establishing PASE from a setup code. `commissionDevice` supports long idle time ICDs, and the commissioning flow supports `StayActive` for those devices.

### Commissioning Proxy (2026-09-project-chip-connectedhomeip-release-notes)

The SDK adds initial cluster and generated type definitions for `CommissioningProxy` (`0x0750`).

## Network credentials and platform commissioning

### Wi-Fi-only commissioning (1.4.2)

Wi-Fi Unsynchronized Service Discovery (USD) lets a device commission over Wi-Fi without a Bluetooth LE radio. This path requires a commissioner that supports USD commissioning.

### Network credentials without a scan (1.5.0.0)

The commissioner can request network credentials without scanning, and `CHIPDeviceController` allows commissioning parameters to be updated. Android JNI exposes `ContinueCommissioningAfterConnectNetworkRequest` to resume commissioning after a network-connect request.

### Secondary network commissioning (1.4.2.0)

The auto-commissioner can commission a secondary network interface. It removes the primary network configuration if secondary commissioning fails.

### Network Commissioning handoff (1.4.2.0)

Network Commissioning disconnects from the previous network when attempting a new one.

### Darwin commissioning network data (1.5.0.0)

`MTRCommissioneeInfo` exposes the Network Commissioning `FeatureMap` values, and `MTRCommissioningDelegate` is notified when a network scan starts.

### POSIX commissioning credentials (1.5.0.0)

Linux and Darwin can load commissioning passcode and verifier configuration from `PosixConfig`.

### Commissioning time zone on Darwin (sdk-releases)

Darwin commissioning in v1.2.0.1 sets the device's time zone and daylight-saving offsets.

## User Directed Commissioning and TV casting passcodes

### Commissioner-generated passcodes in TV casting (sdk-v1.4.2.0)

The Android `tv-casting-app` supports User Directed Commissioning with a commissioner-generated passcode. Both the Linux and Android examples support the Commissioner Passcode field, and the Linux example adds support for the v1.3 `IdentificationDeclaration` message.

### User Directed Commissioning passcode display (1.5.0.0)

User Directed Commissioning messages can carry the passcode display length. Use the supplied length when rendering a commissioner-generated passcode, including any leading zeroes needed to fill it.

### Commissioner passcode readiness (sdk-releases)

The TV casting commissioner passcode flow accepts `CommissionerPasscodeReady` in v1.4.0.0 and v1.4.2.0.

## Fabric storage, synchronization, and Joint Fabric administration

### Controller restoration and fabric retention (1.4.2.0)

A controller can initialize from a fabric in storage without being given a NOC chain again. Use `deleteFromFabricTableOnShutdown` on `DeviceController` to control whether shutdown removes its fabric-table entry.

### Fabric Synchronization administration (1.4.2.0)

Linux adds the `fabric-admin` implementation. The fabric bridge and administrator can pass commissioning-window parameters including a verifier, and `CommissioningWindowOpener` can target an endpoint.

### Fabric Synchronization bits (sdk-1.4.2.0)

The SDK removes the provisional designation from the Fabric Synchronization bits in its data model.

### Joint Fabric slot usage (1.6)

Controllers from multiple ecosystems can share a fabric identity and coordinate administration and datastore state. The device uses one fabric-table slot for the joint fabric across the participating ecosystems.

### Joint Fabric administrator membership (1.6-update-2)

Administrators can be added to or removed from a Joint Fabric independently of device enrollment. Devices can belong to a Joint Fabric and traditional ecosystem fabrics at the same time.

### Joint Fabric commissioning and datastore (1.5.0.0)

`CommissioningWindowManager` handles Open Joint Commissioning Window, and `DeviceInstanceInfoProvider::GetJointFabricMode()` reports Joint Fabric mode. This release adds ICAC CSR generation and issuance and implements Joint Fabric Datastore attributes and commands.

### Joint Fabric status codes (sdk-1.5.0.0)

The SDK implements Joint Fabric status codes that controllers can use to interpret Joint Fabric operation results.

### Joint Fabric synchronization with bindings (2026-09-project-chip-connectedhomeip-release-notes)

`jf-admin-app` can synchronize nodes with non-empty binding tables without aborting.

## Attestation, certificates, and cryptographic interfaces

### Device attestation certificate revocation (1.4.2)

Ecosystems can check Certificate Revocation Lists during commissioning to identify revoked Device Attestation Certificates and warn users or block commissioning.

### Partitioned Certificate Revocation Lists (1.6)

Matter 1.6 extends attestation-certificate revocation with partitioned Certificate Revocation Lists. Each partition can be updated independently.

### Vendor ID verification credentials (1.4.2.0)

The Operational Credentials cluster implements Vendor ID verification. `CHIPCryptoPAL` can generate the verification payload, and the SDK supports the `VendorIdVerificationSigner` certificate.

### PAA certificate filenames (2026-09-project-chip-connectedhomeip-release-notes)

Production PAA certificate filenames now include `SubjectKeyId`. Update trust-store import scripts that depend on the old names.

### Certificate decode options (sdk-releases)

In v1.2.0.1, `DecodeChipCert` accepts `CertDecodeFlags` to select certificate-decoding options.

### Operational certificate signing request size (sdk-releases)

The v1.2.0.0 SDK removes its previous NOCSR request-size limits.

### Vendor-reserved NOCSR fields (2026-09-project-chip-connectedhomeip-release-notes)

The NOCSR parser accepts `vendor_reserved` fields.

### PSA-backed commissioning and ICD keys (1.4.2.0)

The crypto abstraction supports PSA-backed SPAKE2+ and introduces `PSAKeyAllocator`. The ICD server can store persistent keys in PSA.

### Raw P-256 keypair loading (1.5.0.0)

`LoadKeypairFromRaw` has moved to `P256Keypair`. Update existing raw-key loading calls to use the class member.

### Single-part authenticated encryption (1.5.0.0)

The crypto abstraction supports single-part AEAD operations for applications that encrypt or decrypt a complete message in one operation.

### PEM encoding (1.4.2.0)

`CHIPCryptoPAL` supplies a PEM encoder.

### SHA-256 initialization check (1.4.2.0)

In SHA-256 backend code, `Hash_SHA256_stream::IsInitialized()` is a protected member in this release.

## Access control and revision validation

### Access Restriction Lists (1.4.2)

Access Restriction Lists limit access to sensitive settings and data on Network Infrastructure Manager devices, such as routers and access points, to trusted, verified controllers.

### Access and path-existence error ordering (1.5.0.0)

The Interaction Model checks access before revealing path existence for reads, subscriptions, writes, and command invocations. Wildcard event reads omit unsupported event paths.

### Fabric-sensitive attribute reads (2026-09-project-chip-connectedhomeip-release-notes)

The SDK enforces fabric filtering on all fabric-sensitive attribute reads.

### Access Control cluster revisions

(1.5.0.1)

The SDK corrects the Access Control cluster revision on the 1.5 branch. Use the 1.5.0.1 definitions when checking the revision against this release.

(sdk-1.5.1.0)

The Access Control cluster XML changes its declared revision from `3` to `2`. Use revision `2` when validating generated definitions against this tag.

## Conformance documents and certification

### Commissioner certificate chains in TC-SC-3.5 (1.5.1.0)

The `TC-SC-3.5` certification test now accepts a commissioner certificate chain without an intermediate CA certificate (ICAC).

### Commissionable discovery verification (sdk-1.5.1.0)

`TC-SC-4.1` and `TC-SC-4.3` use updated verification for the DNS-SD TXT record's `T` key. The same change corrects discriminator-subtype lookup.

### Versioned Matter specification downloads (specification-download)

For implementation and conformance checks, use the Core, Application Clusters, Device Type Library, and Standard Namespace documents from the same Matter release. The download page lists all four for 1.4, 1.4.1, 1.4.2, 1.5, 1.5.1, and 1.6. [Specification downloads](https://csa-iot.org/developer-resource/specifications-download-request/#main)

### Suzi product certification (csa-newsroom)

Product certification for Suzi, the long-range Zigbee technology, opened on September 2, 2026.
