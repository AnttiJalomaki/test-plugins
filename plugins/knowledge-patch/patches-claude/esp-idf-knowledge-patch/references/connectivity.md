# Connectivity

## HTTP servers, HTTP clients, and MQTT delivery

### HTTP server protocol compatibility

*Attribution: 5.4.0, 5.5.0.*

In the final 5.4 release, the built-in HTTP server accepts only HTTP/1.1. Update embedded clients that still send HTTP/1.0 requests. In 5.5.0, the server accepts HTTP/1.0 requests again, restoring support for legacy clients.

### HTTP request-header allocation

*Attribution: 5.5.*

`CONFIG_HTTPD_MAX_REQ_HDR_LEN` now caps the memory allocated for an HTTP request header. The server allocates header memory based on the received header size.

### HTTP server request-body cap and Content-Length

*Attribution: releases, 2026-11-espressif-esp-idf-release-notes.*

Starting with v6.0.3, the HTTP server caps accepted request bodies at 16 MB by default. Set `CONFIG_HTTPD_MAX_REQ_BODY_LEN_KB` in `sdkconfig` to change the limit. [HTTP server change](https://github.com/espressif/esp-idf/commit/a96952e27776d34c2345fd7cabc54ee0e91c0612)

```kconfig
CONFIG_HTTPD_MAX_REQ_BODY_LEN_KB=1024
```

ESP-IDF v6.1.1 fixes truncation of the `Content-Length` header value and applies the request-body cap documented for v6.0.3. [v6.1.1 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.1.1)

### HTTP client header removal

*Attribution: 5.5.0.*

Pass `NULL` as the value to `esp_http_client_set_header()` to remove an existing request header.

```c
esp_http_client_set_header(client, "X-Feature", NULL);
```

### HTTP client URL port

*Attribution: 5.5.0.*

`esp_http_client_get_url()` now includes the port in its returned URL. Update callers that compare the returned string with an expected URL.

### MQTT outbox expiry

*Attribution: 5.4.0.*

Expired MQTT outbox entries can be deleted while the client is disconnected. Reconnection does not guarantee delivery of a message whose outbox lifetime elapsed offline.

## Network interfaces, DNS, DHCP, PPP, and lwIP

### Per-interface network settings

*Attribution: 5.4.0.*

ESP-NETIF can configure IPv6 autoconfiguration and DNS servers separately for each network interface. This lets a multihomed application keep configuration from different uplinks separate.

### IPv6 input requires a link-local address

*Attribution: 5.4.0.*

The default lwIP IPv6 input hook drops all IPv6 packets on interfaces without an assigned link-local IPv6 address. Assign a link-local address even when the interface already has a global IPv6 address.

### Direct PPPoS callbacks

*Attribution: 5.4.0.*

The internal PPPoS callback prototype changed with the lwIP update. Code using PPPoS directly must update its callbacks or move to the `esp_netif` API.

### DHCP server options

*Attribution: 5.4.0.*

ESP-NETIF can advertise a captive portal URI using DHCP option 114. The DHCP server can also omit the DNS option from responses when a DNS server is unspecified.

### External DNS resolution hook

*Attribution: 5.4.0.*

Replace `NETCONN_EXT_RESOLVE_HOOK` with `DNS_EXT_RESOLVE_HOOK` in custom lwIP or Thread integrations that use the external resolver hook. The new hook supports a resolution callback and works across more application-layer protocols.

### Network interface names and socket utilities

*Attribution: 5.5.0.*

`if_nametoindex()` and `if_indextoname()` are available with lwIP’s network interface API always enabled. Add the external `sock_utils` component for minimal implementations of `socketpair()`, `gai_strerror()`, and `gethostname()`.

### Network interface route priority

*Attribution: 5.5.0.*

ESP-NETIF lets a multihomed application change an interface’s route priority after creating it.

### DHCP and PPP server configuration

*Attribution: 5.5.0.*

The DHCP server can advertise multiple DNS servers, and the DHCP client has a hook for handling additional options. The PPP server configuration supports DNS servers and passive connections.

### Network-interface traversal

*Attribution: 6.0.*

`esp_netif_next()` was removed. Use `esp_netif_find_if(predicate, ctx)` for a lookup or run a traversal with `esp_netif_next_unsafe()` inside the TCP/IP context.

```c
static esp_err_t visit_netifs(void *ctx)
{
    for (esp_netif_t *it = esp_netif_next_unsafe(NULL); it;
         it = esp_netif_next_unsafe(it)) {
        /* Inspect the interface here. */
    }
    return ESP_OK;
}

/* From application code */
ESP_ERROR_CHECK(esp_netif_tcpip_exec(visit_netifs, NULL));
```

### DHCP DNS advertisement

*Attribution: 6.0.*

Enable `ESP_NETIF_DOMAIN_NAME_SERVER` through `esp_netif_dhcps_option()` and set the SoftAP's main or backup DNS addresses with `esp_netif_set_dns_info()` to advertise custom DNS servers. The server advertises its own IP when the option is disabled. To omit DNS, enable the option and set the DNS address to `0.0.0.0`.

### lwIP SNTP and ping headers

*Attribution: 6.0.0.*

Include `esp_sntp.h` for SNTP and the `ping_sock.h` header for ping. The lwIP port headers `sntp.h`, `ping.h`, and `esp_ping.h` were removed.

### ESP-NETIF receive errors

*Attribution: 6.0.0.*

Handle errors returned by `esp_netif_receive()`. The option to suppress these error returns was removed.

## Ethernet drivers, clocks, and timestamping

### Ethernet PHY and SPI driver packages

*Attribution: 6.0.*

Declare the matching registry driver for IP101, LAN87xx, RTL8201, DP83848, KSZ80xx, DM9051, KSZ8851SNL, or W5500 and include its `esp_eth_phy_<chip>.h` or `esp_eth_mac_<chip>.h` header. Custom PHY drivers built on the common 802.3 PHY helpers must call `esp_eth_phy_802_3_reset_hw(phy_802_3)` with one argument. The helper takes its reset timing from initialization.

### RMII clock configuration

*Attribution: 6.0.*

Move custom RMII clock mode and pin settings out of the removed `CONFIG_ETH_RMII_CLK_*` Kconfig options and into `eth_esp32_emac_config_t.clock_config.rmii`. This ESP32 example drives the clock on GPIO0. Use `EMAC_CLK_EXT_IN` for an external clock.

```c
eth_esp32_emac_config_t emac_config = ETH_ESP32_EMAC_DEFAULT_CONFIG();
emac_config.clock_config.rmii.clock_mode = EMAC_CLK_OUT;
emac_config.clock_config.rmii.clock_gpio = 0;
```

### Ethernet PTP controls

*Attribution: 6.0.*

Move code that enables PTP, reads or adjusts PTP time, or sets target times and callbacks from the removed `ETH_MAC_ESP_CMD_*` PTP ioctls to the dedicated PTP API.

### Ethernet timestamps through L2 TAP

*Attribution: 5.5.0.*

Applications can retrieve timestamps through the L2 TAP interface. The ESP32-P4 Ethernet driver adds timestamping support for uses such as PTP time synchronization.

## Wi-Fi configuration, authentication, and ESP-NOW

### Wi-Fi and Bluetooth power-domain declarations

*Attribution: 5.4.0.*

Include `esp_phy_init.h` for `esp_wifi_bt_power_domain_on()` and `esp_wifi_bt_power_domain_off()`. The declarations moved out of `esp_bt.h`.

### Wi-Fi AP bandwidth field

*Attribution: 5.4.*

`wifi_ap_record_t.bandwidth` now has type `wifi_bandwidth_t` instead of `uint8_t`. Use `wifi_bandwidth_t` when handling the bandwidth from scan results.

### Wi-Fi operating mode fields

*Attribution: 5.4.*

The `uph_id`, `ul_pw_headroom`, and `min_tx_pw_flag` fields of `esp_wifi_htc_omc_t` are deprecated.

### Wi-Fi band enumeration

*Attribution: 5.4.0.*

`wifi_band_t` no longer defines `WIFI_BAND_2G_5G`. On dual-band hardware, a SoftAP can be configured for either the 2.4 GHz or the 5 GHz band.

### WPA3 Enterprise scan results

*Attribution: 5.4.0.*

Handle `WIFI_AUTH_WPA3_ENTERPRISE` for WPA3-Enterprise-only access points and `WIFI_AUTH_WPA2_WPA3_ENTERPRISE` for WPA2/WPA3 Enterprise transition mode.

### SoftAP DTIM default

*Attribution: 5.4.0.*

The SoftAP `dtim_period` defaults to 1, so every beacon carries a DTIM. Set the period explicitly if clients rely on a different cadence.

### ESP-NOW send callback

*Attribution: 5.5.*

Update the first parameter of the send callback to take a pointer to `esp_now_send_info_t`. The argument now points to transmit information, so update code that treated it as a MAC-address byte buffer.

### Wi-Fi configuration during connection

*Attribution: 5.5.0.*

`esp_wifi_set_config()` returns `ESP_ERR_WIFI_STATE` while the station is connecting. Apply the configuration before starting the connection or retry after the connecting state ends.

### SoftAP wrong-password event

*Attribution: 5.5.0.*

Handle `WIFI_EVENT_AP_WRONG_PASSWORD` to detect stations that use the wrong password on SoftAPs using WPA-PSK, WPA2-PSK, or WPA3-SAE.

### Wi-Fi on chips without an integrated radio

*Attribution: 5.5.0.*

Use `esp-extconn` to provide Wi-Fi APIs and features through an external connection on targets without built-in Wi-Fi.

### Enterprise Wi-Fi validation and caching

*Attribution: 5.5.0.*

Enterprise Wi-Fi can validate the server domain name for EAP connections and supports opportunistic key caching. The EAP compatibility workarounds default to enabled.

### Wi-Fi IP renewal default

*Attribution: 5.5.0.*

Skipping IP renewal now defaults to disabled. An application that relies on skipping renewal must opt in.

### Wi-Fi control API replacements

*Attribution: 6.0.*

Move antenna and antenna GPIO configuration from `esp_wifi_{set,get}_ant*` to the corresponding `esp_phy_{set,get}_ant*` APIs. Use `esp_now_set_peer_rate_config()` for ESP-NOW peer rates and `esp_rrm_send_neighbor_report_request()` for RRM neighbor requests.

### Wi-Fi interface and result definitions

*Attribution: 6.0.*

Use `wifi_interface_t` and `WIFI_IF_STA` or `WIFI_IF_AP` from `esp_wifi_types_generic.h`. The old `esp_interface.h` and `ESP_IF_WIFI_*` names are gone. Use `WIFI_BW20` and `WIFI_BW40`, and replace the removed `WIFI_AUTH_WPA3_EXT_PSK*` values with `WIFI_AUTH_WPA3_PSK`.

### Wi-Fi measurement reports

*Attribution: 6.0.*

Read the flexible array `n_report` in `wifi_event_neighbor_report_t`. For FTM, fetch raw data with `esp_wifi_ftm_get_report()`. The setup flag `use_get_report_api` and event member `ftm_report_data` were removed.

### Wi-Fi initialization

*Attribution: 6.0.*

A second `esp_wifi_init()` call on an initialized driver returns `ESP_ERR_INVALID_STATE`. Callers that depended on the previous `ESP_OK` result need to track or handle the initialized state.

### OWE-only SoftAP

*Attribution: 6.1.*

SoftAP mode supports OWE-only operation for encrypted Wi-Fi without a shared password. [OWE-only change](https://github.com/espressif/esp-idf/commit/f7a5ef7ad5f118240225dcc40b86e51952e58148)

### Wi-Fi station privacy extensions

*Attribution: 6.1.*

Wi-Fi station mode supports privacy extension mechanisms. [Station privacy change](https://github.com/espressif/esp-idf/commit/6544496a2281955ea8c960ecdc44fb35f2f13ab2)

### ESP32-C2 Wi-Fi with light sleep in v6.1-beta1

*Attribution: releases.*

On ESP32-C2 revision v2.0 running v6.1-beta1, Wi-Fi packet transmission may fail with light sleep enabled. Disable light sleep if the application needs to transmit Wi-Fi packets on this combination. [v6.1-beta1 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.1-beta1)

### Wi-Fi protected management frame compatibility

*Attribution: 2026-11-espressif-esp-idf-release-notes.*

In v5.4.5, stations and SoftAPs use IEEE 802.11-2020 byte order for the BIP replay counter (IPN). Update both ESP peers because older firmware drops protected broadcast management frames from updated firmware after 256 frames per IGTK, including deauthentication and disassociation frames. [v5.4.5 release notes](https://github.com/espressif/esp-idf/releases/tag/v5.4.5)

## Wi-Fi Aware and off-channel action frames

### Wi-Fi Aware discovery

*Attribution: 5.5.0.*

Wi-Fi Aware (NAN) is enabled on ESP32-C5 and ESP32-C61. NAN service discovery frames can carry service-specific information.

### NAN synchronization and discovery

*Attribution: 6.0.*

Use `esp_wifi_nan_sync_start()` and `esp_wifi_nan_sync_stop()` with `wifi_nan_sync_config_t` and `WIFI_NAN_SYNC_CONFIG_DEFAULT()`, and handle `WIFI_EVENT_NAN_SYNC_STARTED` and `WIFI_EVENT_NAN_SYNC_STOPPED`. The publish and subscribe APIs are shared by NAN-Sync and NAN-USD, while datapath APIs are specific to NAN-Sync. Initialize the discovery mode in the publish or subscribe configuration, set `ndp_resp_needed` in `wifi_nan_publish_cfg_t`, and migrate `svc_info` and `peer_svc_info` to `ssi` and `ssi_len`. Treat `wifi_nan_wfa_ssi_t.proto` as a single byte.

### Off-channel action frames

*Attribution: 6.0.*

Initialize `wifi_action_tx_req_t.bssid` for Address3. An all-zero BSSID preserves the driver's broadcast address behavior. Set `wifi_roc_req_t.allow_broadcast` to pass broadcast and multicast action frames to `rx_cb` during remain-on-channel operations. Frames with a broadcast Address3 still reach `rx_cb` when the flag is false.

### Wi-Fi Aware pairing on iOS

*Attribution: 6.1.*

Wi-Fi Aware Pairing and Security support for iOS is experimental. Pairing may fail on any model in the iPhone 17 lineup. [Wi-Fi Aware pairing change](https://github.com/espressif/esp-idf/commit/169aded5b1d0b5f0c64a6fbb3c22eb2d3251b639)

## Network provisioning, DPP, and WPS

### Network provisioning component

*Attribution: 6.0.*

Replace the in-tree `wifi_provisioning` component with `network_provisioning`, which adds Thread provisioning. Most names change from `wifi_prov_*` to `network_prov_*`. The Wi-Fi-specific manager functions include `network_prov_mgr_is_wifi_provisioned()`, `network_prov_mgr_configure_wifi_sta()`, `network_prov_mgr_reset_wifi_provisioning()`, `network_prov_mgr_reset_wifi_sm_state_on_failure()`, and `network_prov_mgr_reset_wifi_sm_state_for_reprovision()`. When using the new component on ESP-IDF 5.x, add `wifi_provisioning` to `EXCLUDE_COMPONENTS`.

```yaml
dependencies:
  espressif/network_provisioning:
    version: "^1.1.0"
```

### Protocomm security defaults

*Attribution: 6.0.*

Protocomm security versions 0 and 1 are disabled by default. If an existing provisioning client requires one of them, enable the corresponding `CONFIG_ESP_PROTOCOMM_SUPPORT_SECURITY_VERSION_0` or `CONFIG_ESP_PROTOCOMM_SUPPORT_SECURITY_VERSION_1` option.

### DPP events and WPS startup

*Attribution: 6.0.*

Call `esp_supp_dpp_init()` without a callback and subscribe to Wi-Fi events such as `WIFI_EVENT_DPP_URI_READY`, `WIFI_EVENT_DPP_CFG_RECVD`, and `WIFI_EVENT_DPP_FAILED`. Call `esp_wifi_wps_start()` without the former timeout argument.

### DPP station provisioning

*Attribution: 6.1.*

A Wi-Fi station can receive multiple network configurations through Device Provisioning Protocol (DPP). [DPP multi-configuration change](https://github.com/espressif/esp-idf/commit/0b0c85cb3bd35a5a25302cee5c2e63800ad752b6)

## OpenThread, Zigbee, and IEEE 802.15.4

### Thread border router defaults and transport

*Attribution: 5.4.0.*

The Thread border router library enables Backbone Router multicast support by default and sets `CONFIG_LWIP_IPV6_NUM_ADDRESSES` to 12. Thread also supports Thread Radio Encapsulation Link (TREL).

### Zigbee gateway radio coprocessor

*Attribution: 5.4.0.*

Use the `ot_rcp` example as the radio coprocessor for the Zigbee Gateway example. The `esp_zigbee_rcp` example was removed, and the Zigbee examples now target ESP-Zigbee 1.6.x.

### Thread border router configuration

*Attribution: 5.5.0.*

The `ot_br` example supports ESP32-P4, and Thread border routers can configure `bus_latency` and support DNS resolution and forwarding. OpenThread also accepts a custom configuration header and a configurable radio preferred-channel mask.

### Thread RCP recovery

*Attribution: 5.5.0.*

Register handlers for RCP reset failure and RCP compatibility mismatch. The `ot_br` example can use a hardware reset during RCP failure recovery.

### Thread dataset events and shutdown

*Attribution: 5.5.0.*

Applications can listen for OpenThread dataset changes and explicitly exit the OpenThread main loop during shutdown.

### Scheduled IEEE 802.15.4 reception

*Attribution: 5.5.0.*

Supply the new receive-duration argument to `ieee802154_receive_at()` when porting scheduled receive calls.

### OpenThread CLI command prefix

*Attribution: 5.2.7.*

The OpenThread examples now use `esp_console`. Prefix OpenThread CLI commands with `ot`, including commands sent by scripts to the example console.

```text
ot state
```

### IEEE 802.15.4 EUI-64 byte order

*Attribution: 2026-10-espressif-esp-idf-release-notes, 2026-11-espressif-esp-idf-release-notes.*

ESP-IDF v5.5.6 corrects the `MAC_EXT` eFuse byte order used for IEEE 802.15.4 EUI-64 addresses on ESP32-C5. Recheck any application code that compensates for the old byte order when upgrading. [v5.5.6 release notes](https://github.com/espressif/esp-idf/releases/tag/v5.5.6)

In v6.1.1, the `MAC_EXT` eFuse byte-order correction previously documented for ESP32-C5 applies to both ESP32-C5 and ESP32-H21. Recheck any application-level byte swapping on ESP32-H21. [v6.1.1 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.1.1)

## Bluetooth controller and Bluedroid migration

### Bluedroid SDP configuration

*Attribution: 5.4.*

Enable `CONFIG_BT_SDP_COMMON_ENABLED=y` before calling common SDP APIs. These APIs previously depended on `CONFIG_BT_L2CAP_ENABLED`.

### Bluedroid SDP record fields

*Attribution: 5.4.*

`user2_ptr_len` and `user2_ptr` in `esp_bluetooth_sdp_hdr_overlay_t` are deprecated. Omit them when setting up SDP records or searches.

### Vendor-specific Bluetooth HCI defaults

*Attribution: 5.5.0.*

The Bluetooth controller’s vendor-specific HCI commands and events default to disabled in HCI UART mode and when using a non-ESP host. See the target’s `esp_bt_vs.h` when migrating an external host that relies on them.

### BLE controller filtering

*Attribution: 5.5.0.*

The BLE controller allowlist supports up to 31 entries on ESP32-C2, ESP32-C5, ESP32-C6, ESP32-C61, and ESP32-H2. ESP32-C3 and ESP32-S3 disable reporting anonymous extended advertisements.

### BLE connections while scanning

*Attribution: 5.5.0.*

ESP32-C6 and ESP32-H2 can initiate a BLE connection during scanning.

### Bluedroid LE features

*Attribution: 5.5.0.*

Bluedroid supports LE isochronous operation, constant tone extensions, LE power control, and connection subrating. ESP32-H2 adds controller support for constant tone extensions for direction finding.

### Classic Bluetooth audio and profiles

*Attribution: 5.5.0.*

The Bluedroid HFP and A2DP audio data paths support external codecs. Bluedroid also supports the Phone Book Access Profile client role and play-status queries from the AVRCP controller.

### Bluedroid device names, SPP, and HFP

*Attribution: 6.0.*

Use `esp_bt_gap_set_device_name()` and `esp_bt_gap_get_device_name()` for Classic Bluetooth, or their `esp_ble_gap_*` equivalents for BLE. Replace `esp_spp_init(mode)` with `esp_spp_enhanced_init(&cfg)` using an `esp_spp_cfg_t`, and replace `esp_hf_ag_devices_status_indchange()` with `esp_hf_ag_ciev_report()`. Applications that used the removed `ESP_BT_GAP_RSSI_HIGH_THRLD` and `ESP_BT_GAP_RSSI_LOW_THRLD` macros must supply their own thresholds.

### A2DP media control and codec fields

*Attribution: 6.0.*

Use `ESP_A2D_MEDIA_CTRL_SUSPEND` in place of `ESP_A2D_MEDIA_CTRL_STOP`. The `esp_a2d_mcc_t` members `sbc`, `m12`, `m24`, and `atrac` became `sbc_info`, `m12_info`, `m24_info`, and `atrc_info`. Use the corrected `ESP_A2D_SBC_CIE_ALLOC_MTHD_SNR` spelling.

## BLE Audio and ISO interfaces

### BLE Audio role and callback return values

*Attribution: 2026-11-espressif-esp-idf-release-notes.*

In v6.1.1, `esp_ble_audio_tmap_set_role()` and `esp_ble_audio_tbs_register_cb()` return `esp_err_t`. Update any function pointer declarations that expect a `void` return type. [v6.1.1 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.1.1)

### BLE Audio subgroup codec lengths

*Attribution: 2026-11-espressif-esp-idf-release-notes.*

In v6.1.1, pass a length output parameter to `esp_ble_audio_bap_base_get_subgroup_codec_data()` and `esp_ble_audio_bap_base_get_subgroup_codec_meta()` to receive the size of the returned data or metadata. [v6.1.1 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.1.1)

### BLE ISO and Audio address byte order

*Attribution: 2026-11-espressif-esp-idf-release-notes.*

BLE ISO and BLE Audio APIs use LSB-first addresses in v6.1.1. Reverse the byte order when passing an address between those APIs and native Bluedroid APIs, which use MSB-first order. [v6.1.1 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.1.1)

### BLE ISO sent callback data

*Attribution: 2026-11-espressif-esp-idf-release-notes.*

In v6.1.1, the sent callback's `user_data` (`esp_ble_iso_tx_cb_info_t`) reports per SDU through `sdu[]`, `framing`, and `version`. Migrate uses of the removed `completed_pkts`, `not_txd_pkts`, `pkt_cnt`, and `pkt[]` fields, including the packet drift flag. [v6.1.1 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.1.1)

## BLE Mesh and NimBLE

### BLE Mesh model defaults

*Attribution: 5.4.0.*

The generic, sensor, time and scene, and lighting server models now default to disabled. Enable the models the application exposes. `CONFIG_BLE_MESH_V11_SUPPORT` controls BLE Mesh 1.1 features.

### BLE Mesh concurrency

*Attribution: 5.5.0.*

BLE Mesh can use multiple advertising instances, and the Proxy Client and Proxy Server can coexist.

### NimBLE GATT capabilities

*Attribution: 5.4.0.*

NimBLE supports Multiple Variable Length Notifications and Enhanced ATT (EATT) with multiple concurrent bearers.

### NimBLE direction finding

*Attribution: 5.4.0.*

Bluetooth LE 5.1 direction finding is supported in NimBLE host-only mode.

### NimBLE periodic advertising with responses

*Attribution: 5.5.0.*

NimBLE supports PAwR and the Advertising Interval Long, LE Supported Features, and Encrypted Advertising Data advertising data types.

### NimBLE runtime configuration

*Attribution: 5.5.0.*

NimBLE can configure the observer role, Security Mode 1 level, and GATT caching at runtime. There is also an option for the stack to handle repeat pairing internally.

### NimBLE GATT additions

*Attribution: 5.5.0.*

NimBLE supports the LE GATT Security Level characteristic and the ANCS profile.

### NimBLE long GATT reads

*Attribution: 5.5.0.*

The GATT server access context now exposes the offset for a long read. Use it when serving the requested part of a characteristic value.

### NimBLE link-established event

*Attribution: 5.5.0.*

`BLE_GAP_EVENT_LINK_ESTAB` is deprecated, and code that accessed the old `link_estab` structure needs to migrate.

### NimBLE min and max macros

*Attribution: 5.5.0.*

NimBLE’s `os.h` no longer defines `min` and `max`. Supply replacements where application code depended on the transitive macros.
