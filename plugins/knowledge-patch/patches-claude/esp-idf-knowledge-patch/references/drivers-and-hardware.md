# Drivers and Hardware

## Target revisions, boot behavior, and hardware constraints

### Supported silicon revisions

*Attribution: 5.5.0.*

ESP32-C5 and ESP32-C61 are preview targets, with v0.2 support replacing support for earlier revisions of those chips. The release also adds ESP32-H2 v1.2 and ESP32-C2 v2.0 support.

### ESP32-S31 preview support

*Attribution: 6.1.*

ESP32-S31 is a preview target in v6.1. [ESP32-S31 support status](https://developer.espressif.com/hardware/esp32s31/)

### ESP32-P4 silicon revision selection

*Attribution: 6.0.0.*

ESP32-P4 builds target silicon revision v3.0 by default. For pre-v3.0 hardware, set this in `sdkconfig` before reconfiguring or building.

```kconfig
CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y
```

### ESP32-C5 frequency with flash encryption

*Attribution: 6.0.0.*

With flash encryption enabled on ESP32-C5, the CPU is capped at 160 MHz to prevent possible data corruption or panics.

### ESP32-C61 flash and PSRAM clocks

*Attribution: 6.0.0.*

Avoid the 80/40 MHz and 40/80 MHz flash/PSRAM frequency pairs on ESP32-C61, where flash access can be unstable.

### ESP32-P4 v0.x brownout threshold

*Attribution: 5.5.0.*

The configurable brownout threshold on ESP32-P4 v0.x is replaced by a fixed threshold of approximately 2.52 V.

### ESP32-P4 v3.x boot with PSRAM XIP

*Attribution: 2026-11-espressif-esp-idf-release-notes.*

ESP-IDF v6.1.1 fixes repeated `CHIP_LP_WDT_RESET` on ESP32-P4 v3.x when an application uses PSRAM XIP and the bootloader was built with ESP-IDF v5.5.2 through v5.5.4. [v6.1.1 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.1.1)

### ESP32-P4 boot after flash remapping

*Attribution: 2026-11-espressif-esp-idf-release-notes.*

ESP-IDF v6.1.1 and v5.4.5 fix ESP32-P4 boot failures caused by stale L1 flash data after the bootloader remaps flash. Affected boots can fail in `esp_mmu_map_init` or `pmu_init`. [v6.1.1 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.1.1) · [v5.4.5 release notes](https://github.com/espressif/esp-idf/releases/tag/v5.4.5)

## Peripheral migration, GPIO ownership, and electrical settings

### Removed legacy peripheral drivers

*Attribution: 6.0.*

Replace `driver/adc.h` with the oneshot, continuous, or calibration headers in `esp_adc`. Port `driver/timer.h` to `driver/gptimer.h`, `driver/rmt.h` to the RMT TX/RX and encoder headers, `driver/pcnt.h` to `driver/pulse_cnt.h`, and `driver/mcpwm.h` to `driver/mcpwm_prelude.h`. The legacy I2S, DAC, temperature-sensor, and sigma-delta headers are also gone. Use `driver/i2s_std.h`, `driver/i2s_pdm.h`, or `driver/i2s_tdm.h` for I2S, the oneshot, continuous, or cosine DAC headers for DAC, `driver/temperature_sensor.h` for temperature sensing, and `driver/sdm.h` for sigma-delta.

### Shared GPIO and electrical settings

*Attribution: 6.0.*

Assign the same GPIO number to both driver objects for shared-pin operation, such as RMT TX and RX. The `io_loop_back` field was removed. Configure open-drain with `gpio_od_enable()` where the driver dropped `io_od_mode`, and apply MCPWM generator, fault, sync, and capture pulls with `gpio_set_pull_mode()`.

### GPIO low-level APIs

*Attribution: 6.0.*

The GPIO IOMUX helpers moved to private `esp_private/gpio.h` as `gpio_iomux_input()` and `gpio_iomux_output()`. Calls to the ROM GPIO routines use the `rom_` prefix, for example `rom_gpio_iomux_in()`. `gpio_uninstall_isr_service()` now returns `esp_err_t`.

### Removed GPIO macros

*Attribution: 6.1.*

Update code that uses `MAX_PAD_GPIO_NUM`, `MAX_GPIO_NUM`, or `DIG_IO_HOLD_BIT_SHIFT`. All three macros were removed.

### GPIO reset and reservations

*Attribution: 5.5.0.*

Use `gpio_reset_pin()` to reset a GPIO and revoke its existing reservation.

### Peripheral driver pull settings

*Attribution: 5.5.0.*

The MCPWM driver disables internal pulls that are omitted from its GPIO flags. The I2C driver disables the internal pull-down when enabling the internal pull-up.

### Capture and parallel-input GPIO cleanup

*Attribution: 5.4.0.*

MCPWM capture and PARL_IO RX leave their GPIO configuration in place on teardown. Remove the deprecated `keep_io_conf_at_exit` and `io_no_init` flags, and reset GPIOs explicitly if the application needs to restore their state.

## Touch sensing and TWAI

### Capacitive touch driver

*Attribution: 5.5.*

Add the `esp_driver_touch_sens` component and include `driver/touch_sens.h` for the unified, thread-safe API across touch hardware versions. Projects using the legacy `driver/touch_sensor.h` header can suppress its deprecation warning with `CONFIG_TOUCH_SUPPRESS_DEPRECATE_WARN=y`.

### ESP32-P4 touch channel numbering

*Attribution: 5.5.0.*

Update ESP32-P4 touch channel numbers from 0–13 to 1–14. ESP32-P4 also supports a ULP touch sensor driver.

### Touch and I2S type changes

*Attribution: 6.0.*

Remove `touch_sensor_sample_config_t.bypass_shield_output` for touch hardware v3 and use `int` for ULP touch channel IDs previously declared as `touch_pad_t`. Use `int` in place of `i2s_port_t`. The `I2S_NUM_*` identifiers used by those port declarations are now macros.

### TWAI driver selection

*Attribution: 5.5.*

Add `esp_driver_twai` and include `esp_twai.h` and `esp_twai_onchip.h` for runtime bitrate and filter changes, multiple controllers, and CAN FD on ESP32-C5. Choose either this driver or the legacy `driver/twai.h` driver per application, since mixing them can cause crashes even if `CONFIG_TWAI_SKIP_LEGACY_CONFLICT_CHECK=y` suppresses the startup check.

### TWAI receive and alerts

*Attribution: 5.5.*

Replace `twai_read_alerts()` with the `on_state_change` and `on_error` callbacks, and call `twai_node_receive_from_isr()` only inside `on_rx_done`. When porting to the new driver, replace blocking receives with the callback flow and remove reliance on `twai_clear_transmit_queue()` and `twai_clear_receive_queue()`.

## UART, I2C, I2S, and SPI

### UART FIFO and pin definitions

*Attribution: 6.0.*

Use `UART_HW_FIFO_LEN` in place of `UART_FIFO_LEN`. For UART pin macros, include `soc/uart_pins.h` and use names such as `U0TXD_GPIO_NUM` in place of `UART_NUM_0_TXD_DIRECT_GPIO_NUM` from the removed `soc/uart_channel.h`.

### UART DMA and shared pins

*Attribution: 5.5.0.*

UART can use the DMA driver. `uart_set_pin()` can assign TX and RX to the same GPIO for a shared data line.

### UART DMA transmission from multiple buffers

*Attribution: releases.*

The UART DMA controller (UHCI) in v6.0.3 can transmit multiple non-contiguous buffers in one operation. This lets you send data from separate buffers without copying it into a contiguous buffer first. [UART change](https://github.com/espressif/esp-idf/commit/8ca8e0062124afd69d5e8c99650b673440e98904)

### I2C driver lifecycle and slave callbacks

*Attribution: 6.0.*

The legacy `driver/i2c.h` is end-of-life in 6.0 and scheduled for removal in 7.0. In the redesigned `driver/i2c_slave.h`, handle reception through master-triggered callbacks and queue outgoing data with `i2c_slave_write()`. The old `i2c_slave_receive()`, `i2c_slave_transmit()`, and slave RAM read/write APIs are gone. LCD I2C panel I/O now requires `driver/i2c_master.h`.

### I2C master NACK result

*Attribution: 6.0.*

Handle `ESP_ERR_INVALID_RESPONSE` for NACKs from `i2c_master_transmit()`, `i2c_master_multi_buffer_transmit()`, `i2c_master_transmit_receive()`, and `i2c_master_execute_defined_operations()`. These functions previously returned `ESP_ERR_INVALID_STATE` for NACKs.

### Nonstandard I2C devices

*Attribution: 5.5.0.*

The I2C driver supports custom transaction sequences and lets an application change a slave address on an existing device handle. The original ESP32 also gains 10-bit addressing support in this driver.

### I2S clocks and formats

*Attribution: 5.5.0.*

I2S can tune the audio rate at runtime, select raw or PCM PDM data, and use one slot in PCM-short TDM mode. Clock configurations with a source-to-MCLK divider below two now return an error.

### SPI master frequency and sampling

*Attribution: 5.5.0.*

Set `spi_transaction_t.override_freq_hz` to change a device’s clock through a transaction. On ESP32-H2 v1.2 and later, use `spi_device_interface_config_t.sample_point` to adjust the receive sampling point.

### SPI interrupt allocation

*Attribution: 6.0.0.*

Remove `ESP_INTR_FLAG_SHARED` from interrupt allocation flags passed when initializing SPI master or SPI slave.

## Timers, PWM, RMT, parallel I/O, and sigma-delta

### Idempotent GPTimer control

*Attribution: 5.5.0.*

`gptimer_start()` and `gptimer_stop()` are idempotent. The caller can repeat the operation when the timer is already in the requested state.

### MCPWM generator actions and clock divider

*Attribution: 6.0.*

Replace the removed variadic action setters with one typed call per action. The default MCPWM group clock divider is now 1. Review timing code that assumed the previous default.

```c
ESP_ERROR_CHECK(mcpwm_generator_set_action_on_compare_event(
    generator, MCPWM_GEN_COMPARE_EVENT_ACTION(
        MCPWM_TIMER_DIRECTION_UP, comparator, MCPWM_GEN_ACTION_LOW)));
```

### LEDC timer configuration

*Attribution: 5.5.0.*

`ledc_timer_set()` is deprecated. Use `ledc_timer_config()` for timer setup and `ledc_set_freq()` to change an existing timer’s frequency.

### LEDC interrupt and clock configuration

*Attribution: 6.0.*

Use `ledc_cb_register()` for fade-end notification. The driver manages the interrupts, and `ledc_isr_register()` and `ledc_channel_config_t.intr_type` are deprecated. Replace `LEDC_SLOW_CLK_RTC8M` and `LEDC_USE_RTC8M_CLK` with `LEDC_SLOW_CLK_RC_FAST` and `LEDC_USE_RC_FAST_CLK`, and add an explicit GPIO driver dependency if your code relied on LEDC to supply it.

### BitScrambler transfer integration

*Attribution: 5.5.0.*

The BitScrambler can process memory-to-memory transfers with its loopback driver. An RMT TX encoder can delegate the full encoding session to a BitScrambler program, and `parlio_tx_unit_transmit()` can run a program as part of a parallel transmission.

### PARL_IO transmit controls

*Attribution: 5.5.0.*

PARL_IO TX can repeat a transmission indefinitely. On ESP32-C5, it can also set start and stop delays on the valid signal.

### ESP32-H2 pulse-counter step notification

*Attribution: 5.5.0.*

ESP32-H2 v1.2 supports PCNT step notifications.

### Runtime RMT output selection

*Attribution: 5.5.0.*

An RMT TX channel can switch its output GPIO at runtime. Query the actual channel resolution when timing depends on the achievable clock rate.

### Sigma-delta pulse density

*Attribution: 6.0.0.*

Replace calls to the removed `sdm_channel_set_duty()` with `sdm_channel_set_pulse_density()`.

## DMA, memory transfers, flash, PSRAM, and SD hosts

### DMA driver and allocation

*Attribution: 6.0.*

Add `esp_driver_dma` when using `esp_async_memcpy.h` or `esp_dma_utils.h`. Choose `gdma_new_ahb_channel()` or `gdma_new_axi_channel()` for the DMA bus in use and use `async_memcpy_config_t.dma_burst_size` in place of the old alignment fields. Replace `esp_dma_capable_malloc()` and `esp_dma_capable_calloc()` with `heap_caps_malloc()` or `heap_caps_calloc()` from `esp_heap_caps.h`, passing `MALLOC_CAP_DMA | MALLOC_CAP_CACHE_ALIGNED`.

### Asynchronous memory-copy alignment

*Attribution: 5.5.0.*

The asynchronous memory-copy driver accepts destination addresses that are not aligned to the cache line size.

### XMC-C SPI flash suspend

*Attribution: 5.4.*

Flash suspend is disabled for XMC-C series chips. Set `CONFIG_SPI_FLASH_FORCE_ENABLE_XMC_C_SUSPEND=y` if an existing configuration must force it on.

### Octal flash driver selection

*Attribution: 5.5.0.*

`CONFIG_SPI_FLASH_ROM_IMPL` and `CONFIG_ESPTOOLPY_OCT_FLASH` are mutually exclusive. Select the non-ROM flash implementation for octal flash.

### SPI flash headers and custom drivers

*Attribution: 6.0.*

Include `spi_flash_mmap.h` in place of `esp_spi_flash.h` and `esp_psram.h` in place of `esp_spiram.h`. Treat `esp_flash_t` as opaque in application code and use accessors such as `esp_flash_get_size()`. Custom chip drivers can find the definitions in `esp_flash_chips/esp_flash_types.h` and must accept the new `flags` argument in `esp_flash_os_functions_t.start`.

### SPI flash read cache behavior

*Attribution: 2026-10-espressif-esp-idf-release-notes.*

In v5.5.6, SPI flash read APIs keep the cache enabled on all targets except the original ESP32. [v5.5.6 release notes](https://github.com/espressif/esp-idf/releases/tag/v5.5.6)

### Quad PSRAM error correction

*Attribution: 5.5.0.*

ESP32-C5 and ESP32-C61 support ECC for quad PSRAM.

### Shared SDMMC host and slot teardown

*Attribution: 5.4.0.*

`sdmmc_host_init()` returns `ESP_OK` when the host is already initialized, allowing multiple slots to share it. `SDMMC_HOST_DEFAULT()` now uses `sdmmc_host_deinit_slot(slot)` for per-slot cleanup. A direct call to `sdmmc_host_deinit()` still forces teardown even when other slots are in use.

### SD host DMA metadata

*Attribution: 6.0.*

Remove use of `sdmmc_host_t.get_dma_info`, `sdmmc_host_get_dma_info()`, and `sdspi_host_get_dma_info()` when porting host integrations. The host drivers now handle the DMA configuration internally.

### ESP32-P4 UHS-I modes

*Attribution: 5.5.0.*

The ESP32-P4 SD host supports the SDR50 and DDR50 UHS-I modes.

## Camera, ISP, JPEG, LCD, and color conversion

### ESP32-P4 ISP input format

*Attribution: 5.4.0.*

Configure the image signal processor input for RAW8. This release restricts ISP input to that format.

### ISP bypass and byte order

*Attribution: 5.5.0.*

The camera pipeline can receive MIPI CSI data with the ISP bypassed. The ISP also supports swapping byte endianness when processing is enabled.

### ISP RAW input from memory

*Attribution: releases, 2026-10-espressif-esp-idf-release-notes, 2026-11-espressif-esp-idf-release-notes.*

In v6.0.3, the ISP can process RAW images directly from memory, which lets you tune ISP parameters without a live sensor. [ISP change](https://github.com/espressif/esp-idf/commit/80f969e2798fb6213ebe7d89a44169902d38ff92)

This RAW-from-memory ISP feature is also available in v5.5.6 and v6.1.1. [v5.5.6 release notes](https://github.com/espressif/esp-idf/releases/tag/v5.5.6) · [v6.1.1 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.1.1)

### DPI panel configuration for HDMI

*Attribution: 5.4.0.*

Disable low-power mode in the DPI panel configuration when the display path uses HDMI.

### PPA scaling limit

*Attribution: 5.4.0.*

The minimum supported scale factor for a PPA scale-rotate-mirror operation is `1.0f / 16.0f`.

### JPEG input without Huffman tables

*Attribution: 5.5.0.*

The JPEG decoder accepts images that omit Huffman tables.

### LCD interface and color conversion

*Attribution: 5.5.0.*

PARL_IO can emulate SPI or I80 for LCD panels. MIPI LCD output supports color conversion in the driver.

### LCD panel configuration

*Attribution: 6.0.*

Use `gpio_num_t` values such as `GPIO_NUM_5` for LCD pins, `dma_burst_size` for I80 and RGB burst configuration, and `rgb_ele_order` of type `lcd_rgb_element_order_t` for color element order. Set `in_color_format` for DPI input and RGB framebuffer depth. For YUV conversion, call `esp_lcd_dpi_panel_set_yuv_conversion()` on DPI and use `esp_lcd_color_conv_yuv_config_t` with the RGB conversion API.

### LCD panel operations

*Attribution: 6.0.*

Use `esp_lcd_panel_disp_on_off()` to switch the display, `on_frame_buf_complete` to receive a callback when the controller has received a full RGB framebuffer, and `esp_lcd_dpi_panel_enable_dma2d()` to enable DPI DMA2D after creating the panel.

### FourCC color formats

*Attribution: 6.0.*

Replace `color_space_t` and `color_space_pixel_format_t` from `hal/color_types.h` with `esp_color_fourcc_t`. For example, select RGB565 with `esp_color_fourcc_t format = ESP_COLOR_FOURCC_RGB565;`.

### Asynchronous color conversion

*Attribution: releases.*

ESP-IDF v6.0.3 adds the `esp_async_color_convert` driver for asynchronous RGB and YUV format conversions using DMA2D. [Driver change](https://github.com/espressif/esp-idf/commit/7a627c71aca8644ca5435d1ed0a1766f517248b9)

### DMA2D bitmap drawing on RGB LCD panels

*Attribution: 2026-11-espressif-esp-idf-release-notes.*

ESP-IDF v6.1.1 adds DMA2D bitmap drawing to the RGB LCD panel driver. [v6.1.1 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.1.1)

## USB Host

### USB Host hubs and device configurations

*Attribution: 5.4.0.*

USB Host supports external hubs, enabled by default in the USB Host examples. It can start with an unpowered port and can read and cache multiple device configuration descriptors. ESP32-P4 supports two USB Host instances.

### USB Host devices behind hubs

*Attribution: 5.5.0.*

USB Host supports low-speed devices connected through full-speed hubs.

## Sleep clocks, retention, wakeup, and low-power cores

### RC32K as the RTC slow clock

*Attribution: 5.4.0.*

On ESP32-C6, set `CONFIG_RTC_CLK_SRC_USE_DANGEROUS_RC32K_ALLOWED=y` before selecting RC32K as the RTC slow clock. ESP32-H2 and ESP32-P4 no longer offer RC32K as an RTC slow-clock choice.

### ESP32-C6 RTC slow clock

*Attribution: 6.0.0.*

Select another RTC slow-clock source on ESP32-C6. The RC32K selection `CONFIG_RTC_CLK_SRC_INT_RC32K` and its opt-in `CONFIG_RTC_CLK_SRC_USE_DANGEROUS_RC32K_ALLOWED` were removed.

### ESP32-P4 light-sleep storage

*Attribution: 5.4.0.*

ESP32-P4 supports PSRAM retention in light sleep. Keep the default `CONFIG_ESP_SLEEP_KEEP_DCDC_ALWAYS_ON=y` when Flash or PSRAM must read correctly after light sleep.

### ESP32-P4 deep-sleep GPIO hold

*Attribution: 5.4.0.*

ESP32-P4 no longer supports holding GPIO state through deep sleep. Account for this if external hardware depends on a pin retaining its level while the chip sleeps.

### Battery-backed sleep and RTC

*Attribution: 5.5.0.*

ESP32-P4 can switch to VBAT during deep sleep. ESP32-H2 adds RTC battery backup support.

### ETM light-sleep retention

*Attribution: 5.4.0.*

Set `allow_pd` in the ETM driver configuration to allow power-down in light sleep while retaining the ETM configuration across wake.

### Peripheral state retention in light sleep

*Attribution: 5.5.0.*

MCPWM supports sleep retention. SPI slave and SPI slave HD support retention on ESP32-C6, ESP32-H2, ESP32-P4, ESP32-C5, and ESP32-C61.

### Runtime sleep retention

*Attribution: 6.1.*

Applications can attach and detach sleep-retention modules while running. [Sleep retention change](https://github.com/espressif/esp-idf/commit/d7a2e1516428ae0fbe67a57dadbc3c4c6c00730e)

### GPIO wakeup with peripheral power-down

*Attribution: 6.0.*

Use `esp_sleep_enable_gpio_wakeup_on_hp_periph_powerdown()` with `esp_sleep_gpio_wake_up_mode_t` for a pin mask, or `gpio_wakeup_enable_on_hp_periph_powerdown_sleep()` and `gpio_wakeup_disable_on_hp_periph_powerdown_sleep()` for an individual GPIO. Test pin eligibility with `GPIO_IS_HP_PERIPH_PD_WAKEUP_VALID_IO()`. These replace the deep-sleep-specific interfaces and also support light sleep with `CONFIG_PM_POWER_DOWN_PERIPHERAL_IN_LIGHT_SLEEP=y`.

### HP UART wakeup modes

*Attribution: 5.5.0.*

ESP32-C5, ESP32-C6, ESP32-C61, and ESP32-H2 support `UART_WK_MODE_FIFO_THRESH`, `UART_WK_MODE_START_BIT`, and `UART_WK_MODE_CHAR_SEQ` for HP UART wakeup.

### LP-core wake sources and peripherals

*Attribution: 5.4.0.*

LP-core programs can wake on LP-IO and ETM events. The LP voice activity detector can wake either the HP or LP core, and ESP32-P4 LP-core programs can now use LP ADC and LP SPI.

### Cross-core critical sections

*Attribution: 5.4.0.*

Use the new LP-core critical section for data shared between the main CPU and the LP CPU. Both cores can enter the same critical section.

### Multiple ULP binaries

*Attribution: 5.5.0.*

Use binary-specific prefixes when embedding more than one ULP binary in an application so that the generated variable names stay distinct.

### LP-core timer and UART wakeup

*Attribution: 5.5.0.*

The LP core supports LP Timer interrupts and LP UART wakeup modes.

### LP-core exceptions during deep sleep

*Attribution: 6.0.*

An LP-core exception now wakes the main CPU by default. Set `CONFIG_ULP_TRAP_WAKEUP=n` to disable this behavior.

### ESP32-P4 LP-SPI transfer modes

*Attribution: releases.*

On ESP32-P4 with v6.0 through v6.0.3, LP-SPI full-duplex and LSB-first master/slave transfers can return stale or zero data on MISO. Use 3-wire (SIO) transfers on those releases or upgrade to v6.1 for the fix. [v6.0.3 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.0.3)
