# Peripherals and events

## QDEC input pin modes

In 0.20.0, QDEC is generic over the modes of its input pins. Code that names
the QDEC pin types explicitly can now express those modes in the type
signature.

## Comparator and QDEC drivers

The 0.12.0 HAL adds COMP, LPCOMP, and QDEC drivers.

## NVMC and multiwrite flash

The NVMC driver is available from 0.13.0. It implements
`embedded_storage::nor_flash::MultiwriteNorFlash` on supported nRF52
targets from 0.15.0 and on nRF9160 from 0.15.1.

## Sealed peripheral and PPI traits

The 0.12.0 HAL seals the peripheral `Instance` and PPI traits, reserving
implementations for HAL-provided types. `ConfigurablePpi` extends `Ppi`.

## PPI groups and timers

In 0.12.0, PPI gains task endpoints for channel groups as well as endpoints
for timers, enabling hardware-triggered group control and timer operations.

## RTC typestate migration

The RTC API drops typestate in 0.12.0. Remove RTC state parameters from
driver types when migrating code from earlier releases.

## Internal ADC inputs

The nRF51 ADC gains VDD sampling in 0.11.1 and additional internal VDD
channels in 0.15.1. In 0.12.1, SAADC adds the internal `vddhdiv5` channel
for measuring the divided high-voltage supply.
