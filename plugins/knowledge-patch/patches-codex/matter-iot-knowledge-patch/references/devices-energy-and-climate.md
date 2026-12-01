# Devices, Energy, and Climate

## Device metadata, capabilities, and schema declarations

### Bridged-device KeepActive fields (1.4.2.0)

Bridged Device Information's `KeepActive` command gains `StayActiveDuration` and `TimeoutMs`, so callers can supply an active duration and a separate timeout.

### Cluster schema removals and renames (1.4.2.0)

Use `LocationDescriptorStruct` in place of `HomeLocationStruct`. Ecosystem Information removes `RemovedOn`, and Service Area removes the `DuplicatedAreas` error.

### Persistent endpoint unique IDs (1.4.2)

Endpoint unique IDs are independent of the admin and survive recommissioning. Controllers can use them to match endpoints to existing records after setup.

### Node reconfiguration notifications (1.4.2)

Devices can notify controllers when firmware or user changes alter node capabilities. Controllers can re-evaluate the node's configuration without recommissioning.

### Capability and limit reporting (1.6)

Devices can report capabilities and operational limits in a standardized form, so controllers can use the reported limits when choosing available actions.

### Cluster maturity in the SDK schema (sdk-v1.4.2.0)

The SDK removes the provisional designation from Boolean State Configuration, Valve Configuration and Control, Oven Cavity Operational State, Oven Mode, Energy EVSE, Energy EVSE Mode, Electrical Power Measurement, Electrical Energy Measurement, Power Topology, Microwave Oven Control, Microwave Oven Mode, and Laundry Dryer Controls.

## Scenes and attribute reporting

### Mode Select scenes (1.4.2.0)

The Scenes implementation includes a Mode Select cluster handler, allowing scenes to store and recall that cluster's mode.

### Certifiable scenes and transition timing (1.4.2)

Scenes are certifiable and support standardized time-based behavior. Controllers can define scenes for coordinated transitions and trigger them with fewer commands.

### Level Control scenes without MaxLevel (1.5.1.0)

Level Control scene handling now supports endpoints that omit the optional `MaxLevel` attribute.

### Expanded Quieter Reporting (1.4.2)

Quieter Reporting covers more attributes and device types. Controllers may receive fewer reports for intermediate or unchanged values.

### Group table reports (sdk-releases)

The v1.2.0.1 SDK reports `GroupTable` changes, so controllers can subscribe to updates to group membership.

## Robot vacuums and service areas

### Robot Vacuum Cleaner operational states and errors (sdk-1.4.2.0)

The SDK adds Robot Vacuum Cleaner operational states and errors. Controllers that decode these values should use the updated SDK definitions.

### Robot vacuum command sequencing (1.4.2-update-2)

Matter 1.4.2 standardizes how robot vacuums handle successive commands, including a request to start a new job while one is in progress. Controllers can follow the same job transition rules across vendors.

### Robot vacuum startup mode (sdk-releases)

The Robot Vacuum Cleaner mode clusters in v1.2.0.1 remove `StartUpMode`. Omit that attribute from reads and writes to those clusters.

### Service Area field declarations (sdk-v1.4.2.0)

The Service Area schema removes nullable qualifiers from some fields and renames fields in `PositionTag` and `AreaDesc`. Use the regenerated declarations when checking nullability and updating field references.

## Locks, occupancy, and safety sensors

### Door Lock AutoRelockTime is optional (sdk-v1.4.2.0)

The Door Lock XML marks `AutoRelockTime` optional. Controllers should account for its absence when working with a lock endpoint.

### Door Lock credential status data (sdk-v1.4.2.0)

The SDK supports returning credential data in `GetCredentialStatusResponse`. Handle the credential-data field when present.

### Door Lock example target (sdk-releases)

The Linux `lock-app` in v1.2.0.1 accepts JSON through its FIFO to trigger lock and unlock. The same tag removes the Door Lock cluster from `all-clusters-app`.

### Occupancy Sensing revision 5 (sdk-v1.4.2.0)

The SDK updates the Occupancy Sensing XML to revision 5 and adds the occupancy event definition to the data model.

### Security sensor event history (1.6)

Security sensors can expose event history alongside current status, so controllers can display past activity as well as the current condition.

### Unmounted alarm reporting (1.6)

Smoke and carbon monoxide alarms can report when they are unmounted, allowing controllers to surface that condition.

### Smoke and CO alarm callbacks (2026-09-project-chip-connectedhomeip-release-notes)

