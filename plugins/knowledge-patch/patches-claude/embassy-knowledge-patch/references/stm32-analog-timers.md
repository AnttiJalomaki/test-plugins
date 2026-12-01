# STM32 analog conversion and timer waveforms

Version numbers below refer to `embassy-stm32` unless another crate or dependency is named explicitly.

## ADC configuration, channels, and conversions

### ADC sample time and clock selection

Starting in 0.5.0, supply `sample_time` when requesting a conversion, and revisit STM32G0 oversampling setup because its API changed and now allows separate sample times. Since 0.4.0, `Adc::new_with_clock()` can configure the analog clock.

### Erased ADC channels

Use `pin.degrade_adc()` to obtain an `AnyAdcChannel` when storing different ADC pins in one array. Version 0.5.0 extends erased channel support to ADC4.

### ADC injected and triggered conversion

STM32G4 gains injected ADC measurements in 0.5.0. Version 0.6.0 adds injected conversions and hardware-triggered conversions for ADC v2.

### ADC continuous scans

ADC v3 supports continuous DMA and repeated scans of enabled channels from 0.4.0, and STM32G4 supports conversion into a ring-buffered ADC from 0.5.0. In 0.6.0, ring-buffer reads align to the scan sequence length and `RingBufferedAdc` exposes `set_alignment()`.

### ADC oversampling and analog watchdog

Version 0.3.0 adds hardware oversampling on ADC v3 and an analog watchdog on ADC v1.

### STM32WBA ADC4

ADC4 becomes available on STM32WBA in 0.3.0. In 0.6.0 it gains circular DMA and temperature calibration support.

## DAC, OPAMP, and other peripheral drivers

### DAC output routing

Version 0.6.0 type-erases the DAC driver and implements the trigger trait. STM32G4 supports sawtooth generation, and HRTIM events can trigger DAC conversions.

### OPAMP analog routing

Version 0.2.0 supports follower mode with an internal DAC channel and adds STM32G4 external OPAMP outputs. Version 0.6.0 allows VINM0 as a bias input.

### Analog peripheral drivers

Version 0.3.0 adds a voltage reference buffer driver. Version 0.6.0 adds a window watchdog driver and comparator support on STM32WBA and STM32U5.

## Timer capture, PWM, encoders, and HRTIM

### Timer input capture and waveform DMA

Version 0.5.0 adds DMA input capture through `InputCapture::receive_waveform`, supports 32-bit timers in `SimplePwm::waveform_up`, and adds continuous and complementary PWM waveform APIs. Version 0.6.0 uses the timer's word size for all input capture outputs, so use buffers and downstream values of the matching width.

### Quadrature encoder configuration

Version 0.5.0 allows selecting the QEI decoder mode and the pins' internal pulls. Version 0.6.0 adds an auto-reload setting for the count range and allows resetting the counter.

### HRTIM driver migration

Version 0.6.0 uses the `stm32-hrtim` driver on STM32G474, G484, and F334 and adds master timer support.
