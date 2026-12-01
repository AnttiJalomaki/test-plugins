# Devicetree and Hardware Description

Guidance is grouped by task. Parenthetical batch identifiers scope each change;
retain that scope when applying a migration or interpreting a default.

## Binding syntax, macros, and include paths

### Devicetree binding defaults

(4.4.0)

Zephyr 4.4 rejects binding defaults for `status`, `#address-cells`, and `#size-cells`. Move the required values into the affected Devicetree nodes.

### Devicetree binding include filenames

(4.2.0-guide)

Update out-of-tree binding `include:` references to `cirrus,cs43l22.yaml` and `andestech,atcspi200.yaml` where applicable. For DMA controller binding includes using the `xilinx` prefix, use the filename matching the full compatible string with its `xlnx` prefix.

### Devicetree boolean properties across driver instances

(4.1.0-update-2)

Use `DT_ANY_INST_HAS_BOOL_STATUS_OKAY(wakeup_source)` in a preprocessor condition to include driver code when at least one enabled instance of `DT_DRV_COMPAT` sets `wakeup-source`.

### Devicetree enum-array checks

(migration-4.2)

`DT_ENUM_HAS_VALUE` and `DT_INST_ENUM_HAS_VALUE` now test every element of an array property. Check the first element explicitly if your code depends on first-element semantics.

### Devicetree include paths

(migration-4.2)

Drop `common/` from includes of vendor- and architecture-specific DTS files that moved out of `dts/common`. For Series 2 SoC files, move the include from `<silabs/some_soc.dtsi>` into the matching family directory under `silabs/`, for example `<silabs/xg24/some_soc.dtsi>`.

### Devicetree nexus maps and integer unit addresses

(4.4.0)

Devicetree now supports nexus nodes and specifier mappings through `*-map` properties. Look up a child by its numeric unit address with `DT_CHILD_BY_UNIT_ADDR_INT` or `DT_INST_CHILD_BY_UNIT_ADDR_INT`.

### Devicetree power domain and driver bindings

(4.0.0)

Use `power-domains` in place of `power-domain`, provide `#power-domain-cells` on the provider, and use `power-domain-names` to name consumer entries. Replace `litex,eth0` with `litex,liteeth`, `litex,uart0` with `litex,uart`, `nxp,iap-msf1` with `nxp,msf1`, and `microchip,mcp9808` with `jedec,jc-42.4-temp`.

### Devicetree property migrations

(migration-4.2)

Run `scripts/utils/migrate_bindings_style.py` to migrate local bindings to hyphenated names. Update existing overlays that use the underscore forms of these affected properties.

- DAI: `dai-id`, `afe-name`, `agent-disable`, `ch-num`, `mono-invert`, `quad-ch`, `int-odd`.
- DMA: `nxp,a-on`, `dma-channels`.
- eSPI: `io-girq`, `vw-girqs`, `pc-girq`, `poll-timeout`, `poll-interval`, `consec-rd-timeout`, `sus-chk-delay`, `sus-rsm-interval`.
- SPI: `chip-select`.

### Devicetree register iteration

(4.4.0)

Iterate a node's `reg` entries with `DT_FOREACH_REG`, `DT_FOREACH_REG_SEP`, `DT_FOREACH_REG_VARGS`, or `DT_FOREACH_REG_SEP_VARGS`, and use the matching `DT_INST_FOREACH_REG*` forms in instance-based drivers.

### Devicetree register literals and property enums

(4.0.0)

`DT_*_REG_ADDR` expands to an unsigned C literal with a `U` suffix. Bindings can define enums for `string-array` and `array` properties, and `DT_ENUM_IDX_BY_IDX` gives the enum index for a selected element.

(migration-4.0)

Use the `DT_REG_ADDR_RAW` variants when an address is used as a Devicetree index. `DT_REG_SIZE` and its variants now emit unsigned C literals with a `U` suffix, and only the address macros provide raw variants.

