# Serial buses and DMA

## SPI migration and clock pins

In 0.12.0, replace `Spi::read` with `transfer_split_uneven`. The legacy SPI
peripheral becomes available on all nRF52 chips in 0.13.0. From 0.16.0,
both `Spi` and `Spim` accept an omitted SCK pin.

## TWIM transfer buffers

The 0.11.0 legacy embedded-hal trait path can copy a transmit buffer into
RAM when required for EasyDMA. Starting in 0.12.0, callers must split
oversized transfers themselves.

## TWIM overrun errors

From 0.15.1, TWIM reports overruns separately from target rejection.
Match `DataNack` for target rejection and handle overruns separately.

## Peripheral-side I²C and SPI

The 0.12.0 HAL's TWIS and SPIS modules support the peripheral side of I²C
and SPI.
