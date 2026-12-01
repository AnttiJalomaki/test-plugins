# SDK Migration and Platform Integration

## Data-model providers, attributes, and interaction status

### Data-model namespace and headers (1.4.2.0)

SDK data-model APIs move from `chip::app::InteractionModel` to `chip::app::DataModel`, and the former `DataModel` interface is now `Provider`. Include `DataModelTypes.h` for data-model types previously provided by `basic-types.h`.

### Custom data-model providers (1.4.2.0)

Provider implementations enumerate metadata through span-based list iterators and use `chip::ReadOnlyBuffer` in place of `DataModelProvider::MetadataList`. The provider takes a pointer for the subject descriptor and reports endpoint device types used by access control.

### Command invocation through data-model providers (sdk-1.4.2.0)

Custom `chip::app::DataModel::Provider` implementations can handle Interaction Model command invocations through the provider interface.

### Data-model provider validation (1.5.0.0)

Data-version and attribute-existence checks now run outside `DataModel::Provider`. Custom providers can rely on the Interaction Model to perform those checks on requests it dispatches.

### Attribute access registration (1.4.2.0)

Use the separate attribute-access registry to register overrides. The free functions in `InteractionModelEngine.h` were removed, and the classes previously grouped in `AttributeAccessInterface.h` have separate headers.

### Interaction status APIs (1.4.2.0)

Provider actions return `ActionReturnStatus`, and `AddStatus` has overloads accepting `ClusterStatusCode`. `StatusIB` and `StatusCode` use `std::optional` in place of `chip::Optional`, and `StatusIB::InitFromChipError` was removed.

### ReadClient data-version filters (sdk-v1.4.2.0)

`ReadClient` can truncate the data-version filter list to fit the encoded read request. Handle attribute data for a cluster whose filter was omitted.

## Code-driven clusters and registration

### Server-cluster registration (1.5.0.0)

`ServerClusterInterfaceRegistry` moves to `app/server-cluster`, with separate registries for single- and multi-endpoint paths. Use `ServerClusterShim` when registering a legacy code-generated Ember cluster through `ServerClusterInterface`.

### Optional attributes in code-driven clusters (1.5.0.0)

Use `OptionalAttributeSet` and `AttributeSet` to pass attribute enablement into code-driven clusters, and `AttributeListBuilder` to construct their attribute lists. `IsAttributeEnabled` supports static and dynamic endpoints.

### Code-driven cluster migrations

(1.6.0.0)

Clusters migrated to `DefaultServerCluster` include Actions, Bridged Device Basic Information, Groups, Scenes Management, Unit Localization, Wi-Fi Network Management, Occupancy Sensing, Illuminance Measurement, Relative Humidity Measurement, Temperature Measurement, Air Quality, Switch, Level Control, Smoke CO Alarm, Chime, Valve Configuration and Control, Water Heater Management, Microwave Oven Control, Electrical Power Measurement, Energy EVSE, Device Energy Management, Camera AV Stream Management, and WebRTC Provider.

(2026-09-project-chip-connectedhomeip-release-notes)

`LaundryWasherControls` moves to `DefaultServerCluster`, and `OperationalState` uses the code-driven server interface. `ColorControl` and `ServiceArea` begin decoupling from Ember code generation, and integrations that reference `ModeBase` or `ModeSelect` implementation files need to account for the renamed files.

### Cluster initialization order (1.6.0.0)

Code-driven clusters initialize before Ember callbacks. Move initialization for migrated clusters from `emberAf*ClusterInitCallback` to `ServerClusterInterface` initialization hooks.

### Ember attribute accessors (1.6.0.0)

Migrated clusters have removed or renamed `emberAf*` attribute getters and setters. Use the replacement cluster APIs, including `GetDefault` where the cluster exposes it in place of direct global access.

### Nullable and quiet attribute updates (1.6.0.0)

`DefaultServerCluster::SetAttributeValue` supports `Nullable` values. Code-driven servers can emit explicit attribute modification events for quiet updates.

### Binding cluster interface (1.5.0.0)

Binding cluster structures and classes move to `chip::app::Clusters`. Implementations of `ListAttributeWriteNotification` need to accept the `accessingFabricIndex` parameter.

