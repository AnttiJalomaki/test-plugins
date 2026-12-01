# Networking and Protocols

## HTTP server compatibility and limits

### HTTP protocol compatibility (5.4.0; 5.5.0)

**5.4.0:** The built-in HTTP server accepts only HTTP/1.1 in the final 5.4 release. Update embedded clients that still send HTTP/1.0 requests.

**5.5.0:** The built-in HTTP server accepts HTTP/1.0 requests again, restoring support for legacy clients after the HTTP/1.1 restriction in 5.4.

### HTTP request-header allocation (5.5)

`CONFIG_HTTPD_MAX_REQ_HDR_LEN` now caps the memory allocated for an HTTP request header. The server allocates header memory based on the received header size.

### HTTP request-body limits and Content-Length (releases; 2026-11-espressif-esp-idf-release-notes)

**releases:** Starting with v6.0.3, the HTTP server caps accepted request bodies at 16 MB by default. Set `CONFIG_HTTPD_MAX_REQ_BODY_LEN_KB` in `sdkconfig` to change the limit. [HTTP server change](https://github.com/espressif/esp-idf/commit/a96952e27776d34c2345fd7cabc54ee0e91c0612)

```kconfig
CONFIG_HTTPD_MAX_REQ_BODY_LEN_KB=1024
```

**2026-11-espressif-esp-idf-release-notes:** ESP-IDF v6.1.1 fixes truncation of the `Content-Length` header value and applies the request-body cap documented for v6.0.3. [v6.1.1 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.1.1)

## HTTP clients and MQTT delivery

### HTTP client header removal (5.5.0)

Pass `NULL` as the value to `esp_http_client_set_header()` to remove an existing request header.

```c
esp_http_client_set_header(client, "X-Feature", NULL);
```

### HTTP client URL port (5.5.0)

`esp_http_client_get_url()` now includes the port in its returned URL. Update callers that compare the returned string with an expected URL.

### MQTT outbox expiry (5.4.0)

Expired MQTT outbox entries can be deleted while the client is disconnected. Reconnection does not guarantee delivery of a message whose outbox lifetime elapsed offline.

## ESP-NETIF, IPv6, sockets, and lwIP headers

### Per-interface network settings (5.4.0)

ESP-NETIF can configure IPv6 autoconfiguration and DNS servers separately for each network interface. This lets a multihomed application keep configuration from different uplinks separate.

### IPv6 input requires a link-local address (5.4.0)

The default lwIP IPv6 input hook drops all IPv6 packets on interfaces without an assigned link-local IPv6 address. Assign a link-local address even when the interface already has a global IPv6 address.

### Network interface names and socket utilities (5.5.0)

`if_nametoindex()` and `if_indextoname()` are available with lwIP’s network interface API always enabled. Add the external `sock_utils` component for minimal implementations of `socketpair()`, `gai_strerror()`, and `gethostname()`.

### Network interface route priority (5.5.0)

ESP-NETIF lets a multihomed application change an interface’s route priority after creating it.

### Network-interface traversal (6.0)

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

### ESP-NETIF receive errors (6.0.0)

Handle errors returned by `esp_netif_receive()`. The option to suppress these error returns was removed.

### lwIP SNTP and ping headers (6.0.0)

Include `esp_sntp.h` for SNTP and the `ping_sock.h` header for ping. The lwIP port headers `sntp.h`, `ping.h`, and `esp_ping.h` were removed.

## DHCP, DNS, and PPP

### Direct PPPoS callbacks (5.4.0)

The internal PPPoS callback prototype changed with the lwIP update. Code using PPPoS directly must update its callbacks or move to the `esp_netif` API.

### DHCP server options (5.4.0)

ESP-NETIF can advertise a captive portal URI using DHCP option 114. The DHCP server can also omit the DNS option from responses when a DNS server is unspecified.

### DHCP and PPP server configuration (5.5.0)

The DHCP server can advertise multiple DNS servers, and the DHCP client has a hook for handling additional options. The PPP server configuration supports DNS servers and passive connections.

### DHCP DNS advertisement (6.0)

Enable `ESP_NETIF_DOMAIN_NAME_SERVER` through `esp_netif_dhcps_option()` and set the SoftAP's main or backup DNS addresses with `esp_netif_set_dns_info()` to advertise custom DNS servers. The server advertises its own IP when the option is disabled. To omit DNS, enable the option and set the DNS address to `0.0.0.0`.

### External DNS resolution hook (5.4.0)

Replace `NETCONN_EXT_RESOLVE_HOOK` with `DNS_EXT_RESOLVE_HOOK` in custom lwIP or Thread integrations that use the external resolver hook. The new hook supports a resolution callback and works across more application-layer protocols.

## Ethernet drivers, clocks, and timestamps

### Ethernet PHY and SPI driver packages (6.0)

Declare the matching registry driver for IP101, LAN87xx, RTL8201, DP83848, KSZ80xx, DM9051, KSZ8851SNL, or W5500 and include its `esp_eth_phy_<chip>.h` or `esp_eth_mac_<chip>.h` header. Custom PHY drivers built on the common 802.3 PHY helpers must call `esp_eth_phy_802_3_reset_hw(phy_802_3)` with one argument. The helper takes its reset timing from initialization.

### RMII clock configuration (6.0)

Move custom RMII clock mode and pin settings out of the removed `CONFIG_ETH_RMII_CLK_*` Kconfig options and into `eth_esp32_emac_config_t.clock_config.rmii`. This ESP32 example drives the clock on GPIO0. Use `EMAC_CLK_EXT_IN` for an external clock.

```c
eth_esp32_emac_config_t emac_config = ETH_ESP32_EMAC_DEFAULT_CONFIG();
emac_config.clock_config.rmii.clock_mode = EMAC_CLK_OUT;
emac_config.clock_config.rmii.clock_gpio = 0;
```

### Ethernet timestamps through L2 TAP (5.5.0)

Applications can retrieve timestamps through the L2 TAP interface. The ESP32-P4 Ethernet driver adds timestamping support for uses such as PTP time synchronization.

### Ethernet PTP controls (6.0)

Move code that enables PTP, reads or adjusts PTP time, or sets target times and callbacks from the removed `ETH_MAC_ESP_CMD_*` PTP ioctls to the dedicated PTP API.

## Thread border routers and Zigbee gateways

### Thread border router defaults and transport (5.4.0)

The Thread border router library enables Backbone Router multicast support by default and sets `CONFIG_LWIP_IPV6_NUM_ADDRESSES` to 12. Thread also supports Thread Radio Encapsulation Link (TREL).

### Thread border router configuration (5.5.0)

The `ot_br` example supports ESP32-P4, and Thread border routers can configure `bus_latency` and support DNS resolution and forwarding. OpenThread also accepts a custom configuration header and a configurable radio preferred-channel mask.

### Thread RCP recovery (5.5.0)

Register handlers for RCP reset failure and RCP compatibility mismatch. The `ot_br` example can use a hardware reset during RCP failure recovery.

### Thread dataset events and shutdown (5.5.0)

Applications can listen for OpenThread dataset changes and explicitly exit the OpenThread main loop during shutdown.

### OpenThread CLI command prefix (5.2.7)

The OpenThread examples now use `esp_console`. Prefix OpenThread CLI commands with `ot`, including commands sent by scripts to the example console.

```text
ot state
```

### Zigbee gateway radio coprocessor (5.4.0)

Use the `ot_rcp` example as the radio coprocessor for the Zigbee Gateway example. The `esp_zigbee_rcp` example was removed, and the Zigbee examples now target ESP-Zigbee 1.6.x.
