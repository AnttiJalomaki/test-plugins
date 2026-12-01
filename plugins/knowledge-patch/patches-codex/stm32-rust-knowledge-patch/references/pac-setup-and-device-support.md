# PAC setup and device support

All guidance in this file is from PAC batch `0.16.0-pacs`.

## Dependencies, device features, and generation

### PAC dependencies and atomic register access

The PAC crates use Rust edition 2021 and depend on `defmt` 1.0. They now support atomic register operations.

### Device feature selection

The build lists the available device features when none is selected, so you can use the list to choose the feature for your target in Cargo.

### Regenerating PACs

This release generates PACs with `svd2rust` 0.36.1, `svdtools` 0.4.6, and `form` 0.13.0. The `svd2rust.toml` configuration sets custom identifier suffixes for generated code.

## Device families and shared peripheral support

### Device and family coverage

C0, N6, U0, and H7R/S gain initial support. New device definitions include H523 and H533, H723/H725/H730/H733/H742/H750/H755/H7A3/H7B0, and U535/U545/U595/U5A5/U599/U5A9.

### UCPD peripheral

PAC definitions for UCPD are available on G0x1, G4, H5, H7R/S, L5, and U5.

### FLASH option-control registers

The F2, F4, and F7 FLASH definitions add `OPTCR`, `OPTCR1`, and `OPTCR2`.

### F1, F2, and F4 UART prescaler

The UART register definitions add the `PSC` field in `GPTR` and share identical register definitions with USART1.

## G0 device support

### G050, G051, and G061 peripheral coverage

These devices gain COMP, DBG, DMA1, EXTI, FLASH, GPIO, PWR, RCC, RTC, SPI, SYSCFG, and TAMP definitions. G051 and G061 gain `LPUART1`, and G061 also gains AES and RNG.

### G0B0 peripheral coverage

G0B0 gains ADC, EXTI, FLASH, I2C3, PWR, RCC, RTC, SPI, SYSCFG, TAMP, TIM4, and USB definitions.

## G4, H5, and H7 device support

### G4 peripheral and FLASH coverage

G491 and G4A1 gain FDCAN2 and TIM20, G471 gains OPAMP6, and G4A1 gains `BCDR` and renames its USB peripheral. G4 category 3 devices gain dual-bank FLASH fields.

### H5 peripheral definitions

H5 adds CRS, WWDG, IWDG, I2C, SBS, PWR, GPIO, EXTI, GPDMA, SPI, UART, RCC, and TIM1–TIM8 definitions, including RCC definitions for H56x and H573. H503 gains `RNG_NSCR`.

### H7 device-specific peripheral access

H72x and H73x gain ADC3 fields, and H735 gains I2C5. The H747 Cortex-M4 PAC exposes the `TRBUFF` bit in `DMA_SxCR`.

## L1, L4, and U5 device support

### L1 and L4 register coverage

L1 TIM9 exposes `CCER`, and L4x3/L4x5 gain missing CAN registers.

### U5 peripheral and register layout

U5 adds ADC, DMA2D, EXTI, FMC, GPIO, I2C, OCTOSPI, PWR, and RCC definitions. U5 also strips prefixes from generated register names and groups MDF registers into clusters.