### Runtime cluster revision overrides (2026-09-project-chip-connectedhomeip-release-notes)

The data-model errata engine supports overriding a cluster revision at runtime. Use the effective revision when checking cluster conformance at runtime.

## Removed interfaces, C++ utilities, and error strings

### Array-size macro (1.4.2.0)

Replace `ArraySize(array)` with `MATTER_ARRAY_SIZE(array)` for C++ arrays.

```cpp
constexpr int values[] = {1, 2, 3};
static_assert(MATTER_ARRAY_SIZE(values) == 3);
```

### EventList attribute removal (1.4.2.0)

The SDK and generated code remove the `EventList` attribute. Applications that read it or reference its generated symbols need to remove that dependency.

### Device instance software version (1.5.0.0)

Remove `SoftwareVersionString` overrides from custom `DeviceInstanceInfoProvider` implementations. The member has been removed from that provider interface.

### Configuration version removal (1.5.0.1)

The 1.5 SDK branch removes configuration version support. Remove dependencies on that capability when targeting 1.5.0.1.

### Cancelable assignment (2026-09-project-chip-connectedhomeip-release-notes)

`Cancelable::operator=` is explicitly deleted. Update callers that copy-assign `Cancelable` objects.

### CharSpan string literals (1.6.0.0)

For string literals, replace `CharSpan::fromCharString("label")` with the SDK’s `"label"_span` literal.

### Fixed span absence (sdk-releases)

In v1.2.0.0, a positive-extent `FixedSpan` has no separate empty state. Use an optional span to represent a missing fixed-size buffer.

### Span deduction from `std::array` (sdk-releases)

The v1.5.0.0 SDK can deduce `chip::Span` template arguments from a `std::array`.

```cpp
std::array<int, 3> values{1, 2, 3};
chip::Span view{values};
```

### Session handle header (sdk-releases)

In v1.2.0.0, `SessionHandle.h` is removed. Include `Session.h` for `SessionHandle`.

### Source locations in error strings (sdk-v1.4.2.0)

C++20 builds add `std::source_location` support to `ChipError`. `ErrorStr(error, false)` sets `withSourceLocation` to false to omit the location from the formatted error.

### Thread-local SDK error strings (sdk-releases)

In v1.5.0.0, the formatted `CHIP_ERROR` string uses thread-local storage. Copy the text into owned storage before retaining it across formatting calls or passing it to another thread.

## Python controller integration

### Python asynchronous controller calls (1.4.2.0)

`GetConnectedDevice` and `DiscoverCommissionableNodes` support asyncio. Python no longer provides its former Bluetooth and `ChipStack` event-loop integration.

```python
devices = await controller.DiscoverCommissionableNodes()
```

### Python ZCL methods removed (1.4.2.0)

Migrate calls to `ZCLReadAttribute`, `ZCLSubscribeAttribute`, and `ZCLSend` to the controller's read, subscription, and command APIs. `Read` can also accept direct attribute paths.

### Python subscription retry boundary (1.4.2.0)

Automatic resubscription starts only after the initial subscription succeeds, so callers must handle an initial failure themselves. `SubscriptionTransaction.TriggerResubscribeIfScheduled` can trigger a pending retry.

### Python controller exceptions (1.4.2.0)

`ChipStackException` retains the original `PyChipError`, allowing callers to inspect the underlying SDK error.

### Python generated cluster data (1.4.2.0)

Python code generation supports global structs, enums, and bitmaps. The generated `ALL_EVENTS` lookup complements `ALL_ATTRIBUTES` for resolving event types.

### Python controller report boundaries (1.5.0.0)

Python controller callbacks support report-begin and report-end notifications, so consumers can process updates at the boundaries of a report. The Python binding can also be used without Joint Fabric support.

### Python controller command retries (2026-09-project-chip-connectedhomeip-release-notes)

The Python controller automatically retries commands when it encounters a defunct secure session.

## Java, Android, and Darwin interfaces

### Android and Java controller bindings (1.4.2.0)

