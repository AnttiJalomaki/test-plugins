# Radio setup, Wi-Fi, BLE, and IEEE 802.15.4

## Crate migration, initialization, and scheduler ownership

### Radio crate and scheduler migration

Source: radio-networking.

Version 0.16.0 renames `esp-wifi` to `esp-radio`, drops the `EspWifi` prefix from its types, and removes `builtin-scheduler`, so applications must supply a scheduler. On the older crate, external scheduling is optional from 0.13.0 and the built-in Xtensa scheduler runs at interrupt priority 1 from 0.14.0.

### Radio initialization and ownership

Source: radio-networking.

The old `esp_wifi::init` returns an `EspWifiController` from 0.11.0, drops the `RADIO_CLK` argument in 0.15.0, and drops the RNG argument in 0.16.0. In 0.18.0, call `esp_radio::wifi::new` and `BleConnector::new` without a shared controller argument because `esp_radio::init` is private and `Controller` has been removed.

### Legacy async and ESP-NOW migration

Source: radio-networking.

In `esp-wifi` 0.11.0, remove the `async` and `embassy-net` Cargo features, use the `_async` method names, and migrate off the removed blocking network stack. Read ESP-NOW receive payloads with `ReceivedData::data()` after the data field becomes private.

## Toolchain, logging, and Cargo feature selection

### Radio toolchain and logging

Source: radio-networking.

`esp-wifi` 0.12.0 requires Rust 1.84, 0.14.0 moves to edition 2024 and Rust 1.86, and 0.15.0 raises the minimum to 1.88. Use `log-04` in place of `log` and defmt 1.0 from 0.14.0, select at most one of `log-04` and `defmt` from 0.15.0, and replace `sys-logs` with the unstable `print-logs-from-driver` in `esp-radio` 0.18.0.

### Radio Cargo features

Source: radio-networking.

In 0.16.0, enable `unstable` alongside the relevant feature for BLE, ESP-NOW, CSI, sniffing, IEEE 802.15.4, smoltcp, or enterprise Wi-Fi (`wifi-eap`). In 0.18.0, remove `serde` and `smoltcp` from the radio crate's features, and select the radio crate's own `unstable` for its gated APIs since its Wi-Fi support can use `esp-hal` without that crate's `unstable` feature.

### Radio allocator features

Source: radio-networking.

In 0.18.0, `esp-radio` disables the default features on its `esp-alloc` dependency. Select the required allocator features explicitly if the application depended on that dependency to enable them.

## Wi-Fi configuration, interfaces, and lifecycle

### Wi-Fi configuration names and builders

Source: radio-networking.

In 0.16.0, `Configuration` becomes `ModeConfig`, and `ClientConfiguration`, `AccessPointConfiguration`, and `EapClientConfiguration` lose the `uration` suffix and use builder methods. In 0.18.0, `ModeConfig` becomes `wifi::Config`, the former `wifi::Config` becomes `wifi::ControllerConfig`, and the Wi-Fi API uses `Station`, `AccessPoint`, and `AccessPointStation` in place of `Client` or `Sta`, `Ap`, and `ApSta`.

### Configuration accessors and runtime settings

Source: radio-networking.

From 0.16.0, match the configuration enum in place of the removed `as_client_conf_*`, `as_ap_conf_*`, and `as_mixed_conf_mut` accessors, and use `set_config` in place of `set_configuration`. Set scan mode, AP or station beacon timeout, listen interval, and failure retries in the applicable AP, station, or EAP configuration, and account for the new `wifi_max_burst_size` default of 3.

### Wi-Fi interfaces and sniffer lifetime

Source: radio-networking.

Use `Interfaces` to obtain ESP-NOW and the sniffer from 0.14.0, and account for `Sniffer` gaining a lifetime in 0.16.0. The Wi-Fi network handle is `Interface` in 0.18.0, replacing `WifiDevice`, with `InterfaceType` replacing `WifiDeviceMode`.

### Wi-Fi controller lifecycle

Source: radio-networking.

In 0.18.0, use `set_config` to start or restart the controller and drop the controller to stop it. A failed `set_config` also stops Wi-Fi, and the release removes `start_async`, `stop_async`, `WifiMode`, `set_mode`, and the old `ModeConfig::None` option.

### Removed blocking Wi-Fi and state APIs

Source: radio-networking.

In 0.18.0, migrate blocking `WifiController` start, stop, scan, connect, and disconnect calls to the configuration-driven lifecycle and the remaining async operations. Remove uses of `capabilities`, `Capability`, `is_started`, and the old free-standing AP and station state queries and their `WifiApState` and `WifiStaState` return types.

## Connection status and results

Source: radio-networking.

In 0.18.0, `connect_async` and `disconnect_async` return `ConnectedStationInfo` and `DisconnectedStationInfo` on success, and `WifiError::Disconnected(info)` carries a `DisconnectedStationInfo` on failure. `is_connected()` returns a plain `bool` and requires `unstable`, while `ap_info()` retrieves information about the currently connected AP.

```rust
let connection = controller.connect_async().await?;
let ap = controller.ap_info();
```

## Wi-Fi event subscriptions and queue limits

### Wi-Fi event subscriptions

Source: radio-networking.

In 0.18.0, replace `EventExt` handlers and the generic `wait_for_event`, `wait_for_events`, and `wait_for_all_events` methods with `WifiController::subscribe()` for an `EventSubscriber`, or use `wait_for_disconnect_async` and `wait_for_access_point_connected_event_async` for those specific events. The `event` module requires `unstable`, and `EventInfo` and the renamed `WifiEvent` variants expose typed station and access-point station event data, including `DisconnectReason`.

