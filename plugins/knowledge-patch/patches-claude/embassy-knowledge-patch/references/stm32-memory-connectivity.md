# STM32 DMA, memory, connectivity, and accelerators

Version numbers below refer to `embassy-stm32` unless another crate or dependency is named explicitly.

## DMA channels, rings, and transfers

### Alternate DMA channels

Version 0.3.0 sets the hardware remap bits automatically when you assign alternate DMA channels on STM32F0 or STM32F3.

### GPDMA linked lists and ring alignment

Version 0.4.0 adds GPDMA linked-list and ring-buffer support. In 0.6.0, the GPDMA `ReadableRingBuffer` exposes `set_alignment` for alignment-sensitive reads.

### DMA transfer options

Version 0.2.0 enables the half-transfer interrupt when constructing a `ReadableDmaRingBuffer` and right-aligns `write_immediate()` writes. Version 0.6.0 adds memory-to-memory transfers for BDMA and GPDMA and adds MDMA support on STM32H7.

## Flash, backup SRAM, and UID

### Flash address layout

For targets with configurable flash banks, select the `single-bank` or `dual-bank` Cargo feature introduced in 0.3.0 to match the configured layout. Version 0.6.0 supports remapping the flash base address.

### Async flash targets

Version 0.5.0 adds asynchronous flash operations for STM32H7 and adds a flash driver for STM32C0. Version 0.6.0 extends asynchronous flash support to STM32L4, G0, and G4.

### UID and backup SRAM on STM32H5

Version 0.5.0 changes `uid()` to return an owned `[u8; 12]`, so update call sites that expect a reference. Use `backup_sram::init()` to enable access to STM32H5 backup SRAM.

## External memory and storage

### Serial memory transfers

From 0.2.0, QSPI and OCTOSPI support memory mapping and use `blocking_*` names for synchronous operations. Version 0.5.0 supports DMA writes above 64 KiB on OSPI, HSPI, and XSPI and more OCTOSPI memory configurations, including APS6408 RAM, while 0.6.0 adds dual-DQS Hexadeca-SPI operation.

### SDRAM geometry

Version 0.5.0 supports FMC SDRAM devices with 13 address bits and a 16-bit data bus.

### SDMMC storage integration

Version 0.2.0 implements `block-device-driver` for SDMMC so it can be used with `embedded-fatfs`. Version 0.3.0 adds eMMC support.

## Ethernet and USB

### Standalone Ethernet station management

From 0.5.0, Ethernet and station management can be used independently. Version 0.6.0 exposes `smi::Instance` for code that abstracts over station management instances.

### USB OTG options and target support

Since 0.2.0, the Synopsys OTG driver lives in a separate crate and supports a configurable endpoint limit and full-speed ULPI. Version 0.3.0 adds USB OTG HS on STM32WBA, and 0.5.0 adds USB clock recovery synchronization on STM32C071.

## Cryptographic accelerators and displays

### STM32WBA cryptographic accelerators

Version 0.6.0 adds AES, SAES, and PKA drivers on STM32WBA. AES gains GMAC and CCM, and PKA supports ECDSA signing and verification, ECDH, Montgomery operations, arithmetic, and RSA.

### Display commands and LCD

Version 0.5.0 introduces an LCD peripheral driver and allows DSI `write_cmd` calls with zero parameters.
