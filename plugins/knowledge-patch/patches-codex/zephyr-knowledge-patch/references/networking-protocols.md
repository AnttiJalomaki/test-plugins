# Networking and Protocols

## Contents

- [Cellular, LoRa, and radio interfaces](#cellular-lora-and-radio-interfaces)
- [CoAP and LwM2M](#coap-and-lwm2m)
- [Ethernet and PHY drivers](#ethernet-and-phy-drivers)
- [HTTP servers and clients, QUIC, and WebSockets](#http-servers-and-clients-quic-and-websockets)
- [MQTT and MQTT-SN](#mqtt-and-mqtt-sn)
- [Name resolution, address configuration, and network time](#name-resolution-address-configuration-and-network-time)
- [OpenThread](#openthread)
- [Routing, network management, diagnostics, and services](#routing-network-management-diagnostics-and-services)
- [Sockets, buffers, and transport contracts](#sockets-buffers-and-transport-contracts)
- [Wi-Fi](#wi-fi)

## Cellular, LoRa, and radio interfaces

### Asynchronous LoRa receive context (migration-4.1)

Add a `void *user_data` parameter to the `lora_recv_cb` handler and pass its context to `lora_recv_async()`. Pass `NULL` when the handler needs no context.

### Cellular modem communication checks (4.3.0-update-2)

Handle `CELLULAR_EVENT_MODEM_COMMS_CHECK_RESULT` in the cellular event callback to receive the modem communication-check result.

### Cellular technology and registration enums (migration-4.3)

Update code that stores or decodes numeric `cellular_access_technology` values because those values were redefined to align with 3GPP TS 27.007. Handle the additional `cellular_registration_status` values in status switches and mappings.

### Dedicated modem workqueue (4.3.0-update-2)

Set `CONFIG_MODEM_DEDICATED_WORKQUEUE=y` to give the modem subsystem a dedicated workqueue.

### HL78xx modem features (4.4.0-update-2)

Set `CONFIG_MODEM_HL78XX_AT_SHELL=y` for shell access to modem AT commands or `CONFIG_MODEM_HL78XX_AIRVANTAGE=y` to enable AirVantage support.

### HL78xx modem, GNSS, and offload bindings (4.3.0-update-2-2)

Use `swir,hl78xx` for the modem and the corresponding `swir,hl78xx-gnss` and `swir,hl78xx-offload` compatibles for GNSS and socket offload. The HL7812 has dedicated `swir,hl7812`, `swir,hl7812-gnss`, and `swir,hl7812-offload` compatibles. [Modem binding](https://docs.zephyrproject.org/4.3.0/build/dts/api/bindings/modem/swir%2Chl78xx.html#std-dtcompatible-swir-hl78xx)

### HL78xx startup timing (migration-4.4)

Append `_MS` to the `CONFIG_MODEM_HL78XX_DEV_*` options `POWER_PULSE_DURATION`, `RESET_PULSE_DURATION`, `STARTUP_TIME`, and `SHUTDOWN_TIME`. Set `CONFIG_MODEM_HL78XX_DEV_STARTUP_TIME_MS=1000` if the hardware needs the old one-second delay, since the default is 120 ms.

### IEEE 802.15.4 radio coprocessor interfaces (4.1.0-update-2)

An IEEE 802.15.4 radio coprocessor can use an HDLC interface described with `uart,hdlc-rcp-if` for UART or `nxp,hdlc-rcp-if` for the NXP-specific interface.

### LoRa airtime (4.4.0-update-2)

Use `lora_airtime()` to calculate packet time on air for transmission scheduling or duty-cycle accounting.

### LoRa channel activity and RX duty cycling (4.4.0)

Use `lora_cad()` or `lora_cad_async()` for Channel Activity Detection and configure CAD and listen-before-talk mode in `lora_modem_config`. Use `lora_recv_duty_cycle()` for hardware-driven wake-on-radio.

### LoRaWAN region Kconfig (migration-4.4)

Replace the `CONFIG_LORAMAC_REGION_` prefix with `CONFIG_LORAWAN_REGION_`, keeping the region suffix.

### Modem CMUX sizing and AT pipe configuration

**migration-4.2 — Modem CMUX frame sizing.**

Replace `CONFIG_MODEM_CELLULAR_CMUX_MAX_FRAME_SIZE` with `CONFIG_MODEM_CMUX_WORK_BUFFER_SIZE` and `CONFIG_MODEM_CMUX_MTU` to configure the working buffer and MTU separately.

**migration-4.3 — Modem AT pipe and CMUX buffer settings.**

Rename `CONFIG_MODEM_AT_SHELL_USER_PIPE` to `CONFIG_MODEM_AT_USER_PIPE`. Replace `CONFIG_MODEM_CMUX_WORK_BUFFER_SIZE` with `CONFIG_MODEM_CMUX_WORK_BUFFER_SIZE_EXTRA` and set it to the extra bytes needed above the new base size of `CONFIG_MODEM_CMUX_MTU + 7`.

### Radio binding names (migration-4.4)

Replace `generic-fem-two-ctrl-pins` and `gpio-radio-coex` with `radio-fem-two-ctrl-pins` and `radio-gpio-coex`. Rename `tx-high-power-supported` to `radio-tx-high-power-supported`.

### Silicon Labs radio power amplifier settings (migration-4.3)

Migrate the RAIL power amplifier options to the SiSDK-prefixed names.

- `CONFIG_RAIL_PA_CURVE_HEADER` → `CONFIG_SILABS_SISDK_RAIL_PA_CURVE_HEADER`
- `CONFIG_RAIL_PA_CURVE_TYPES_HEADER` → `CONFIG_SILABS_SISDK_RAIL_PA_CURVE_TYPES_HEADER`
- `CONFIG_RAIL_PA_ENABLE_CALIBRATION` → `CONFIG_SILABS_SISDK_RAIL_PA_ENABLE_CALIBRATION`

## CoAP and LwM2M

### CoAP ACK timeout configuration (migration-4.0)

`struct coap_transmission_parameters` exposes `ack_random_percent` when `CONFIG_COAP_RANDOMIZE_ACK_TIMEOUT=y`.

### CoAP block-wise transfers

**4.0.0-update-2 — CoAP block numbers.**

CoAP block-wise transfers can exceed block number 255. Applications and tests can exercise larger transfers without assuming an 8-bit block number.

**migration-4.0 — CoAP block option arguments.**

Pass a `uint32_t *` for the block number in `coap_get_block1_option()` and `coap_get_block2_option()`. Pass the additional `bool *has_more` argument to `coap_get_block2_option()` to receive the More flag.

### CoAP client cancellation (4.1.0)

Cancel a pending CoAP client request with `coap_client_cancel_request()`.

### CoAP client multicast (4.4.0)

Enable `CONFIG_COAP_CLIENT_MULTICAST` to issue multicast requests from the CoAP client.

### CoAP client request isolation (2026-10-zephyrproject-rtos-zephyr-release-notes)

In 4.3.2, a malformed datagram received by the CoAP client leaves unrelated ongoing requests active.

### CoAP client uploads and response callbacks

**4.3.0 — CoAP client uploads.**

Use `coap_client_request.payload_cb` to provide payload data for an upload. The `coap-upload` sample demonstrates the client flow. The client exposes `coap_client_response_data` and configurable request limits through `CONFIG_COAP_CLIENT_MAX_PATH_LENGTH` and `CONFIG_COAP_CLIENT_MAX_EXTRA_OPTIONS`.

**migration-4.3 — CoAP client callback and request fields.**

Update `coap_client_response_cb_t` implementations to read response arguments through a `coap_client_response_data` pointer. Initialize or copy request paths and options into the inline `coap_client_request.path` and `coap_client_request.options` arrays instead of assigning pointers.

### CoAP discovery metadata (migration-4.4)

Move `.well-known/core` metadata from `coap_resource.user_data` to `coap_resource.metadata` and keep `user_data` for application state. Remove uses of `COAP_RESPONSE_CODE_OK`, the removed definition for unassigned response code 2.00.

### CoAP over DTLS (4.2.0)

Use `COAPS_SERVICE_DEFINE` to declare a CoAP service that uses DTLS.

### CoAP transmission behavior (4.0.0)

CoAP supports the No-Response option and runtime configuration of the ACK random factor, and its client sends RST responses for unknown queries.

### LwM2M accelerometer resource buffers (migration-4.2)

Provide a read buffer for each optional Y value, Z value, minimum range, or maximum range resource that the accelerometer application exposes.

### LwM2M bootstrap on failure (4.2.0-update-2)

Set `CONFIG_LWM2M_SERVER_BOOTSTRAP_ON_FAIL=y` to let a failed LwM2M server connection trigger bootstrap.

### LwM2M cache filtering (4.3.0)

Register a `lwm2m_cache_filter_cb_t` callback with `lwm2m_set_cache_filter()` to filter cached data.

### LwM2M CoAP message sizing (4.2.0)

Remove `CONFIG_LWM2M_ENGINE_MESSAGE_HEADER_SIZE` and budget for headers in `CONFIG_LWM2M_COAP_MAX_MSG_SIZE`. Ensure a block sized by `CONFIG_LWM2M_COAP_BLOCK_SIZE` still fits with headers. The previous header allowance was 48 bytes.

### LwM2M Location resources and certificate verification (4.0.0)

Applications using the optional altitude, radius, or speed resources must supply a read buffer for each resource they use. Certificate-based connections support X.509 hostname verification when the server URI contains a valid hostname.

### LwM2M Observe thresholds (4.2.0)

LwM2M now evaluates the Greater Than, Less Than, and Step Observe attributes. Set `CONFIG_LWM2M_MAX_NOTIFIED_NUMERICAL_RES_TRACKED` to size the tracking capacity for numerical resources.

### LwM2M pull socket callback (4.1.0)

Use `lwm2m_pull_context_set_sockopt_callback()` to customize socket options on an LwM2M pull context.

### LwM2M Send scheduling and magnetometer (4.4.0)

Select `CONFIG_LWM2M_SEND_SCHEDULER` for the Send scheduler and `CONFIG_LWM2M_IPSO_MAGNETOMETER` for the IPSO magnetometer object.

### LwM2M SenML-CBOR interoperability (4.0.0-update-2)

The LwM2M engine accepts integer encodings for floating-point values in SenML CBOR. The DTLS cipher list also includes `TLS_ECDHE_ECDSA_WITH_AES_128_CCM_8`.

## Ethernet and PHY drivers

### Ethernet bridge interfaces (migration-4.0)

Pass the bridge's virtual `struct net_if *` as the first argument to `eth_bridge_iface_add()` and `eth_bridge_iface_remove()`. Remove `eth_bridge_iface_allow_tx()` calls because member interfaces can send and receive directly, and replace `eth_bridge_listener_add()` and `eth_bridge_listener_remove()` with the promiscuous API.

### Ethernet checksum offload and address updates (migration-4.4)

Drivers that provide checksum offload must select `CONFIG_NET_CHECKSUM_OFFLOAD_SUPPORTED`, which enables `CONFIG_NET_CHECKSUM_OFFLOAD` by default. When changing a MAC through `ETHERNET_CONFIG_TYPE_MAC_ADDRESS`, drivers can leave the `net_if_set_link_addr()` call to the networking layer.

### Ethernet DSA and speed enums (migration-4.2)

Replace `ETHERNET_DSA_MASTER_PORT` and `ETHERNET_DSA_SLAVE_PORT` with `ETHERNET_DSA_CONDUIT_PORT` and `ETHERNET_DSA_USER_PORT`, respectively. Drop the trailing `_T` from the 10/100/1000/2500/5000BASE speed constants in the `LINK_*` and `ETHERNET_LINK_*` families.

### Ethernet initialization order (migration-4.4)

`CONFIG_ETH_INIT_PRIORITY` now defaults to 60, and `CONFIG_PHY_INIT_PRIORITY` and `CONFIG_MDIO_INIT_PRIORITY` default to that same setting. `CONFIG_PTP_CLOCK_INIT_PRIORITY` follows it when `CONFIG_ETH_DRIVER` is enabled.

### Ethernet link configuration API (migration-4.2)

Replace `ETHERNET_CONFIG_TYPE_LINK`, `ETHERNET_CONFIG_TYPE_DUPLEX`, `ETHERNET_CONFIG_TYPE_AUTO_NEG`, and their corresponding `NET_REQUEST_ETHERNET_SET_LINK`, `NET_REQUEST_ETHERNET_SET_DUPLEX`, and `NET_REQUEST_ETHERNET_SET_AUTO_NEGOTIATION` requests with PHY configuration through `phy_configure_link()`. Get the PHY with `net_eth_get_phy()` and pass flags of `0` to preserve the old PHY API behavior, for example `phy_configure_link(net_eth_get_phy(iface), LINK_FULL_100BASE, 0)`.

### Ethernet MAC provisioning

**4.4.0 — Ethernet addresses from NVMEM.**

Initialize a `net_eth_mac_config` with `NET_ETH_MAC_DT_CONFIG_INIT` or `NET_ETH_MAC_DT_INST_CONFIG_INIT` and use `net_eth_mac_load()` to load the address, including from an NVMEM cell.

**migration-4.4 — Ethernet MAC provisioning changes.**

For SAM GMAC boards that used `mac-eeprom` or the `CONFIG_ETH_SAM_GMAC_MAC_I2C_*` options, describe the MAC address cell under `nvmem-layout`. STM32's `zephyr,random-mac-address` and `local-mac-address` no longer prepend the ST OUI, so check any provisioning that depended on those bytes.

**4.4.0-guide — Ethernet NVMEM MAC address support.**

Boards can provision MAC addresses from NVMEM cells with `atmel,sam0-gmac`, `litex,liteeth`, `microchip,lan865x`, `microchip,lan9250`, `nxp,enet-mac`, `sensry,sy1xx-mac`, `virtio,net`, `vnd,ethernet`, `wiznet,w5500`, and `snps,designware-ethernet`.

**4.4.0-guide — STM32 MAC address fallback.**

STM32 Ethernet uses legacy MAC address generation when the MAC node omits all three properties `zephyr,random-mac-address`, `local-mac-address`, and `nvmem-cells`.

### Ethernet PHY advertised speeds

**4.3.0 — Ethernet PHY advertised speeds.**

Set the PHY node's `default-speeds` property on supported drivers to choose which speeds the PHY advertises for auto-negotiation when it initializes.

**migration-4.3 — NXP ENET and Xilinx GEM PHY initialization.**

The `nxp,enet-mac` and `xlnx,gem` MAC drivers have dropped their initialization call to `phy_configure_link()`. Specify any restrictions on advertised link speeds in the PHY node's `default-speeds` property.

### Ethernet PHY migration (migration-4.4)

Move configurations using the removed `fixed-link` property on `ethernet-phy` to `default-speeds` on the fixed-link PHY node, and point `microchip,lan865x`'s `phy-handle` at its PHY node. Check `microchip,ksz8081` overlays and use `GPIO_ACTIVE_LOW` for an active-low reset.

### Ethernet protocol extensions (4.1.0)

Register handlers for additional Ethernet protocol types with `NET_L3_REGISTER`. Use `CONFIG_NET_L2_ETHERNET_RESERVE_HEADER` to configure Ethernet header space reservation.

### Ethernet statistics types (4.4.0)

Implement the optional `ethernet_api.get_stats_type` callback with `ethernet_stats_type` support to return common statistics, vendor-specific statistics, or both.

### Fixed Ethernet PHY links (4.4.0-update-2-2)

Use the `ethernet-phy-fixed-link` Devicetree compatible to describe an Ethernet link with a fixed configuration. [Binding](https://docs.zephyrproject.org/4.4.0/build/dts/api/bindings/ethernet/phy/ethernet-phy-fixed-link.html#std-dtcompatible-ethernet-phy-fixed-link)

### Gecko Ethernet PHY properties (migration-4.1)

Normalize the `location-phy_*` names to hyphenated `location-phy-*` names. For the `location-rmii_*` properties, also change the prefix to `location-phy-`, for example `location-rmii_tx_en` becomes `location-phy-tx-en`.

### Legacy Ethernet DSA drivers (migration-4.4)

`CONFIG_NET_DSA_DEPRECATED` and the drivers for `microchip,ksz8463`, `microchip,ksz8794`, and `microchip,ksz8863` have been removed.

### MDIO bus lifecycle (migration-4.4)

Remove `mdio_bus_enable()` and `mdio_bus_disable()` calls because MDIO drivers now manage the bus lifecycle. Update direct references to drivers and bindings to `drivers/ethernet/mdio/` and `dts/bindings/ethernet/mdio/`.

### Network-management Qav socket options (migration-4.2)

Use `SO_NET_MGMT_ETHERNET_SET_QAV_PARAM` and `SO_NET_MGMT_ETHERNET_GET_QAV_PARAM` for Qav on management sockets. These replace the `NET_REQUEST_ETHERNET_SET_QAV_PARAM` and `NET_REQUEST_ETHERNET_GET_QAV_PARAM` values in socket option calls.

### NuMaker Ethernet MAC provisioning (migration-4.2)

Migrate boards that obtained the MAC address from EMAC data flash, since the driver removed that source. The driver now supports random MAC generation.

### Removed MCUX Ethernet driver (migration-4.1)

The deprecated `eth_mcux` driver has been removed from Zephyr.

### STM32 Ethernet PHY configuration (migration-4.2)

Set `phy-connection-type` and a `phy-handle` pointing to the PHY node for `st,stm32-ethernet`. Move PHY configuration to the PHY driver and remove `CONFIG_ETH_STM32_HAL_MII`, `CONFIG_ETH_STM32_HAL_PHY_ADDRESS`, `CONFIG_ETH_STM32_CARRIER_CHECK`, `CONFIG_ETH_STM32_CARRIER_CHECK_RX_IDLE_TIMEOUT_MS`, `CONFIG_ETH_STM32_AUTO_NEGOTIATION_ENABLE`, `CONFIG_ETH_STM32_SPEED_10M`, and `CONFIG_ETH_STM32_MODE_HALFDUPLEX` from existing configurations.

### VSC8541 PHY reset polarity (migration-4.3)

Add `GPIO_ACTIVE_LOW` to the `reset-gpios` specifier for a `microchip,vsc8541` PHY wired for active-low reset. The driver now reads the reset polarity from the GPIO flags.

### Xilinx GEM bus width (migration-4.3)

Remove `amba-ahb-dbus-width` from `xlnx,gem` nodes. The driver reads the bus width from the SoC at runtime.

### Xilinx GEM checksum offload (migration-4.3)

Remove `rx-checksum-offload` and `tx-checksum-offload` from `xlnx,gem` nodes because hardware checksum offload is enabled by default on hardware. Set `disable-rx-checksum-offload` or `disable-tx-checksum-offload` to opt out per direction. QEMU targets always disable hardware checksum offload.

## HTTP servers and clients, QUIC, and WebSockets

### HTTP client response callback (migration-4.2)

Change `http_response_cb_t` implementations to return `int`. Return `0` to continue processing the response, or use the return value to abort the connection.

### HTTP dynamic resource transactions (migration-4.4)

Change dynamic resource callbacks to accept `enum http_transaction_status` and migrate `HTTP_SERVER_DATA_ABORTED`, `HTTP_SERVER_DATA_MORE`, and `HTTP_SERVER_DATA_FINAL` to `HTTP_SERVER_TRANSACTION_ABORTED`, `HTTP_SERVER_REQUEST_DATA_MORE`, and `HTTP_SERVER_REQUEST_DATA_FINAL`. Reset resource state on `HTTP_SERVER_TRANSACTION_COMPLETE` after the response has been sent.

### HTTP fallback resources and methods

**4.1.0 — HTTP fallback resources and methods.**

`HTTP_SERVICE_DEFINE` can now specify a fallback resource for requests without a matching resource. Dynamic resources can handle `PUT`, `PATCH`, and `DELETE`.

**migration-4.1 — HTTP and HTTPS service macro migration.**

Pass `NULL` for the new `_res_fallback` argument to `HTTP_SERVICE_DEFINE` and `HTTPS_SERVICE_DEFINE` to preserve the behavior of a service with no fallback resource.

### HTTP resources and request contexts

**4.0.0 — HTTP server resources and callbacks.**

The HTTP server can serve static filesystem resources and hand request headers to application callbacks, which can set response headers and status codes through the revised dynamic-resource interface. A service can omit its local host, and IPv6 sockets can accept IPv4 connections.

**migration-4.1 — HTTP request callback context.**

Read payload, length, and headers from the `struct http_request_ctx` argument to `http_resource_dynamic_cb_t` so concurrent HTTP/2 streams use their own request data. The `http_resource_websocket_cb_t` callback also takes a request context, which supplies the headers from the WebSocket upgrade request.

### HTTP server compression (4.2.0-update-2)

Set `CONFIG_HTTP_SERVER_COMPRESSION=y` to enable HTTP server compression support.

### HTTP server connection limits (migration-4.2)

Set appropriate `_concurrent` and `_backlog` arguments on `HTTP_SERVICE_DEFINE` and `HTTPS_SERVICE_DEFINE` and their `_EMPTY` variants. The server now enforces those values.

### HTTP server failure reporting and ALPN (4.1.0)

Use `CONFIG_HTTP_SERVER_REPORT_FAILURE_REASON` to enable failure-reason reporting and `CONFIG_HTTP_SERVER_TLS_USE_ALPN` to enable ALPN for TLS services.

### HTTP server service configuration (migration-4.3)

Supply the intended `_config` argument to `HTTP_SERVICE_DEFINE`, `HTTPS_SERVICE_DEFINE`, `HTTP_SERVICE_DEFINE_EMPTY`, and `HTTPS_SERVICE_DEFINE_EMPTY`. The server now honors that argument.

### HTTP static filesystem responses

**4.3.0 — HTTP static filesystem responses.**

Set `CONFIG_HTTP_SERVER_STATIC_FS_RESPONSE_SIZE` to size static filesystem responses. HTTP services also expose `http_service_config`.

**4.4.2 — HTTP static filesystem resources.**

Upgrade deployments that serve static filesystem resources through Zephyr's HTTP server to 4.4.2. The release fixes path traversal outside the configured web root (CVE-2026-8023).

**2026-10-zephyrproject-rtos-zephyr-release-notes — Uncompressed HTTP/2 file responses.**

Zephyr 4.3.2 can serve a static filesystem resource over HTTP/2 when no compressed variant is served.

### QUIC and HTTP/3 (2026-10-zephyrproject-rtos-zephyr-release-notes)

Zephyr exposes a QUIC transport interface, and its HTTP server supports HTTP/3. [QUIC transport](https://docs.zephyrproject.org/latest/services/connectivity/networking/api/quic.html#quic-transport-interface) · [HTTP server](https://docs.zephyrproject.org/latest/services/connectivity/networking/api/http_server.html#http-server-interface)

## MQTT and MQTT-SN

### MQTT 5.0 and interface selection (4.2.0)

Enable MQTT 5.0 with `CONFIG_MQTT_VERSION_5_0=y`. Set `mqtt_transport.if_name` to specify the transport's network interface.

### MQTT disconnect parameters (migration-4.2)

Pass the new second argument to `mqtt_disconnect()`. Use `mqtt_disconnect(client, NULL)` for MQTT 3.1.1.

### MQTT-SN gateway discovery (4.1.0)

MQTT-SN supports gateway advertisement and discovery. Use `mqtt_sn_add_gw()` to add a gateway and `mqtt_sn_search()` to search for gateways.

### MQTT-SN topic registration (4.3.0)

Use `mqtt_sn_predefine_topic()` and `mqtt_sn_define_short_topic()` for predefined and short topics. The client can update the Will topic and message with `mqtt_sn_update_will_topic()` and `mqtt_sn_update_will_message()`.

## Name resolution, address configuration, and network time

### Asynchronous SNTP

**4.2.0 — Asynchronous SNTP.**

Use `sntp_init_async()`, `sntp_send_async()`, `sntp_read_async()`, and `sntp_close_async()` to manage an SNTP exchange asynchronously.

**4.4.2 — Asynchronous SNTP shutdown.**

`sntp_close_async()` can close the socket while the socket service is still polling it (CVE-2026-10655).

### DHCPv4 lease reuse (4.2.0)

Enable `CONFIG_NET_DHCPV4_INIT_REBOOT=y` to have the DHCPv4 client request its previously assigned address during initialization.

### DHCPv4 options and address assignment

**4.0.0 — DHCPv4 DNS and address assignment.**

DHCPv4 servers can advertise DNS and router options and use an application callback to assign addresses, while clients can consume multiple DNS server addresses.

**4.1.0-update-2 — DHCPv4 option configuration.**

Use `CONFIG_NET_DHCPV4_SERVER_OPTION_ROUTER` to control whether the server advertises the router option. Use `CONFIG_NET_DHCPV4_OPTION_DNS_ADDRESS` to control whether the client processes DNS server addresses.

**4.4.0 — DHCPv4 server address validation.**

Register an address validator with `net_dhcpv4_server_set_address_validator_cb()` to apply application-specific validation to DHCPv4 server addresses.

### DHCPv6 DNS addresses (4.1.0)

Use `CONFIG_NET_DHCPV6_OPTION_DNS_ADDRESS` to enable DHCPv6 DNS server address handling.

### DNS resolver queries and server management (4.3.0)

The resolver supports `DNS_QUERY_TYPE_CNAME`, `DNS_QUERY_TYPE_TXT`, and `DNS_QUERY_TYPE_SRV`. Use `dns_resolve_enable_packet_forwarding()` to enable forwarding and `dns_resolve_remove_server_addresses()` to remove server addresses.

### DNS resolver reconfiguration

**4.2.0 — DNS service resolution and interfaces.**

Use `dns_resolve_service()` for service resolution and `dns_resolve_reconfigure_with_interfaces()` to reconfigure a resolver with interfaces for its DNS servers.

**migration-4.2 — DNS resolver configuration source.**

Pass the DNS server information source to both `dns_resolve_reconfigure()` and `dns_resolve_reconfigure_with_interfaces()`. Use `DNS_SOURCE_DHCPV4` for servers learned through DHCPv4.

### mDNS name probing (4.1.0)

Enable `CONFIG_MDNS_RESPONDER_PROBE=y` to have the mDNS responder probe for name conflicts.

### PTP Announce interval (2026-10-zephyrproject-rtos-zephyr-release-notes)

In 4.3.2, outgoing PTP Announce messages set `logMessageInterval` to the Announce interval. The field had carried the Sync interval.

### PTP clock rate adjustment (migration-4.3)

Update drivers implementing `ptp_clock_rate_adjust()` to apply the requested ratio relative to the nominal clock frequency. The PTP and gPTP servos now expect nominal-relative adjustment, replacing current-frequency-relative behavior.

### Set the RTC from SNTP (4.3.0-update-2)

Set `CONFIG_NET_CONFIG_CLOCK_SNTP_SET_RTC=y` to update the RTC from SNTP during network clock setup.

## OpenThread

### OpenThread border routing (4.3.0)

Enable the Zephyr border router with `CONFIG_OPENTHREAD_ZEPHYR_BORDER_ROUTER=y` and its DHCPv6 prefix-delegation client with `CONFIG_OPENTHREAD_BORDER_ROUTING_DHCP6_PD_CLIENT=y`. Configure multi-instance builds with `CONFIG_OPENTHREAD_MULTIPLE_INSTANCE_NUM` and radio co-existence or a microsecond timer with `CONFIG_OPENTHREAD_PLATFORM_RADIO_COEX_ENABLE` or `CONFIG_OPENTHREAD_PLATFORM_USEC_TIMER`.

### OpenThread border-router NAT64 (4.4.0)

Enable the Zephyr NAT64 translator for the OpenThread border router with `CONFIG_OPENTHREAD_ZEPHYR_BORDER_ROUTER_NAT64_TRANSLATOR=y`.

### OpenThread PSA security and storage

**migration-4.4 — OpenThread security configuration.**

Rename `CONFIG_OPENTHREAD_MBEDTLS_CHOICE` and `CONFIG_CUSTOM_OPENTHREAD_SECURITY` to `CONFIG_OPENTHREAD_SECURITY_DEFAULT_CONFIG` and `CONFIG_OPENTHREAD_SECURITY_CUSTOM_CONFIG`. Remove `CONFIG_OPENTHREAD_CRYPTO_LEGACY_MBEDTLS_CONFIG` and use `CONFIG_OPENTHREAD_CRYPTO_PSA_CONFIG`, the sole crypto configuration choice.

**migration-4.4 — OpenThread PSA storage dependency.**

`CONFIG_OPENTHREAD_CRYPTO_PSA` now defaults to enabled and selects `CONFIG_PSA_CRYPTO`. Without TF-M, the default OpenThread security configuration with PSA implies `CONFIG_SECURE_STORAGE`, which requires a Settings, ZMS, or custom backend for PSA ITS.

**4.4.0-guide — OpenThread PSA Kconfig dependency.**

Drop downstream `PSA_CRYPTO_CLIENT` dependencies added solely to satisfy `OPENTHREAD_CRYPTO_PSA`. OpenThread's PSA option no longer directly depends on that symbol.

### OpenThread radio and NAT64 settings (4.0.0)

OpenThread adds NAT64 send and receive callbacks and the `CONFIG_OPENTHREAD_NAT64_CIDR` setting. The radio platform supports `CONFIG_IEEE802154_SELECTIVE_TXCHANNEL`, and OpenThread exposes `CONFIG_OPENTHREAD_STORE_FRAME_COUNTER_AHEAD`, `CONFIG_OPENTHREAD_DEFAULT_RX_SENSITIVITY`, and `CONFIG_OPENTHREAD_CSL_REQUEST_TIME_AHEAD`.

### OpenThread radio configuration (4.3.0-update-2)

Control automatic channel monitoring with `CONFIG_OPENTHREAD_CHANNEL_MONITOR_AUTO_START` and MAC beacon payload parsing with `CONFIG_OPENTHREAD_MAC_BEACON_PAYLOAD_PARSING`. Set the radio coprocessor restoration limit with `CONFIG_OPENTHREAD_RCP_RESTORATION_MAX_COUNT`.

### OpenThread service discovery (4.3.0-update-2)

Use `CONFIG_OPENTHREAD_SRP_SERVER_FAST_START` for SRP server fast start and `CONFIG_OPENTHREAD_TREL_MANAGE_DNSSD` for TREL DNS-SD management.

### OpenThread standalone module API

**migration-4.2 — OpenThread standalone module API.**

Applications can use OpenThread directly without Zephyr's L2 or IEEE 802.15.4 shim, while L2 builds use the module automatically. Migrate off direct `openthread_context` access and use the module entry points.

- Initialize with `openthread_init()`, replace `openthread_start()` with `openthread_run()`, and use `openthread_stop()` to stop and disable the stack.
- Replace `openthread_api_mutex_lock()`, `openthread_api_mutex_try_lock()`, and `openthread_api_mutex_unlock()` with `openthread_mutex_lock()`, `openthread_mutex_try_lock()`, and `openthread_mutex_unlock()`.
- Replace `openthread_state_changed_cb` with `openthread_state_changed_callback` and use `openthread_state_changed_callback_register()` and `openthread_state_changed_callback_unregister()`. Use `openthread_set_receive_cb()` to set the stack's receive callback.

**4.2.0-guide — OpenThread legacy API compatibility.**

The deprecated APIs in `<zephyr/net/openthread.h>` remain available in 4.2. The deprecated `struct openthread_context` fields are `instance`, `api_lock`, `work_q`, `api_work`, and `state_change_cbs`.

### OpenThread storage selection (migration-4.1)

Select `CONFIG_NVS=y` or `CONFIG_ZMS=y` explicitly when using `CONFIG_NET_L2_OPENTHREAD`. OpenThread no longer implies NVS.

### OpenThread system initialization (4.2.0)

Use `CONFIG_OPENTHREAD_SYS_INIT` to control startup initialization and `CONFIG_OPENTHREAD_SYS_INIT_PRIORITY` to set its priority. OpenThread Kconfig definitions moved to `modules/openthread/Kconfig`.

### OpenThread wake-up and message management (4.1.0)

Use `CONFIG_OPENTHREAD_WAKEUP_COORDINATOR` and `CONFIG_OPENTHREAD_WAKEUP_END_DEVICE` for the wake-up roles. Platform message management and TCAT multiradio capabilities have separate switches, `CONFIG_OPENTHREAD_PLATFORM_MESSAGE_MANAGEMENT` and `CONFIG_OPENTHREAD_TCAT_MULTIRADIO_CAPABILITIES`.

## Routing, network management, diagnostics, and services

### Forwarded packet lifetime (4.4.2)

Zephyr's IP forwarding path decrements the IPv4 TTL or IPv6 Hop Limit. The IPv6 fix also covers forwarding through `net_route_packet_if()`.

### FTP client (4.4.0)

Enable `CONFIG_FTP_CLIENT=y` to use the FTP client. The `ftp-client` sample demonstrates it.

### High-priority transmit traffic classes (migration-4.1)

Replace `CONFIG_NET_TC_SKIP_FOR_HIGH_PRIO` with `CONFIG_NET_TC_TX_SKIP_FOR_HIGH_PRIO`.

### ICMP context address family (migration-4.3)

Pass the new `family` argument to `net_icmp_init_ctx()`. Use `AF_INET` for ICMPv4 or `AF_INET6` for ICMPv6.

### ICMP handler return type (migration-4.4)

Change callbacks implementing `net_icmp_handler_t` to return `enum net_verdict` in place of `int`.

### IP gateway support (2026-10-zephyrproject-rtos-zephyr-release-notes)

Zephyr 4.5's gateway features cover IPv4 forwarding and NAT, IPv6 router operation, and DHCPv6 prefix delegation. [4.5.0 release notes](https://github.com/zephyrproject-rtos/zephyr/releases/tag/v4.5.0) · [DHCPv6 interface](https://docs.zephyrproject.org/latest/services/connectivity/networking/api/dhcpv6.html#dhcpv6-interface)

### IP multicast loopback (4.2.0-update-2)

Control local loopback of outgoing multicast with the `IP_MULTICAST_LOOP` socket option for IPv4 and `IPV6_MULTICAST_LOOP` for IPv6.

### IPv4 default netmask (migration-4.1)

New IPv4 addresses get their subnet mask from `CONFIG_NET_IPV4_DEFAULT_NETMASK`. Override it for an individual address with `net_if_ipv4_set_netmask_by_addr()`.

### IPv6 Neighbor Discovery interoperability (2026-10-zephyrproject-rtos-zephyr-release-notes)

In 4.3.2, valid Neighbor Advertisements and Router Advertisements can omit options. The Retrans Timer received in a Router Advertisement is interpreted in network byte order.

### IPv6 Neighbor Solicitation timeout (4.3.0-update-2)

Set `CONFIG_NET_IPV6_NS_TIMEOUT` to configure the timeout for IPv6 Neighbor Solicitation.

### MCP server (2026-10-zephyrproject-rtos-zephyr-release-notes)

The Model Context Protocol server lets applications expose device tools that agents can call. [MCP server interface](https://docs.zephyrproject.org/latest/services/connectivity/networking/api/mcp.html#mcp-server-interface)

### Network API namespaces (migration-4.4)

Use the `net_`, `NET_`, or `ZSOCK_` identifiers exported by Zephyr's networking headers, or include `<zephyr/net/net_compat.h>` temporarily for the old names. Include POSIX headers such as `<sys/socket.h>` directly when calling POSIX APIs.

### Network interface idle timeouts (4.3.0)

Configure the timeout with `conn_mgr_if_set_idle_timeout()`, query it with `conn_mgr_if_get_idle_timeout()`, and record interface activity with `conn_mgr_if_used()`. Listen for `NET_EVENT_CONN_IF_IDLE_TIMEOUT` to detect expiry.

### Network latency monitoring and MIDI (4.3.0)

Enable latency monitoring with `CONFIG_NET_LATMON=y` or a Network MIDI 2.0 host with `CONFIG_NETMIDI2_HOST=y`. The `latmon-client` and `netmidi2` samples demonstrate the respective facilities.

### Network management commands and monitoring (4.0.0)

Use `net bridge` in place of `bridge`, and use `net dhcpv4 client`, `net dhcpv6 client`, `net virtual`, and `net cm` to manage interfaces and connectivity. Network shell commands can be enabled individually, and the networking stack adds optional periodic SNTP resynchronization and a Prometheus library that exposes metrics over HTTP.

### Network management handler signatures (4.2.0)

Change the event or request value from `uint32_t` to `uint64_t` in callbacks implementing `net_mgmt_event_handler_t` or `net_mgmt_request_handler_t`.

### Network-management event and command masks (migration-4.2)

Treat network-management event command values as bit masks while keeping the layer code an enum. Use `NET_MGMT_GET_COMMAND()` to extract the command from an event value.

### Offloaded IP builds (4.0.0-update-2)

Offload-only applications can use the socket API with the native INET socket implementation omitted. The `net ipv4` and `net ipv6` shell commands are available with the native IP stack disabled.

### Packet filter priorities (4.3.0)

Set `npf_rule.priority` or use `NPF_PRIORITY` to specify a network packet filter rule's priority.

### PPP peer control-character map (4.3.0-update-2-2)

Use `ppp_peer_async_control_character_map()` to obtain the peer's asynchronous control-character map for PPP transmit framing. [PPP API](https://docs.zephyrproject.org/4.3.0/doxygen/html/group__ppp.html#ga716727874cecc8ee358da6c76adedc0a)

### Prometheus metric definitions (migration-4.1)

Update calls to `PROMETHEUS_COUNTER_DEFINE`, `PROMETHEUS_GAUGE_DEFINE`, `PROMETHEUS_HISTOGRAM_DEFINE`, and `PROMETHEUS_SUMMARY_DEFINE` to use the revised argument lists and remove the separate `struct prometheus_metric` objects.

### Prometheus network statistics (4.1.0)

Set `CONFIG_NET_STATISTICS_VIA_PROMETHEUS=y` to expose network statistics through the Prometheus integration.

### Removed networking settings (4.1.0)

Remove `CONFIG_NET_PKT_BUF_DATA_POOL_SIZE`, `CONFIG_NET_TCP_ACK_TIMEOUT`, and `CONFIG_WIFI_NM_WPA_SUPPLICANT_CRYPTO` from Kconfig fragments.

### RTP media streams (2026-10-zephyrproject-rtos-zephyr-release-notes)

The RTP stack implements RFC 3550 for sending and receiving media streams over UDP. [RTP interface](https://docs.zephyrproject.org/latest/services/connectivity/networking/api/rtp.html#rtp-interface)

### SSH client and server (2026-10-zephyrproject-rtos-zephyr-release-notes)

Zephyr supports both SSH endpoints and provides an SSH shell backend for remote access to the Zephyr shell. [SSH sample](https://docs.zephyrproject.org/latest/samples/net/ssh/README.html#ssh-server-client)

### TFTP server address validation (2026-10-zephyrproject-rtos-zephyr-release-notes)

The TFTP client validates the source address of the first reply in 4.3.2.

### WireGuard

**4.4.0 — WireGuard.**

Enable the WireGuard tunnel with `CONFIG_WIREGUARD=y`. The `wireguard-vpn` sample demonstrates a configuration.

**4.4.2 — WireGuard receive handling.**

Upgrade Zephyr's WireGuard endpoints to 4.4.2 for receive-side replay and packet-length fixes (CVE-2026-10665 for the packet-length fix).

### zperf raw transmission (4.4.0-update-2)

Set `CONFIG_NET_ZPERF_RAW_TX=y` to enable raw transmission in zperf.

### zperf server configuration

**4.2.0-update-2 — zperf session and payload configuration.**

Set `CONFIG_ZPERF_SESSION_PER_THREAD=y` for per-thread session state and use `zperf_upload_params.data_loader` to supply upload payload data. Set `CONFIG_NET_ZPERF_SERVER=n` for a client-only build.

**migration-4.2 — zperf server opt-in.**

Set `CONFIG_NET_ZPERF_SERVER=y` to keep server commands when upgrading a build that only selected `CONFIG_NET_ZPERF`. Client-only builds may need fewer poll slots in `CONFIG_ZVFS_POLL_MAX`.

## Sockets, buffers, and transport contracts

### DTLS server concurrency and TLS timeout (4.4.0)

A DTLS server socket can now serve multiple parallel client sessions on the same socket. Use `CONFIG_NET_SOCKETS_TLS_CONNECT_TIMEOUT` to configure the TLS connect timeout.

### Inline link-layer address storage (migration-4.2)

Replace `struct net_linkaddr_storage` with `struct net_linkaddr`, which now stores the address in the struct. Change checks for an unset address from `lladdr->addr == NULL` to `lladdr->len == 0`.

### IPv4 destinations on mapped sockets (4.0.0-update-2)

With `CONFIG_NET_IPV4_MAPPING_TO_IPV6=y`, `sendmsg()` now sets IPv4 destination addresses correctly.

### Native raw sockets and offloaded DNS (4.2.0)

Enable `CONFIG_NET_SOCKETS_INET_RAW` for native INET raw sockets. Use `socket_offload_dns_enable()` to control DNS offload.

### Network buffer and socket service migration

**4.0.0 — Network buffer and socket service migration.**

Switch to `<zephyr/net_buf.h>` and use `k_fifo_put()` and `k_fifo_get()` in place of `net_buf_put()` and `net_buf_get()`. Socket service definitions drop the `work_q` macro argument, handlers use `net_socket_service_handler_t`, and `CONFIG_NET_SOCKETS_POLL_MAX` is deprecated.

**migration-4.0 — Socket service event and poll limit.**

Update socket-service callback definitions to take `struct net_socket_service_event *pev` in place of `struct k_work *work`. Use `CONFIG_ZVFS_POLL_MAX` in place of `CONFIG_NET_SOCKETS_POLL_MAX`.

**4.4.2 — Concurrent network buffer release.**

Callers holding separate references to the same `net_buf` can release them concurrently with `net_buf_unref()` in 4.4.2 (CVE-2026-10653).

### Path MTU and socket options (4.1.0)

Enable path MTU support with `CONFIG_NET_IPV4_PMTU` or `CONFIG_NET_IPV6_PMTU`, and query it with `IP_MTU` or `IPV6_MTU`. The socket layer also supports `IP_LOCAL_PORT_RANGE` and multicast interface selection with `IP_MULTICAST_IF` and `IPV6_MULTICAST_IF`.

### POSIX socket names (4.1.0)

`CONFIG_NET_SOCKETS_POSIX_NAMES` has been removed. Set `CONFIG_POSIX_API=y` to keep BSD names such as `socket()`, or use the `zsock_` functions, such as `zsock_socket()`, in builds with POSIX APIs disabled.

### Raw socket protocol selection (migration-4.2)

Replace the removed `socket(AF_PACKET, SOCK_RAW, IPPROTO_RAW)` combination with `socket(AF_PACKET, SOCK_DGRAM, ETH_P_ALL)` for packet sockets or `socket(AF_INET, SOCK_RAW, IPPROTO_IP)` for raw IP sockets. For IPv6, use `AF_INET6` in the raw IP form.

### Secure socket protocol and crypto selection (migration-4.4)

The protocol passed to `zsock_socket()` now sets the minimum TLS version. Explicitly select the TLS protocol version and cipher suites in builds using `CONFIG_NET_SOCKETS_SOCKOPT_TLS`.

### Socket address length type (migration-4.3)

`socklen_t` is now always `uint32_t`, replacing the architecture-dependent `size_t` definition. Use `socklen_t` for socket API length variables, especially where their addresses are passed on 64-bit builds.

### Socket ancillary data (4.4.2)

When adding packet info, `recvmsg()` checks the space available at the selected control-message slot and accounts for the control-message header (CVE-2026-10643).

### TCP listen backlog and socket metadata (4.3.0)

`zsock_listen()` now uses `backlog` to cap the number of pending incoming TCP connections. The sockets API also adds `IP_RECVTTL`, `IPV6_PKTINFO`, `IPV6_RECVHOPLIMIT`, and `IPV6_HOPLIMIT` for packet metadata.

### TLS 1.3 sockets (4.0.0)

Set `CONFIG_MBEDTLS_TLS_VERSION_1_3=y` to enable TLS 1.3 support in Mbed TLS for Zephyr TLS sockets. This enables selection of `CONFIG_MBEDTLS_TLS_SESSION_TICKETS` and the `CONFIG_MBEDTLS_SSL_TLS1_3_KEY_EXCHANGE_MODE_PSK_ENABLED`, `CONFIG_MBEDTLS_SSL_TLS1_3_KEY_EXCHANGE_MODE_EPHEMERAL_ENABLED`, and `CONFIG_MBEDTLS_SSL_TLS1_3_KEY_EXCHANGE_MODE_PSK_EPHEMERAL_ENABLED` options.

### TLS socket certificates (4.2.0)

Replace `TLS_CREDENTIAL_SERVER_CERTIFICATE` with `TLS_CREDENTIAL_PUBLIC_CERTIFICATE` when registering a public certificate. Use the `TLS_CERT_VERIFY_RESULT` socket option to obtain the verification result.

## Wi-Fi

### Concurrent ESP32 Wi-Fi roles (4.0.0-update-2)

The ESP32 Wi-Fi driver supports APSTA mode, which runs the access point and station roles concurrently.

### Enterprise Wi-Fi certificate validation (4.3.0-update-2)

The enterprise-crypto configuration is marked insecure because certificate validation is disabled.

### Wi-Fi builds without vendor blobs (migration-4.1)

Replace `CONFIG_NXP_WIFI_BUILD_ONLY_MODE` and `CONFIG_NRF_WIFI_BUILD_ONLY_MODE` with `CONFIG_BUILD_ONLY_NO_BLOBS`.

### Wi-Fi cleanup intervals (4.4.0-update-2)

Configure the supplicant and access point cleanup intervals separately with `CONFIG_WIFI_NM_WPA_SUPPLICANT_CLEANUP_INTERVAL` and `CONFIG_WIFI_NM_HOSTAPD_CLEANUP_INTERVAL`.

### Wi-Fi Direct and supplicant configuration (4.4.0)

Use `wifi_mgmt_p2p` for Wi-Fi Direct discovery and connections. The supplicant selects PSA Crypto by default through `CONFIG_WIFI_NM_WPA_SUPPLICANT_CRYPTO_MBEDTLS_PSA`, and legacy WEP support is opt-in through `CONFIG_WIFI_NM_WPA_SUPPLICANT_WEP`.

### Wi-Fi provisioning and roaming (4.0.0)

Wi-Fi adds Easy Connect (DPP), enterprise station support, and shell controls for WPS, regulatory domain, and 802.11r fast transition.

### Wi-Fi set-channel band (migration-4.4)

Set `wifi_channel_info.band` to `WIFI_FREQ_BAND_6_GHZ` for 6 GHz requests. Use `WIFI_FREQ_BAND_UNKNOWN` or leave the field unset for 2.4 and 5 GHz inference, and rebuild code passing the struct to `net_mgmt` for its new size.

### Wi-Fi shell interface options (migration-4.2)

Update shell scripts for the options renamed to accommodate interface selection.

- `wifi connect` and `wifi ap enable` use `-g` in place of `-i`.
- `wifi twt setup` uses `-p` in place of `-i`.
- `wifi ap config` uses `-t` in place of `-i`.
- `wifi mode`, `wifi channel`, and `wifi packet_filter` use `--iface` in place of `--if-index`.

### Wi-Fi supplicant interface modes (4.3.0)

An AP-enabled usage mode now enables AP mode automatically. The supplicant supports multiple virtual interfaces and configurable background scanning (`bgscan`).

### WPA supplicant key logging (4.3.0-update-2-2)

Setting `CONFIG_WIFI_NM_WPA_SUPPLICANT_DEBUG_SHOW_KEYS=y` allows WPA supplicant debug output to include key material. [Kconfig reference](https://docs.zephyrproject.org/4.3.0/kconfig.html#CONFIG_WIFI_NM_WPA_SUPPLICANT_DEBUG_SHOW_KEYS)
