# Application Subsystems and Services

## Contents

- [Application and management protocols](#application-and-management-protocols)
- [Encoding, time, collections, and watchdog services](#encoding-time-collections-and-watchdog-services)
- [Logging, instrumentation, and tracing](#logging-instrumentation-and-tracing)
- [Messaging, state machines, and RTIO](#messaging-state-machines-and-rtio)
- [Power management, firmware control, and device lifecycle](#power-management-firmware-control-and-device-lifecycle)
- [Shell interfaces](#shell-interfaces)

## Application and management protocols

### MCTP over I2C with GPIO signaling (4.3.0-update-2)

Use `samples/subsys/pmci/mctp/i2c_gpio_bus_endpoint` for the endpoint and `mctp_i2c_bus_owner` for the bus owner. [Endpoint sample](https://docs.zephyrproject.org/latest/samples/subsys/pmci/mctp/i2c_gpio_bus_endpoint/README.html#mctp_i2c_bus_endpoint)

### MCTP over I3C (4.4.0-update-2)

Configure MCTP over I3C with the `zephyr,mctp-i3c-controller`, `zephyr,mctp-i3c-endpoint`, and `zephyr,mctp-i3c-target` bindings. The `mctp_i3c_bus_endpoint` and `mctp_i3c_bus_owner` samples show the two sides of the transport.

### MCTP over UART (4.1.0-update-2)

Use `samples/modules/mctp/mctp_host` and `samples/modules/mctp/mctp_endpoint` as the starting points for the host and endpoint roles over UART.

### MCTP over USB (4.3.0-update-2)

Use the USB device interface for an MCTP endpoint. Start with `samples/subsys/pmci/mctp/usb_endpoint`. [Sample](https://docs.zephyrproject.org/latest/samples/subsys/pmci/mctp/usb_endpoint/README.html#mctp-usb-endpoint)

### Modbus serial stop bits (migration-4.2)

Replace `modbus_serial_param.client_stop_bits` with `modbus_serial_param.stop_bits`, which applies to both client and server. Set `CONFIG_MODBUS_NONCOMPLIANT_SERIAL_MODE=y` to enable custom stop-bit settings.

### OCPP 1.6 Charge Point library (4.3.0)

Enable `CONFIG_OCPP=y` to implement a Charge Point that communicates with a Central System over WebSocket. The library covers authorization, transaction management, and meter-value reporting in the OCPP 1.6 Core profile.

## Encoding, time, collections, and watchdog services

### Clock skew correction (4.4.0-update-2)

Select `CONFIG_TIMEUTIL_APPLY_SKEW=y` to apply clock skew correction in the time utility library.

### CRC driver and subsystem APIs (4.3.0-update-2)

Use the CRC driver API for checksum computation and verification through a CRC device. Start with `samples/drivers/crc` for the driver API or `samples/subsys/crc` for the subsystem API. [Driver sample](https://docs.zephyrproject.org/latest/samples/drivers/crc/README.html#crc_drivers) · [Subsystem sample](https://docs.zephyrproject.org/latest/samples/subsys/crc/README.html#crc_subsys)

### Disjoint sets (4.4.0-update-2)

Use `struct sys_set_node` for union-find data. Initialize each singleton with `sys_set_makeset()`, combine sets with `sys_set_union()`, and get a set representative with `sys_set_find()`.

### Streaming COBS (4.4.0)

COBS can encode and decode in chunks. Use the `cobs_encoder_init()`, `cobs_encoder_write()`, and `cobs_encoder_close()` sequence or the corresponding `cobs_decoder_*` functions.

### Task watchdog dummy mode (4.3.0-update-2)

Set `CONFIG_TASK_WDT_DUMMY=y` to select the dummy task watchdog implementation.

### zcbor decoding and generated headers (4.0.0)

With zcbor 0.9.0, callers can choose at runtime whether the decoder enforces canonical encoding. The generator's `--file-header` argument can take a path to a file containing the header text.

### zcbor generated identifiers (migration-4.0)

After regenerating code, check references to identifiers derived from C keywords and to `bstr` fields with a `.size` specifier. More keywords are capitalized, and the generated names for sized byte strings can change.

### zcbor simple values (migration-4.0)

Replace calls to the removed `zcbor_simple_*()` API with `zcbor_bool_*()`, `zcbor_nil_*()`, or `zcbor_undefined_*()` for the type being encoded or decoded.

## Logging, instrumentation, and tracing

### Compiler instrumentation

**4.3.0 — Compiler instrumentation.**

Enable `CONFIG_INSTRUMENTATION=y` and select `CONFIG_INSTRUMENTATION_MODE_CALLGRAPH` for call traces or `CONFIG_INSTRUMENTATION_MODE_STATISTICAL` for profiles. Limit capture with `CONFIG_INSTRUMENTATION_TRIGGER_FUNCTION` and `CONFIG_INSTRUMENTATION_STOPPER_FUNCTION`, or set the functions at runtime with `instr_set_trigger_func()` and `instr_set_stop_func()`.

```conf
CONFIG_INSTRUMENTATION=y
CONFIG_INSTRUMENTATION_MODE_CALLGRAPH=y
CONFIG_INSTRUMENTATION_MODE_CALLGRAPH_BUFFER_SIZE=4096
```

**4.3.0-update-2 — Instrumentation buffer and profile limits.**

Set `CONFIG_INSTRUMENTATION_MODE_CALLGRAPH_BUFFER_OVERWRITE=y` to overwrite older call-graph records when the buffer fills. Bound statistical profiling with `CONFIG_INSTRUMENTATION_MODE_STATISTICAL_MAX_NUM_FUNC` and `CONFIG_INSTRUMENTATION_MODE_STATISTICAL_MAX_CALL_DEPTH`.

**4.3.0-update-2 — Instrumentation exclusions.**

Use `CONFIG_INSTRUMENTATION_EXCLUDE_FUNCTION_LIST` and `CONFIG_INSTRUMENTATION_EXCLUDE_FILE_LIST` to exclude selected functions or files from compiler instrumentation.

**4.3.0-update-2-2 — Instrumentation output over UART.**

Use `instr_dump_buffer_uart()` to send the instrumentation buffer over UART or `instr_dump_deltas_uart()` to send the instrumentation deltas.

### CTF event ID compatibility (migration-4.4)

Use a CTF decoder and metadata schema that read event IDs as `uint16_t`. Traces recorded with the previous 8-bit event header are incompatible with that schema.

### Live dictionary log parser

**migration-4.3 — Live dictionary log parser.**

Migrate invocations of `scripts/logging/dictionary/log_parser_uart.py` to `scripts/logging/dictionary/live_log_parser.py`. The replacement uses different command-line arguments.

**4.3.0-guide — UART dictionary parser deprecation.**

The legacy UART dictionary parser `scripts/logging/dictionary/log_parser_uart.py` remains available in 4.3 as a deprecated script.

### Log backend output (4.3.0)

Disable timestamp or level output with `CONFIG_LOG_BACKEND_SHOW_TIMESTAMP=n` or `CONFIG_LOG_BACKEND_SHOW_LEVEL=n`. Configure SWO synchronization packets with `CONFIG_LOG_BACKEND_SWO_SYNC_PACKETS`.

### Nordic ETR configuration (migration-4.3)

Replace `CONFIG_NRF_ETR` and its related `CONFIG_NRF_ETR_*` options with their `CONFIG_DEBUG_NRF_ETR` counterparts. Enable `CONFIG_DEBUG_DRIVER=y` explicitly to build the driver.

### Rate-limited logging (4.3.0)

Use `LOG_INF_RATELIMIT()` and its other level and hexdump variants to limit logging independently at each call site. The convenience macros use `CONFIG_LOG_RATELIMIT_INTERVAL_MS`, and the `_RATELIMIT_RATE` variants take a custom interval.

```c
LOG_WRN_RATELIMIT("Sensor read failed (%d)", err);
```

Enable rate limiting with `CONFIG_LOG_RATELIMIT=y`. When it is disabled, `CONFIG_LOG_RATELIMIT_FALLBACK` controls whether these calls log every message or drop them all.

### Trace viewing and backends (2026-10-zephyrproject-rtos-zephyr-release-notes)

Zephyr tracing adds a terminal viewer, Perfetto export, shell support, and an ITM backend. [Tracing](https://docs.zephyrproject.org/latest/services/tracing/index.html#tracing)

## Messaging, state machines, and RTIO

### RTIO callback chains (migration-4.3)

Update RTIO callbacks to take an additional argument carrying the first error result in the chain. Callbacks now run even when an earlier submission failed, so check that result before processing data from the chain.

### State Machine Framework

**migration-4.2 — State Machine Framework run actions.**

Change run actions to return `enum smf_state_result` and replace `smf_set_handled()` with a return of `SMF_EVENT_HANDLED`. Return `SMF_EVENT_PROPAGATE` when a parent run action should handle the event. Flat machines ignore the result.

**4.3.0-update-2 — State Machine Framework state queries.**

Use `smf_get_current_leaf_state()` to query the active leaf and `smf_get_current_executing_state()` to identify the state whose action is running. If an event propagates to a parent, the parent's run action can execute while the leaf remains active.

### Zbus async listeners (4.4.0)

Enable `CONFIG_ZBUS_ASYNC_LISTENER` and declare listeners with `ZBUS_ASYNC_LISTENER_DEFINE` or `ZBUS_ASYNC_LISTENER_DEFINE_WITH_ENABLE` to invoke observers in workqueue context. Choose a workqueue with `zbus_async_listener_set_work_queue()` and configure the execution timeout with `CONFIG_ZBUS_ASYNC_LISTENER_EXEC_TIMEOUT`.

### Zbus lookup and publication age (4.4.0-update-2)

Use `zbus_chan_from_name()` to resolve a channel from its name string and `zbus_chan_pub_stats_msg_age()` to measure the time since a channel last published, in milliseconds.

### Zbus proxy agents (4.4.0)

Use experimental proxy agents to forward channel data across domains. Enable `CONFIG_ZBUS_PROXY_AGENT=y` and `CONFIG_ZBUS_PROXY_AGENT_IPC=y` for IPC, then use `ZBUS_PROXY_AGENT_DEFINE`, `ZBUS_PROXY_ADD_CHAN`, and `ZBUS_SHADOW_CHAN_DEFINE` or `ZBUS_SHADOW_CHAN_DEFINE_WITH_ID` as shown by `zbus-proxy-agent-ipc`.

### Zbus runtime observer allocation (4.2.0)

Zbus API 1.0.0 is stable. Select `CONFIG_ZBUS_RUNTIME_OBSERVERS_NODE_ALLOC_DYNAMIC` for heap allocation or `CONFIG_ZBUS_RUNTIME_OBSERVERS_NODE_ALLOC_STATIC` for a pool sized by `CONFIG_ZBUS_RUNTIME_OBSERVERS_NODE_POOL_SIZE`. With `CONFIG_ZBUS_RUNTIME_OBSERVERS_NODE_ALLOC_NONE`, supply your own node through `zbus_chan_add_obs_with_node()`.

## Power management, firmware control, and device lifecycle

### CPU frequency policies

**4.3.0 — CPU load and dynamic frequency scaling.**

Enable the experimental frequency-scaling subsystem with `CONFIG_CPU_FREQ=y` and see the `cpu_freq_on_demand` sample for a policy example. The `cpu_load` subsystem measures CPU usage from scheduler statistics and can feed a frequency policy.

**4.4.0 — Pressure-based CPU frequency scaling.**

Select `CONFIG_CPU_FREQ_POLICY_PRESSURE=y` to scale CPU frequency according to scheduler load. The `cpu_freq_pressure` sample demonstrates the policy.

### Device API introspection

**4.1.0 — Driver API introspection.**

Driver API structures are available through iterable sections. Use `DEVICE_API_IS` to check whether a device implements a given API, as shell commands now do when completing device arguments.

**migration-4.1 — Out-of-tree driver API declarations.**

Declare the API table for an upstream driver class with `DEVICE_API()` in out-of-tree driver implementations so the table is registered for runtime API checks.

### Device initialization errors (migration-4.3)

`device_init()` now returns negative errno values for initialization failures. Update workarounds that check for or negate the former positive values.

### Device power-management teardown (4.3.0-update-2)

Use `pm_device_driver_deinit()` for device power-management cleanup during driver deinitialization. [Device PM API](https://docs.zephyrproject.org/latest/doxygen/html/group__subsys__pm__device.html#gadf145eb83c32eac741ab08fb7b262a55)

### NXP RW61x standby timing (migration-4.3)

Review power-policy assumptions for Standby (PM3) on RW61x boards. The updated Devicetree `exit-latency-us` and increased `min-residency-us` can change when PM3 is selected.

### Removed power-management interfaces (4.1.0)

Migrate `CONFIG_PM_DEVICE_RUNTIME_EXCLUSIVE` configurations to `CONFIG_PM_DEVICE_SYSTEM_MANAGED`. Remove calls to `z_pm_save_idle_exit()`, which has been removed.

### Runtime device power management by default (4.3.0)

Set `CONFIG_PM_DEVICE_RUNTIME_DEFAULT_ENABLE=y` to enable runtime power management by default for devices that support it.

### Runtime device power-management workqueue (4.2.0)

Choose `CONFIG_PM_DEVICE_RUNTIME_USE_SYSTEM_WQ` or `CONFIG_PM_DEVICE_RUNTIME_USE_DEDICATED_WQ` for asynchronous runtime PM work. Drivers that need the dedicated queue can select `CONFIG_PM_DEVICE_DRIVER_NEEDS_DEDICATED_WQ`. Control async support with `CONFIG_PM_DEVICE_RUNTIME_ASYNC` and size the dedicated stack with `CONFIG_PM_DEVICE_RUNTIME_DEDICATED_WQ_STACK_SIZE`.

### SCMI command status and polling (4.3.0)

Supply the new polling argument to `scmi_send_message()` and use `scmi_status_to_errno()` directly for the returned command status. Use `CONFIG_ARM_SCMI_CHAN_SEM_TIMEOUT_USEC` to set the channel semaphore timeout in microseconds.

### SCMI firmware interface (4.0.0)

The System Control and Management Interface supports a subset of clock-management and pin-control commands over shared memory and mailbox transport.

### SCMI power domains

**4.1.0-update-2 — SCMI power domains.**

Use the `arm,scmi-power` Devicetree compatible for the SCMI power domain protocol.

**4.4.0-update-2 — SCMI-backed power domains.**

Use the `arm,scmi-power-domain` Devicetree binding for a power domain managed through SCMI.

## Shell interfaces

### Kernel shell command changes (4.0.0)

Use `kernel thread list` and `kernel thread stacks` in place of `kernel threads` and `kernel stacks`, see `kernel thread -h` for CPU affinity commands, and expect a cold reboot from bare `kernel reboot`.

### MQTT shell topics and controls

**4.3.0 — MQTT shell backend controls.**

Configure receive and transmit topic IDs with `CONFIG_SHELL_MQTT_TOPIC_RX_ID` and `CONFIG_SHELL_MQTT_TOPIC_TX_ID`. Connection and listen timeouts and the work delay are set through `CONFIG_SHELL_MQTT_CONNECT_TIMEOUT_MS`, `CONFIG_SHELL_MQTT_LISTEN_TIMEOUT_MS`, and `CONFIG_SHELL_MQTT_WORK_DELAY_MS`.

**migration-4.3 — MQTT shell topic paths.**

Update MQTT shell clients to use `<device_id>/sh/rx` and `<device_id>/sh/tx` in place of `<device_id>_rx` and `<device_id>_tx`. To preserve existing clients, configure the RX and TX topic suffixes to `_rx` and `_tx`.

### Shell bypass callback context (migration-4.4)

Pass a user data pointer to `shell_set_bypass()` and update the `shell_bypass_cb_t` handler signature to accept it.

### Shell device-memory loading (4.4.0-update-2)

Use `devmem load` to load data into device memory from the shell. The `devmem_load` sample demonstrates the command.

### Shell line input (4.4.0-update-2)

Use `shell_readline()` to read interactive line input from a shell session, for example when a command needs an additional response from the user.
