# PAC Generation and Device Coverage

The PAC guidance in this reference is from `0.16.0-pacs`.

## Dependencies and atomic access

The PAC crates use Rust edition 2021 and depend on `defmt` 1.0. They support
atomic register operations.

## Device feature selection

The build lists available device features when none is selected. Use that
list to choose the feature for the target in Cargo.

## Regenerating PACs

PACs are generated with `svd2rust` 0.36.1, `svdtools` 0.4.6, and `form` 0.13.0.
The `svd2rust.toml` configuration sets custom identifier suffixes for
generated code.

## Device and family coverage

C0, N6, U0, and H7R/S gain initial support. New device definitions include:

- H523 and H533.
- H723, H725, H730, H733, H742, H750, H755, H7A3, and H7B0.
- U535, U545, U595, U5A5, U599, and U5A9.

## UCPD availability

UCPD PAC definitions are available on G0x1, G4, H5, H7R/S, L5, and U5.

## G0 peripheral coverage

G050, G051, and G061 gain COMP, DBG, DMA1, EXTI, FLASH, GPIO, PWR, RCC, RTC,
SPI, SYSCFG, and TAMP definitions. G051 and G061 gain `LPUART1`; G061 also
gains AES and RNG.

G0B0 gains ADC, EXTI, FLASH, I2C3, PWR, RCC, RTC, SPI, SYSCFG, TAMP, TIM4,
and USB definitions.

## G4 peripheral and FLASH coverage

G491 and G4A1 gain FDCAN2 and TIM20. G471 gains OPAMP6. G4A1 gains `BCDR`
and renames its USB peripheral. G4 category 3 devices gain dual-bank FLASH
fields.

## H5 peripheral definitions

H5 adds CRS, WWDG, IWDG, I2C, SBS, PWR, GPIO, EXTI, GPDMA, SPI, UART, RCC,
and TIM1–TIM8 definitions, including RCC definitions for H56x and H573.
H503 gains `RNG_NSCR`.

## H7 device-specific access

H72x and H73x gain ADC3 fields. H735 gains I2C5. The H747 Cortex-M4 PAC
exposes `TRBUFF` in `DMA_SxCR`.

## L1 and L4 register coverage

L1 TIM9 exposes `CCER`. L4x3/L4x5 gain missing CAN registers.
