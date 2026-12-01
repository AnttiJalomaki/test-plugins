# Bluetooth

## Contents

- [Audio services, groups, and callbacks](#audio-services-groups-and-callbacks)
- [Classic Bluetooth and Hands-Free Profile](#classic-bluetooth-and-hands-free-profile)
- [Connections, pairing, advertising, and ISO](#connections-pairing-advertising-and-iso)
- [GATT services and attributes](#gatt-services-and-attributes)
- [HCI drivers, controllers, and buffers](#hci-drivers-controllers-and-buffers)
- [Mesh provisioning and cryptography](#mesh-provisioning-and-cryptography)

## Audio services, groups, and callbacks

### BAP broadcast source callbacks (4.1.0-update-2)

Use `bt_bap_broadcast_source_register_cb()` to subscribe to Basic Audio Profile broadcast source events and `bt_bap_broadcast_source_unregister_cb()` to remove the subscription.

### BAP QoS naming (migration-4.0)

Replace the `bt_audio_codec_qos` and `BT_AUDIO_CODEC_QOS` names with `bt_bap_qos_cfg` and `BT_BAP_QOS_CFG` throughout types and macros.

### BAP Unicast Server registration (migration-4.0)

Pass the runtime source and sink ASE counts in a `bt_bap_unicast_server_register_param` to `bt_bap_unicast_server_register()` before the first `bt_bap_unicast_server_register_cb()` call, and register again only after `bt_bap_unicast_server_unregister()`. Replace `CONFIG_BT_ASCS_ASE_SRC_COUNT` and `CONFIG_BT_ASCS_ASE_SNK_COUNT` with `CONFIG_BT_ASCS_MAX_ASE_SRC_COUNT` and `CONFIG_BT_ASCS_MAX_ASE_SNK_COUNT` to set the compile-time limits.

### Bluetooth Audio and TBS configuration (migration-4.4)

Enable `CONFIG_UTF8=y` with `CONFIG_BT_AUDIO` and select TBS feature bits with `BT_TBS_FEATURE_HOLD` and `BT_TBS_FEATURE_JOIN`. Pass a comma-separated string such as `"tel,skype"` to `bt_tbs_set_uri_scheme_list()` in place of an array.

### Bluetooth Audio codec configuration

**4.3.0 — Bluetooth Audio stream and group queries.**

`bt_audio_codec_cfg` exposes `target_latency` and `target_phy`, and `bt_bap_stream.iso` refers to its ISO channel. Use `bt_bap_unicast_group_get_info()` or `bt_cap_unicast_group_get_info()` for group information, and `bt_bap_broadcast_source_foreach_stream()` or `bt_cap_initiator_broadcast_foreach_stream()` to traverse broadcast streams.

**migration-4.3 — Bluetooth Audio codec defaults.**

For hand-initialized `bt_audio_codec_cfg` objects, set `target_latency` to `BT_AUDIO_CODEC_CFG_TARGET_LATENCY_BALANCED` and `target_phy` to `BT_AUDIO_CODEC_CFG_TARGET_PHY_2M` to preserve the previous defaults. `BT_AUDIO_CODEC_CFG` supplies those defaults automatically.

### Bluetooth Audio codec metadata (4.0.0-update-2)

Both codec configurations and capabilities can carry Assisted Listening Stream and Broadcast Name metadata. Use the `bt_audio_codec_cfg_meta_get_*` and `bt_audio_codec_cfg_meta_set_*` families with the `assisted_listening_stream` or `broadcast_name` suffix, or use the corresponding `bt_audio_codec_cap_meta_*` family for capabilities.

### Bluetooth Audio context name (migration-4.2)

Replace `BT_AUDIO_CONTEXT_TYPE_PROHIBITED` with `BT_AUDIO_CONTEXT_TYPE_NONE`.

### Bluetooth audio handover and context notifications (4.4.0)

Use `bt_cap_handover_cb.unicast_to_broadcast_created` for the unicast-to-broadcast creation event and `bt_bap_unicast_client_cb.supported_contexts` for supported audio context notifications.

### Bluetooth Audio iteration callbacks (migration-4.4)

Return `true` to continue or `false` to stop in callbacks passed to `bt_bap_unicast_server_foreach_ep()`, `bt_bap_unicast_group_foreach_stream()`, `bt_bap_broadcast_source_foreach_stream()`, `bt_cap_unicast_group_foreach_stream()`, `bt_cap_initiator_broadcast_foreach_stream()`, and `bt_has_preset_foreach()`. Handle errors from `bt_bap_unicast_server_foreach_ep()` and `bt_has_preset_foreach()` on early termination or invalid input.

### Bluetooth BAP Scan Delegator PA state (migration-4.3)

Call `bt_bap_scan_delegator_set_pa_state()` to keep the Scan Delegator's periodic advertising sync state current. A BAP Broadcast Sink used with the Scan Delegator still updates the PA state in its own receive state automatically.

### Bluetooth BAP unicast client callbacks

**migration-4.0 — BAP Unicast Client callbacks.**

Pass a mutable callback structure to `bt_bap_unicast_client_register_cb()`. The client can now register multiple callback structures.

**4.3.0-update-2-2 — Bluetooth Audio unicast client callback removal.**

Use `bt_bap_unicast_client_unregister_cb()` to remove a previously registered BAP unicast client callback. [BAP unicast client API](https://docs.zephyrproject.org/4.3.0/doxygen/html/group__bt__bap__unicast__client.html#gaee092a4e918a67bb5fd94cb78cc21141)

### Bluetooth broadcast code distribution (4.1.0)

A Common Audio Profile Commander can distribute a broadcast code through `bt_cap_commander_distribute_broadcast_code()`.

### Bluetooth call control and bearer selection (4.4.0-update-2)

`struct bt_ccp_call_control_client_cb` now has a `user_data` member, and `bt_tbs_client_get_by_index()` looks up a TBS client instance by index. Set `CONFIG_BT_TBS_MAX_FRIENDLY_NAME_LENGTH` to configure the TBS friendly-name length limit.

### Bluetooth Call Control Profile (4.1.0-update-2)

The `bt_ccp` API is in progress. Start with `samples/bluetooth/ccp_call_control_client` or `samples/bluetooth/ccp_call_control_server`. The server sample registers one or more Telephone Bearer Service bearers and advertises their UUIDs.

### Bluetooth CAP unicast groups

**4.2.0-update-2 — Bluetooth CAP unicast groups.**

Manage Common Audio Profile unicast groups with `bt_cap_unicast_group_create()`, `bt_cap_unicast_group_reconfig()`, `bt_cap_unicast_group_add_streams()`, and `bt_cap_unicast_group_delete()`. Traverse a group's streams with `bt_cap_unicast_group_foreach_stream()`.

**2026-10-zephyrproject-rtos-zephyr-release-notes — CAP unicast group creation failures.**

In 4.3.2, `bt_cap_unicast_group_create()` sets the output group pointer to `NULL` on failure.

### Bluetooth CSIP set information

**4.2.0-update-2 — Bluetooth coordinated set size and rank.**

Use `bt_csip_set_member_set_size_and_rank()` to update a coordinated set member's size and rank at runtime. Read its information back with `bt_csip_set_member_get_info()`.

**migration-4.2 — Bluetooth CSIP SIRK access and notifications.**

Read the SIRK through `bt_csip_set_member_get_info()` in place of the removed `bt_csip_set_member_get_sirk()`. Replace `CONFIG_BT_CSIP_SET_MEMBER_NOTIFIABLE` with `CONFIG_BT_CSIP_SET_MEMBER_SIRK_NOTIFIABLE`.

### Bluetooth GMAP Broadcast Game Sender (migration-4.3)

Enable and implement the BAP Broadcast Assistant (`CONFIG_BT_BAP_BROADCAST_ASSISTANT`) when using the GMAP BGS role.

### Bluetooth LE Audio dependencies (migration-4.1)

Explicitly enable the options the application needs from `CONFIG_BT_GATT_CLIENT`, `CONFIG_BT_GATT_AUTO_DISCOVER_CCC`, `CONFIG_BT_GATT_AUTO_UPDATE_MTU`, `CONFIG_BT_EXT_ADV`, `CONFIG_BT_PER_ADV_SYNC`, `CONFIG_BT_ISO_BROADCASTER`, `CONFIG_BT_ISO_SYNC_RECEIVER`, `CONFIG_BT_PAC_SNK`, and `CONFIG_BT_PAC_SRC`. The LE Audio options have stopped enabling these automatically. AICS, ASCS, CSIP, HAS, MCS, PACS, TBS, VCP, and VOCS now also depend on `CONFIG_BT_SMP`.

### Bluetooth PACS registration

**4.1.0 — Bluetooth PACS registration.**

Use `bt_pacs_register()` and `bt_pacs_unregister()` to control registration of the Published Audio Capabilities Service at runtime.

**migration-4.1 — Bluetooth PACS and ASCS initialization order.**

Call `bt_pacs_register()` before `bt_ascs_register()`. Runtime registration respects the build-time PACS options.

### Bluetooth telephone bearer listeners (4.0.0)

Check the return value of `bt_tbs_client_register_cb()` for errors now that multiple listeners can register.

### Broadcast Assistant discovery (migration-4.4)

After `bt_bap_broadcast_assistant_discover()`, call `bt_bap_broadcast_assistant_read_recv_state()` for any existing remote BASS receive states before performing operations that depend on them.

### Broadcast Audio ID and code size (migration-4.0)

Generate or assign the broadcast ID in the application because `bt_cap_initiator_broadcast_get_id()` and `bt_bap_broadcast_source_get_id()` have been removed. Replace `BT_AUDIO_BROADCAST_CODE_SIZE` with `BT_ISO_BROADCAST_CODE_SIZE`.

### Broadcast Audio Scan Service registration (migration-4.0)

Pass callbacks to `bt_bap_scan_delegator_register()` in place of `bt_bap_scan_delegator_register_cb()`. This registers both the scan delegator and BASS at runtime, and `bt_bap_scan_delegator_unregister()` unregisters them.

### CSIP set locking (migration-4.0)

Set `CONFIG_BT_BONDABLE=y` and bond every set member before using `bt_csip_set_coordinator_lock()` or `bt_csip_set_coordinator_release()`.

### SBC include path (migration-4.4)

Use `<zephyr/bluetooth/sbc.h>` for the moved SBC interface.

### Telephone Bearer Service registration (migration-4.0)

Register TBS and GTBS bearers at runtime with `bt_tbs_register_bearer()`. Use `bt_tbs_unregister_bearer()` to unregister a bearer.

### VCP Volume Renderer callbacks (migration-4.0)

Add the connection parameter to callbacks assigned to `bt_vcp_vol_rend_cb.state` and `bt_vcp_vol_rend_cb.flags`.

## Classic Bluetooth and Hands-Free Profile

### Bluetooth Classic pairing policy (4.0.0-update-2)

BR/EDR Secure Simple Pairing supports non-bondable mode and security level 4. It skips MITM protection when the requested security level is below level 3.

### Bluetooth Hands-Free Profile (4.2.0)

HFP supports both the Hands-Free and Audio Gateway roles. Enable codec negotiation with `CONFIG_BT_HFP_HF_CODEC_NEG` or `CONFIG_BT_HFP_AG_CODEC_NEG` for the corresponding role, and implement `bt_hfp_ag_cb.get_ongoing_call()` on the gateway to handle ongoing-call queries.

### Bluetooth HFP SCO disconnection callback (migration-4.2)

Update `bt_hfp_ag_cb.sco_disconnected` to accept `struct bt_conn *sco_conn` followed by `uint8_t reason`. The arguments identify the SCO connection and its disconnection reason.

### Bluetooth HFP three-way calling (4.2.0-update-2)

Enable three-way calling with `CONFIG_BT_HFP_HF_3WAY_CALL=y` for the Hands-Free role or `CONFIG_BT_HFP_AG_3WAY_CALL=y` for the Audio Gateway role.

### Classic Bluetooth bonding (4.2.0)

Call `bt_br_unpair()` and `bt_br_foreach_bond()` to delete and enumerate BR/EDR bonds. `bt_unpair()` and `bt_foreach_bond()` now apply to LE bonds only.

### Classic Bluetooth discoverability (4.2.0)

Pass a second Boolean argument to `bt_br_set_discoverable()`. Use `bt_br_set_discoverable(true, false)` for general discoverability or `bt_br_set_discoverable(true, true)` for limited discoverability.

### Classic Bluetooth L2CAP modes

**4.2.0 — Classic Bluetooth L2CAP modes.**

Enable the required BR/EDR L2CAP modes with `CONFIG_BT_L2CAP_RET`, `CONFIG_BT_L2CAP_FC`, `CONFIG_BT_L2CAP_ENH_RET`, or `CONFIG_BT_L2CAP_STREAM`. Register a signaling echo callback with `bt_l2cap_br_echo_cb_register()` and use `bt_l2cap_br_echo_req()` and `bt_l2cap_br_echo_rsp()` for echo exchanges.

**2026-10-zephyrproject-rtos-zephyr-release-notes — Deferred Bluetooth Classic L2CAP receive.**

In 4.3.2, a Classic L2CAP `recv()` callback that returns `-EINPROGRESS` retains ownership of its receive buffer for deferred processing.

## Connections, pairing, advertising, and ISO

### Bluetooth application-supplied passkeys (migration-4.3)

Replace deprecated `CONFIG_BT_FIXED_PASSKEY` with `CONFIG_BT_APP_PASSKEY=y` and provide a `bt_conn_auth_cb.app_passkey` callback. Return the pairing passkey or `BT_PASSKEY_RAND` to let the Host generate one.

### Bluetooth automatic PHY selection (4.3.0)

Replace `CONFIG_BT_AUTO_PHY_UPDATE` with one preference per role using `CONFIG_BT_AUTO_PHY_CENTRAL_*` and `CONFIG_BT_AUTO_PHY_PERIPHERAL_*`. Each role has `NONE`, `1M`, `2M`, and `CODED` choices.

```conf
CONFIG_BT_AUTO_PHY_CENTRAL_2M=y
CONFIG_BT_AUTO_PHY_PERIPHERAL_NONE=y
```

### Bluetooth automatic reconnection (4.1.0)

`bt_le_set_auto_conn()` is deprecated. Implement automatic reconnection in the application by reconnecting to the peer when `bt_conn_cb.disconnected` runs.

### Bluetooth callback deregistration (4.4.0-update-2-2)

Modules can remove their registered GATT and periodic advertising sync callbacks during teardown with `bt_gatt_cb_unregister()` and `bt_le_per_adv_sync_cb_unregister()`, respectively. [GATT API](https://docs.zephyrproject.org/4.4.0/doxygen/html/group__bt__gatt__server.html#ga5fb25c5eec91045dc4c7fd61ef7e528e) · [GAP API](https://docs.zephyrproject.org/4.4.0/doxygen/html/group__bt__gap.html#gab1576c66b08dc855b2d17fc562f36724)

### Bluetooth Channel Sounding (4.1.0-update-2)

Use `samples/bluetooth/channel_sounding` to exercise Bluetooth LE Channel Sounding for distance estimation.

### Bluetooth Channel Sounding antenna configuration names (migration-4.2)

Replace `BT_LE_CS_TONE_ANTENNA_CONFIGURATION_INDEX_<NUMBER>` constants with the corresponding `BT_LE_CS_TONE_ANTENNA_CONFIGURATION_A<NUMBER>_B<NUMBER>` constants.

### Bluetooth Channel Sounding modes (migration-4.3)

Replace `bt_conn_le_cs_main_mode` and `bt_conn_le_cs_sub_mode` with `bt_conn_le_cs_mode`. Supply one combined mode in `bt_le_cs_test_param` and `bt_le_cs_create_config_params`, and read one combined mode from `bt_conn_le_cs_config`.

### Bluetooth connection and callback contracts (4.0.0)

The host disconnects peers on ATT timeout. Initialize the `struct bt_conn *` output variable to `NULL` before calling `bt_conn_le_create()` or `bt_conn_le_create_synced()`, as enforced by `CONFIG_BT_CONN_CHECK_NULL_BEFORE_CREATE=y`.

### Bluetooth ECC Kconfig selection (4.1.0-guide)

`CONFIG_BT_ECC` is now promptless. Remove direct assignments from application configuration and add `select BT_ECC` to the Kconfig option for the component that uses the internal ECC API.

### Bluetooth ISO and advertising identifiers (4.3.0)

Read `cig_id` and `cis_id` from `bt_iso_unicast_info`, or `big_handle` and `bis_number` from `bt_iso_broadcaster_info` and `bt_iso_sync_receiver_info`. The advertising set ID is available as `bt_le_ext_adv_info.sid`.

### Bluetooth ISO disconnect order (4.4.0)

For connected isochronous streams (CIS), `bt_iso_chan_ops.disconnected` now always runs before `bt_conn_cb.disconnected`.

### Bluetooth ISO paths and channel roles (migration-4.2)

Set up and tear down ISO data paths explicitly with `bt_iso_setup_data_path()` and `bt_iso_remove_data_path()`. For a test that previously matched `BT_ISO_CHAN_TYPE_CONNECTED`, match either `BT_ISO_CHAN_TYPE_CENTRAL` or `BT_ISO_CHAN_TYPE_PERIPHERAL`, and drop the unused `CONFIG_BT_ISO_TX_FRAG_COUNT` setting.

### Bluetooth ISO security (migration-4.4)

Remove `bt_iso_chan.required_sec_level` and `bt_iso_server.sec_level` initializers. To request security for an outgoing CIS, call `bt_conn_set_security()` on its ACL connection before `bt_iso_chan_connect()`.

### Bluetooth LE Connection Subrating stability (4.2.0-update-2)

LE Connection Subrating has graduated from experimental status in the Bluetooth host.

### Bluetooth LE legacy pairing default (migration-4.1)

LE pairing now defaults to Secure Connections only. Set `CONFIG_BT_SMP_SC_PAIR_ONLY=n` if interoperability with a legacy pairing peer requires it.

### Bluetooth LE legacy passkey security (migration-4.4)

Legacy LE passkey entry no longer provides authenticated MITM protection. On loading stored bonds made with this method, Zephyr downgrades them to unauthenticated.

### Bluetooth workqueues and periodic advertising sync transfer (4.0.0)

`CONFIG_BT_CONN_TX_NOTIFY_WQ=y` puts connection TX notifications on a dedicated workqueue, and `CONFIG_BT_MESH_WORKQ_SYS=y` restores Mesh processing on the system workqueue. Enable PAST roles with `CONFIG_BT_CTLR_SYNC_TRANSFER_SENDER=y` and `CONFIG_BT_CTLR_SYNC_TRANSFER_RECEIVER=y` as needed.

### Connectable advertiser resumption (migration-4.0)

Use `BT_LE_ADV_CONN_FAST_2` in place of `BT_LE_ADV_CONN` for extended advertising, and use `BT_LE_ADV_OPT_CONN` alone in custom connectable parameters that used `BT_LE_ADV_OPT_CONNECTABLE` with or without `BT_LE_ADV_OPT_ONE_TIME`. Legacy applications that relied on automatic resumption must explicitly restart the advertiser.

### STM32WBA extended advertising (4.4.2)

4.4.2 fixes STM32WBA extended advertising with advertising data longer than 250 bytes.

## GATT services and attributes

### Bluetooth Alert Notification Service (4.4.0)

Enable `CONFIG_BT_ANS=y` for the Alert Notification Service. See `ble_peripheral_ans` for usage.

### Bluetooth Device Information strings (4.1.0)

Use `CONFIG_BT_DIS_MODEL_NUMBER` and `CONFIG_BT_DIS_MANUF_NAME` to control which string characteristics are present. Set their values with `CONFIG_BT_DIS_MODEL_NUMBER_STR` and `CONFIG_BT_DIS_MANUF_NAME_STR` in place of the deprecated `CONFIG_BT_DIS_MODEL` and `CONFIG_BT_DIS_MANUF`.

### Bluetooth Elapsed Time Service (4.4.0-update-2-2)

Use `samples/bluetooth/peripheral_ets` as a starting point for a peripheral that exposes the Elapsed Time Service over GATT. [Peripheral ETS sample](https://docs.zephyrproject.org/4.4.0/samples/bluetooth/peripheral_ets/README.html#ble_peripheral_ets)

### Bluetooth GATT managed CCC data (migration-4.2)

Replace `struct _bt_gatt_ccc` with `struct bt_gatt_ccc_managed_user_data` and `BT_GATT_CCC_INITIALIZER` with `BT_GATT_CCC_MANAGED_USER_DATA_INIT`.

### Bluetooth GATT notification and indication permissions (4.4.2)

When a call supplies a characteristic declaration, the GATT notification and indication APIs now apply the permissions of the characteristic value attribute.

### Bluetooth host signing and polling (migration-4.4)

`CONFIG_BT_SIGNING` and `BT_GATT_CHRC_AUTH` are deprecated. Select `CONFIG_POLL=y` explicitly when application code uses `k_poll()`, since the Bluetooth Host no longer selects it.

### Bluetooth signed writes after reboot (2026-10-zephyrproject-rtos-zephyr-release-notes)

ATT Signed Writes continue to work after reboot with `CONFIG_BT_SETTINGS=y` in 4.3.2.

### OTS checksum callback (2026-10-zephyrproject-rtos-zephyr-release-notes)

The Bluetooth Object Transfer Service client invokes `obj_checksum_calculated` for a completed checksum calculation in 4.3.2.

### Unenhanced ATT MTU (4.0.0-update-2)

The experimental `bt_gatt_get_uatt_mtu()` API reports the current MTU for the connection's Unenhanced ATT bearer.

## HCI drivers, controllers, and buffers

### Bluetooth ACL receive buffer sizing

**4.1.0 — Bluetooth ACL receive buffers.**

`CONFIG_BT_BUF_ACL_RX_COUNT` is deprecated. `CONFIG_BT_BUF_ACL_RX_COUNT_EXTRA` configures additional ACL receive buffers.

**migration-4.1 — Bluetooth ACL receive buffer sizing.**

The default allocation is `CONFIG_BT_MAX_CONN + 1` buffers, so set the extra count to the difference between the former total and this baseline. For example, three connections and a former total of seven buffers require `CONFIG_BT_BUF_ACL_RX_COUNT_EXTRA=3`.

**4.1.0-guide — Bluetooth ACL legacy buffer-count default.**

The deprecated `CONFIG_BT_BUF_ACL_RX_COUNT` now defaults to `0`. Update downstream sizing code that still reads this symbol as the ACL receive-pool capacity.

### Bluetooth connection TX capacity (4.2.0)

`CONFIG_BT_CONN_TX_MAX` is deprecated. Use `CONFIG_BT_BUF_ACL_TX_COUNT` to size the ACL TX pool, which now also determines the pending TX buffer limit.

### Bluetooth controller symbols (migration-4.3)

Replace `CONFIG_BT_CTRL_ADV_ADI_IN_SCAN_RSP` with `CONFIG_BT_CTLR_ADV_ADI_IN_SCAN_RSP`. Update users of `bt_hci_vs_fata_error_cpu_data_cortex_m` to `bt_hci_vs_fatal_error_cpu_data_cortex_m`, which now contains the program counter.

### Bluetooth GAP and HCI option names (4.4.0)

Use `CONFIG_BT_DEVICE_NAME_GATT_WRITABLE_NONE`, `CONFIG_BT_DEVICE_NAME_GATT_WRITABLE_ENCRYPT`, `CONFIG_BT_DEVICE_NAME_GATT_WRITABLE_AUTHEN`, and `CONFIG_BT_DEVICE_APPEARANCE_GATT_WRITABLE_AUTHEN` in place of the deprecated options with `CONFIG_DEVICE_` prefixes. For the HCI timeout bounds, use `BT_HCI_LE_SUPERVISION_TIMEOUT_MIN` and `BT_HCI_LE_SUPERVISION_TIMEOUT_MAX` in place of the misspelled `SUPERVISON` names.

### Bluetooth HCI buffer types and command allocation (migration-4.2)

Encode HCI buffer types as H:4 prefix bytes in the payload, and migrate off the deprecated `bt_buf_set_type()` and `bt_buf_get_type()` helpers, which can only be used once per buffer. Replace `bt_hci_cmd_create()` with the parameterless `bt_hci_cmd_alloc()` and let the send function encode the command header.

### Bluetooth HCI Devicetree properties (migration-4.0)

Use lowercase strings in `bt-hci-bus` and `bt-hci-quirks`, dropping the `BT_HCI_BUS_` and `BT_HCI_QUIRK_` prefixes. The Devicetree compatible now selects `CONFIG_BT_SPI`, so remove manual selections from board `.defconfig` files.

### Bluetooth HCI drivers (4.1.0)

The legacy HCI driver API has been removed. Out-of-tree HCI drivers must use the HCI API that follows the Zephyr device driver model.

### Bluetooth HCI entropy before host startup (migration-4.1)

The Bluetooth HCI entropy driver can now obtain random data from a controller-owned generator before Bluetooth is fully enabled.

### Bluetooth HCI IPC bus value (migration-4.3)

Replace `bt-hci-bus = "ipm";` with `bt-hci-bus = "ipc";` in Devicetree.

### Bluetooth HCI transmit buffer ownership (4.4.2)

For `hci_bflb` and `hci_bee`, the caller retains ownership of the transmit buffer when `send()` returns an error.

### Bluetooth host and controller migration (4.4.0)

Use `bt_conn_le_info.interval_us` in place of the deprecated `interval` field and update calculations from 1.25 ms units to microseconds. The legacy `bt_hci_cmd_create()` and `CONFIG_BT_TBS_SUPPORTED_FEATURES` are removed, and `CONFIG_BT_CTLR_ADV_AUX_SET`, `CONFIG_BT_CTLR_ADV_SYNC_SET`, and `CONFIG_BT_CTLR_ADV_DATA_BUF_MAX` can be configured independently of `CONFIG_BT_CTLR_ADVANCED_FEATURES`.

### Bluetooth host removals and HCI bus lookup (4.3.0)

`bt_le_set_auto_conn()` and `CONFIG_BT_BUF_ACL_RX_COUNT` are now removed. Use `BT_DT_HCI_BUS_GET` for a Devicetree HCI bus lookup in place of the deprecated `bt_hci_bus`.

### Bluetooth local controller selection (migration-4.1)

The `BT_CTLR` Kconfig symbol is deprecated. Use `select HAS_BT_CTLR` in the Kconfig option for a local HCI link layer so the host can use controller capabilities known at build time.

## Mesh provisioning and cryptography

### Bluetooth Mesh Health Client publication (4.1.0)

Set `bt_mesh_health_cli::update` to update the Health Client's message for periodic publication.

### Bluetooth Mesh key migration to PSA (migration-4.1)

`CONFIG_BT_MESH_USES_TINYCRYPT` is deprecated, and `CONFIG_BT_MESH_USES_MBEDTLS_PSA` is now the default on platforms without TF-M. When retaining persistent data across a TinyCrypt-to-Mbed TLS PSA or TinyCrypt-to-TF-M PSA upgrade, unprovision before the update and reprovision afterward because the stored key formats are incompatible. For Mesh DFU, use `BT_MESH_DFU_EFFECT_UNPROV`. Enable `CONFIG_SECURE_STORAGE=y` for Mesh persistence with `CONFIG_BT_SETTINGS=y` and Mbed TLS PSA.

### Bluetooth Mesh provisioning and key synchronization (4.4.0)

Replace `bt_mesh_input_number()` and `bt_mesh_prov.output_number` with `bt_mesh_input_numeric()` and `bt_mesh_prov.output_numeric` for numeric OOB provisioning. `CONFIG_BT_MESH_CDB_KEY_SYNC` is enabled by default and synchronizes key changes between the Configuration Database and the local Subnet and AppKey stores.

### Bluetooth Mesh PSA configuration (migration-4.3)

Remove `CONFIG_BT_MESH_USES_MBEDTLS_PSA` and `CONFIG_BT_MESH_USES_TFM_PSA` from Mesh configurations. Provider selection now follows `CONFIG_PSA_CRYPTO`.

### Bluetooth Mesh vendor company ID (4.4.0-update-2)

`CONFIG_BT_MESH_MODEL_VND_MSG_CID_FORCE`, which controls company ID enforcement for vendor model messages, is deprecated.
