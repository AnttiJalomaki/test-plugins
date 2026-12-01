# Target-specific programming and attachment

## Espressif firmware and flash

### ESP32 application descriptors

(0.30.0) The default ESP32 bootloader supplied by espflash v4 requires an application descriptor in the firmware. For `esp-hal` firmware, add `esp_bootloader_esp_idf` to the project and include its application descriptor.

### ESP firmware compatibility checks

(0.31.0) probe-rs can check whether firmware is compatible with an ESP chip. It also checks for the application descriptor required by the ESP-IDF bootloader.

### ESP-IDF application partition

(0.28.0) Use the `idf-target-app-partition` option to select the ESP-IDF application partition to flash.

### ESP-IDF flash image settings

(0.31.0) Use `--idf-flash-freq` and `--idf-flash-mode` to set the flash frequency and mode for ESP-IDF images.

### ESP32-S2 erasure

(0.27.0) `probe-rs erase` now works on the ESP32-S2.

### ESP32-S3 flashing

(0.31.0) probe-rs can program blank ESP32-S3 devices and supports ESP32-S3 devices with octal flash.

## Nordic target selection and unlock

### Shared nRF9120 target

(0.28.0) The `nRF9120` target definition covers nRF9161, nRF9151, and nRF9120 devices.

### nRF5340 application-core-only target

(0.32.0) Select `nRF5340_xxAA_APPONLY` when a session needs to operate on the application core without accessing or erasing the network core.

### nRF54L15 unlocking

(0.26.0) probe-rs now includes a debug sequence for unlocking nRF54L15 devices.

### nRF91x1 debug unlock

(0.30.0) Mass-erase unlock works on nRF91x1 devices with a locked debug port.

### nRF53 debug unlock after mass erase

(probe-rs-changelog-current) Starting in 0.31.0, nRF53 debug unlock can complete after a mass erase.

## NXP names, families, and debug sequences

### NXP target names

(0.30.0) NXP target names now omit the redundant `NXP` prefix. Update chip names in commands and configuration that used that prefix.

### MCXA target support

(0.27.0) probe-rs adds support for the MCXA series of microcontrollers.

### NXP Trimension OL23D0 support

(0.26.0) The NXP Trimension OL23D0 supports `run`, `flash`, and `reset`, including running firmware from RAM.

### S32K14 target support

(0.26.0) probe-rs now includes target definitions for the S32K14 series.

### LPC80x debug sequences

(0.26.0) probe-rs now includes CMSIS-PACK debug sequences for LPC80x devices.

## MIMXRT memory configuration and flashing

### MIMXRT1040 support

(0.26.0) probe-rs now supports the NXP MIMXRT1040.

### MIMXRT FlexRAM memory maps

(0.30.0) MIMXRT target definitions list all possible memory regions. Check the target's FlexRAM configuration to determine which regions are accessible on the device.

### MIMXRT flashing after FlexRAM changes

(0.26.0) Flashing MIMXRT devices is now reliable when firmware has changed the FlexRAM configuration from the power-on-reset fuse settings.

### MIMXRT1015 flashing after reset catch

(probe-rs-changelog-current) The MIMXRT1015 flash sequence disables the MPU left enabled by the boot ROM after a reset catch so flashing can proceed.

### MIMXRT11xx revision B

(probe-rs-changelog-current) The MIMXRT11xx debug sequence recognizes the additional boot ROM spin address used by revision B silicon.

## STM32 and shared target-definition changes

### STM32 flash definitions

(0.28.0) STM32 target definitions now include OTP memory. On affected STM32F7 parts, `stm32f7x_1024dual` is no longer marked as a default flash algorithm, resolving the conflict when multiple algorithms were marked as default.

### STM32N6 and MIMXRT1052 flashing support

(0.30.0) The STM32N6 target definition ships without a flash algorithm. The MIMXRT1052 target definition includes a flash algorithm.

### STM32C0 erase algorithms

(0.31.0) STM32C0 target definitions use the flash algorithms from STM32C0xx_DFP 2.4.0, which fix the `SwdDpWait` warning during erase. The release also adds STM32C051 and STM32C091 support.

### External NOR flash on STM32N6570-DK

(0.32.0) The STM32N6570-DK target includes an algorithm for MX66UW1G45G NOR flash on XSPI2 and a corrected XSPI2NOR memory region size. The algorithm uses 4096-byte pages and sectors for multi-partition layouts.

