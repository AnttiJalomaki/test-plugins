# Builds, Boards, Flashing, and Testing

## Contents

- [Board targets and SoC migrations](#board-targets-and-soc-migrations)
- [Build configuration, toolchains, and generated artifacts](#build-configuration-toolchains-and-generated-artifacts)
- [Documentation tools](#documentation-tools)
- [Flashing, signing, and debug runners](#flashing-signing-and-debug-runners)
- [Release support and maintenance](#release-support-and-maintenance)
- [Simulation and emulation](#simulation-and-emulation)
- [Testing and CI](#testing-and-ci)

## Board targets and SoC migrations

### Board metadata and qualifiers (migration-4.4)

Add `full_name` to each new board entry in `board.yml`. CMake's `BOARD_QUALIFIERS` now omits the leading slash, so use `${BOARD}/${BOARD_QUALIFIERS}` when constructing a qualified target.

### Board target migrations (4.0.0)

Use `mps3/corstone300/an547` or `mps3/corstone300/an547/ns` in place of `mps3/an547` or `mps3/an547/ns`, and use `phyboard_pollux` and `phyboard_polis` in place of `mimx8mp_phyboard_pollux` and `mimx8mm_phyboard_polis`. Replace `nrf54l15pdk` with `nrf54l15dk_nrf54l15`, remove `google_kukui` from build matrices, and use silicon cut 2.0 for S32Z270.

### ESP32 DevKitC board target (migration-4.2)

Use `esp32_devkitc` in place of `esp32_devkitc_wroom` and `esp32_devkitc_wrover`. Select the module-specific settings in Kconfig.

### ESP32-C6 low-power core (4.2.0-update-2)

The samples in `samples/boards/espressif/ulp/lp_core` show how to debug the ESP32-C6 LP core, use its LP UART, and interrupt it from the HP core.

### Hardware Model v1 removal

**4.1.0 — HWMv1 board aliases.**

Aliases deprecated in 3.7 have been removed. Update build commands and test configurations to use the current hardware-model board targets.

**migration-4.2 — Hardware Model v1 removal.**

Migrate out-of-tree HWMv1 boards and SoCs to HWMv2 before building with Zephyr 4.2.

### M5Stack Fire Grove UART (migration-4.4)

The `m5stack_fire` UART1 pin mapping moves from GPIO32/GPIO33 to GPIO16/GPIO17 for Grove PORT.C.

### NEORV32 board and processor (migration-4.2)

Update the NEORV32 processor implementation to version 1.11.6 and replace the old `neorv32` board target with `neorv32/neorv32/up5kdemo`.

### nRF54 PDK target removals (4.3.0)

Switch `nrf54l20pdk` builds to `nrf54lm20dk`. The emulator-only `nrf54l09pdk` target has also been removed.

### NXP board compile definitions (migration-4.4)

If downstream code still needs `BOARD_FLASH_SIZE` or the RT11xx board-local `XIP_EXTERNAL_FLASH`, `USE_HYPERRAM`, and `XIP_BOOT_HEADER_XMCD_ENABLE` definitions, supply them in that target's CMake configuration. Use the boot-header Kconfig options on RTxxx and RTxxxx evaluation boards in place of board-wide `BOOT_HEADER_ENABLE`, `XIP_BOOT_HEADER_ENABLE`, and `XIP_BOOT_HEADER_DCD_ENABLE` compile definitions.

### Raspberry Pi RP2040 SoC selection (migration-4.1)

Replace `CONFIG_SOC_SERIES_RP2XXX` with `CONFIG_SOC_SERIES_RP2040`.

### Renamed board targets

**migration-4.3 — Renamed board targets.**

Replace `frdm_mcxa166` with `frdm_mcxa346`, `frdm_mcxa276` with `frdm_mcxa266`, and `panb511evb` with `panb611evb` in build commands and board-specific configuration.

**migration-4.4 — Renamed board targets.**

Replace `ai_m62_12f`, `ai_wb2_12f`, and `it515xx_evb` with `ai_m62_12f_kit`, `ai_wb2_12f_kit`, and `it51xxx_evb` respectively. Use `ek_ra8t2/r7ka8t2lflcac/cm85` in place of `ek_ra8t2/r7ka8t2lfecac/cm85`.

### RW612 board compile definition (4.4.0-guide)

The `rd_rw612_bga` board stopped exporting `BOOT_HEADER_ENABLE`. Code that still depends on the macro must define it in its own CMake target.

### Silicon Labs SoC symbols and power states (migration-4.3)

Update references to affected Silicon Labs `CONFIG_SOC_*` symbols to the names without `PART_NUMBER`. Remove explicit Series 2 `em3` power states because oscillator requests now determine whether the SoC enters EM2 or EM3.

### SoC Kconfig names (migration-4.4)

Drop the final `X` from the Nordic `CONFIG_SOC_SERIES_NRF{51,52,53,54H,54L,91,92}X` names and drop `SIFIVE_FREEDOM_` from the SiFive FE300, FU500, and FU700 series symbols and their FE310, FU540, and FU740 SoC symbols. Replace `CONFIG_SOC_SERIES_CH32V00X` with `CONFIG_SOC_SERIES_QINGKE_V2C`.

### STM32F4 Discovery peripheral defaults (migration-4.1)

`stm32f4_disco` disables CAN1 and USART1 by default because their pin assignments conflict with I2C1, which controls the audio codec.

### STM32N6 TrustZone state (migration-4.4)

STM32N6 boards and projects must explicitly select `CONFIG_TRUSTED_EXECUTION_SECURE=y` or `CONFIG_TRUSTED_EXECUTION_NON_SECURE=y` according to the application's execution state.

### STM32N6570-DK boot variants (migration-4.2)

Build `stm32n6570_dk/stm32n657xx` with `--sysbuild` for a chainloaded application. Select `stm32n6570_dk/stm32n657xx/fsbl` to build an application that runs as the first-stage bootloader.

### Target migrations (4.2.0)

Use `arduino_uno_r4@minima` and `arduino_uno_r4@wifi` in place of `arduino_uno_r4_minima` and `arduino_uno_r4_wifi`. Use `esp32c6_devkitc/esp32c6/hpcore` and `xiao_esp32c6/esp32c6/hpcore` in place of the unqualified targets, and migrate `nucleo_wba52cg` builds to `nucleo_wba55cg`.

### TriCore and Hexagon targets (2026-10-zephyrproject-rtos-zephyr-release-notes)

Zephyr 4.5 adds the `tricore` architecture for AURIX microcontrollers and `hexagon` for Hexagon DSPs. [TriCore targets](https://docs.zephyrproject.org/latest/boards/index.html#arch=tricore) · [Hexagon targets](https://docs.zephyrproject.org/latest/boards/index.html#arch=hexagon)

### Weather Click shield bus selection (migration-4.1)

Replace the `mikroe_weather_click` shield with `mikroe_weather_click_i2c` or `mikroe_weather_click_spi` to match the wired bus.

## Build configuration, toolchains, and generated artifacts

### Application snippet roots (migration-4.4)

Zephyr no longer adds the application source directory to `SNIPPET_ROOT` automatically. Set `snippet_root` in `zephyr/module.yml` or add the directory in the application's CMake code before finding Zephyr.

```cmake
list(APPEND SNIPPET_ROOT "${CMAKE_CURRENT_SOURCE_DIR}")
```

### Build dashboard (4.4.0)

The build dashboard consolidates RAM and ROM footprint, Devicetree configuration, and subsystem initialization levels in one report.

### Build diagnostics and footprint charts (4.3.0)

Use dtdoctor for Devicetree build errors and `west build -t traceconfig` in a configured build to inspect Kconfig symbol origins and final values. Interactive RAM and ROM footprint charts are available for inspecting application size.

### Build variant selection (migration-4.1)

The build-type feature has been removed. Migrate build variants to the file-suffix mechanism for application and sysbuild configuration.

### C layout constants in generated headers (4.4.0)

Use the CMake function `zephyr_constants_library()` to generate headers containing build-time constants derived from C structure layouts.

### CMSIS 6 for Cortex-M (migration-4.2)

Run `west update` before building Cortex-M targets to fetch CMSIS 6. Point custom module paths at `CONFIG_ZEPHYR_CMSIS_6_MODULE_DIR` in place of `CONFIG_ZEPHYR_CMSIS_MODULE_DIR` for Cortex-M builds. Cortex-A and Cortex-R builds use the original `cmsis` module.

### Devicetree changes refresh Kconfig (2026-10-zephyrproject-rtos-zephyr-release-notes)

In 4.3.2, changes to Devicetree inputs trigger regeneration of the Kconfig `.config` during incremental builds.

### EDT generation and firmware build controls (4.0.0)

Move the EDT arguments `--dts`, `--dtc-flags`, `--bindings-dirs`, `--dts-out`, `--edt-pickle-out`, `--vendor-prefixes`, and `--edtlib-Werror` from `EXTRA_GEN_DEFINES_ARGS` to `EXTRA_GEN_EDT_ARGS`. Build-time MCUboot signing calls `imgtool` directly, sysbuild exposes the `SB_CONFIG_MCUBOOT_MODE` choice with RAM-load support, and J-Link, pyOCD, and LinkServer can flash ELF files with `west flash`.

### Experimental Arm compiler support (4.1.0)

The `toolchain_iar_arm` toolchain can now build Zephyr applications. Support is experimental.

### Generated heap header dependencies (migration-4.4)

If an application CMake library that includes `<zephyr/kernel.h>` can compile before the generated `zephyr/heap_constants.h` exists, give that library an explicit dependency on `zephyr_generated_headers`.

```cmake
add_dependencies(my_app_library zephyr_generated_headers)
```

### Rust application support (4.1.0)

Rust application support is available through an optional Zephyr module with application samples.

### SDK 1.0 and C17

**4.4.0 — SDK 1.0 and C17.**

Zephyr 4.4 adds support for SDK 1.0, including its experimental Clang/LLVM toolchain, and raises the default minimum C standard to C17.

**migration-4.4 — Build prerequisites.**

Upgrade to Python 3.12 or later and Zephyr SDK 1.0.0 or later. A toolchain without C17 support can still select the deprecated `CONFIG_STD_C99` or `CONFIG_STD_C11`.

### SPDX build SBOMs

**4.4.2 — Windows SPDX generation.**

`west spdx` supports Windows applications on a different drive from the Zephyr tree.

**2026-10-zephyrproject-rtos-zephyr-release-notes — SPDX 3 build SBOMs.**

`west spdx` supports SPDX 3 SBOMs that record the build profile, linked prebuilt libraries, and package identifiers used to match dependencies against vulnerability reports. [Build profile](https://docs.zephyrproject.org/latest/develop/west/zephyr-cmds.html#west-spdx-build-profile) · [Prebuilt libraries](https://docs.zephyrproject.org/latest/develop/west/zephyr-cmds.html#west-spdx-blobs) · [Package identifiers](https://docs.zephyrproject.org/latest/develop/west/zephyr-cmds.html#west-spdx-package-id)

### STM32WBA Bluetooth blobs (migration-4.0)

Run `west blobs fetch hal_stm32` in place of `west blobs fetch stm32` when preparing to build Bluetooth LE applications for STM32WBA.

### Sysbuild variants and merged HEX (4.4.0)

Use experimental `ExternalZephyrVariantProject_Add()` to derive a variant image from an existing image in the same build. Set `SB_CONFIG_MERGED_HEX_FILES=y` in the sysbuild configuration to generate merged HEX output.

### West board completion (migration-4.4)

Regenerate shell completions with `west completion` to complete board revisions as part of board targets.

## Documentation tools

### Board hardware feature documentation (4.1.0)

Use the `zephyr:board-supported-hw` Sphinx directive to generate a supported-hardware list in board documentation. The interactive board catalog can now filter boards by supported hardware features.

### Live documentation builds (4.0.0-update-2)

Use `make html-live` or `make html-live-fast` to serve the generated documentation locally and rebuild it when an input `.rst` file changes.

## Flashing, signing, and debug runners

### BOSSA flash erasure (migration-4.1)

The `bossac` runner defaults to flashing without a full erase. Run `west flash --erase` when you need a full erase.

### nRF flashing defaults

**migration-4.1 — nRF reset and external flash erasure.**

`west flash` now uses a system reset by default on nRF52. Use `west flash --pinreset` to keep pin reset. For external flash on nRF52 and nRF53, both the `nrfjprog` and `nrfutil` backends honor the presence or absence of `--erase`.

**migration-4.2 — nRF flashing defaults.**

Boards that previously defaulted to `nrfjprog` now require `nrfutil` for the default flash command. Use `west flash -r nrfjprog` to select the old runner, or use `west flash --erase-mode ranges` on nRF54L to restore erasure of the written ranges, since the nRF54L default preserves internal storage outside the writes and performs no erase.

**4.2.0-guide — nRF54L range erase granularity.**

Range erase on nRF54L uses emulated 4 KiB pages. Keep persistent data outside any erase page touched by a firmware write when flashing with range erase.

### OpenOCD flash file selection

**migration-4.4 — OpenOCD flash file selection.**

Replace the OpenOCD runner's `--use-hex`, `--use-elf`, and `--use-bin` options with `--file-type=hex`, `--file-type=elf`, or `--file-type=bin`. Hex remains the default, and `--file` takes a custom path while `--file-type` alone selects a build artifact.

**4.4.0-guide — OpenOCD runner deprecation warnings.**

Board CMake files that pass `--use-hex`, `--use-elf`, or `--use-bin` to the OpenOCD runner emit a deprecation warning in 4.4.

### probe-rs flash runner (4.0.0-update-2)

Select the new runner with `west flash --runner probe-rs` on boards that support it.

### STM32 board flash layout changes (migration-4.3)

The TF-M 2.2.1 layout for `b_u585i_iot02a//ns` expands partitions and moves secondary slots to external NOR, blocking firmware upgrades from older Zephyr images to 4.3. On `nucleo_h753zi`, the storage partition grows to two sectors, the scratch partition is removed, and partitions are reordered, so upgrades using the previous layout can fail.

### STM32 clock, pin control, and flashing defaults (4.0.0)

Configure MCO through Devicetree as shown by `samples/boards/st/mco`. STM32 enables `CONFIG_CLOCK_CONTROL` at the family level, drivers select `CONFIG_PINCTRL` as needed, and STM32CubeProgrammer is the default flashing runner on STM32 reference boards.

### STM32 OpenOCD transport

**migration-4.2 — STM32 OpenOCD board include.**

Include `openocd-stm32.board.cmake` in STM32 board definitions in place of `openocd.board.cmake` to pick up STM32-specific programming settings such as the mass-erase command.

**migration-4.3 — STM32 OpenOCD transport.**

With OpenOCD newer than 0.12.0, update ST-Link firmware older than v2j24 if it fails to connect with the new STM32 board scripts. If the adapter firmware cannot be updated, select the legacy transport in the board's OpenOCD script.

```tcl
source [find interface/stlink-hla.cfg]
transport select hla_swd
```

**4.3.0-guide — STM32 OpenOCD compatibility.**

The updated STM32 board scripts still support OpenOCD 0.12.0 and older.

## Release support and maintenance

### Branch end-of-life dates (release-index)

The release index lists end-of-life dates of 2026-10-15 for 4.3.0, 2027-04-12 for 4.4.0, and 2029-07-27 for 3.7.0 (LTS3). [Supported releases](https://docs.zephyrproject.org/latest/releases/index.html#supported-releases)

### Release cadence and LTS roadmap (release-index)

Starting with Zephyr 4.4, major releases target April and October, and maintenance releases ship as significant fixes accumulate. The release index projects 4.5 for October 2026, 4.6 (LTS4) for April 2027, 5.0 for October 2027, and 5.4 (LTS5) for October 2029. [Release cadence](https://docs.zephyrproject.org/latest/releases/index.html#transitioning-to-the-new-release-cadence)

### Release support windows (release-index)

Regular stable releases receive support for two release cycles, about one year. LTS releases arrive every 2.5 to 3 years and are maintained on independent branches for about five years. [LTS maintenance](https://docs.zephyrproject.org/latest/releases/index.html#long-term-support-and-maintenance)

### Security backports (release-index)

Zephyr backports or submits each security fix to the supported LTS release and the two most recent releases. Security maintenance ends at end of life. [Security fixes](https://docs.zephyrproject.org/latest/releases/index.html#security-fixes) · [End-of-life releases](https://docs.zephyrproject.org/latest/releases/index.html#end-of-life-releases)

### Zephyr 4.5 support deadline (2026-10-zephyrproject-rtos-zephyr-release-notes)

The Zephyr 4.5 release is supported until October 28, 2027. [4.5.0 release lifecycle](https://github.com/zephyrproject-rtos/zephyr/releases/tag/v4.5.0)

## Simulation and emulation

### Host-backed native simulator peripherals (2026-10-zephyrproject-rtos-zephyr-release-notes)

`native_sim` can use host-backed Wi-Fi, audio, video, and LEDs, and can mount host directories. [Native simulator peripherals](https://docs.zephyrproject.org/latest/boards/native/native_sim/doc/index.html#native-sim-peripherals)

### Native PTY UART configuration

**4.2.0-update-2 — Host pseudo-terminal UART.**

Use `zephyr,native-pty-uart` in a `native_sim` Devicetree to connect a simulated UART to a host pseudo-terminal.

**migration-4.2 — Native PTY UART configuration.**

Migrate `CONFIG_UART_NATIVE_POSIX` and its related options to `CONFIG_UART_NATIVE_PTY`, `CONFIG_NATIVE_UART_0` to `CONFIG_UART_NATIVE_PTY_0`, and `CONFIG_NATIVE_UART_AUTOATTACH_DEFAULT_CMD` to `CONFIG_UART_NATIVE_PTY_AUTOATTACH_DEFAULT_CMD`. Select process stdin/stdout at runtime with `--<uart_name>_stdinout` and instantiate a Devicetree node per UART in place of `CONFIG_UART_NATIVE_POSIX_PORT_1_ENABLE`. Drop `CONFIG_UART_NATIVE_WAIT_PTS_READY_ENABLE`, since waiting for the PTY is automatic.

**4.2.0-guide — Native UART Devicetree deprecation.**

Replace the deprecated `zephyr,native-posix-uart` compatible with `zephyr,native-pty-uart` in simulator overlays.

### Native simulator compatibility (4.1.0)

`CONFIG_NATIVE_APPLICATION` is deprecated. On `native_sim`, `CONFIG_NATIVE_SIM_NATIVE_POSIX_COMPAT` is deprecated and now defaults to `n`.

### Native simulator device and Kconfig names (migration-4.2)

Use `CONFIG_NATIVE_SIM_SLOWDOWN_TO_REAL_TIME` and `zephyr,native-sim-cpu` in place of the `NATIVE_POSIX` slowdown option and `zephyr,native-posix-cpu`. Migrate simulated peripherals using the following mappings.

- Counter: `CONFIG_COUNTER_NATIVE_POSIX` → `CONFIG_COUNTER_NATIVE_SIM` and `zephyr,native-posix-counter` → `zephyr,native-sim-counter`.
- Entropy: `CONFIG_FAKE_ENTROPY_NATIVE_POSIX` → `CONFIG_FAKE_ENTROPY_NATIVE_SIM` and `zephyr,native-posix-rng` → `zephyr,native-sim-rng`.
- Ethernet: `CONFIG_ETH_NATIVE_POSIX` → `CONFIG_ETH_NATIVE_TAP`.
- Timer: `CONFIG_NATIVE_POSIX_TIMER` → `CONFIG_NATIVE_SIM_TIMER`.

### Native simulator FUSE (migration-4.4)

Host FUSE access on `native_sim` now defaults to libfuse 3. Use `CONFIG_FUSE_LIBRARY_VERSION` to select the version explicitly.

### OpenRISC (4.4.0)

Build an OpenRISC application for QEMU with `west build -b qemu_or1k` from the application directory.

### Out-of-tree native simulator boards (migration-4.1)

Migrate out-of-tree native boards to the `native_simulator` runner and remove code dependencies on `CONFIG_BOARD_NATIVE_POSIX`.

### QEMU VirtIO peripherals (2026-10-zephyrproject-rtos-zephyr-release-notes)

VirtIO drivers add block, input, GPIO, I2C, and SPI devices to supported QEMU targets. [VirtIO support](https://docs.zephyrproject.org/latest/hardware/virtualization/virtio.html#virtio)

### Renesas RX emulation (4.2.0)

Build for `qemu_rx` to run a Zephyr application on the newly supported Renesas RX architecture in QEMU.

### Simulator builds and displays (4.4.0)

`native_sim` targets can now be cross-compiled. QEMU display applications can use the `qemu,ramfb` framebuffer driver.

### Virtio networking and console (4.3.0-update-2)

Use `virtio,net` for a Virtio Ethernet device and `virtio,console` for a Virtio serial console in Devicetree.

### Virtio transports and entropy (4.2.0-update-2)

Describe Virtio transports in Devicetree with `virtio,mmio` or `virtio,pci`. The Virtio random-number device uses `virtio,device4`.

### Xtensa QEMU target (migration-4.0)

Replace the deprecated `qemu_xtensa` target with `qemu_xtensa/dc233c` in builds and test configurations.

## Testing and CI

### Cycle-count benchmarks (4.4.0)

The ztest benchmarking framework collects cycle measurements, compensates for measurement overhead, and reports statistics. See `ztest_benchmark` for usage.

### Hardening checks in CI (2026-10-zephyrproject-rtos-zephyr-release-notes)

Zephyr's hardening tool supports CI integration and associates its checks with CWE references. [Hardening tool](https://docs.zephyrproject.org/latest/security/hardening-tool.html#hardening)

### Network conformance tests (2026-10-zephyrproject-rtos-zephyr-release-notes)

The networking stack has TTCN-3 conformance suites. [TTCN-3 testing](https://docs.zephyrproject.org/latest/services/connectivity/networking/conformance/index.html#ttcn3-testing)

### Removed Twister section check (4.2.0)

Remove `--disable-unrecognized-section-test` from Twister commands. Twister dropped the check, so the former opt-out behavior now applies by default.

### Twister display harness (4.3.0)

Use the display harness to validate output on a physical screen. It captures frames with a USB camera and compares them with prerecorded visual fingerprints.

### Twister multi-device and toolchain selection

**2026-10-zephyrproject-rtos-zephyr-release-notes — Twister tests with multiple devices.**

Twister can run a test against multiple devices under test, allowing one scenario to exercise interactions between boards. [Multi-device testing](https://docs.zephyrproject.org/latest/develop/twister/index.html#twister-multi-duts-testing)

**2026-10-zephyrproject-rtos-zephyr-release-notes — Twister toolchain selection.**

Twister can build with multiple toolchains. [Toolchain selection](https://docs.zephyrproject.org/latest/develop/twister/index.html#twister-toolchain-selection)

### Twister power harness (4.2.0)

Use the power harness to measure the device under test's power consumption and check it against a configured tolerance.

### Twister YAML lists (4.1.0)

Convert space-separated lists in Twister configuration files to YAML sequences. Use `scripts/utils/twister_to_list.py` to convert existing files.

```yaml
tags: [sensor, smoke]
```

### Ztest case identifiers (4.1.0)

Twister uses `<test_scenario_name>.<ztest_suite_name>.<ztest_name>` in logs, `twister.json`, `testplan.json`, and `--sub-test` selectors. Pass `--no-detailed-test-id` to omit the scenario prefix from the case name.
