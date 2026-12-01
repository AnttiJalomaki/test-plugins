# Drivers and Peripherals

Guidance is grouped by task. Parenthetical batch identifiers scope each change;
retain that scope when applying a migration or interpreting a default.

## Driver lifecycle and power management

### AXP192 and AXP2101 MFD configuration

(migration-4.3)

Replace `CONFIG_MFD_AXP192_AXP2101` with `CONFIG_MFD_AXP192` for AXP192 or `CONFIG_MFD_AXP2101` for AXP2101.

### Comparator, stepper, and haptics drivers

(4.0.0)

Enable `CONFIG_COMPARATOR=y`, `CONFIG_STEPPER=y`, or `CONFIG_HAPTICS=y` for the portable driver APIs. Comparators take their initial configuration from Devicetree and expose driver-specific runtime controls, while `CONFIG_COMPARATOR_SHELL=y` and `CONFIG_STEPPER_SHELL=y` enable the corresponding shell commands.

### Cortex-M system context save and restore

(4.3.0-update-2)

Cortex-M suspend and resume code can save and restore System Control Block context with `z_arm_save_scb_context()` and `z_arm_restore_scb_context()`. Use `z_arm_save_mpu_context()` and `z_arm_restore_mpu_context()` for MPU context.

### Device initialization errors

(migration-4.3)

`device_init()` now returns negative errno values for initialization failures. Update workarounds that check for or negate the former positive values.

### Device power-management teardown

(4.3.0-update-2)