### Wi-Fi event selection and queue limits

Source: radio-networking.

Use `enable_wifi_events` and `disable_wifi_events` in 0.18.0 to select which events are processed. Set `ESP_RADIO_CONFIG_EVENT_CHANNEL_CAPACITY` for the event queue depth and `ESP_RADIO_CONFIG_EVENT_CHANNEL_SUBSCRIBERS` for the subscriber limit.

```sh
ESP_RADIO_CONFIG_EVENT_CHANNEL_CAPACITY=16 ESP_RADIO_CONFIG_EVENT_CHANNEL_SUBSCRIBERS=2 cargo build
```

## Scanning, SSIDs, authentication, and country information

### Wi-Fi scanning

Source: radio-networking.

In 0.16.0, limit results with `ScanConfig`'s optional `max` field in place of `scan_n` or `scan_n_async`. In 0.18.0, use `scan_async` in place of `scan_with_config_async`, import `ScanConfig` and `ScanTypeConfig` from `wifi::scan` and `ScanMethod` from `wifi::sta`, use `esp_hal::time::Duration` for the scan type's durations, and remove uses of `FreeApListOnDrop`.

### Wi-Fi SSID and authentication types

Source: radio-networking.

From 0.16.0, use `AuthenticationMethod` in place of `AuthMethod` and include wildcard arms when exhaustively matching radio enums marked `#[non_exhaustive]`, such as `Protocol` and `ScanTypeConfig`. In 0.18.0, adapt callers to use `Ssid` where Wi-Fi types formerly took or returned `String`.

### Wi-Fi country and protocol types

Source: radio-networking.

From 0.16.0, `AccessPointInfo::country` exposes a scanned AP's country code, and `Protocol` and `Country` lose `EnumSetType`. In 0.18.0, replace `wifi::Country` with the unstable `wifi::CountryInfo` in code that configures country information.

## Power saving, bands, channels, and transmit power

### Wi-Fi power saving

Source: radio-networking.

On older `esp-wifi`, use runtime `PowerSaveMode` and `set_power_saving` in place of the `ps-min-modem` and `ps-max-modem` features, including with `coex` from 0.13.0. The default becomes no power saving in 0.14.0, `PowerSaveMode` gains a DTIM period parameter in 0.16.0, and 0.18.0 removes `power_save` from `ControllerConfig`.

### Wi-Fi band, channel, and transmit power

Source: radio-networking.

In 0.18.0, use `set_band_mode` for 5 GHz and update calls to `set_protocols` and `set_bandwidths` for band-aware configuration. `WifiController` also exposes `set_channel` and `channel`, `set_bandwidth` and `bandwidth` with `Bandwidth`, and `set_max_tx_power` for the transmit power limit.

## MAC addresses and RF calibration

### Radio MAC address getters

Source: radio-networking.

In 0.18.0, migrate `access_point_mac()`, `station_mac()`, and `ble::mac()` to `esp_hal::efuse::interface_mac_address` with the appropriate `InterfaceMacAddress` variant.

### RF calibration

Source: radio-networking.

`esp-wifi` 0.14.0 allows partial calibration and skipping calibration after deep sleep, and 0.16.0 adds `phy_calibration_data` and `set_phy_calibration_data` for saving and restoring calibration data. In 0.18.0, those two functions require `unstable`, and `last_calibration_result` exposes the last calibration result.

## CSI and receive metadata

Source: radio-networking.

In 0.18.0, enable `unstable` for the `csi` and `sniffer` modules and for `RxControlInfo`, whose `from_raw()` is now private. Import `CsiConfig` and `WifiCsiInfo` from `wifi::csi`, replace direct use of `wifi_csi_info_t` with the wrapper `WifiCsiInfo`, and exclude CSI on ESP32-C2.

## Radio errors and BLE compatibility

### Radio error types

Source: radio-networking.

From 0.16.0, radio error types implement `core::error::Error`. In 0.18.0, `BleConnector::new` returns `BleInitError` instead of `InvalidConfigError`, Wi-Fi's `InitializationError` is no longer public, and `InternalWifiError` is folded into `WifiError`, with the `InternalError` wrapper and variants including `NotInitialized`, `NotStarted`, and `WouldBlock` removed.

### BLE configuration and compatibility

Source: radio-networking.

BLE supports `embedded-io` 0.7 from 0.16.0, including BLE operation on ESP32-C2 with a 26 MHz crystal. In 0.18.0, the types needed to construct `ble::Config` are public, the default BLE task priority stays within the scheduler's supported range, and BLE host integration uses `bt-hci` 0.8 and `trouble-host` 0.6.

## IEEE 802.15.4 allocation, addresses, and transmission

### IEEE 802.15.4 allocation and settings

Source: radio-networking.

In 0.16.0, migrate the separate `esp-ieee802154` package to the allocation-backed driver in `esp-radio`. Configure receive queue size at runtime in `esp_radio::ieee802154::Config` in place of the `ieee802154_rx_queue_size` build option.

### IEEE 802.15.4 addresses and transmit behavior

Source: radio-networking.

In 0.18.0, pass extended addresses in little-endian order. Transmission supports clear-channel assessment and returning ACK frames, and the default transmit power is 20 dBm.

## Additional radio targets

Source: radio-networking.

Version 0.18.0 adds basic Wi-Fi, BLE, and IEEE 802.15.4 on ESP32-C5, plus Wi-Fi and BLE on ESP32-C61.