### Devicetree status values

(4.3.0)

Replace `status = "ok";` with `status = "okay";` for enabled nodes. The base binding no longer accepts `"ok"`.

### Interrupt controller sizing

(4.4.0)

Use the Kconfig preprocessor function `dt_highest_controller_irq_number` to derive the highest interrupt number for a controller from Devicetree.

### NXP SoC includes

(4.4.0)

Update out-of-tree references to NXP SoC DTSI files to use the new family-specific subdirectories under `dts/arm/nxp`.

### Renamed Devicetree properties

(migration-4.1)

Replace the underscore forms in affected bindings with `freqs-mhz`, `cg-reg`, `pll-ctrl-reg`, `primary-source`, `secondary-source`, `filter-count`, `filter-period`, `clock-div8`, `pclk-pol`, `data-cmd-gpios`, `voltage-reference`, `power-down-mode`, `pin-mask`, `pinmux-mask`, `vbatts-pins`, `bit-per-gpio`, `off-val`, `on-val`, `num-locks`, `port-sel`, `fifo-depth`, `max-curr-opt`, `power-delay-ms`, `max-current-330`, `ticks-us`, and `phy-handle`.

### Renamed peripheral compatibles

(migration-4.1)

- Migrate `nxp,kinetis-adc12` to `nxp,adc12`, `nxp,imx-lpi2c` to `nxp,lpi2c`, `nxp,kinetis-ftm-pwm` to `nxp,ftm-pwm`, `nxp,kinetis-lpuart` to `nxp,lpuart`, `nxp,imx-lpspi` to `nxp,lpspi`, `nxp,kinetis-dspi` to `nxp,dspi`, `nxp,kinetis-rtc` to `nxp,rtc`, `nxp,kinetis-ftm` to `nxp,ftm`, and `nxp,kinetis-wdog32` to `nxp,wdog32`.
- Use `nxp,port-pinctrl` and `nxp,port-pinmux` in place of `nxp,kinetis-pinctrl` and `nxp,kinetis-pinmux`. Replace `nxp,kinetis-mpu` with `nxp,sysmpu` and `CONFIG_CPU_HAS_NXP_MPU` with `CONFIG_CPU_HAS_NXP_SYSMPU`.
- Replace `renesas,ra8-pwm` with `renesas,ra-pwm` and `ti,ads114s0x-gpio` with `ti,ads1x4s0x-gpio`.

## Board trees, connectors, and pin control

### Arduino Nano connector binding

(migration-4.2)

Replace `arduino-nano-header-r3` with `arduino-nano-header` in custom Devicetrees.

### External I2C connectors

(4.2.0)

Reference `&zephyr_i2c` in shield overlays for external I2C modules. The shared Devicetree label lets the same overlay work across compatible Qwiic, Stemma, and Grove connectors.

### nPM1300 regulator GPIO cells

(migration-4.2)

On BUCK and LDO nodes, supply a pin and flags as an integer array. An `enable-gpios` entry for active-low PMIC pin 3 becomes the following property, which works without a separate enabled PMIC GPIO node.

```dts
enable-gpio-config = <3 GPIO_ACTIVE_LOW>;
```

### nRF52 and nRF53 DC/DC regulator settings

(migration-4.0)

Move `CONFIG_SOC_DCDC_NRF52X*` and `CONFIG_SOC_DCDC_NRF53X*` settings to the regulator nodes. Set `regulator-initial-mode = <NRF5X_REG_MODE_DCDC>;` on the applicable nRF52 REG/REG1 or nRF53 `vregmain` and `vregradio` nodes, and set `status = "okay";` on `reg0` or `vregh` to enable the respective high-voltage regulator.

### nRF53 crystal load capacitors

(migration-4.0)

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

### RA4M1 FSP Devicetree

(migration-4.2)