Use a 64-bit `Long` for `CHIP_ERROR` in Java or Kotlin. The Java controller supports custom certificates, and Android implements `ChipDnssdStopBrowse` for stopping DNS-SD browsing.

### Darwin build requirements (1.4.2.0)

Darwin builds enable ARC globally, and `Matter.framework` prohibits static initializers.

### Darwin XPC initializer (1.5.0.0)

Replace `initWithXPConnectionBlock` with `initWithXPCConnectionBlock` in callers of the Matter.framework initializer.

### Swift API compatibility headers (sdk-releases)

Matter.framework v1.2.0.1 stops generating Objective-C compatibility headers for its Swift APIs. Call those framework APIs from Swift.

## BLE, event loops, and Linux configuration

### BLE platform delegates and events (1.4.2.0)

`BlePlatformDelegate` operations now return `CHIP_ERROR`, and obsolete operations were removed. Platform implementations can disable BLE-related device events and query layer state through `BleLayer` accessors.

### Lowercase BLE UUID strings (sdk-v1.4.2.0)

The SDK's BLE UUID string constants now use lowercase. Normalize UUID text before comparing it with these constants in platform adapters that use case-sensitive string comparisons.

### Platform event loops (1.4.2.0)

`EventLoopHandlers` can participate in a select-based event loop, and Zephyr has a system layer that runs without select.

### Shell shutdown (1.4.2.0)

Exiting the shell prompt stops the main event loop. Closing the shell input stream also ends the shell read loop.

### Linux device identity configuration (1.5.0.0)

The Linux `UniqueId` setting moves from the `ChipFactory` namespace to `ChipConfig`. Update provisioning that supplies this key.

### Linux connectivity events and BLE confirmation (1.5.0.0)

The Linux platform publishes `WiFiConnectivityChange` and BLE device events for application handlers. BlueZ indication confirmations are supported with BlueZ 5.80 or newer.

## Build configuration and code generation

### Build and dependency settings (1.4.2.0)

The SDK adds the `matter_enable_recommended` build setting and selects the logging backend per target. lwIP is now a Git submodule, so include it when updating dependencies for lwIP builds.

### ZAP generation in CMake (1.5.0.0)

CMake's `chip_zapgen()` can pass an optional `--zcl` argument to select the ZCL definition used for generation.

### C++20 build defaults (1.6.0.0)

Linux and Tizen builds default to C++20. Check aggregate initialization when migrating to the newer build mode, including braces around `NFCTag::Identifier` initializers.

### lwIP core locking (sdk-releases)

ESP32 builds in v1.2.0.0 enable `LWIP_TCPIP_CORE_LOCKING` by default and check it at compile time. The shared `UDPEndPointImplLwIP` also supports `LWIP_TCPIP_CORE_LOCKING=0` on configurations that disable core locking.

### Build target preprocessor flags (sdk-releases)

The v1.2.0.0 SDK defines all known `CHIP_DEVICE_LAYER_TARGET_*` macros and enables `-Wundef` by default. Test target flag values with `#if`, and guard optional macros with `defined()`.

### Platform callback alignment (2026-09-project-chip-connectedhomeip-release-notes)

`CHIP_CONFIG_LAMBDA_EVENT_ALIGN` now uses `max_align_t` alignment. Custom platform event storage for these callbacks must meet the new alignment.

## Thread and embedded platform integration

### OpenThread builds on Zephyr (sdk-v1.4.2.0)

The Matter build skips building OpenThread when the target OS is Zephyr. Use Zephyr's OpenThread integration for a Thread-enabled build.

### Embedded build targets and SDK versions (1.5.0.0)

Zephyr platform code aligns with Zephyr 4.2, and the nRF Connect SDK integration updates to 3.1.0 and adds the nRF54L15 DK. The `k32w1` CMake target has been removed.

### Zephyr lighting application targets (1.6.0.0)

The SDK adds Zephyr lighting application targets in the EFR32 / SiWx917 platform group.

### Zephyr 4.3 platform layer (1.6.0.0)

The MCXW72, RW61x, and RT1060 platform group moves to the Zephyr 4.3 platform layer at `src/platform/Zephyr`. This release adds SE05x configurations and hardware reboot-reason tracking for that platform group.