Use `pm_device_driver_deinit()` for device power-management cleanup during driver deinitialization. [Device PM API](https://docs.zephyrproject.org/latest/doxygen/html/group__subsys__pm__device.html#gadf145eb83c32eac741ab08fb7b262a55)

### Driver API introspection

(4.1.0)

Driver API structures are available through iterable sections. Use `DEVICE_API_IS` to check whether a device implements a given API, as shell commands now do when completing device arguments.

### ESP32 GPIO wakeup

(4.4.2)

ESP32 GPIO wakeup from deep sleep works with `CONFIG_PM` disabled.

### Ethos-U and LPSPI Kconfig

(migration-4.2)

Migrate `CONFIG_ARM_ETHOS_U` and its prefixed options to `CONFIG_ETHOS_U` and `CONFIG_ETHOS_U_*`. Replace `CONFIG_SPI_MCUX_LPSPI` and its child options with the `CONFIG_SPI_NXP_LPSPI` family, including `CONFIG_SPI_NXP_LPSPI_DMA` and `CONFIG_SPI_NXP_LPSPI_CPU`.

### FlexRAM public header and identifiers

(migration-4.2)

Include `<zephyr/drivers/misc/flexram/nxp_flexram.h>` and remove CMake include paths added for the old private header. Migrate C identifiers from `memc_flexram_*` to `flexram_*` and Kconfig symbols from `CONFIG_MEMC_FLEXRAM_*` to `CONFIG_FLEXRAM_*`.

### I2C and SPI device deinitialization

(4.2.0)

Register a device deinit callback with `I2C_DEVICE_DT_DEINIT_DEFINE` or `SPI_DEVICE_DT_DEINIT_DEFINE`. Use `I2C_DEVICE_DT_INST_DEINIT_DEFINE` or `SPI_DEVICE_DT_INST_DEINIT_DEFINE` when defining the device by Devicetree instance.

### Infineon driver configuration

(migration-4.4)

Migrate `CONFIG_*_INFINEON_CAT1` to `CONFIG_*_INFINEON` and replace `infineon,cat1-adc` with `infineon,adc`. For AIROC chips on HCI UART, replace `CONFIG_BT_CYW43XX` and `infineon,cyw43xxx-bt-hci` with `CONFIG_BT_HCI_UART_INFINEON` and `infineon,bt-hci-uart`.

### nPM13xx public headers and Kconfig

(migration-4.2)

Replace `NPM1300` with `NPM13XX` in GPIO, LED, MFD, regulator, watchdog, and charger Kconfig symbols, including initialization priorities, and update the C identifiers from the migrated headers. The new headers under `zephyr/` are `dt-bindings/gpio/nordic-npm13xx-gpio.h`, `dt-bindings/regulator/npm13xx.h`, `drivers/mfd/npm13xx.h`, and `drivers/sensor/npm13xx_charger.h`.

### NXP RW61x standby timing

(migration-4.3)

Review power-policy assumptions for Standby (PM3) on RW61x boards. The updated Devicetree `exit-latency-us` and increased `min-residency-us` can change when PM3 is selected.

### Out-of-tree driver API declarations

(migration-4.1)

Declare the API table for an upstream driver class with `DEVICE_API()` in out-of-tree driver implementations so the table is registered for runtime API checks.

### Removed power-management interfaces

(4.1.0)

Migrate `CONFIG_PM_DEVICE_RUNTIME_EXCLUSIVE` configurations to `CONFIG_PM_DEVICE_SYSTEM_MANAGED`. Remove calls to `z_pm_save_idle_exit()`, which has been removed.

### Runtime device power management by default

(4.3.0)

Set `CONFIG_PM_DEVICE_RUNTIME_DEFAULT_ENABLE=y` to enable runtime power management by default for devices that support it.

### Runtime device power-management workqueue

(4.2.0)

Choose `CONFIG_PM_DEVICE_RUNTIME_USE_SYSTEM_WQ` or `CONFIG_PM_DEVICE_RUNTIME_USE_DEDICATED_WQ` for asynchronous runtime PM work. Drivers that need the dedicated queue can select `CONFIG_PM_DEVICE_DRIVER_NEEDS_DEDICATED_WQ`. Control async support with `CONFIG_PM_DEVICE_RUNTIME_ASYNC` and size the dedicated stack with `CONFIG_PM_DEVICE_RUNTIME_DEDICATED_WQ_STACK_SIZE`.

### SCMI command status and polling

(4.3.0)

Supply the new polling argument to `scmi_send_message()` and use `scmi_status_to_errno()` directly for the returned command status. Use `CONFIG_ARM_SCMI_CHAN_SEM_TIMEOUT_USEC` to set the channel semaphore timeout in microseconds.

### SCMI firmware interface

(4.0.0)

The System Control and Management Interface supports a subset of clock-management and pin-control commands over shared memory and mailbox transport.

### SCMI power domains

(4.1.0-update-2)

Use the `arm,scmi-power` Devicetree compatible for the SCMI power domain protocol.

### SCMI-backed power domains

(4.4.0-update-2)

Use the `arm,scmi-power-domain` Devicetree binding for a power domain managed through SCMI.

### STM32U5 power scaling

(4.4.0)

Set `voltage-scale` on a `st,stm32u5-pwr` node to select the voltage scale manually, for example when running USB at a lower system clock frequency.

### Suspend-to-RAM configuration

(4.3.0)

Enable a `"suspend-to-ram"` power state in Devicetree. `CONFIG_PM_S2RAM` is now promptless, and SoCs select the renamed, promptless `HAS_PM_S2RAM_CUSTOM_MARKING` when their implementation needs custom marking.

### Wake-up controllers

(4.4.0)

Use the Wake-up Controller API to manage low-power wake sources, for example on `nxp,llwu`. The `lp-gpio-wakeup` and `lp-timer-wakeup` samples show GPIO and timer wakeups.

## ADC, DAC, comparators, and amplifiers

### ADC bindings and reference selection

(migration-4.4)

Use `renesas,ra-adc12` in place of `renesas,ra-adc` and use `renesas,ra-adc16` on EK-RA2A1. Rename `CONFIG_ADC_MCUX_SAR_ADC` to `CONFIG_ADC_NXP_SAR_ADC`, set `zephyr,input-positive` to the hardware channel on NXP SAR ADC channel nodes, and select `ADC_REF_VDD_1` in place of `ADC_REF_INTERNAL` on supported SoCs.

### ADC sequence priority

(4.4.0)

Enable `CONFIG_ADC_SEQUENCE_PRIORITY` to use the `priority` member of `struct adc_sequence`.

### Current-sense amplifier units

(migration-4.0)

Convert `sense-resistor-micro-ohms` to `sense-resistor-milli-ohms`, for example replacing a value of `<100000>` with `<100>` for a 100 mΩ shunt. Keep `sense-gain-mult` and `sense-gain-div` at or below `UINT16_MAX`.

### Devicetree DAC channels

(4.4.0)

Resolve a `dac_dt_spec` using `DAC_DT_SPEC_GET` or its by-name, by-index, or instance variants. Check readiness with `dac_is_ready_dt()`, configure the channel with `dac_channel_setup_dt()`, and write with `dac_write_value_dt()` after converting voltage with `dac_millivolts_to_raw_dt()` or `dac_microvolts_to_raw_dt()`.

### i.MX RT11xx ADC labels

(migration-4.3)

Change references to the original `lpadc0` to `lpadc1` and references to the original `lpadc1` to `lpadc2` in i.MX RT11xx overlays.

### Internal DAC routing

(4.0.0-update-2)

The DAC channel configuration can select an internal signal path. STM32 DAC drivers implement this option.

### LPCMP sensor migration

(4.4.0-update-2)

The `mcux_lpcmp` sensor driver and its sample are deprecated and scheduled for removal in 4.6. Migrate LPCMP projects to the Comparator API with the `nxp,lpcmp` Devicetree binding.

### Nordic comparator input selection and deprecated strings

(migration-4.3)

Change `psel` and `extrefsel` in `nordic,nrf-comp` and `nordic,nrf-lpcomp` nodes from strings to integer cells. Use `NRF_COMP_AIN0` through `NRF_COMP_AIN7` for external inputs, `NRF_COMP_AIN_VDD_DIV2` for VDD/2, and `NRF_COMP_AIN_VDDH_DIV5` for VDDH/5.

(4.3.0-guide)

String values for `psel` and `extrefsel` in `nordic,nrf-comp` and `nordic,nrf-lpcomp` nodes are deprecated in 4.3.

### NXP Kinetis comparator properties

(migration-4.0)

Drop the `nxp,` prefix from property names inside `nxp,kinetis-acmp` nodes. The prefixed properties are deprecated.

### Operational amplifiers and the Fast OPAMP binding

(4.3.0; 4.3.0-update-2)

Enable `CONFIG_OPAMP=y` and configure the initial state in Devicetree using a supported compatible such as `nxp,opamp` or `nxp,opamp-fast`. Runtime configuration uses hardware-specific APIs. Use `compatible = "nxp,opamp-fast";` for the OPAMP_FAST peripheral. [Devicetree binding](https://docs.zephyrproject.org/latest/build/dts/api/bindings/opamp/nxp%2Copamp-fast.html#std-dtcompatible-nxp-opamp-fast)

### Optional Devicetree ADC inputs

(4.4.0-update-2-2)

Use `ADC_DT_SPEC_GET_OR`, `ADC_DT_SPEC_GET_BY_IDX_OR`, or `ADC_DT_SPEC_GET_BY_NAME_OR` to supply a compile-time fallback when an `io-channels` entry is absent. The matching `ADC_DT_SPEC_INST_GET*_OR` forms take a driver instance number. With a zero-initialized fallback, check `adc.dev` before using the channel. [ADC API](https://docs.zephyrproject.org/4.4.0/doxygen/html/group__adc__interface.html#ga9525d07f52b7e25fa65bdff8865260c9)

```c
#include <zephyr/drivers/adc.h>

static const struct adc_dt_spec adc =
    ADC_DT_SPEC_GET_OR(DT_PATH(zephyr_user), { 0 });
```

### Silicon Labs IADC binding

(migration-4.3)

Replace `compatible = "silabs,gecko-iadc";` with `compatible = "silabs,iadc";`.

### STM32 ADC resolutions

(migration-4.4)

Rename the `st,stm32-adc` property `resolutions` to `st,adc-resolutions`. STM32H7 revision Y can use the standard 12- and 14-bit settings without the previous resolution overrides.

## UART, I2C, I3C, and SPI

### Asynchronous LPUART on MCXC242

(4.4.2)

MCXC242 now supports the asynchronous UART API on LPUART via DMA.

### GPIO-backed software UART

(4.3.0-update-2-2)

Use `compatible = "zephyr,uart-bitbang";` to expose a software UART through the serial device API. [Devicetree binding](https://docs.zephyrproject.org/4.3.0/build/dts/api/bindings/serial/zephyr%2Cuart-bitbang.html#std-dtcompatible-zephyr-uart-bitbang)

### I2C EEPROM target data

(migration-4.4)

Replace deprecated `eeprom_target_program()` calls with `eeprom_target_write_data()`, specifying the offset and length. Use `eeprom_target_read_data()` for reads over an explicit range.

### I2C RTIO loopback

(4.1.0-update-2)

Use `samples/drivers/i2c/rtio_loopback` to exercise asynchronous I2C transfers between a controller and a custom I2C target using RTIO.

### I3C controller bindings

(4.1.0-update-2)

Use `snps,designware-i3c` for a DesignWare I3C controller and `st,stm32-i3c` for an STM32 I3C controller in Devicetree.

### I3C dynamic addressing

(4.0.0)

Pass the assigned dynamic address explicitly to `i3c_ccc_do_setdasa()` and remove calls to `i3c_determine_default_addr()`. The `attach_i3c_device` driver callback gets the attached address from `i3c_device_desc`, and targets can declare `supports-setaasa;` to opt into SETAASA during initialization.

### I3C roles and group addresses

(4.2.0)

Select `CONFIG_I3C_CONTROLLER_ROLE_ONLY`, `CONFIG_I3C_TARGET_ROLE_ONLY`, or `CONFIG_I3C_DUAL_ROLE` for `CONFIG_I3C_MODE`. Group addressing support and `CONFIG_I3C_USE_GROUP_ADDR` have been removed.

### I3C secondary controllers and data rates

(4.0.0-update-2)

Bus initialization sends DEFTGTS when a device can act as a secondary controller, and `i3c_device_basic_info_get()` retrieves GETMXDS when the BCR advertises it. The I3C shell can change the bus speed, send HDR-DDR, raise or control in-band interrupts, and scan for I2C addresses.

### I3C target buffers, RTIO, and controller handoff

(4.1.0)

Enable target buffer mode or RTIO with `CONFIG_I3C_TARGET_BUFFER_MODE` or `CONFIG_I3C_RTIO`. The API now exposes `i3c_ibi_hj_response()` for Hot-Join responses, `i3c_ccc_do_getacccr()` for the GETACCCR command, and `i3c_device_controller_handoff()` for controller handoff.

### LiteX UART Kconfig

(migration-4.0)

Replace `CONFIG_UART_LITEUART` with `CONFIG_UART_LITEX`.

### Native PTY UART binding and runtime configuration

(4.2.0-update-2; 4.2.0-guide)

In simulator overlays, replace the deprecated `zephyr,native-posix-uart` compatible with `zephyr,native-pty-uart` to connect a simulated UART to a host pseudo-terminal.

(migration-4.2)

Migrate `CONFIG_UART_NATIVE_POSIX` and its related options to `CONFIG_UART_NATIVE_PTY`, `CONFIG_NATIVE_UART_0` to `CONFIG_UART_NATIVE_PTY_0`, and `CONFIG_NATIVE_UART_AUTOATTACH_DEFAULT_CMD` to `CONFIG_UART_NATIVE_PTY_AUTOATTACH_DEFAULT_CMD`. Select process stdin/stdout at runtime with `--<uart_name>_stdinout` and instantiate a Devicetree node per UART in place of `CONFIG_UART_NATIVE_POSIX_PORT_1_ENABLE`. Drop `CONFIG_UART_NATIVE_WAIT_PTS_READY_ENABLE`, since waiting for the PTY is automatic.

### Nordic asynchronous UART receive

(4.2.0)

The TIMER-backed receive mode remains supported. Use the per-instance `CONFIG_UART_0_NRF_HW_ASYNC` option for UART 0 when reliable reception is needed without hardware flow control.

### Nordic UART GPIO management

(4.0.0)

Remove `CONFIG_UART_n_GPIO_MANAGEMENT` for each UART instance from Kconfig fragments and configure the pins through pinctrl.

### PL011 receive errors

(migration-4.4)

Check PL011 receive errors through the UART error-checking API because polling reads no longer check the receive status register.

### SERCOM G1 single-byte UART reception

(4.4.2)

Single-byte receive buffers work with the asynchronous UART API on SERCOM G1 (PIC32CM-JH) in 4.4.2 (CVE-2026-10644).

### Series 2 USART and SPI compatibles

(migration-4.1)

Use `silabs,usart-uart` for Series 2 USART nodes and `silabs,gecko-usart` for Series 0 and 1. Replace `silabs,gecko-spi-usart` and `silabs,gecko-spi-eusart` with `silabs,usart-spi` and `silabs,eusart-spi`.

### SPI chip-select timing and initializer arguments

(4.3.0)

Move chip-select timing into the SPI device node using `spi-cs-setup-delay-ns` and `spi-cs-hold-delay-ns`. Drop the deprecated third argument to `SPI_CONFIG_DT`, `SPI_CONFIG_DT_INST`, `SPI_DT_SPEC_GET`, and `SPI_DT_SPEC_INST_GET`, and the deprecated second argument to `SPI_CS_CONTROL_INIT`.

(migration-4.3)

Drop the delay argument from `SPI_CS_CONTROL_INIT_INST` calls.

### STM32 SPI NSS and pin slew rate

(migration-4.4)

STM32 SPI replaces `CONFIG_SPI_STM32_USE_HW_SS` with per-instance Devicetree selection, using software NSS with `cs-gpios` or `st,soft-nss` and hardware NSS when both are absent. SPI pinctrl now defaults to `very-high-speed` slew rate, which boards can override.

### UART interrupt-driven transmit readiness

(migration-4.0)

Check `uart_irq_tx_ready(dev) > 0` where code previously checked for exactly 1. A positive result is now a lower bound on the number of bytes `uart_fifo_fill()` can accept without truncation.

## CAN, LIN, and DALI buses

### CAN identifiers, bitrates, and prescalers

(4.1.0)

Replace `CAN_MAX_STD_ID` and `CAN_MAX_EXT_ID` with `CAN_STD_ID_MASK` and `CAN_EXT_ID_MASK`. Rename `can_get_min_bitrate()` and `can_get_max_bitrate()` to `can_get_bitrate_min()` and `can_get_bitrate_max()`, and remove uses of `can_calc_prescaler()`.

### CAN receive filter capacity

(migration-4.4)

Replace `CONFIG_CAN_MAX_FILTER`, `CONFIG_CAN_MAX_STD_ID_FILTER`, and `CONFIG_CAN_MAX_EXT_ID_FILTER` with driver-specific options. Use `CONFIG_CAN_<driver>_MAX_FILTERS` with `LOOPBACK`, `MAX32`, `MCP2515`, `MCP251XFD`, `MCUX_FLEXCAN`, `NATIVE_LINUX`, `RCAR`, `SJA1000`, or `XMC4XXX`, and use `CONFIG_CAN_STM32_BXCAN_MAX_{STD,EXT}_ID_FILTERS` or `CONFIG_CAN_STM32_FDCAN_MAX_{STD,EXT}_ID_FILTERS` for STM32.

### DALI drivers

(2026-10-zephyrproject-rtos-zephyr-release-notes)

Zephyr provides a driver API for the Digital Addressable Lighting Interface bus. [DALI API](https://docs.zephyrproject.org/latest/hardware/peripherals/dali.html#dali-api)

### FlexCAN mailboxes and clocks

(migration-4.4)

Set `number-of-mb` per `nxp,flexcan` or `nxp,flexcan-fd` instance in place of `CONFIG_CAN_MAX_MB`. On `nxp,flexcan`, `clk-source` now selects the named `clksrc0` or `clksrc1` input for the protocol engine.

### LIN drivers

(2026-10-zephyrproject-rtos-zephyr-release-notes)

Zephyr provides a driver API for the Local Interconnect Network automotive serial bus. [LIN API](https://docs.zephyrproject.org/latest/hardware/peripherals/lin.html#lin)

### LPC MCAN and TCAN4x5x configuration

(migration-4.4)

Rename `CONFIG_CAN_MCUX_MCAN` to `CONFIG_CAN_NXP_LPC_MCAN`. Set `ti,nwkrq-voltage-vio;` on `ti,tcan4x5x` nodes to preserve the previous VIO supply selection for the `nWKRQ` pin.

### STM32 bxCAN filter IDs

(4.4.2)

With split filter banks on STM32 bxCAN, the maximum filter ID is relative to the controller's own filter range.

## GPIO, PWM, LEDs, and signal routing

### Arduino Modulino LED strip

(migration-4.3)

Replace the `arduino,modulino-smartleds` compatible with `arduino,modulino-pixels`.

### Buzzer drivers

(2026-10-zephyrproject-rtos-zephyr-release-notes)

The buzzer API supports passive and active buzzers driven by PWM or GPIO. [Buzzer API](https://docs.zephyrproject.org/latest/hardware/peripherals/buzzer.html#buzzer-api)

### Devicetree LED specifications

(4.1.0-update-2)

Use `struct led_dt_spec` to pass a Devicetree LED reference as a single value containing its controller device and LED index.

### Fake PWM for tests

(4.1.0-update-2)

Use the `zephyr,fake-pwm` Devicetree compatible to supply a fake PWM controller to a test application.

### Grouped multicolor LEDs

(4.3.0-update-2-2)

Use `compatible = "leds-group-multicolor";` to represent separate color channels as a single multicolor LED in Devicetree. [Devicetree binding](https://docs.zephyrproject.org/4.3.0/build/dts/api/bindings/led/leds-group-multicolor.html#std-dtcompatible-leds-group-multicolor)

### Hardware multiplexer drivers

(2026-10-zephyrproject-rtos-zephyr-release-notes)

Use the MUX driver API to select paths through hardware signal multiplexers. [MUX API](https://docs.zephyrproject.org/latest/hardware/peripherals/mux.html#mux-api)

### LiteX GPIO direction

(migration-4.4)

Remove `port-is-output` from `litex,gpio` nodes and supply LiteX's `reg-names` so the driver can detect the supported directions.

### MCP23xxx GPIO expanders

(migration-4.0)

Replace `microchip,mcp230xx` and `microchip,mcp23sxx` with the specific chip compatible, such as `microchip,mcp23017`, and remove `ngpios` because the variant determines the pin count. The `mcp23x09` and `mcp23x18` drivers now expose open-drain outputs, so account for that when setting pins with `gpio_pin_set()`.

### Nonblocking PWM capture

(2026-10-zephyrproject-rtos-zephyr-release-notes)

In 4.3.2, `pwm_capture_cycles()` with `K_NO_WAIT` no longer leaves the capture armed.

### PCA9685 PWM polarity

(migration-4.3)

Remove the `invert` property from `nxp,pca9685` nodes. The binding now has three PWM cells, `channel`, `period`, and `flags`, so set `#pwm-cells = <3>;` in custom nodes and add `PWM_POLARITY_INVERTED` or `PWM_POLARITY_NORMAL` as the third cell in consumer specifiers.

### Pulse IO drivers

(2026-10-zephyrproject-rtos-zephyr-release-notes)

Use Pulse IO hardware to generate or capture timed digital edges for peripherals such as infrared transceivers and addressable LED strips. [Pulse IO API](https://docs.zephyrproject.org/latest/hardware/peripherals/pulse_io.html#pulse-io-api)

### PWM events

(4.4.0)

Enable `CONFIG_PWM_EVENT` and initialize a `pwm_event_callback` with `pwm_init_event_callback()`. Register and remove it with `pwm_add_event_callback()` and `pwm_remove_event_callback()`. Drivers handle registration through `pwm_driver_api.manage_event_callback`.

### Raspberry Pi Pico PWM divider

(migration-4.0)

Set a channel's `divider-int-0` or corresponding channel property to a nonzero value on `raspberry,pico-pwm` to retain a fixed division ratio. A value of zero selects adaptive division based on the requested cycles.

### Renesas GPIO interrupt mapping

(migration-4.4)

The `renesas,rz-gpio` `irqs` property now takes an interrupt phandle followed by the pin number. Enable the referenced interrupt node.

```dts
&tint7 {
    status = "okay";
};

&gpio16 {
    irqs = <&tint7 3>;
};
```

### RP2 GPIO port nodes

(migration-4.2)

Use `raspberrypi,rpi-gpio-port` for GPIO controller port nodes in custom Devicetrees. The `raspberrypi,rpi-gpio` node now maps ports so the driver can support devices such as the RP2350B.

### WS2812 strips over UART

(4.3.0-update-2-2)

Use `compatible = "worldsemi,ws2812-uart";` to drive a WS2812 LED strip with a UART. [Devicetree binding](https://docs.zephyrproject.org/4.3.0/build/dts/api/bindings/led_strip/worldsemi%2Cws2812-uart.html#std-dtcompatible-worldsemi-ws2812-uart)

## Stepper controllers and drivers

### GPIO stepper binding

(migration-4.1)

Replace `zephyr,gpio-steppers` with `zephyr,gpio-stepper`.

### H-bridge stepper binding

(migration-4.3)

Replace `zephyr,gpio-stepper` with `zephyr,h-bridge-stepper` in Devicetree.

### H-bridge stepper migration

(migration-4.4)

Rename `zephyr,h-bridge-stepper` to `zephyr,h-bridge-stepper-ctrl`, delete `en-gpios`, and use `lut-step-gap` in place of `micro-step-res`. Remove `stepper_enable()`, `stepper_disable()`, `stepper_set_micro_step_res()`, and `stepper_get_micro_step_res()` calls on H-bridge controllers.

### Step and direction motion migration

(migration-4.4)

Move `step-gpios`, `dir-gpios`, `invert-direction`, and `counter` from step/direction driver nodes to a `zephyr,gpio-step-dir-stepper-ctrl` node and link it to the existing driver with a property such as `stepper-driver = <&motor_driver>;`. On `adi,tmc2209`, replace `msx-gpios` with `m0-gpios` and `m1-gpios`.

### Step and direction stepper support

(4.1.0)

Use `CONFIG_STEP_DIR_STEPPER` to enable the step and direction stepper driver.

### Stepper controller and driver bindings

(4.4.0-update-2)

Use `stepper_ctrl_configure_ramp()` to configure motion ramps through the stepper controller API. Devicetree distinguishes controller and driver bindings, for example `adi,tmc50xx-stepper-ctrl` and `adi,tmc50xx-stepper-driver` for hardware or `zephyr,fake-stepper-ctrl` and `zephyr,fake-stepper-driver` for tests.

### Stepper enable and disable calls

(migration-4.2)

Replace `stepper_enable(dev, true)` with `stepper_enable(dev)` and `stepper_enable(dev, false)` with `stepper_disable(dev)`.

### Stepper event configuration

(migration-4.4)

Replace `CONFIG_STEPPER_STEP_DIR_GENERATE_ISR_SAFE_EVENTS` with `CONFIG_STEPPER_CTRL_ISR_SAFE_EVENTS`, which now defaults to enabled. Use `CONFIG_STEPPER_CTRL_EVENT_QUEUE_LEN` in place of `CONFIG_STEPPER_STEP_DIR_EVENT_QUEUE_LEN`.

### Stepper motion calls and events

(migration-4.4)

Call `stepper_ctrl_*` on the controller for `move_by`, `move_to`, `is_moving`, `run`, `stop`, `set_reference_position`, `get_actual_position`, and `set_microstep_interval`. Use `enum stepper_ctrl_event` and change the `STEPPER_EVENT_` prefix to `STEPPER_CTRL_EVENT_` for controller events.

### Stepper movement and timing

(migration-4.1)

Use `stepper_set_reference_position()`, `stepper_move_by()`, and `stepper_move_to()` in place of `stepper_set_actual_position()`, `stepper_move()`, and `stepper_set_target_position()`. Replace `stepper_set_max_velocity()` with `stepper_set_microstep_interval()`, passing the interval in nanoseconds, and set it before calling `stepper_run()` in place of `stepper_enable_constant_velocity_mode()`.

### TMC50xx and TMC51xx Devicetree layout

(migration-4.4)

Update existing `adi,tmc50xx` and `adi,tmc51xx` nodes to use their multifunction-device layout.

### TMC50xx driver, ramp settings, and property names

(migration-4.1)

The `tmc5041` driver is now `tmc50xx`. Use `CONFIG_STEPPER_ADI_TMC50XX_RAMP_GEN` in place of `CONFIG_STEPPER_ADI_TMC_RAMP_GEN` and configure velocity for `adi,tmc50xx` through `tmc50xx_stepper_set_max_velocity()` or `tmc50xx_stepper_set_ramp()`. Update affected properties to `en-spreadcycle`, `i-scale-analog`, `index-otpw`, `index-step`, `internal-rsense`, `lock-gconf`, `mstep-reg-select`, `pdn-disable`, `poscmp-enable`, and `test-mode`.

(4.1.0-guide)

Rename `index_optw` to `index-otpw` in TMC50xx Devicetree overlays. The letter order changes along with the separator.

## Sensors, biometrics, and haptics

### Asynchronous sensor FIFO processing

(4.1.0-update-2)

Use `SENSOR_TRIG_FIFO_WATERMARK` to trigger streaming of accelerometer, gyroscope, and temperature FIFO frames as shown in `samples/sensor/stream_fifo`. The `samples/subsys/rtio/sensor_batch_processing` sample demonstrates asynchronous batch processing with RTIO.

### Biometrics drivers

(4.4.0)

The Biometrics API supports sensors such as fingerprint readers. See `fingerprint-sensor` for usage or use the `zephyr,biometrics-emul` compatible in tests.

### GPIO tachometer

(4.3.0-update-2-2)

Use `compatible = "zephyr,tach-gpio";` for a tachometer with a GPIO pulse input. [Devicetree binding](https://docs.zephyrproject.org/4.3.0/build/dts/api/bindings/tach/zephyr%2Ctach-gpio.html#std-dtcompatible-zephyr-tach-gpio)

### Haptics fault callbacks

(4.4.0)

Use `haptics_register_error_callback()` with a `haptics_error_callback_t` handler to receive driver faults classified by `haptics_error_type`.

### Haptics shell

(4.3.0-update-2)

Set `CONFIG_HAPTICS_SHELL=y` to expose haptics controls in shell-enabled builds.

### ICM42688 sensor compatible

(migration-4.3)

List both compatibles on ICM42688 nodes using `compatible = "invensense,icm42688", "invensense,icm4268x";`.

### MS5837 variant selection and node enablement

(4.2.0)

Replace `meas,ms5837` with `meas,ms5837-30ba` or `meas,ms5837-02ba` to match the fitted sensor.

(4.2.0-guide)

When selecting an MS5837 sensor variant in an overlay, explicitly enable its node with `status = "okay";`.

### PSI5 sensor interface

(4.2.0-update-2)

Use the `nxp,s32-psi5` compatible for S32 PSI5 hardware. See `samples/drivers/psi5` for an example of using the driver.

### Renamed sensor compatibles

(migration-4.1)

Replace `we,wsen-pads` with `we,wsen-pads-2511020213301`, `we,wsen-pdus` with `we,wsen-pdus-25131308XXXXX`, `we,wsen-tids` with `we,wsen-tids-2521020222501`, and `invensense,icp10125` with `invensense,icp101xx`.

### Renamed sensor streaming samples

(4.4.0-update-2-2)

Update build paths from `samples/sensor/stream_fifo` to `samples/sensor/6dof_fifo_stream` and from `samples/sensor/accel_polling` to `samples/sensor/accel_stream`. [FIFO sample](https://docs.zephyrproject.org/4.4.0/samples/sensor/6dof_fifo_stream/README.html#6dof_fifo_stream) · [Accelerometer sample](https://docs.zephyrproject.org/4.4.0/samples/sensor/accel_stream/README.html#accel_stream)

### Sensor gain, resolution, and streaming

(4.0.0-update-2)

The sensor API adds `SENSOR_ATTR_GAIN` and `SENSOR_ATTR_RESOLUTION`. ADXL345, ADXL362, and ADXL372 support RTIO sensor streaming.

### SENT sensor interface

(4.2.0-update-2)

Use the `nxp,s32-sent` compatible for S32 Single Edge Nibble Transmission hardware. See `samples/drivers/sent` for an example of using the driver.

### TMP11x and LTRF216A sensor bindings

(migration-4.2)

Replace `ti,tmp116` with `ti,tmp11x` and `ti,tmp116-eeprom` with `ti,tmp11x-eeprom`. Replace `ltr,f216a` with `liteon,ltrf216a` and update Kconfig references from `DT_HAS_LTR_F216A_ENABLED` to `DT_HAS_LITEON_LTRF216A_ENABLED`.

(4.2.0-guide)

Use `ti,tmp11x` for TMP117 and TMP119 sensor nodes and `ti,tmp11x-eeprom` for their EEPROM nodes.

### u-blox GNSS driver

(migration-4.0)

Switch the M10 driver's compatible and Kconfig selection to `u-blox,m8` and `CONFIG_GNSS_U_BLOX_M8` for M8 hardware. Remove calls to `gnss_set_periodic_config()` and `gnss_get_periodic_config()`, which have been removed from the GNSS API.

### WSEN-ITDS accelerometer binding

(migration-4.2)

Replace `we,wsen-itds` with `we,wsen-itds-2533020201601`. The updated node can set the data rate and modes as strings and wire the event and data-ready IRQs separately.

```dts
&i2c0 {
    itds: itds@19 {
        compatible = "we,wsen-itds-2533020201601";
        reg = <0x19>;
        odr = "400";
        op-mode = "high-perf";
        power-mode = "normal";
        events-interrupt-gpios = <&gpio1 1 GPIO_ACTIVE_HIGH>;
        drdy-interrupt-gpios = <&gpio1 2 GPIO_ACTIVE_HIGH>;
    };
};
```

## Timers, RTC, and watchdogs

### 64-bit counter ticks

(migration-4.4)

Counter drivers implementing `get_value_64` must select `CONFIG_COUNTER_SUPPORTS_64BITS_TICKS`. Applications using the API must enable `CONFIG_COUNTER_64BITS_TICKS`.

### Clock Monitor drivers

(2026-10-zephyrproject-rtos-zephyr-release-notes)

Use the Clock Monitor API to observe clock frequency at runtime. [Clock Monitor API](https://docs.zephyrproject.org/latest/hardware/peripherals/clock_monitor.html#clock-monitor-api)

### Cortex-M low-power timer companion migration

(4.4.0)

Migrate platform hooks from `z_cms_lptim_hook_on_lpm_entry` and `z_cms_lptim_hook_on_lpm_exit` to `z_sys_clock_lpm_enter` and `z_sys_clock_lpm_exit` in `<zephyr/drivers/timer/system_timer_lpm.h>`. Replace the `CONFIG_CORTEX_M_SYSTICK_LPM_TIMER_{NONE,COUNTER,HOOKS}` choices with `CONFIG_SYSTEM_TIMER_LPM_COMPANION_{NONE,COUNTER,HOOKS}`, use `CONFIG_SYSTEM_TIMER_RESET_BY_LPM` in place of `CONFIG_CORTEX_M_SYSTICK_RESET_BY_LPM`, and rename the chosen property from `zephyr,cortex-m-idle-timer` to `zephyr,system-timer-companion`.

(4.4.0-guide)

The compatibility shim in `drivers/timer/cortex_m_systick.h` is deprecated in 4.4 and scheduled for removal in 4.6.

### Counter-backed RTC

(4.3.0-update-2-2)

Use `compatible = "zephyr,rtc-counter";` to expose a counter-backed device through the RTC API. [Devicetree binding](https://docs.zephyrproject.org/4.3.0/build/dts/api/bindings/rtc/zephyr%2Crtc-counter.html#std-dtcompatible-zephyr-rtc-counter)

### DS3231 RTC binding

(4.3.0)

Change DS3231 nodes to `compatible = "maxim,ds3231-rtc";`. The `maxim,ds3231` compatible is deprecated.

### i.MX GPT alarm behavior

(migration-4.4)

The `nxp,imx-gpt` default `run-mode = "restart";` resets the count on a Compare Channel 1 match, including a counter alarm. Add `run-mode = "free-run";` to the node when alarms must preserve a continuous count.

### NXP LPTMR modes, prescaler, and glitch-filter bypass

(migration-4.4)

Use `prescale-glitch-filter-bypass;` for bypass, including nodes that previously used `prescale-glitch-filter = <0>` for that purpose. With bypass absent, use 0–15 in time-counter mode for a clock divisor of 2^(N+1), or 1–15 in pulse-counter mode to require 2^N rising edges.

```dts
&lptmr0 {
    prescale-glitch-filter-bypass;
};
```

(4.4.0-guide)

On `nxp,lptmr`, `timer-mode-sel = <0>;` selects time counting and `timer-mode-sel = <1>;` selects pulse counting. In either mode, `prescale-glitch-filter-bypass` takes precedence over `prescale-glitch-filter`, including when the numeric value is inherited from the board DTS.

### NXP LPTMR system timer selection and SoC defaults

(migration-4.4)

If the SoC Devicetree does not already select an LPTMR, set `zephyr,system-timer` when using `CONFIG_MCUX_LPTMR_TIMER` or when enabling `CONFIG_PM` on Kinetis KE1xF.

```dts
/ {
    chosen {
        zephyr,system-timer = &lptmr0;
    };
};
```

(4.4.0-guide)

The i.MX95 and MCX-W SoC Devicetree includes already set `zephyr,system-timer` for their LPTMR instances.

### Renesas OSTM timer binding

(migration-4.4)

Replace `renesas,rza2m-ostm` and `DT_HAS_RENESAS_RZA2M_OSTM_ENABLED` with `renesas,rza2m-ostm-timer` and `DT_HAS_RENESAS_RZA2M_OSTM_TIMER_ENABLED`.

### Task watchdog dummy mode

(4.3.0-update-2)

Set `CONFIG_TASK_WDT_DUMMY=y` to select the dummy task watchdog implementation.

### Watchdog startup

(migration-4.4)

Configure watchdog timeouts and start the watchdog explicitly in the application, since `CONFIG_WDT_DISABLE_AT_BOOT=n` no longer starts it automatically. Remove the old `CONFIG_IWDG_STM32_INITIAL_TIMEOUT` and `CONFIG_WDT_{RPI_PICO,CC13XX_CC26XX,CC23X0,CC32XX}_INITIAL_TIMEOUT` settings.

### XEC EEPROM and watchdog Devicetree macros

(4.4.0-guide)

The `microchip,xec-eeprom` and `microchip,xec-watchdog` nodes use new macros for their PCR and GIRQ properties. Check overrides of these properties against the updated definitions. [EEPROM change](https://github.com/zephyrproject-rtos/zephyr/issues/104591) · [Watchdog change](https://github.com/zephyrproject-rtos/zephyr/issues/105668)

## USB device stack, USB-C, and debug probes

### CMSIS-DAP initialization

(migration-4.4)

Use the `cmsis-dap` sample as the migration reference for initializing and configuring DAP Link with the USB backend.

### Firmware update, console, and WebUSB on the new USB stack

(4.1.0-update-2)

Use `samples/subsys/usb/dfu-next` for a basic USB Device Firmware Upgrade device, `samples/subsys/usb/console-next` for a CDC ACM console, and `samples/subsys/usb/webusb-next` for browser-to-device data exchange.

### STM32U5 USB high-speed PHY reference

(migration-4.3)

Set `clock-reference` on `st,stm32u5-otghs-phy` nodes to select the PHY reference clock (`CLKSEL`) that matches the RCC `OTGHSSEL` kernel clock selection.

### USB controller migration

(migration-4.4)

Replace `maxim,max3421e_spi` with `maxim,max3421e-spi`. Update out-of-tree UDC drivers for control-transfer buffers allocated by the USB Device Next stack.

### USB Device Next becomes the default

(4.3.0)

Zephyr now defaults to the UDC-based USB device stack, which supports multiple active controllers and runtime configuration. The legacy device stack is deprecated and scheduled for removal in 4.5.

### USB host configuration validation

(2026-10-zephyrproject-rtos-zephyr-release-notes)

In 4.3.2, USB host device initialization fails when the device exposes zero configurations.

### USB networking on the new device stack

(4.0.0)

The new USB device stack implements CDC NCM, so it can expose a network interface over USB. Echo Server and zperf demonstrate the use of this class.

### USB-C alert callback

(migration-4.4)

Remove `alert_handler_cb` from `tcpc_driver_api` initializers and use the callback registered through `tcpc_set_alert_handler_cb()`.

### USB-C dual-role power

(4.4.0-update-2-2)

The `zephyr,usb-c-pwrctrl` Devicetree binding supports USB-C power control. The `samples/subsys/usb_c/drp` sample shows a USB Power Delivery application that can act as a power source or sink. [Binding](https://docs.zephyrproject.org/4.4.0/build/dts/api/bindings/usb-c/zephyr%2Cusb-c-pwrctrl.html#std-dtcompatible-zephyr-usb-c-pwrctrl) · [Sample](https://docs.zephyrproject.org/4.4.0/samples/subsys/usb_c/drp/README.html#usb-c-drp)

## DMA, mailbox, and cross-core synchronization

### DMA callers in user mode

(migration-4.3)

Move DMA API calls into supervisor-mode code because the DMA API no longer provides user-mode syscalls.

### Hardware spinlocks across cores

(4.4.0-update-2-2)

Use the `nxp,sema42` Devicetree binding for SEMA42 hardware locks. The `samples/drivers/hwspinlock` sample demonstrates cross-core synchronization with the HWSPINLOCK and MBOX APIs. [Binding](https://docs.zephyrproject.org/4.4.0/build/dts/api/bindings/hwspinlock/nxp%2Csema42.html#std-dtcompatible-nxp-sema42) · [Sample](https://docs.zephyrproject.org/4.4.0/samples/drivers/hwspinlock/README.html#hwspinlock)

### Mailbox-backed IPM callbacks

(4.4.0)

Handle a `NULL` payload pointer in IPM callbacks when the underlying mailbox delivers a signal without a data buffer.

### NXP eDMA selection

(migration-4.4)

Use `CONFIG_DMA_MCUX_EDMA_V4` in place of `CONFIG_DMA_MCUX_EDMA_V5`. The V4 selection now covers both controller versions.

## MCTP transports and CRC devices

### CRC driver and subsystem APIs

(4.3.0-update-2)

Use the CRC driver API for checksum computation and verification through a CRC device. Start with `samples/drivers/crc` for the driver API or `samples/subsys/crc` for the subsystem API. [Driver sample](https://docs.zephyrproject.org/latest/samples/drivers/crc/README.html#crc_drivers) · [Subsystem sample](https://docs.zephyrproject.org/latest/samples/subsys/crc/README.html#crc_subsys)

### MCTP over I2C with GPIO signaling

(4.3.0-update-2)

Use `samples/subsys/pmci/mctp/i2c_gpio_bus_endpoint` for the endpoint and `mctp_i2c_bus_owner` for the bus owner. [Endpoint sample](https://docs.zephyrproject.org/latest/samples/subsys/pmci/mctp/i2c_gpio_bus_endpoint/README.html#mctp_i2c_bus_endpoint)

### MCTP over I3C

(4.4.0-update-2)

Configure MCTP over I3C with the `zephyr,mctp-i3c-controller`, `zephyr,mctp-i3c-endpoint`, and `zephyr,mctp-i3c-target` bindings. The `mctp_i3c_bus_endpoint` and `mctp_i3c_bus_owner` samples show the two sides of the transport.

### MCTP over UART

(4.1.0-update-2)

Use `samples/modules/mctp/mctp_host` and `samples/modules/mctp/mctp_endpoint` as the starting points for the host and endpoint roles over UART.

### MCTP over USB

(4.3.0-update-2)

Use the USB device interface for an MCTP endpoint. Start with `samples/subsys/pmci/mctp/usb_endpoint`. [Sample](https://docs.zephyrproject.org/latest/samples/subsys/pmci/mctp/usb_endpoint/README.html#mctp-usb-endpoint)