`SmokeCoAlarmDelegate` exposes callback hooks for application integrations.

## Water heating, EV charging, metering, and tariffs

### Water Heater Management SDK support (1.4.2.0)

The SDK includes Water Heater Management cluster support. The all-clusters and energy management example apps include the cluster for reference.

### Water Heater Reference Server (1.6.0.0)

The SDK adds a Water Heater Reference Server application for integrating the Water Heater Management cluster.

### Energy EVSE feature support (1.5.0.0)

The SDK implements Plug and Charge, RFID, and V2X feature support for the Energy EVSE cluster.

### Certifiable EV charging capabilities (1.5)

EV charging can be certified for state-of-charge reporting and bidirectional charging.

### Commodity metering and tariffs (1.5.0.0)

The SDK adds generated Commodity Metering definitions and a cluster server, with an example for integration. The Commodity Tariff example uses `MockClock` to exercise time-dependent tariff behavior.

### Electrical-energy tariff device type (1.5)

The electrical-energy tariff device type carries current and forecast prices, tariffs, and carbon data from utilities, grid operators, and energy services. Consumers can use these data to report cost and carbon impact or schedule device operation around user preferences and regional requirements.

### Smart-metering data (1.5)

Smart metering covers historical data, time-varying tariffs, grid-connection details, and power limits.

## Thermostats and soil sensors

### Thermostat suggestions, events, and schedules (1.5.0.0)

The Thermostat schema adds suggestions and events, and the server supports suggestions. Thermostat delegates can supply the `ScheduleTypes` attribute.

### Thermostat deadband limits (1.5.0.0)

Use `0..127` as the supported range for `MinSetpointDeadBand` when validating thermostat configuration.

### Context-aware thermostat control (1.6)

Thermostats can evaluate suggestions from automations and energy services against user preferences, demand-response commitments, and recent manual changes, and can return a standardized reason for declining a suggestion. Presets can be time-bounded.

### Time-bound thermostat suggestions (1.6-update-2)

To propose a temperature or mode change, controllers submit a time-bound suggestion tied to one of the thermostat's supported presets.

### Thermostat preset notifications (2026-09-project-chip-connectedhomeip-release-notes)

Thermostat subscriptions now receive change notifications for `ActivePresetHandle` when the active preset changes.

### Soil Measurement server migration (1.5.0.0)

Soil Measurement is now a code-driven cluster. Its server no longer applies the previous value validation, and the all-clusters example supplies an initial value.

### Soil sensor measurements

(1.5; 1.5-update-2)

Matter soil sensors expose interoperable soil-state readings that controllers can use for irrigation and plant-care automation. They measure soil moisture and can optionally report soil temperature.

## Closure mechanisms, commands, and state

### Modular closure mechanisms (1.5)

Shades, drapes, awnings, gates, and garage doors share a modular closure model. Model mechanisms by combining sliding, rotating, or opening motions with single-panel, dual-panel, or nested arrangements for consistent position reporting.

### Closure positioning commands (1.5.0.0)

Closure `SetTarget` rounds the requested position to the nearest supported resolution increment. Position validation is gated on the Positioning feature, and movement checks the latch state.

### Closure state reporting (1.5.0.0)

Closure Control validates secure-state fields and generates `SecureStateChanged` events. Closure Dimension applies Quieter Reporting to current-state changes.

### Closure Dimension server and sample (sdk-1.5.0.0)

The SDK includes the Closure Dimension schema, generated code, and server support. The closure sample demonstrates dimension control and Closure Control operations for stopping, stepping, setting a target, and moving to a position.

### Closure grouped commands (2026-09-project-chip-connectedhomeip-release-notes)

The SDK implements grouped commands for Closure Control and Closure Dimension alongside the updated cluster XML.

## Network infrastructure devices

### Thread Border Router Management server (1.4.2.0)

The SDK supplies a Thread Border Router Management server and a generic Thread border router delegate. The server includes `PendingDatasetTimestamp` and checks for a CASE session.

### Network infrastructure requirements (1.4.2)

A Thread Border Router included in a Network Infrastructure Manager must be certified for Thread 1.4 and support at least 150 devices. A Wi-Fi access point must support 100 simultaneous associations, Extended Sleep, and Proxy ARP/NDP.

### OpenWrt border-router integration (1.5.0.0)

The `network-manager-app` supports integrating an OpenThread Border Router on OpenWrt.