### ESP-IDF 6.0 build compatibility (1.6.0.0)

This release includes ESP-IDF 6.0 build compatibility changes for ESP32 targets.

### Ameba idle and Groupcast support (1.6.0.0)

Ameba builds gain Long Idle Time ICD and Groupcast support.

### Thread operational dataset views (sdk-releases)

The v1.5.0.0 SDK makes `OperationalDatasetView` a base class of `OperationalDataset`. Functions that only inspect a Thread dataset can accept the view type.

### Zephyr short idle polling interval (2026-09-project-chip-connectedhomeip-release-notes)

Common Zephyr Kconfigs expose `ICD_SIT_POLLING_INTERVAL` for Short Idle Time polling.

### Series 3 and Zephyr platform support (2026-09-project-chip-connectedhomeip-release-notes)

GN builds support the `BRD4407A` Series 3 board, and SiSDK moves to `2026.6`. The platform's Zephyr support adds OTA updates and `ProvisionStorage` as a factory-data backend.

### SiWx917 Wi-Fi connection behavior (2026-09-project-chip-connectedhomeip-release-notes)

SiWx917 removes WPA3 transition mode and the `mUseQuickJoin` path that joined a network without scanning.

### Zephyr 4.4 and PSA support (2026-09-project-chip-connectedhomeip-release-notes)

Zephyr examples for the MCXW72, RW61x, and RT1060 platform group move to Zephyr `4.4` and SDK `26.03.00`. The platform adds PSA Crypto support and SE05x middleware `v04.07.04.04` with PSA host fallback, and verifies the fused encryption key during OTA updates.

### ESP32 build targets (2026-09-project-chip-connectedhomeip-release-notes)

The SDK adds targets for ESP32H4, ESP32S31, and ESP32H21.

### STM32WBA platform support (2026-09-project-chip-connectedhomeip-release-notes)

The Matter 1.6 SDK branch adds STM32WBA platform support.

### TLSR build support (2026-09-project-chip-connectedhomeip-release-notes)

TLSR builds support C++20, and the `tl3218x_retention` board can complete commissioning.

### Ameba ICD and connection support (2026-09-project-chip-connectedhomeip-release-notes)

Ameba adds ICD client support and can operate in environments that require non-concurrent connections.

## All-Devices application

### All-Devices dynamic registration (1.6.0.0)

The All-Devices application adds Aggregator, Smoke CO Alarm, and Chime device types through dynamic factory registration.

### All-Devices CLI and bridged topology (2026-09-project-chip-connectedhomeip-release-notes)

In `all-devices-app`, pass `device,bridged` as a compound device specification to create a bridged topology with automatically named children. Pass `'*'` as a CLI argument to instantiate every simulated device configuration, quoting it to prevent shell expansion.

### All-Devices runtime control (2026-09-project-chip-connectedhomeip-release-notes)

`all-devices-app` supports named-pipe IPC for runtime control and is included in the `chip-cert-bins` Docker images.

## Generated revisions and test integration

### Reported data-model and cluster revisions (2026-09-project-chip-connectedhomeip-release-notes)

`BasicInformation.DataModelRevision` increases from `20` to `21`. Network Commissioning returns to cluster revision `2`.

### Python test framework module paths (1.5.0.0)

`MatterTestConfig` moves to `matter_test_config.py`, `SetupParameters` moves to `commissioning.py`, and the argument parser and helpers move to `runner.py`. The Interoperability Debugging Tool tests are also available as a Python wheel.

### Python certification suites (2026-09-project-chip-connectedhomeip-release-notes)

Run the Python versions of `TC-SC-3.1`, `TC-SC-3.2`, `TC-SC-3.5`, `TC-SMOKECO-2.1` through `TC-SMOKECO-2.6`, and `TC-S-2.3` in place of the old YAML suites. `MatterBaseTest` also supports validating wildcard subscriptions with `C` and `Q` attribute filtering.

### Fault-injection build support (sdk-releases)

The v1.4.0.0 and v1.4.2.0 SDKs compile fault-injection support only when `NLFAULTINJECTION` support is enabled. Enable it in builds used to run fault-injection tests.