Rebase Arduino Uno R4 Minima, Uno R4 WiFi, and `mikroe_clicker_ra4m1` overlays on the FSP-based board trees. Replace `renesas,ra-gpio`, `renesas,ra-uart-sci`, `renesas,ra-pinctrl`, and `renesas,ra-clock-generation-circuit` with `renesas,ra-gpio-ioport`, `renesas,ra-sci-uart`, `renesas,ra-pinctrl-pfs`, and `renesas,ra-cgc-pclk-block`, respectively, and remove references to the retired `renesas,ra-interrupt-controller-unit` binding.

### Series 2 pin control

(migration-4.1)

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

### STM32 power supply and DTCM

(migration-4.4)

Replace the removed `CONFIG_POWER_SUPPLY_*` Kconfigs with supply properties on the appropriate `st,stm32h7-pwr`, `st,stm32h7rs-pwr`, or `st,stm32-dualreg-pwr` node. Rename `/chosen/zephyr,ccm` to `/chosen/zephyr,dtcm` and use `__dtcm_{data,bss,noinit}_section` before the `__ccm_*` aliases are removed in 4.5.

## Clock sources and configuration

### Clock binding properties

(migration-4.4)

Bouffalo clock nodes now use the generic `bflb,root-clk`, `bflb,pll`, and `bflb,flash-clk` compatibles for root, PLL, and flash clocks. Remove `resource-type`, `resource-instance`, and `resource-channel` from `infineon,peri-div` nodes.

### RISC-V clock frequency from Devicetree

(migration-4.2)

Set `timebase-frequency` on the `/cpus` node to supply `CONFIG_SYS_CLOCK_HW_CYCLES_PER_SEC` from Devicetree.

### RISC-V machine timer binding

(migration-4.2)

Migrate the Andes, NEORV32, Telink, lowRISC, Nios V, and SCR machine timer compatibles to `riscv,machine-timer`. List both `mtime` and `mtimecmp` register ranges explicitly and match them one-to-one with the required `reg-names`.

```dts
mtimer: timer@d1000000 {
    compatible = "riscv,machine-timer";
    interrupts-extended = <&cpu0_intc 7>;
    reg = <0xd1000000 0x8>, <0xd1000008 0x8>;
    reg-names = "mtime", "mtimecmp";
};
```

### Silicon Labs Series 2 clock initialization

(4.0.0-update-2)

Series 2 SoCs take oscillator, clock, and DC/DC converter configuration from Devicetree at startup. The default OS timer is the sleeptimer, with the `silabs,gecko-stimer` binding.

### STM32 ADC asynchronous clocks

(migration-4.0)

Explicitly specify a domain clock in the ADC node when using `st,adc-clock-source = <ASYNC>;`.

### STM32 ADC clocks and prescalers

(migration-4.3)

STM32 ADC nodes now require one `clock-names` entry for each entry in `clocks`. Use `adcx` for the register clock, `adc-ker` for the kernel source, and `adc-pre` for the RCC prescaler. On STM32F1 and F3, move `adc-prescaler`, `adc12-prescaler`, or `adc34-prescaler` settings from the removed `st,stm32f1-rcc` and `st,stm32f3-rcc` bindings to an additional ADC clock entry named `adc-pre`.

### STM32 ADC property types

(migration-4.1)

Use string values for `st,adc-sequencer` and `st,adc-clock-source` in Devicetree.

### STM32 clock, pin control, and flashing defaults

(4.0.0)

Configure MCO through Devicetree as shown by `samples/boards/st/mco`. STM32 enables `CONFIG_CLOCK_CONTROL` at the family level, drivers select `CONFIG_PINCTRL` as needed, and STM32CubeProgrammer is the default flashing runner on STM32 reference boards.

### STM32 HSE clock frequency and migration scope

(migration-4.3)

Set `clock-frequency` on the enabled `&clk_hse` Devicetree node instead of setting `CONFIG_CLOCK_STM32_HSE_CLOCK` directly. The symbol is now derived from that node and is undefined when the node is disabled.

(4.3.0-guide)

