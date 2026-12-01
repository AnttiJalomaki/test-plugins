# HAL Types and Clocks

## PAC compatibility and device selection

### F1 PAC dependency and feature check

In `0.11.0-f1-hal`, `stm32f1xx-hal` uses `stm32f1` 0.16.0. Align direct PAC
dependencies with that version when passing PAC peripheral types to the HAL.
The F1 HAL checks at build time that a device feature is selected.

### F4 PAC dependency and generic peripheral traits

In `0.23.0-f4-hal`, the HAL switches its PAC dependency from
`stm32f4-staging` back to `stm32f4`. Use a compatible `stm32f4` dependency
if code passes PAC peripheral types to the HAL.

Generic PAC `Periph` types implement `Ptr` and `Steal`, so they can be used
in HAL code with those trait bounds.

## Pin conversion, remapping, and erasure

### F1 constructors and remapping

In `0.11.0-f1-hal`, constructors for `Serial`, `I2c`, `Spi`, `Can`, `Qei`,
and `PwmInput` accept pin enums through `RInto` conversions.

The peripheral `remap` API and `Rmp` wrapper replace `RemapStruct` types.
CAN1 and CAN2 remapping is also corrected.

### F4 erased and optional pins

In `0.23.0-f4-hal`, replace `ErasedPin` with `AnyPin` in imports and type
annotations.

`Option` replaces `NoPin`. Use `None` for an unused pin and `Some(pin)` for
a connected pin when constructing a peripheral with optional pins.

## RCC ownership and mutable access

### F1 clock ownership

In `0.11.0-f1-hal`, `Rcc` contains `Clocks`, and `freeze` accepts `Config`
or `RawConfig`. Peripheral APIs use `&mut Rcc` or `&mut RCC` where
supported. Clock arguments that previously took `Clocks` by value now take
`&Clocks`.

### F4 peripheral enable and reset

In `0.23.0-f4-hal`, peripheral enable and reset require mutable access to
the PAC RCC. Pass `&mut rcc` to `PER::enable` and `PER::reset`.

## F1 clock configuration

In `0.11.0-f1-hal`, enable HSE bypass in the RCC clock configuration when
supplying an external clock signal on `OSC_IN`.

The RCC clock configuration has an option to allow overclocking.
