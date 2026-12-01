# nRF target initialization and peripheral support

HAL release numbers below refer to `embassy-nrf`.

## nRF51, nRF52, nRF53, and nRF91

### nRF51, nRF9151, and EGU support

Version 0.2.0 adds nRF51 and nRF9151 targets and support for the event generation unit (EGU).

### nRF52 regulator and power controls

Version 0.2.0 adds a DC/DC voltage setting for the nRF52840 REG0 regulator. Version 0.3.0 adds system-off and wake-on-field operations for nRF52840 and nRF9160.

### nRF5340 peripherals and clocks

Version 0.3.0 adds reset operations on nRF5340 and SPIM4 on its application core. Version 0.4.1 adds watchdog and temperature drivers and expands the clock configuration.

### CryptoCell RNG

Version 0.10.0 adds a CryptoCell RNG driver for nRF52840, nRF5340, nRF9120, and nRF9160.

## nRF54L initialization, registers, and timekeeping

### nRF54L chip and peripheral coverage

Initial nRF54L15 support in 0.3.0 covers GPIO and timers. Version 0.9.0 adds UART, GPIOTE, TWIM, TWIS, SPIM, SPIS, DPPI, PWM, SAADC, and CRACEN support for the nRF54L family and adds nRF54L10, nRF54L05, and nRF54LM20A targets.

### nRF54L initialization and clock speed

Version 0.8.0 disables glitch detection and enables DC/DC during nRF54L initialization. Version 0.9.0 adds nRF54L clock-speed configuration and applies factory trims from `FICR.TRIMCNF` during initialization on nRF53 and nRF54L.

### UICR writes

Version 0.9.0 exposes UICR write functions. On nRF53, the HAL no longer writes UICR during non-secure initialization.

### nRF54L GRTC time driver

Version 0.9.0 introduces a basic GRTC time driver. On nRF54, 0.10.0 lets `now()` return before the system counter is enabled. Version 0.11.0 corrects system-counter initialization for the nRF54L/LM time driver and uses the last GRTC capture/compare channel.

## nRF54 memory, analog, coprocessor, and USB

### nRF54 buffered RRAM

Version 0.9.0 adds buffered RRAM access on nRF54.

### nRF54 SAADC oversampling

In 0.10.0, the nRF54 SAADC driver enables burst mode when oversampling is configured.

### nRF54 SQSPI

Version 0.11.0 adds support for the nRF54 SQSPI peripheral.

### nRF54 VPR coprocessor

Version 0.11.0 supports loading and running programs on the nRF54 VPR coprocessor and issuing individual opcodes.

### nRF54LM20A USB

Version 0.11.0 adds USB on nRF54LM20A through `embassy-usb-synopsys-otg`.
