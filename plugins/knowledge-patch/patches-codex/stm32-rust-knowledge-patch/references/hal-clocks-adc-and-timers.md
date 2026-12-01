# HAL clocks, ADC, timers, and RTC

F1 HAL guidance is from `0.11.0-f1-hal`; F4 HAL guidance is from `0.23.0-f4-hal`.

## RCC access and clock configuration

### F1 HAL: RCC owns the clocks

`Rcc` contains `Clocks`, and `freeze` accepts `Config` or `RawConfig`. Peripheral APIs use `&mut Rcc` or `&mut RCC` where supported, and clock arguments that previously took `Clocks` by value now take `&Clocks`.

### F4 HAL: Mutable RCC access

Peripheral enable and reset require mutable access to the PAC RCC. Pass `&mut rcc` to `PER::enable` and `PER::reset`.

### F1 HAL: External HSE clock input

Enable HSE bypass in the RCC clock configuration when supplying an external clock signal on `OSC_IN`.

### F1 HAL: Overclocking

The RCC clock configuration has an option to allow overclocking.

### F4 HAL: FMPI2C timing

FMPI2C timing setup accounts for the APB clock when setting the bus rate.

## ADC construction, control, and calibration

### F1 HAL: ADC construction

`Adc::new` replaces the peripheral-specific `Adc::adcX` constructors, and the HAL adds the `AdcExt` trait.

### F1 HAL: ADC internal sensor control

ADC methods let callers control the internal temperature sensor and voltage reference. Explicit control can reduce the time spent reading these channels.

### F1 HAL: ADC conversion interrupts

ADC methods can enable and disable end-of-conversion (EOC) interrupts.

### F4 HAL: ADC2 and ADC3 calibration

ADC2 and ADC3 satisfy the `Calibrate` trait bound with no-op implementations.

## PWM updates and timer input capture

### F1 HAL: Buffered PWM period changes

The PWM timer now preloads its auto-reload value. A change to the period takes effect at a timer update event.

### F4 HAL: Timer input capture

The HAL supports timer input capture for recording timer counts at input edges.

## RTC restoration and frequency selection

### F1 HAL: Restoring a running RTC

Use `Rtc::restore_or_new` to initialize the RTC while preserving an RTC that is already running.

### F1 HAL: RTC clock frequency selection

`Rtc::select_frequency` now selects the correct frequency for LSI and HSE clock sources.