### STM32G47x images over 128 KB

(probe-rs-changelog-current) In 0.32.0, probe-rs can flash binaries larger than 128 KB on 256 KB STM32G47x devices.

## Raspberry Pi targets

### ADIv6 and RP235x flashing

(0.27.0) probe-rs now supports the Arm Debug Interface v6 (ADIv6) and can flash RP235x targets. ADIv6 also supports the 8-bit and 16-bit memory reads needed for semihosting.

### RP2040 and RP235x reset

(0.30.0) probe-rs can reset RP2040 and RP235x targets through their Rescue Debug Port.

## WCH targets and autodetection

### CH32V003 support

(0.31.0) probe-rs supports the CH32V003 microcontroller and its RV32EC RISC-V core.

### CH32 target definitions and autodetection

(0.32.0) Migrate from the removed `CH32V0_Series.yaml`, `CH32V2_Series.yaml`, and `CH32V3_Series.yaml` files to the ch32-metapac-generated families, which also cover CH32F1, CH32H4, CH32L1, CH32V00X, CH32V1, CH32X0/CH643, and CH32V003/CH641. A WCH-Link probe can now identify the CH32 variant without `--chip`, and `CH32H4_Series` exposes writable SYS flash through `ch32-h4-sys`.

## CC2340R5, TMS570, and Cortex-R5F

### CC2340R5 programming

(0.28.0) probe-rs supports CC2340R5 devices with a valid CCFG. Provision a blank device with UniFlash before programming it through probe-rs.

### TI TMS570 support

(0.29.0) probe-rs adds initial support for TI TMS570 microcontrollers.

### TI TMS570 reset

(probe-rs-changelog-current) The TMS570 ICEPICK reset sequence now resets the target in 0.32.0.

### Cortex-R5F debugging

(0.32.0) The library and CLI support the AM2612 Cortex-R5F, including semihosting and vector catch.

## Zynq-7000 workflows

### Zynq-7000 support

(0.31.0) Initial Zynq-7000 support includes programming QSPI flash and attaching to RTT.

### Zynq-7000 RAM workflows

(0.32.0) Zynq-7000 targets can now be flashed and run from RAM.

### Zynq-7000 flash loads over 64 KB

(probe-rs-changelog-current) The Zynq-7000 flash algorithm in 0.32.0 supports loads beyond 64 KB.

## Nuclei and SiFive workflows

### Nuclei and SiFive target workflows

(0.32.0) Nuclei RISC-V support includes program-buffer memory access and NUSPI XIP flash. The SiFive FU740-C000, used in the HiFive Unmatched, gets e51 monitor-core debugging and support for its QSPI0 XIP flash controller.

## Silicon Labs Gecko workflows

### Mass-erased EFM32xG2 devices

(0.28.0) probe-rs can flash a mass-erased EFM32xG2 device using its target-specific reset sequence.

### Gecko attachment and flashing

(0.32.0) EFM32 Series 1 Gecko targets use a hardware breakpoint at the reset vector to halt out of reset during attachment. Gecko Series 2 Configuration 3 flashing works, including EFM32PG26 at flash base `0x0800_0000` with the MSC mass-erase path.

## Other flash regions and target definitions

### Renesas RA flash regions

(0.31.0) The corrected Renesas RA memory maps let probe-rs program the ConfigROM and DataFlash regions.

### T32CZ20 reserved flash

(probe-rs-changelog-current) The T32CZ20 flash algorithm accounts for reserved pages when setting the writable flash end address.

### Additional chip autodetection

(0.32.0) Autodetection covers many Renesas RA devices using CMSIS Pack 6.4.0, plus ESP32-C61 revision 1.0 and STM32WBA65RI. STM32WBA devices now use the ARMv8-M debug sequence.

### Additional target definitions

(0.32.0) New targets include Renesas RA4L1, Silicon Labs EFR32MG26, Microchip ATSAMG, and GigaDevice GD32F4xx (GD32F403/405/407/425/427/450/470) and GD32E23x (GD32E230 and GD32E231C4/C6/C8). Support also expands to PSOC Edge E84, PSOC Control C3 M3/M5/M7/M8/P2/P5/P7/P8, NXP MCXA5xx, MCXA185/186/255/256, MCXN236 and some S32K3 parts, plus ESP32-S31 and ESP32-P4 revisions 3.1 and 3.2.
