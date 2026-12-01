# HAL dependencies, pins, and peripheral interfaces

F1 HAL guidance is from `0.11.0-f1-hal`; F4 HAL guidance is from `0.23.0-f4-hal`.

## PAC integration and device selection

### F1 HAL: PAC dependency

`stm32f1xx-hal` uses `stm32f1` 0.16.0. Align direct PAC dependencies with that version when passing PAC peripheral types to the HAL.

### F4 HAL: PAC dependency

The HAL switches its PAC dependency from `stm32f4-staging` back to `stm32f4`. Use a compatible `stm32f4` dependency if your code passes PAC peripheral types to the HAL.

### F1 HAL: Device selection

The HAL now checks at build time that a device feature is selected.

### F4 HAL: Generic peripheral traits

Generic PAC `Periph` types now implement `Ptr` and `Steal`, so they can be used in HAL code with those trait bounds.

## Pin types, remapping, and SPI construction

### F1 HAL: Peripheral pin types and remapping

Constructors for `Serial`, `I2c`, `Spi`, `Can`, `Qei`, and `PwmInput` accept pin enums through `RInto` conversions. The peripheral `remap` API and the `Rmp` wrapper replace `RemapStruct` types. The release also corrects CAN1 and CAN2 remapping.

### F4 HAL: Type-erased GPIO pins

Replace `ErasedPin` with `AnyPin` in imports and type annotations.

### F4 HAL: Optional peripheral pins

`Option` replaces `NoPin`. Use `None` for an unused pin and `Some(pin)` for a connected pin when constructing a peripheral with optional pins.

### F1 HAL: SPI master and slave types

Use `Spi` for master mode and `SpiSlave` for slave mode. The two types replace the `OP` generic that distinguished the roles.

### F1 HAL: Optional SPI pins

SPI takes `Option<PIN>` for each of SCK, MISO, and MOSI. Use `Some(pin)` for a connected signal and a peripheral-specific helper such as `SPIx::NoSck` for an unused signal.

### F1 HAL: SPI frames and embedded-hal 1.0

SPI exposes `spi::FrameSize` for frame typing. The HAL introduces initial `embedded-hal` 1.0 support, including SPI trait implementations.

## I2C and serial interfaces

### F1 HAL: I2C implementation and resets

The F1 HAL adopts the F4 HAL's I2C implementation. Both `I2c` and the blocking I2C interface expose reset methods.

### F4 HAL: DMA-backed I2C masters

`I2cMasterDma` implements `embedded_hal::i2c::I2c`, so it can be passed to drivers that require the blocking `embedded-hal` I2C trait.

### F1 HAL: UART4 and UART5

`Serial` supports UART4 and UART5 on devices that provide them.

## QEI imports and DAC support

### F1 HAL: QEI imports

The `qei` module moves under `pwm_input`. QEI also gets a `Direction` re-export.

### F1 HAL: DAC support

The F1 HAL supports the DAC on devices that provide it.
