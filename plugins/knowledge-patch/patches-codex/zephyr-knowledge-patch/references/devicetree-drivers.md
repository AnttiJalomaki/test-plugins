# Devicetree, Drivers, and Hardware

## Contents

- [Analog conversion and comparators](#analog-conversion-and-comparators)
- [Clocks, timers, PWM, and wake sources](#clocks-timers-pwm-and-wake-sources)
- [Devicetree macros, bindings, and general driver configuration](#devicetree-macros-bindings-and-general-driver-configuration)
- [GPIO, pin control, LEDs, and signal routing](#gpio-pin-control-leds-and-signal-routing)
- [Peripheral buses and data transfer](#peripheral-buses-and-data-transfer)
- [Power, memory, and miscellaneous hardware](#power-memory-and-miscellaneous-hardware)
- [Sensors and GNSS](#sensors-and-gnss)

## Analog conversion and comparators

### ADC bindings and reference selection (migration-4.4)

Use `renesas,ra-adc12` in place of `renesas,ra-adc` and use `renesas,ra-adc16` on EK-RA2A1. Rename `CONFIG_ADC_MCUX_SAR_ADC` to `CONFIG_ADC_NXP_SAR_ADC`, set `zephyr,input-positive` to the hardware channel on NXP SAR ADC channel nodes, and select `ADC_REF_VDD_1` in place of `ADC_REF_INTERNAL` on supported SoCs.

### ADC sequence priority (4.4.0)

Enable `CONFIG_ADC_SEQUENCE_PRIORITY` to use the `priority` member of `struct adc_sequence`.

### Comparator, stepper, and haptics drivers (4.0.0)

Enable `CONFIG_COMPARATOR=y`, `CONFIG_STEPPER=y`, or `CONFIG_HAPTICS=y` for the portable driver APIs. Comparators take their initial configuration from Devicetree and expose driver-specific runtime controls, while `CONFIG_COMPARATOR_SHELL=y` and `CONFIG_STEPPER_SHELL=y` enable the corresponding shell commands.

### Current-sense amplifier units (migration-4.0)

Convert `sense-resistor-micro-ohms` to `sense-resistor-milli-ohms`, for example replacing a value of `<100000>` with `<100>` for a 100 mΩ shunt. Keep `sense-gain-mult` and `sense-gain-div` at or below `UINT16_MAX`.

### Devicetree DAC channels (4.4.0)

Resolve a `dac_dt_spec` using `DAC_DT_SPEC_GET` or its by-name, by-index, or instance variants. Check readiness with `dac_is_ready_dt()`, configure the channel with `dac_channel_setup_dt()`, and write with `dac_write_value_dt()` after converting voltage with `dac_millivolts_to_raw_dt()` or `dac_microvolts_to_raw_dt()`.

### i.MX RT11xx ADC labels (migration-4.3)

Change references to the original `lpadc0` to `lpadc1` and references to the original `lpadc1` to `lpadc2` in i.MX RT11xx overlays.

### Internal DAC routing (4.0.0-update-2)

The DAC channel configuration can select an internal signal path. STM32 DAC drivers implement this option.

### LPCMP sensor migration (4.4.0-update-2)

The `mcux_lpcmp` sensor driver and its sample are deprecated and scheduled for removal in 4.6. Migrate LPCMP projects to the Comparator API with the `nxp,lpcmp` Devicetree binding.

### Nordic comparator input selection

**migration-4.3 — Nordic comparator input selection.**

Change `psel` and `extrefsel` in `nordic,nrf-comp` and `nordic,nrf-lpcomp` nodes from strings to integer cells. Use `NRF_COMP_AIN0` through `NRF_COMP_AIN7` for external inputs, `NRF_COMP_AIN_VDD_DIV2` for VDD/2, and `NRF_COMP_AIN_VDDH_DIV5` for VDDH/5.

**4.3.0-guide — Comparator string property deprecation.**

String values for `psel` and `extrefsel` in `nordic,nrf-comp` and `nordic,nrf-lpcomp` nodes are deprecated in 4.3.

### NXP Kinetis comparator properties (migration-4.0)

Drop the `nxp,` prefix from property names inside `nxp,kinetis-acmp` nodes. The prefixed properties are deprecated.

### Operational amplifiers and OPAMP_FAST (4.3.0; 4.3.0-update-2)

Enable `CONFIG_OPAMP=y` and configure the initial state in Devicetree using a supported compatible such as `nxp,opamp` or `nxp,opamp-fast`. Runtime configuration uses hardware-specific APIs. Use `compatible = "nxp,opamp-fast";` for the OPAMP_FAST peripheral. [Devicetree binding](https://docs.zephyrproject.org/latest/build/dts/api/bindings/opamp/nxp%2Copamp-fast.html#std-dtcompatible-nxp-opamp-fast)

### Optional Devicetree ADC inputs (4.4.0-update-2-2)

Use `ADC_DT_SPEC_GET_OR`, `ADC_DT_SPEC_GET_BY_IDX_OR`, or `ADC_DT_SPEC_GET_BY_NAME_OR` to supply a compile-time fallback when an `io-channels` entry is absent. The matching `ADC_DT_SPEC_INST_GET*_OR` forms take a driver instance number. With a zero-initialized fallback, check `adc.dev` before using the channel. [ADC API](https://docs.zephyrproject.org/4.4.0/doxygen/html/group__adc__interface.html#ga9525d07f52b7e25fa65bdff8865260c9)

```c
#include <zephyr/drivers/adc.h>

static const struct adc_dt_spec adc =
    ADC_DT_SPEC_GET_OR(DT_PATH(zephyr_user), { 0 });
```

### Silicon Labs IADC binding (migration-4.3)

Replace `compatible = "silabs,gecko-iadc";` with `compatible = "silabs,iadc";`.

### STM32 ADC clocks and prescalers

**migration-4.0 — STM32 ADC asynchronous clocks.**

Explicitly specify a domain clock in the ADC node when using `st,adc-clock-source = <ASYNC>;`.

**migration-4.1 — STM32 ADC property types.**

Use string values for `st,adc-sequencer` and `st,adc-clock-source` in Devicetree.

**migration-4.3 — STM32 ADC clocks and prescalers.**

STM32 ADC nodes now require one `clock-names` entry for each entry in `clocks`. Use `adcx` for the register clock, `adc-ker` for the kernel source, and `adc-pre` for the RCC prescaler. On STM32F1 and F3, move `adc-prescaler`, `adc12-prescaler`, or `adc34-prescaler` settings from the removed `st,stm32f1-rcc` and `st,stm32f3-rcc` bindings to an additional ADC clock entry named `adc-pre`.

### STM32 ADC resolutions (migration-4.4)

Rename the `st,stm32-adc` property `resolutions` to `st,adc-resolutions`. STM32H7 revision Y can use the standard 12- and 14-bit settings without the previous resolution overrides.

## Clocks, timers, PWM, and wake sources

### 64-bit counter ticks (migration-4.4)

Counter drivers implementing `get_value_64` must select `CONFIG_COUNTER_SUPPORTS_64BITS_TICKS`. Applications using the API must enable `CONFIG_COUNTER_64BITS_TICKS`.

### Clock binding properties (migration-4.4)

Bouffalo clock nodes now use the generic `bflb,root-clk`, `bflb,pll`, and `bflb,flash-clk` compatibles for root, PLL, and flash clocks. Remove `resource-type`, `resource-instance`, and `resource-channel` from `infineon,peri-div` nodes.

### Clock Monitor drivers (2026-10-zephyrproject-rtos-zephyr-release-notes)

Use the Clock Monitor API to observe clock frequency at runtime. [Clock Monitor API](https://docs.zephyrproject.org/latest/hardware/peripherals/clock_monitor.html#clock-monitor-api)

### Counter-backed RTC (4.3.0-update-2-2)

Use `compatible = "zephyr,rtc-counter";` to expose a counter-backed device through the RTC API. [Devicetree binding](https://docs.zephyrproject.org/4.3.0/build/dts/api/bindings/rtc/zephyr%2Crtc-counter.html#std-dtcompatible-zephyr-rtc-counter)

### DS3231 RTC binding (4.3.0)

Change DS3231 nodes to `compatible = "maxim,ds3231-rtc";`. The `maxim,ds3231` compatible is deprecated.

### ESP32 GPIO wakeup (4.4.2)

ESP32 GPIO wakeup from deep sleep works with `CONFIG_PM` disabled.

### Fake PWM for tests (4.1.0-update-2)

Use the `zephyr,fake-pwm` Devicetree compatible to supply a fake PWM controller to a test application.

### i.MX GPT alarm behavior (migration-4.4)

The `nxp,imx-gpt` default `run-mode = "restart";` resets the count on a Compare Channel 1 match, including a counter alarm. Add `run-mode = "free-run";` to the node when alarms must preserve a continuous count.

### Nonblocking PWM capture (2026-10-zephyrproject-rtos-zephyr-release-notes)

In 4.3.2, `pwm_capture_cycles()` with `K_NO_WAIT` no longer leaves the capture armed.

### nRF53 crystal load capacitors (migration-4.0)

Move `CONFIG_SOC_ENABLE_LFXO`, `CONFIG_SOC_LFXO_CAP_*`, and `CONFIG_SOC_HFXO_CAP_*` configuration to the oscillator nodes. Use `load-capacitors = "external";` for external capacitors, or select `"internal"` and specify 6, 7, or 9 pF for LFXO and 7 to 20 pF in 0.5 pF steps for HFXO.

```dts
&lfxo {
    load-capacitors = "internal";
    load-capacitance-picofarad = <7>;
};

&hfxo {
    load-capacitors = "internal";
    load-capacitance-femtofarad = <7500>;
};
```

### NXP LPTMR prescaler and glitch filter

**migration-4.4 — NXP LPTMR prescaler and glitch filter.**

Use `prescale-glitch-filter-bypass;` for bypass, including nodes that previously used `prescale-glitch-filter = <0>` for that purpose. With bypass absent, use 0–15 in time-counter mode for a clock divisor of 2^(N+1), or 1–15 in pulse-counter mode to require 2^N rising edges.

```dts
&lptmr0 {
    prescale-glitch-filter-bypass;
};
```

**4.4.0-guide — LPTMR mode and bypass precedence.**

On `nxp,lptmr`, `timer-mode-sel = <0>;` selects time counting and `timer-mode-sel = <1>;` selects pulse counting. In either mode, `prescale-glitch-filter-bypass` takes precedence over `prescale-glitch-filter`, including when the numeric value is inherited from the board DTS.

### NXP LPTMR system timer

**migration-4.4 — NXP LPTMR system timer.**

If the SoC Devicetree does not already select an LPTMR, set `zephyr,system-timer` when using `CONFIG_MCUX_LPTMR_TIMER` or when enabling `CONFIG_PM` on Kinetis KE1xF.

```dts
/ {
    chosen {
        zephyr,system-timer = &lptmr0;
    };
};
```

**4.4.0-guide — LPTMR system timer defaults.**

The i.MX95 and MCX-W SoC Devicetree includes already set `zephyr,system-timer` for their LPTMR instances.

### PCA9685 PWM polarity (migration-4.3)

Remove the `invert` property from `nxp,pca9685` nodes. The binding now has three PWM cells, `channel`, `period`, and `flags`, so set `#pwm-cells = <3>;` in custom nodes and add `PWM_POLARITY_INVERTED` or `PWM_POLARITY_NORMAL` as the third cell in consumer specifiers.

### PWM events (4.4.0)

Enable `CONFIG_PWM_EVENT` and initialize a `pwm_event_callback` with `pwm_init_event_callback()`. Register and remove it with `pwm_add_event_callback()` and `pwm_remove_event_callback()`. Drivers handle registration through `pwm_driver_api.manage_event_callback`.

### Raspberry Pi Pico PWM divider (migration-4.0)

Set a channel's `divider-int-0` or corresponding channel property to a nonzero value on `raspberry,pico-pwm` to retain a fixed division ratio. A value of zero selects adaptive division based on the requested cycles.

### Renesas OSTM timer binding (migration-4.4)

Replace `renesas,rza2m-ostm` and `DT_HAS_RENESAS_RZA2M_OSTM_ENABLED` with `renesas,rza2m-ostm-timer` and `DT_HAS_RENESAS_RZA2M_OSTM_TIMER_ENABLED`.

### RISC-V clock frequency from Devicetree (migration-4.2)

Set `timebase-frequency` on the `/cpus` node to supply `CONFIG_SYS_CLOCK_HW_CYCLES_PER_SEC` from Devicetree.

### RISC-V machine timer binding (migration-4.2)

Migrate the Andes, NEORV32, Telink, lowRISC, Nios V, and SCR machine timer compatibles to `riscv,machine-timer`. List both `mtime` and `mtimecmp` register ranges explicitly and match them one-to-one with the required `reg-names`.

```dts
mtimer: timer@d1000000 {
    compatible = "riscv,machine-timer";
    interrupts-extended = <&cpu0_intc 7>;
    reg = <0xd1000000 0x8>, <0xd1000008 0x8>;
    reg-names = "mtime", "mtimecmp";
};
```

### Silicon Labs Series 2 clock initialization (4.0.0-update-2)

Series 2 SoCs take oscillator, clock, and DC/DC converter configuration from Devicetree at startup. The default OS timer is the sleeptimer, with the `silabs,gecko-stimer` binding.

### STM32 HSE clock frequency

**migration-4.3 — STM32 HSE clock frequency.**

Set `clock-frequency` on the enabled `&clk_hse` Devicetree node instead of setting `CONFIG_CLOCK_STM32_HSE_CLOCK` directly. The symbol is now derived from that node and is undefined when the node is disabled.

**4.3.0-guide — STM32 HSE migration scope.**

The `CONFIG_CLOCK_STM32_HSE_CLOCK` migration affects STM32 MPU boards. STM32 MCU boards already take their HSE frequency from Devicetree.

### STM32 LPTIM clock source (4.3.0)

Remove `CONFIG_STM32_LPTIM_CLOCK_LSI` and `CONFIG_STM32_LPTIM_CLOCK_LSE` from Kconfig fragments. Select the LPTIM clock source in Devicetree.

### STM32 MCO configuration (migration-4.1)

Remove Kconfig settings for the MCO clock source and prescaler. Zephyr now reads both settings exclusively from Devicetree.

### STM32 PLL bindings (migration-4.4)

Use `st,stm32fx-pll-clock` for the merged STM32F2x/F4x/F7x PLL variants and rename `div-divq` and `div-divr` to `post-div-q` and `post-div-r`, setting the corresponding post-divider when `div-q` or `div-r` is used on applicable SoCs. For STM32L4x, replace `st,stm32l4-pllsai-clock` with `st,stm32l4-pll-clock` and rename `div-divr` to `post-div-r`.

### STM32H7 fractional PLL configuration (4.0.0-update-2)

The `st,stm32h7-pll-clock` Devicetree binding supports configuring the PLL's fractional divider value (FRACN).

### Wake-up controllers (4.4.0)

Use the Wake-up Controller API to manage low-power wake sources, for example on `nxp,llwu`. The `lp-gpio-wakeup` and `lp-timer-wakeup` samples show GPIO and timer wakeups.

### Watchdog startup (migration-4.4)

Configure watchdog timeouts and start the watchdog explicitly in the application, since `CONFIG_WDT_DISABLE_AT_BOOT=n` no longer starts it automatically. Remove the old `CONFIG_IWDG_STM32_INITIAL_TIMEOUT` and `CONFIG_WDT_{RPI_PICO,CC13XX_CC26XX,CC23X0,CC32XX}_INITIAL_TIMEOUT` settings.

## Devicetree macros, bindings, and general driver configuration

### Arduino Nano connector binding (migration-4.2)

Replace `arduino-nano-header-r3` with `arduino-nano-header` in custom Devicetrees.

### Devicetree binding defaults (4.4.0)

Zephyr 4.4 rejects binding defaults for `status`, `#address-cells`, and `#size-cells`. Move the required values into the affected Devicetree nodes.

### Devicetree binding include filenames (4.2.0-guide)

Update out-of-tree binding `include:` references to `cirrus,cs43l22.yaml` and `andestech,atcspi200.yaml` where applicable. For DMA controller binding includes using the `xilinx` prefix, use the filename matching the full compatible string with its `xlnx` prefix.

### Devicetree boolean properties across driver instances (4.1.0-update-2)

Use `DT_ANY_INST_HAS_BOOL_STATUS_OKAY(wakeup_source)` in a preprocessor condition to include driver code when at least one enabled instance of `DT_DRV_COMPAT` sets `wakeup-source`.

### Devicetree enum-array checks (migration-4.2)

`DT_ENUM_HAS_VALUE` and `DT_INST_ENUM_HAS_VALUE` now test every element of an array property. Check the first element explicitly if your code depends on first-element semantics.

### Devicetree include paths (migration-4.2)

Drop `common/` from includes of vendor- and architecture-specific DTS files that moved out of `dts/common`. For Series 2 SoC files, move the include from `<silabs/some_soc.dtsi>` into the matching family directory under `silabs/`, for example `<silabs/xg24/some_soc.dtsi>`.

### Devicetree nexus maps and integer unit addresses (4.4.0)

Devicetree now supports nexus nodes and specifier mappings through `*-map` properties. Look up a child by its numeric unit address with `DT_CHILD_BY_UNIT_ADDR_INT` or `DT_INST_CHILD_BY_UNIT_ADDR_INT`.

### Devicetree power domain and driver bindings (4.0.0)

Use `power-domains` in place of `power-domain`, provide `#power-domain-cells` on the provider, and use `power-domain-names` to name consumer entries. Replace `litex,eth0` with `litex,liteeth`, `litex,uart0` with `litex,uart`, `nxp,iap-msf1` with `nxp,msf1`, and `microchip,mcp9808` with `jedec,jc-42.4-temp`.

### Devicetree property migrations (migration-4.2)

Run `scripts/utils/migrate_bindings_style.py` to migrate local bindings to hyphenated names. Update existing overlays that use the underscore forms of these affected properties.

- DAI: `dai-id`, `afe-name`, `agent-disable`, `ch-num`, `mono-invert`, `quad-ch`, `int-odd`.
- DMA: `nxp,a-on`, `dma-channels`.
- eSPI: `io-girq`, `vw-girqs`, `pc-girq`, `poll-timeout`, `poll-interval`, `consec-rd-timeout`, `sus-chk-delay`, `sus-rsm-interval`.
- SPI: `chip-select`.

### Devicetree register iteration (4.4.0)

Iterate a node's `reg` entries with `DT_FOREACH_REG`, `DT_FOREACH_REG_SEP`, `DT_FOREACH_REG_VARGS`, or `DT_FOREACH_REG_SEP_VARGS`, and use the matching `DT_INST_FOREACH_REG*` forms in instance-based drivers.

### Devicetree register literals

**4.0.0 — Devicetree register addresses and property enums.**

`DT_*_REG_ADDR` expands to an unsigned C literal with a `U` suffix. Bindings can define enums for `string-array` and `array` properties, and `DT_ENUM_IDX_BY_IDX` gives the enum index for a selected element.

**migration-4.0 — Devicetree register literals.**

Use the `DT_REG_ADDR_RAW` variants when an address is used as a Devicetree index. `DT_REG_SIZE` and its variants now emit unsigned C literals with a `U` suffix, and only the address macros provide raw variants.

### Devicetree status values (4.3.0)

Replace `status = "ok";` with `status = "okay";` for enabled nodes. The base binding no longer accepts `"ok"`.

### Infineon driver configuration (migration-4.4)

Migrate `CONFIG_*_INFINEON_CAT1` to `CONFIG_*_INFINEON` and replace `infineon,cat1-adc` with `infineon,adc`. For AIROC chips on HCI UART, replace `CONFIG_BT_CYW43XX` and `infineon,cyw43xxx-bt-hci` with `CONFIG_BT_HCI_UART_INFINEON` and `infineon,bt-hci-uart`.

### Interrupt controller sizing (4.4.0)

Use the Kconfig preprocessor function `dt_highest_controller_irq_number` to derive the highest interrupt number for a controller from Devicetree.

### NXP SoC includes (4.4.0)

Update out-of-tree references to NXP SoC DTSI files to use the new family-specific subdirectories under `dts/arm/nxp`.

### RA4M1 FSP Devicetree (migration-4.2)

Rebase Arduino Uno R4 Minima, Uno R4 WiFi, and `mikroe_clicker_ra4m1` overlays on the FSP-based board trees. Replace `renesas,ra-gpio`, `renesas,ra-uart-sci`, `renesas,ra-pinctrl`, and `renesas,ra-clock-generation-circuit` with `renesas,ra-gpio-ioport`, `renesas,ra-sci-uart`, `renesas,ra-pinctrl-pfs`, and `renesas,ra-cgc-pclk-block`, respectively, and remove references to the retired `renesas,ra-interrupt-controller-unit` binding.

### Renamed Devicetree properties (migration-4.1)

Replace the underscore forms in affected bindings with `freqs-mhz`, `cg-reg`, `pll-ctrl-reg`, `primary-source`, `secondary-source`, `filter-count`, `filter-period`, `clock-div8`, `pclk-pol`, `data-cmd-gpios`, `voltage-reference`, `power-down-mode`, `pin-mask`, `pinmux-mask`, `vbatts-pins`, `bit-per-gpio`, `off-val`, `on-val`, `num-locks`, `port-sel`, `fifo-depth`, `max-curr-opt`, `power-delay-ms`, `max-current-330`, `ticks-us`, and `phy-handle`.

### Renamed peripheral compatibles (migration-4.1)

- Migrate `nxp,kinetis-adc12` to `nxp,adc12`, `nxp,imx-lpi2c` to `nxp,lpi2c`, `nxp,kinetis-ftm-pwm` to `nxp,ftm-pwm`, `nxp,kinetis-lpuart` to `nxp,lpuart`, `nxp,imx-lpspi` to `nxp,lpspi`, `nxp,kinetis-dspi` to `nxp,dspi`, `nxp,kinetis-rtc` to `nxp,rtc`, `nxp,kinetis-ftm` to `nxp,ftm`, and `nxp,kinetis-wdog32` to `nxp,wdog32`.
- Use `nxp,port-pinctrl` and `nxp,port-pinmux` in place of `nxp,kinetis-pinctrl` and `nxp,kinetis-pinmux`. Replace `nxp,kinetis-mpu` with `nxp,sysmpu` and `CONFIG_CPU_HAS_NXP_MPU` with `CONFIG_CPU_HAS_NXP_SYSMPU`.
- Replace `renesas,ra8-pwm` with `renesas,ra-pwm` and `ti,ads114s0x-gpio` with `ti,ads1x4s0x-gpio`.

### SweRV interrupt controller (migration-4.4)

Replace the `swerv,pic` compatible with `cdns,swerv-pic`.

### XEC EEPROM and watchdog Devicetree macros (4.4.0-guide)

The `microchip,xec-eeprom` and `microchip,xec-watchdog` nodes use new macros for their PCR and GIRQ properties. Check overrides of these properties against the updated definitions. [EEPROM change](https://github.com/zephyrproject-rtos/zephyr/issues/104591) · [Watchdog change](https://github.com/zephyrproject-rtos/zephyr/issues/105668)

## GPIO, pin control, LEDs, and signal routing

### Arduino Modulino LED strip (migration-4.3)

Replace the `arduino,modulino-smartleds` compatible with `arduino,modulino-pixels`.

### Buzzer drivers (2026-10-zephyrproject-rtos-zephyr-release-notes)

The buzzer API supports passive and active buzzers driven by PWM or GPIO. [Buzzer API](https://docs.zephyrproject.org/latest/hardware/peripherals/buzzer.html#buzzer-api)

### Devicetree LED specifications (4.1.0-update-2)

Use `struct led_dt_spec` to pass a Devicetree LED reference as a single value containing its controller device and LED index.

### Grouped multicolor LEDs (4.3.0-update-2-2)

Use `compatible = "leds-group-multicolor";` to represent separate color channels as a single multicolor LED in Devicetree. [Devicetree binding](https://docs.zephyrproject.org/4.3.0/build/dts/api/bindings/led/leds-group-multicolor.html#std-dtcompatible-leds-group-multicolor)

### Hardware multiplexer drivers (2026-10-zephyrproject-rtos-zephyr-release-notes)

Use the MUX driver API to select paths through hardware signal multiplexers. [MUX API](https://docs.zephyrproject.org/latest/hardware/peripherals/mux.html#mux-api)

### LiteX GPIO direction (migration-4.4)

Remove `port-is-output` from `litex,gpio` nodes and supply LiteX's `reg-names` so the driver can detect the supported directions.

### MCP23xxx GPIO expanders (migration-4.0)

Replace `microchip,mcp230xx` and `microchip,mcp23sxx` with the specific chip compatible, such as `microchip,mcp23017`, and remove `ngpios` because the variant determines the pin count. The `mcp23x09` and `mcp23x18` drivers now expose open-drain outputs, so account for that when setting pins with `gpio_pin_set()`.

### nPM1300 regulator GPIO cells (migration-4.2)

On BUCK and LDO nodes, supply a pin and flags as an integer array. An `enable-gpios` entry for active-low PMIC pin 3 becomes the following property, which works without a separate enabled PMIC GPIO node.

```dts
enable-gpio-config = <3 GPIO_ACTIVE_LOW>;
```

### Pulse IO drivers (2026-10-zephyrproject-rtos-zephyr-release-notes)

Use Pulse IO hardware to generate or capture timed digital edges for peripherals such as infrared transceivers and addressable LED strips. [Pulse IO API](https://docs.zephyrproject.org/latest/hardware/peripherals/pulse_io.html#pulse-io-api)

### Renesas GPIO interrupt mapping (migration-4.4)

The `renesas,rz-gpio` `irqs` property now takes an interrupt phandle followed by the pin number. Enable the referenced interrupt node.

```dts
&tint7 {
    status = "okay";
};

&gpio16 {
    irqs = <&tint7 3>;
};
```

### RP2 GPIO port nodes (migration-4.2)

Use `raspberrypi,rpi-gpio-port` for GPIO controller port nodes in custom Devicetrees. The `raspberrypi,rpi-gpio` node now maps ports so the driver can support devices such as the RP2350B.

### Series 2 pin control (migration-4.1)

Series 2 uses `silabs,dbus-pinctrl`. Select signals and pins in a group's `pins` property using the SoC binding header and set shared electrical properties on the group.

```dts
#include <dt-bindings/pinctrl/silabs/xg24-pinctrl.h>

&pinctrl {
    i2c0_default: i2c0_default {
        group0 {
            pins = <I2C0_SDA_PD2>, <I2C0_SCL_PD3>;
            drive-open-drain;
            bias-pull-up;
        };
    };
};
```

### WS2812 strips over UART (4.3.0-update-2-2)

Use `compatible = "worldsemi,ws2812-uart";` to drive a WS2812 LED strip with a UART. [Devicetree binding](https://docs.zephyrproject.org/4.3.0/build/dts/api/bindings/led_strip/worldsemi%2Cws2812-uart.html#std-dtcompatible-worldsemi-ws2812-uart)

## Peripheral buses and data transfer

### Asynchronous LPUART on MCXC242 (4.4.2)

MCXC242 now supports the asynchronous UART API on LPUART via DMA.

### CAN identifiers, bitrates, and prescalers (4.1.0)

Replace `CAN_MAX_STD_ID` and `CAN_MAX_EXT_ID` with `CAN_STD_ID_MASK` and `CAN_EXT_ID_MASK`. Rename `can_get_min_bitrate()` and `can_get_max_bitrate()` to `can_get_bitrate_min()` and `can_get_bitrate_max()`, and remove uses of `can_calc_prescaler()`.

### CAN receive filter capacity (migration-4.4)

Replace `CONFIG_CAN_MAX_FILTER`, `CONFIG_CAN_MAX_STD_ID_FILTER`, and `CONFIG_CAN_MAX_EXT_ID_FILTER` with driver-specific options. Use `CONFIG_CAN_<driver>_MAX_FILTERS` with `LOOPBACK`, `MAX32`, `MCP2515`, `MCP251XFD`, `MCUX_FLEXCAN`, `NATIVE_LINUX`, `RCAR`, `SJA1000`, or `XMC4XXX`, and use `CONFIG_CAN_STM32_BXCAN_MAX_{STD,EXT}_ID_FILTERS` or `CONFIG_CAN_STM32_FDCAN_MAX_{STD,EXT}_ID_FILTERS` for STM32.

### DALI drivers (2026-10-zephyrproject-rtos-zephyr-release-notes)

Zephyr provides a driver API for the Digital Addressable Lighting Interface bus. [DALI API](https://docs.zephyrproject.org/latest/hardware/peripherals/dali.html#dali-api)

### Devicetree PDM channel configuration (4.4.0-update-2)

Use `PDM_DT_IO_CFG_GET` to derive digital microphone PDM I/O configuration from Devicetree. Use `PDM_DT_HAS_LEFT_CHANNEL` and `PDM_DT_HAS_RIGHT_CHANNEL` to determine which channels are described.

### DMA callers in user mode (migration-4.3)

Move DMA API calls into supervisor-mode code because the DMA API no longer provides user-mode syscalls.

### Ethos-U and LPSPI Kconfig (migration-4.2)

Migrate `CONFIG_ARM_ETHOS_U` and its prefixed options to `CONFIG_ETHOS_U` and `CONFIG_ETHOS_U_*`. Replace `CONFIG_SPI_MCUX_LPSPI` and its child options with the `CONFIG_SPI_NXP_LPSPI` family, including `CONFIG_SPI_NXP_LPSPI_DMA` and `CONFIG_SPI_NXP_LPSPI_CPU`.

### External I2C connectors (4.2.0)

Reference `&zephyr_i2c` in shield overlays for external I2C modules. The shared Devicetree label lets the same overlay work across compatible Qwiic, Stemma, and Grove connectors.

### FlexCAN mailboxes and clocks (migration-4.4)

Set `number-of-mb` per `nxp,flexcan` or `nxp,flexcan-fd` instance in place of `CONFIG_CAN_MAX_MB`. On `nxp,flexcan`, `clk-source` now selects the named `clksrc0` or `clksrc1` input for the protocol engine.

### GPIO-backed software UART (4.3.0-update-2-2)

Use `compatible = "zephyr,uart-bitbang";` to expose a software UART through the serial device API. [Devicetree binding](https://docs.zephyrproject.org/4.3.0/build/dts/api/bindings/serial/zephyr%2Cuart-bitbang.html#std-dtcompatible-zephyr-uart-bitbang)

### I2C and SPI device deinitialization (4.2.0)

Register a device deinit callback with `I2C_DEVICE_DT_DEINIT_DEFINE` or `SPI_DEVICE_DT_DEINIT_DEFINE`. Use `I2C_DEVICE_DT_INST_DEINIT_DEFINE` or `SPI_DEVICE_DT_INST_DEINIT_DEFINE` when defining the device by Devicetree instance.

### I2C EEPROM target data (migration-4.4)

Replace deprecated `eeprom_target_program()` calls with `eeprom_target_write_data()`, specifying the offset and length. Use `eeprom_target_read_data()` for reads over an explicit range.

### I2C RTIO loopback (4.1.0-update-2)

Use `samples/drivers/i2c/rtio_loopback` to exercise asynchronous I2C transfers between a controller and a custom I2C target using RTIO.

### I2S controller and target terminology (4.4.0)

Replace `I2S_OPT_BIT_CLK_MASTER` and `I2S_OPT_FRAME_CLK_MASTER` with `I2S_OPT_BIT_CLK_CONTROLLER` and `I2S_OPT_FRAME_CLK_CONTROLLER`. Replace the matching `_SLAVE` macros with `I2S_OPT_BIT_CLK_TARGET` and `I2S_OPT_FRAME_CLK_TARGET`.

### I3C controller bindings (4.1.0-update-2)

Use `snps,designware-i3c` for a DesignWare I3C controller and `st,stm32-i3c` for an STM32 I3C controller in Devicetree.

### I3C dynamic addressing (4.0.0)

Pass the assigned dynamic address explicitly to `i3c_ccc_do_setdasa()` and remove calls to `i3c_determine_default_addr()`. The `attach_i3c_device` driver callback gets the attached address from `i3c_device_desc`, and targets can declare `supports-setaasa;` to opt into SETAASA during initialization.

### I3C roles and group addresses (4.2.0)

Select `CONFIG_I3C_CONTROLLER_ROLE_ONLY`, `CONFIG_I3C_TARGET_ROLE_ONLY`, or `CONFIG_I3C_DUAL_ROLE` for `CONFIG_I3C_MODE`. Group addressing support and `CONFIG_I3C_USE_GROUP_ADDR` have been removed.

### I3C secondary controllers and data rates (4.0.0-update-2)

Bus initialization sends DEFTGTS when a device can act as a secondary controller, and `i3c_device_basic_info_get()` retrieves GETMXDS when the BCR advertises it. The I3C shell can change the bus speed, send HDR-DDR, raise or control in-band interrupts, and scan for I2C addresses.

### I3C target buffers, RTIO, and controller handoff (4.1.0)

Enable target buffer mode or RTIO with `CONFIG_I3C_TARGET_BUFFER_MODE` or `CONFIG_I3C_RTIO`. The API now exposes `i3c_ibi_hj_response()` for Hot-Join responses, `i3c_ccc_do_getacccr()` for the GETACCCR command, and `i3c_device_controller_handoff()` for controller handoff.

### Infinite I2S timeout (2026-10-zephyrproject-rtos-zephyr-release-notes)

In 4.3.2, the affected I2S drivers translate `SYS_FOREVER_MS` to `K_FOREVER`, so the transfer wait can block indefinitely.

### LIN drivers (2026-10-zephyrproject-rtos-zephyr-release-notes)

Zephyr provides a driver API for the Local Interconnect Network automotive serial bus. [LIN API](https://docs.zephyrproject.org/latest/hardware/peripherals/lin.html#lin)

### LiteX UART Kconfig (migration-4.0)

Replace `CONFIG_UART_LITEUART` with `CONFIG_UART_LITEX`.

### LPC MCAN and TCAN4x5x configuration (migration-4.4)

Rename `CONFIG_CAN_MCUX_MCAN` to `CONFIG_CAN_NXP_LPC_MCAN`. Set `ti,nwkrq-voltage-vio;` on `ti,tcan4x5x` nodes to preserve the previous VIO supply selection for the `nWKRQ` pin.

### Mailbox-backed IPM callbacks (4.4.0)

Handle a `NULL` payload pointer in IPM callbacks when the underlying mailbox delivers a signal without a data buffer.

### MCUX I2S master clock direction (migration-4.2)

Set `mclk-output;` on the `nxp,mcux-i2s` Devicetree node to drive MCLK. This setting moves master clock direction out of the `I2S_OPT_BIT_CLK_SLAVE` option.

### Nordic asynchronous UART receive (4.2.0)

The TIMER-backed receive mode remains supported. Use the per-instance `CONFIG_UART_0_NRF_HW_ASYNC` option for UART 0 when reliable reception is needed without hardware flow control.

### Nordic UART GPIO management (4.0.0)

Remove `CONFIG_UART_n_GPIO_MANAGEMENT` for each UART instance from Kconfig fragments and configure the pins through pinctrl.

### NXP eDMA selection (migration-4.4)

Use `CONFIG_DMA_MCUX_EDMA_V4` in place of `CONFIG_DMA_MCUX_EDMA_V5`. The V4 selection now covers both controller versions.

### SD host capability fields (migration-4.4)

Read and populate `bus_4_bit_support`, `hs200_support`, and `hs400_support` in `sdhc_host_props` after their move from `sdhc_host_caps`.

### SERCOM G1 single-byte UART reception (4.4.2)

Single-byte receive buffers work with the asynchronous UART API on SERCOM G1 (PIC32CM-JH) in 4.4.2 (CVE-2026-10644).

### Series 2 USART and SPI compatibles (migration-4.1)

Use `silabs,usart-uart` for Series 2 USART nodes and `silabs,gecko-usart` for Series 0 and 1. Replace `silabs,gecko-spi-usart` and `silabs,gecko-spi-eusart` with `silabs,usart-spi` and `silabs,eusart-spi`.

### SPI chip-select timing

**4.3.0 — SPI chip-select timing.**

Move chip-select timing into the SPI device node using `spi-cs-setup-delay-ns` and `spi-cs-hold-delay-ns`. Drop the deprecated third argument to `SPI_CONFIG_DT`, `SPI_CONFIG_DT_INST`, `SPI_DT_SPEC_GET`, and `SPI_DT_SPEC_INST_GET`, and the deprecated second argument to `SPI_CS_CONTROL_INIT`.

**migration-4.3 — SPI instance chip-select initializer.**

Drop the delay argument from `SPI_CS_CONTROL_INIT_INST` calls.

### STM32 bxCAN filter IDs (4.4.2)

With split filter banks on STM32 bxCAN, the maximum filter ID is relative to the controller's own filter range.

### STM32 SPI NSS and pin slew rate (migration-4.4)

STM32 SPI replaces `CONFIG_SPI_STM32_USE_HW_SS` with per-instance Devicetree selection, using software NSS with `cs-gpios` or `st,soft-nss` and hardware NSS when both are absent. SPI pinctrl now defaults to `very-high-speed` slew rate, which boards can override.

### UART interrupt-driven transmit readiness

**migration-4.0 — UART interrupt-driven transmit readiness.**

Check `uart_irq_tx_ready(dev) > 0` where code previously checked for exactly 1. A positive result is now a lower bound on the number of bytes `uart_fifo_fill()` can accept without truncation.

**migration-4.4 — PL011 receive errors.**

Check PL011 receive errors through the UART error-checking API because polling reads no longer check the receive status register.

## Power, memory, and miscellaneous hardware

### AXP192 and AXP2101 MFD configuration (migration-4.3)

Replace `CONFIG_MFD_AXP192_AXP2101` with `CONFIG_MFD_AXP192` for AXP192 or `CONFIG_MFD_AXP2101` for AXP2101.

### ESP32 PSRAM compatibility (4.4.2)

ESP32-S3 can boot with both `CONFIG_ESP32_WIFI_NET_ALLOC_SPIRAM=y` and `CONFIG_SPI=y`. The release also fixes PSRAM Wi-Fi heap mapping on ESP32-C5 and ESP32-S3, and restores runtime flash erase and write on ESP32-S3 with octal PSRAM.

### FlexRAM public header and identifiers (migration-4.2)

Include `<zephyr/drivers/misc/flexram/nxp_flexram.h>` and remove CMake include paths added for the old private header. Migrate C identifiers from `memc_flexram_*` to `flexram_*` and Kconfig symbols from `CONFIG_MEMC_FLEXRAM_*` to `CONFIG_FLEXRAM_*`.

### Hardware spinlocks across cores (4.4.0-update-2-2)

Use the `nxp,sema42` Devicetree binding for SEMA42 hardware locks. The `samples/drivers/hwspinlock` sample demonstrates cross-core synchronization with the HWSPINLOCK and MBOX APIs. [Binding](https://docs.zephyrproject.org/4.4.0/build/dts/api/bindings/hwspinlock/nxp%2Csema42.html#std-dtcompatible-nxp-sema42) · [Sample](https://docs.zephyrproject.org/4.4.0/samples/drivers/hwspinlock/README.html#hwspinlock)

### nPM13xx public headers and Kconfig (migration-4.2)

Replace `NPM1300` with `NPM13XX` in GPIO, LED, MFD, regulator, watchdog, and charger Kconfig symbols, including initialization priorities, and update the C identifiers from the migrated headers. The new headers under `zephyr/` are `dt-bindings/gpio/nordic-npm13xx-gpio.h`, `dt-bindings/regulator/npm13xx.h`, `drivers/mfd/npm13xx.h`, and `drivers/sensor/npm13xx_charger.h`.

### nRF52 and nRF53 DC/DC regulator settings (migration-4.0)

Move `CONFIG_SOC_DCDC_NRF52X*` and `CONFIG_SOC_DCDC_NRF53X*` settings to the regulator nodes. Set `regulator-initial-mode = <NRF5X_REG_MODE_DCDC>;` on the applicable nRF52 REG/REG1 or nRF53 `vregmain` and `vregradio` nodes, and set `status = "okay";` on `reg0` or `vregh` to enable the respective high-voltage regulator.

### STM32 external memory sizing (migration-4.2)

Put the address mapping in the SoC's xSPI, oSPI, or qSPI controller node and specify capacity in bits on the memory node. For example, replace `reg = <0x70000000 DT_SIZE_M(64)>;` on a 512-Mbit flash device with these properties.

```dts
reg = <0>;
size = <DT_SIZE_M(512)>;
```

### STM32 power supply and DTCM (migration-4.4)

Replace the removed `CONFIG_POWER_SUPPLY_*` Kconfigs with supply properties on the appropriate `st,stm32h7-pwr`, `st,stm32h7rs-pwr`, or `st,stm32-dualreg-pwr` node. Rename `/chosen/zephyr,ccm` to `/chosen/zephyr,dtcm` and use `__dtcm_{data,bss,noinit}_section` before the `__ccm_*` aliases are removed in 4.5.

### STM32 PSRAM refresh (migration-4.4)

Set `st,refresh` in memory clock cycles on `st,stm32-xspi-psram` and `st,stm32-ospi-psram` nodes. The previous implicit values were 320 and 129 cycles respectively.

### STM32U5 power scaling (4.4.0)

Set `voltage-scale` on a `st,stm32u5-pwr` node to select the voltage scale manually, for example when running USB at a lower system clock frequency.

## Sensors and GNSS

### Biometrics drivers (4.4.0)

The Biometrics API supports sensors such as fingerprint readers. See `fingerprint-sensor` for usage or use the `zephyr,biometrics-emul` compatible in tests.

### GPIO tachometer (4.3.0-update-2-2)

Use `compatible = "zephyr,tach-gpio";` for a tachometer with a GPIO pulse input. [Devicetree binding](https://docs.zephyrproject.org/4.3.0/build/dts/api/bindings/tach/zephyr%2Ctach-gpio.html#std-dtcompatible-zephyr-tach-gpio)

### ICM42688 sensor compatible (migration-4.3)

List both compatibles on ICM42688 nodes using `compatible = "invensense,icm42688", "invensense,icm4268x";`.

### MS5837 pressure sensor bindings

**4.2.0 — MS5837 pressure sensor bindings.**

Replace `meas,ms5837` with `meas,ms5837-30ba` or `meas,ms5837-02ba` to match the fitted sensor.

**4.2.0-guide — MS5837 variant enablement.**

When selecting an MS5837 sensor variant in an overlay, explicitly enable its node with `status = "okay";`.

### PSI5 sensor interface (4.2.0-update-2)

Use the `nxp,s32-psi5` compatible for S32 PSI5 hardware. See `samples/drivers/psi5` for an example of using the driver.

### Renamed sensor compatibles (migration-4.1)

Replace `we,wsen-pads` with `we,wsen-pads-2511020213301`, `we,wsen-pdus` with `we,wsen-pdus-25131308XXXXX`, `we,wsen-tids` with `we,wsen-tids-2521020222501`, and `invensense,icp10125` with `invensense,icp101xx`.

### Sensor FIFO streaming

**4.1.0-update-2 — Asynchronous sensor FIFO processing.**

Use `SENSOR_TRIG_FIFO_WATERMARK` to trigger streaming of accelerometer, gyroscope, and temperature FIFO frames as shown in `samples/sensor/stream_fifo`. The `samples/subsys/rtio/sensor_batch_processing` sample demonstrates asynchronous batch processing with RTIO.

**4.4.0-update-2-2 — Renamed sensor streaming samples.**

Update build paths from `samples/sensor/stream_fifo` to `samples/sensor/6dof_fifo_stream` and from `samples/sensor/accel_polling` to `samples/sensor/accel_stream`. [FIFO sample](https://docs.zephyrproject.org/4.4.0/samples/sensor/6dof_fifo_stream/README.html#6dof_fifo_stream) · [Accelerometer sample](https://docs.zephyrproject.org/4.4.0/samples/sensor/accel_stream/README.html#accel_stream)

### Sensor gain, resolution, and streaming (4.0.0-update-2)

The sensor API adds `SENSOR_ATTR_GAIN` and `SENSOR_ATTR_RESOLUTION`. ADXL345, ADXL362, and ADXL372 support RTIO sensor streaming.

### SENT sensor interface (4.2.0-update-2)

Use the `nxp,s32-sent` compatible for S32 Single Edge Nibble Transmission hardware. See `samples/drivers/sent` for an example of using the driver.

### TMP11x and LTRF216A sensor bindings

**migration-4.2 — TMP11x and LTRF216A sensor bindings.**

Replace `ti,tmp116` with `ti,tmp11x` and `ti,tmp116-eeprom` with `ti,tmp11x-eeprom`. Replace `ltr,f216a` with `liteon,ltrf216a` and update Kconfig references from `DT_HAS_LTR_F216A_ENABLED` to `DT_HAS_LITEON_LTRF216A_ENABLED`.

**4.2.0-guide — TMP117 and TMP119 Devicetree support.**

Use `ti,tmp11x` for TMP117 and TMP119 sensor nodes and `ti,tmp11x-eeprom` for their EEPROM nodes.

### u-blox GNSS driver (migration-4.0)

Switch the M10 driver's compatible and Kconfig selection to `u-blox,m8` and `CONFIG_GNSS_U_BLOX_M8` for M8 hardware. Remove calls to `gnss_set_periodic_config()` and `gnss_get_periodic_config()`, which have been removed from the GNSS API.

### WSEN-ITDS accelerometer binding (migration-4.2)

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
