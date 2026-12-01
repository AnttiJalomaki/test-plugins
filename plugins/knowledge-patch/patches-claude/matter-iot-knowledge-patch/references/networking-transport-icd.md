# Networking, Transport, and ICD Behavior

## BLE platform integration

### BLE platform delegates and events (1.4.2.0)

`BlePlatformDelegate` operations now return `CHIP_ERROR`, and obsolete operations were removed. Platform implementations can disable BLE-related device events and query layer state through `BleLayer` accessors.

### Lowercase BLE UUID strings (sdk-v1.4.2.0)

The SDK's BLE UUID string constants now use lowercase. Normalize UUID text before comparing it with these constants in platform adapters that use case-sensitive string comparisons.

### BLE connection with multiple discriminators (1.4.2.0)

The SDK adds a BLE connection API that takes multiple discriminators for commissioning from concatenated setup payloads. Darwin implements this API.

## Wi-Fi PAF commissioning and connections

### Wi-Fi PAF commissioning (1.4.2.0)

`chip-tool` and Linux apps gain `--wifipaf` for Wi-Fi PAF commissioning. This path uses MRP and defers PAF sends while the Wi-Fi resource is unavailable.

### Wi-Fi PAF connection establishment (2026-09-project-chip-connectedhomeip-release-notes)

Publisher endpoints now time out pending Wi-Fi PAF connection establishment.

## TCP, large payloads, and secure sessions

### TCP transport for large transfers (1.5)

The Matter specification includes full TCP transport support for large messages and data sets. It can carry workloads such as camera data, richer images, and firmware transfers.

### Controller transport payload capability (1.4.2.0)

Controller connection setup can select a transport for large payloads. The Python controller and script bindings expose `TransportPayloadCapability`, and the Python controller can also be built with TCP disabled.

### Opting in to large interaction payloads (1.5.0.0)

Set `AllowLargePayload` on the controller's `InvokeCommandRequest` when an invocation needs large-payload transport. `BufferedReadCallback` also accepts large payloads, and Matter.framework adds support for large-payload commands.

### TCP listener and connection lifecycle (1.4.2.0)

The TCP server listener can be enabled separately from TCP transport support, and accepted connections use TCP keepalive. An oversized inbound message closes the TCP connection, and disconnecting on the client marks the associated session for eviction.

### TCP over IPv4 (1.5.0.0)

The SDK supports Matter TCP connections over IPv4.

### ESP TCP transport (1.5.1.0)

ESP builds of the 1.5 SDK now support Matter TCP transport, including for interactions that need large payloads.

### Secure-session notifications (1.4.2.0)

The platform posts `SecureSessionEstablished` when a secure session is established. Session hang notifications now use `NotifySessionHang` in place of `DispatchSessionEvent`.

## MRP retry timing and analytics

### Thread MRP retry default (1.4.2.0)

Thread builds use a longer default MRP retry interval. Account for the new default when setting transmission or test timeouts.

### MRP backoff for sleepy peers (1.6.0.0)

Message Reliability Protocol backoff calculations now honor the peer’s Sleepy Active Threshold (SAT). Retransmission timing can vary with the threshold advertised by the peer.

### MRP backoff duration type (sdk-releases)

In v1.4.0.0 and v1.4.2.0, MRP's `GetBackoff()` uses `Timeout` in place of `Timestamp`. Treat its backoff as a duration when calculating a retry deadline.

### MRP transmit analytics (1.4.2.0)

An MRP analytics delegate can receive `TransmitEvent` data that includes the retransmission count and acknowledgment latency.

## DNS-SD discovery and advertisements

### Continuous operational discovery (1.4.2.0)

Linux supports continuous queries for operational discovery. Minimal mDNS keeps a browse running after the first result, and mDNS can report results from all interfaces.

### DNS-SD configuration (1.4.2.0)

The DNS-SD implementation can be selected at runtime, and build-time macros configure minimum and maximum address-resolution lookup times. The SDK's `kHostNameMaxLength` is now 40 bytes.

### DNS-SD advertisements (1.4.2.0)

The TCP capability in DNS-SD advertisements is a bitmap with separate client and server bits. Minimal mDNS sets the cache-flush bit on commissionable-node advertisements, and the SDK omits IPv4 addresses from advertisements when the IPv4 and IPv6 ports differ.

### DNS-SD optional fields (sdk-v1.4.2.0)

DNS-SD types use `std::optional` in place of `chip::Optional`. Code that consumes these fields can replace `HasValue()` and `Value()` with `has_value()` and `value()`.

### Sleepy Active Threshold in discovery (sdk-releases)

The v1.2.0.0 SDK adds `SAT` as a common DNS-SD TXT key carrying the Sleepy Active Threshold.

### Linux mDNS advertisements (2026-09-project-chip-connectedhomeip-release-notes)

Linux suppresses mDNS advertisements for services it cannot resolve.

## ICD timing, check-ins, and subscription lifecycle

### Bridged-device KeepActive fields (1.4.2.0)

Bridged Device Information's `KeepActive` command gains `StayActiveDuration` and `TimeoutMs`, so callers can supply an active duration and a separate timeout.

### ICD check-in lifecycle (1.4.2.0)

The ICD manager handles check-ins at boot, checks for persisted subscriptions, and supports check-in backoff. The manager and the ICD Management cluster also support client type.

### ICD application timing (1.4.2.0)

Applications can obtain `ActiveModeDuration`, `ActiveModeThreshold`, and `IdleModeDuration`, including on Android. Python gains ICD support in its controller bindings.

### ICD idle-mode duration getter (sdk-1.5.0.0)