The `CONFIG_CLOCK_STM32_HSE_CLOCK` migration affects STM32 MPU boards. STM32 MCU boards already take their HSE frequency from Devicetree.

### STM32 LPTIM clock source

(4.3.0)

Remove `CONFIG_STM32_LPTIM_CLOCK_LSI` and `CONFIG_STM32_LPTIM_CLOCK_LSE` from Kconfig fragments. Select the LPTIM clock source in Devicetree.

### STM32 MCO configuration

(migration-4.1)

Remove Kconfig settings for the MCO clock source and prescaler. Zephyr now reads both settings exclusively from Devicetree.

### STM32 PLL bindings

(migration-4.4)

Use `st,stm32fx-pll-clock` for the merged STM32F2x/F4x/F7x PLL variants and rename `div-divq` and `div-divr` to `post-div-q` and `post-div-r`, setting the corresponding post-divider when `div-q` or `div-r` is used on applicable SoCs. For STM32L4x, replace `st,stm32l4-pllsai-clock` with `st,stm32l4-pll-clock` and rename `div-divr` to `post-div-r`.

### STM32H7 fractional PLL configuration

(4.0.0-update-2)

The `st,stm32h7-pll-clock` Devicetree binding supports configuring the PLL's fractional divider value (FRACN).

## Memory maps and interrupt configuration

### Mapped code partition configuration

(migration-4.4)

With a mapped `zephyr,code-partition`, remove `CONFIG_FLASH_LOAD_OFFSET` and `CONFIG_FLASH_LOAD_SIZE` and use nested mapped partitions with Devicetree `ranges` for subpartitions. Board targets that still use a fixed code partition set `CONFIG_FLASH_CODE_PARTITION_USING_FIXED_PARTITIONS`.

### Memory-mapped partitions

(4.4.0)

Use the new `zephyr,mapped-partition` binding and its partition APIs for memory-mapped flash partitions. This is the successor to `fixed-partitions` for that layout.

### NXP FlexSPI NOR topology

(migration-4.4)

Use an `nxp,imx-flexspi-nor` controller node named `flash-controller@0` with `ranges` and a `soc-nv-flash` child that owns `erase-block-size`, `write-block-size`, and the partitions. Point `zephyr,flash` to the child and `zephyr,flash-controller` to the controller.

### RISC-V ISA configuration

(migration-4.4)

Provide a RISC-V CPU node and put the ISA base and extensions in `riscv,isa-base` and `riscv,isa-extensions` in place of `riscv,isa` or SoC Kconfig selections. Replace `CONFIG_SOC_CV64A6_IMAFDC` or `CONFIG_SOC_CV64A6_IMAC` with `CONFIG_SOC_CV64A6`, and migrate AE350's `CONFIG_{RV32I_CPU,RV32E_CPU,RV64I_CPU,NO_FPU,SINGLE_PRECISION_FPU,DOUBLE_PRECISION_FPU}` settings to the CPU node.

### STM32 custom interrupt sizing

(migration-4.4)

STM32 derives `CONFIG_NUM_IRQS` from enabled Devicetree devices. Set it explicitly high enough to cover any custom `IRQ_CONNECT()` entries outside the derived range.

### STM32 external memory sizing

(migration-4.2)

Put the address mapping in the SoC's xSPI, oSPI, or qSPI controller node and specify capacity in bits on the memory node. For example, replace `reg = <0x70000000 DT_SIZE_M(64)>;` on a 512-Mbit flash device with these properties.

```dts
reg = <0>;
size = <DT_SIZE_M(512)>;
```

### STM32 PSRAM refresh

(migration-4.4)

Set `st,refresh` in memory clock cycles on `st,stm32-xspi-psram` and `st,stm32-ospi-psram` nodes. The previous implicit values were 320 and 129 cycles respectively.

### SweRV interrupt controller

(migration-4.4)

Replace the `swerv,pic` compatible with `cdns,swerv-pic`.