The ICD getter now returns the maximum applicable `IdleModeDuration` value.

### Short idle mode duration (1.5.0.1)

`ICDConfigurationData` now exposes `ShortIdleModeDuration` as a separate duration for short idle mode.

### ICD observer pool default (1.5.0.1)

The ICD server defaults `CHIP_CONFIG_ICD_OBSERVERS_POOL_SIZE` to `3` for builds that leave it unset.

### ICD Management integration (1.5.0.0)

Use `ICDManagement` in place of `IcdManagement` in SDK references. Successful `RegisterClient` and `UnregisterClient` operations now trigger an attribute-change notification.

### Android ICD client information removal (sdk-v1.4.2.0)

The Android controller bindings support removing stored ICD client information.

### Long Idle Time check-ins (1.5.0.0)

A Long Idle Time ICD attempts a check-in when a subscription goes away and check-in is allowed. The controller also uses a longer CASE Sigma1 retransmission interval for Long Idle Time devices.

### Long Idle Time subscription persistence (1.6.0.0)

Persistent subscriptions are disabled on Long Idle Time ICDs. Controllers that need reports after a device restart should be prepared to establish a new subscription.

### ICD check-in dispatch (1.6.0.0)

The Long Idle Time and Short Idle Time check-in dispatch path uses `NotifySendCheckIn`. Android chip-tool adds support for both idle modes.

### Thread attachment and ICD check-ins (2026-09-project-chip-connectedhomeip-release-notes)

An unattached Thread ICD defers entry into `ActiveMode` and Check-In dispatch until its Thread interface attaches.

### ICD commissioning response matching (2026-09-project-chip-connectedhomeip-release-notes)

The commissioner keeps the ICD commissioning step pending when it receives a mismatched ICD management response.

### Zephyr short idle polling interval (2026-09-project-chip-connectedhomeip-release-notes)

Common Zephyr Kconfigs expose `ICD_SIT_POLLING_INTERVAL` for Short Idle Time polling.

## Thread datasets and network infrastructure

### Network infrastructure requirements (1.4.2)

A Thread Border Router included in a Network Infrastructure Manager must be certified for Thread 1.4 and support at least 150 devices. A Wi-Fi access point must support 100 simultaneous associations, Extended Sleep, and Proxy ARP/NDP.

### Thread Border Router Management server (1.4.2.0)

The SDK supplies a Thread Border Router Management server and a generic Thread border router delegate. The server includes `PendingDatasetTimestamp` and checks for a CASE session.

### OpenWrt border-router integration (1.5.0.0)

The `network-manager-app` supports integrating an OpenThread Border Router on OpenWrt.

### Thread operational dataset views (sdk-releases)

The v1.5.0.0 SDK makes `OperationalDatasetView` a base class of `OperationalDataset`. Functions that only inspect a Thread dataset can accept the view type.

## BDX, diagnostics, and OTA transfers

### BDX transfer rejection (sdk-v1.4.2.0)

BDX implements `BdxTransferSession::RejectTransfer` for callers that need to decline a transfer request.

### BDX transfers during controller shutdown (sdk-v1.4.2.0)

Controller shutdown aborts in-progress BDX transfers as needed. Keep the controller running until any required transfer completes.

### Diagnostic Logs transfer block size (1.5.0.0)

Both the controller and the device can configure the maximum BDX block size for `DiagnosticLogs` transfers.

### BDX block-size negotiation (2026-09-project-chip-connectedhomeip-release-notes)

The SDK rejects a BDX Accept message if its `MaxBlockSize` exceeds the size proposed for the transfer.

### OTA transfer requester binding (2026-09-project-chip-connectedhomeip-release-notes)

The OTA Provider binds the BDX transfer to the node that sent `QueryImage`. Use that same node for the download.

## Groupcast, group keys, and access validation

### Groupcast build opt-in (1.6.0.0)

Groupcast is disabled by default. Enable it at build time to use the Groupcast protocol and clusters, group KeySet extensions, and Thread Groupcast border routing.

```gn
chip_enable_groupcast = true
```

### Groupcast in ESP32 builds (2026-09-project-chip-connectedhomeip-release-notes)

Enable Groupcast on ESP32 through the SDK build configuration.

```kconfig
CONFIG_ENABLE_GROUPCAST=y
```

### Groupcast and auxiliary access control (2026-09-project-chip-connectedhomeip-release-notes)

The Groupcast schema adds `GroupcastTesting` commands and events, `ConfigureAuxiliaryACL`, and `LN` feature gating. Access Control adds the `AUX` feature for automatically generated auxiliary entries, with `AccessControlAuxiliaryTypeEnum` and the `AuxiliaryAccessUpdated` event.

### Groupcast access validation (1.6.0.0)

Groupcast validates auxiliary ACL entries and checks privileges for endpoint commands. The SDK adds Groupcast conformance coverage in `TC-GC`, `TC-SC-5.2`, `TC-SC-5.3`, and `TC-SM-1.1`.

### Group Key Management revision 4 (2026-09-project-chip-connectedhomeip-release-notes)

`GroupKeyMap` now has Changes Omitted (`C`) quality, so wildcard subscription consumers should account for omitted changes. Remove `GroupKeyMulticastPolicy` from `GroupKeySetStruct` initializers and generated binding references.

### Group message privacy (2026-09-project-chip-connectedhomeip-release-notes)

The SDK sets the privacy flag on every outbound group message.

### Group table reports (sdk-releases)

The v1.2.0.1 SDK reports `GroupTable` changes, so controllers can subscribe to updates to group membership.
