# Graphics, Input, Stepper, and USB

## Contents

- [Displays, graphics, and LVGL](#displays-graphics-and-lvgl)
- [Input and haptics](#input-and-haptics)
- [Stepper drivers and motion controllers](#stepper-drivers-and-motion-controllers)
- [USB device, host, and Type-C](#usb-device-host-and-type-c)
- [Video and media pipelines](#video-and-media-pipelines)

## Displays, graphics, and LVGL

### Character framebuffer coordinates (migration-4.4)

Use signed coordinates with `cfb_print()`, `cfb_invert_area()`, and `cfb_position`.

### Display binding names (migration-4.4)

Update `ilitek,ili9806e-dsi` to `ilitek,ili9806e` and drop the `fb` suffix from `solomon,ssd1327fb`, `solomon,ssd1306fb`, and `solomon,ssd1309fb`. Replace `CONFIG_SSD1327` with `CONFIG_SSD1327_5`, and migrate `waveshare,7inch-dsi-lcd-c` and `CONFIG_WAVESHARE_7INCH_DSI_LCD_C` to `waveshare,dsi2dpi` and `CONFIG_WAVESHARE_DSI2DPI`.

### Display controller configuration (migration-4.4)

Use `PANEL_PIXEL_FORMAT_*` in place of `ILI9XXX_PIXEL_FORMAT_*`, and set `pixel-format = <PANEL_PIXEL_FORMAT_RGB_888>;` on `st,stm32-ltdc` nodes. NXP eLCDIF now advertises `PIXEL_FORMAT_XRGB_8888` in place of `PIXEL_FORMAT_ARGB_8888`.

### Display event callbacks (4.4.0)

Use `display_register_event_cb()` and `display_unregister_event_cb()` to subscribe to display-device events.

### Display pixel formats (migration-4.4)

Replace `PIXEL_FORMAT_BGR_565` and `PANEL_PIXEL_FORMAT_BGR_565` with `PIXEL_FORMAT_RGB_565X` and `PANEL_PIXEL_FORMAT_RGB_565X` for byte-swapped RGB565. Rename `CONFIG_SDL_DISPLAY_DEFAULT_PIXEL_FORMAT_BGR_565` to `CONFIG_SDL_DISPLAY_DEFAULT_PIXEL_FORMAT_RGB_565X` and `CONFIG_ST7789V_BGR565` to `CONFIG_ST7789V_RGB565X`.

### Display sample RGB565 and BGR565 (migration-4.3)

The display sample now distinguishes RGB565 from BGR565. Recheck color-format overrides derived from the previous sample.

### FT8xx driver instances and interrupt callbacks (migration-4.1)

Pass the target device to FT8xx driver calls. The single-instance wrappers in `<zephyr/drivers/misc/ft8xx/ft8xx_reference_api.h>` retain their signatures. Pass a `void *user_data` context to `ft8xx_register_int()` and accept it in the interrupt handler.

### ILI9341 mirroring (migration-4.4)

Check panel orientation when upgrading an ILI9341 display to 4.4.0. The updated mirroring configuration affects some panels, with a fix planned for 4.4.1.

### LVGL display integration (4.2.0)

LVGL 9.3 supports simultaneous displays with input devices bound to individual displays. The `lvgl-multi-display` sample demonstrates binding. Use `CONFIG_LV_Z_COLOR_MONO_HW_INVERSION` for monochrome hardware inversion.

### LVGL flush priority and buffer section (migration-4.1)

Replace `CONFIG_LV_Z_FLUSH_THREAD_PRIO` with `CONFIG_LV_Z_FLUSH_THREAD_PRIORITY` and convert the configured cooperative priority to an absolute Zephyr thread priority. Replace `CONFIG_LV_Z_VBD_CUSTOM_SECTION` with `CONFIG_LV_Z_VDB_CUSTOM_SECTION`.

### LVGL internal data alignment (4.0.0-update-2)

`LV_ATTRIBUTE_MEM_ALIGN` supplies the alignment for LVGL's internal data structures, including when a GPU requires a specific boundary.

### LVGL memory region placement (4.3.0)

Place the LVGL memory pool in a named Zephyr memory region with `CONFIG_LV_Z_MEMORY_POOL_ZEPHYR_REGION` and `CONFIG_LV_Z_MEMORY_POOL_ZEPHYR_REGION_NAME`. Use `CONFIG_LV_Z_VDB_ZEPHYR_REGION` and `CONFIG_LV_Z_VDB_ZEPHYR_REGION_NAME` to place the display buffers independently.

### LVGL monochrome polarity (migration-4.3)

Remove workarounds for inverted black and white in LVGL on monochrome displays. The `PIXEL_FORMAT_MONO10` and `PIXEL_FORMAT_MONO01` mappings have been corrected.

### MIPI DBI mode strings (migration-4.1)

Change `mipi-mode` from an integer cell to a string on displays using the MIPI DBI driver.

```dts
mipi-mode = "MIPI_DBI_MODE_SPI_4WIRE";
```

### MIPI DBI parallel buses (4.0.0-update-2)

Use `zephyr,mipi-dbi-bitbang` for GPIO-driven 8080 or 6800 parallel buses. The `nxp,lcdic` controller also supports 8080 mode.

### SDL alpha-luminance display format (4.3.0-update-2)

Use `PIXEL_FORMAT_AL_88` for pixels with 8 bits of alpha and 8 bits of luminance. Set `CONFIG_SDL_DISPLAY_DEFAULT_PIXEL_FORMAT_AL_88=y` to make it the SDL display's default and use `CONFIG_SDL_DISPLAY_COLOR_TINT` to configure the tint.

### SDL display pixel formats (4.4.0-update-2)

The display API adds `PIXEL_FORMAT_XRGB_8888`, `PIXEL_FORMAT_BGR_888`, `PIXEL_FORMAT_ABGR_8888`, `PIXEL_FORMAT_RGBA_8888`, and `PIXEL_FORMAT_BGRA_8888`, with matching `CONFIG_SDL_DISPLAY_DEFAULT_PIXEL_FORMAT_*` choices. Devicetree panel definitions can use `PANEL_PIXEL_FORMAT_XRGB_8888`.

### SDL rounded display mask (4.4.0-update-2)

Set `CONFIG_SDL_DISPLAY_ROUNDED_MASK=y` to simulate a rounded display and use `CONFIG_SDL_DISPLAY_ROUNDED_MASK_COLOR` to choose the mask color.

### Sharp memory LCD inversion (4.4.0-update-2)

Configure serial VCOM inversion and its interval with the `serial-vcom-inversion` and `serial-vcom-interval` properties on a `sharp,ls0xx` node. Set `CONFIG_LS0XX_VCOM_THREAD_PRIO` to choose the inversion thread priority.

### SSD1325 display settings (4.4.0-update-2)

Set `CONFIG_SSD1325_DEFAULT_CONTRAST` for startup contrast and `CONFIG_SSD1325_CONV_BUFFER_LINES` for the number of lines in the conversion buffer.

### SSD1363 grayscale properties (migration-4.3)

Change `greyscale` to `grayscale` in SSD1363 Devicetree property names.

### STM32 LTDC RGB565 byte order (migration-4.2)

Request `PIXEL_FORMAT_BGR565` for the 16-bit format on `st,stm32-ltdc` displays that previously used `PIXEL_FORMAT_RGB565`.

## Input and haptics

### Analog axis inversion (migration-4.0)

Rename `invert` to `invert-input` on `analog-axis` nodes. Use `invert-output` to invert the mapped output.

### CAP12xx capacitive input (migration-4.1)

Replace `microchip,cap1203` with `microchip,cap12xx` and put one entry per channel in `input-codes`. Drop `CONFIG_INPUT_CAP1203_POLL` and `CONFIG_INPUT_CAP1203_PERIOD`. Set `int-gpios` for interrupt mode, where `repeat` is supported, or omit it and set `poll-interval-ms` for polling.

### CST8xx touch input (migration-4.4)

Replace `hynitron,cst816s` with `hynitron,cst8xx`. Change the `CONFIG_INPUT_CST816S` prefix to `CONFIG_INPUT_CST8XX` and the Devicetree macro prefix from `CST816S_` to `CST8XX_`.

### Deprecated keyboard scan, crypto shim, and simulator (4.0.0)

The `kscan_api` subsystem and the `CONFIG_CRYPTO_TINYCRYPT_SHIM` driver are deprecated. Update simulation build and test targets from `native_posix` to `native_sim`.

### Haptics fault callbacks (4.4.0)

Use `haptics_register_error_callback()` with a `haptics_error_callback_t` handler to receive driver faults classified by `haptics_error_type`.

### Haptics shell (4.3.0-update-2)

Set `CONFIG_HAPTICS_SHELL=y` to expose haptics controls in shell-enabled builds.

### Input bindings and power management (4.0.0)

Keyboard matrix drivers support power management, and `gpio-keys` accepts `no-disconnect;` for controllers that cannot disconnect their pins. Touchscreen drivers share configuration for screen size, inversion and axis swapping, and `zephyr,input-double-tap` adds double-tap detection.

### Input callback context (migration-4.0)

Add a `void *user_data` parameter to input callbacks and pass the context as the third argument to `INPUT_CALLBACK_DEFINE`. Use `INPUT_CALLBACK_DEFINE(NULL, on_input, NULL);` to register `on_input` for all devices without supplying a context.

### Keyboard matrix polling units (migration-4.4)

Rename `poll-period-ms` and `stable-poll-period-ms` to `poll-period-us` and `stable-poll-period-us`, and multiply each value by 1,000. For example, `poll-period-us = <10000>;` preserves a 10 ms interval.

### Keyboard scan subsystem removal (4.2.0-update-2)

Zephyr 4.2 removes the deprecated `kscan` subsystem. Update applications and drivers that still depend on its API before upgrading.

## Stepper drivers and motion controllers

### H-bridge stepper bindings and migration

**migration-4.1 — GPIO stepper binding.**

Replace `zephyr,gpio-steppers` with `zephyr,gpio-stepper`.

**migration-4.3 — H-bridge stepper binding.**

Replace `zephyr,gpio-stepper` with `zephyr,h-bridge-stepper` in Devicetree.

**migration-4.4 — H-bridge stepper migration.**

Rename `zephyr,h-bridge-stepper` to `zephyr,h-bridge-stepper-ctrl`, delete `en-gpios`, and use `lut-step-gap` in place of `micro-step-res`. Remove `stepper_enable()`, `stepper_disable()`, `stepper_set_micro_step_res()`, and `stepper_get_micro_step_res()` calls on H-bridge controllers.

### Step and direction motion migration (migration-4.4)

Move `step-gpios`, `dir-gpios`, `invert-direction`, and `counter` from step/direction driver nodes to a `zephyr,gpio-step-dir-stepper-ctrl` node and link it to the existing driver with a property such as `stepper-driver = <&motor_driver>;`. On `adi,tmc2209`, replace `msx-gpios` with `m0-gpios` and `m1-gpios`.

### Step and direction stepper support (4.1.0)

Use `CONFIG_STEP_DIR_STEPPER` to enable the step and direction stepper driver.

### Stepper controller and driver bindings (4.4.0-update-2)

Use `stepper_ctrl_configure_ramp()` to configure motion ramps through the stepper controller API. Devicetree distinguishes controller and driver bindings, for example `adi,tmc50xx-stepper-ctrl` and `adi,tmc50xx-stepper-driver` for hardware or `zephyr,fake-stepper-ctrl` and `zephyr,fake-stepper-driver` for tests.

### Stepper enable and disable calls (migration-4.2)

Replace `stepper_enable(dev, true)` with `stepper_enable(dev)` and `stepper_enable(dev, false)` with `stepper_disable(dev)`.

### Stepper event configuration (migration-4.4)

Replace `CONFIG_STEPPER_STEP_DIR_GENERATE_ISR_SAFE_EVENTS` with `CONFIG_STEPPER_CTRL_ISR_SAFE_EVENTS`, which now defaults to enabled. Use `CONFIG_STEPPER_CTRL_EVENT_QUEUE_LEN` in place of `CONFIG_STEPPER_STEP_DIR_EVENT_QUEUE_LEN`.

### Stepper motion API migration

**migration-4.1 — Stepper movement and timing.**

Use `stepper_set_reference_position()`, `stepper_move_by()`, and `stepper_move_to()` in place of `stepper_set_actual_position()`, `stepper_move()`, and `stepper_set_target_position()`. Replace `stepper_set_max_velocity()` with `stepper_set_microstep_interval()`, passing the interval in nanoseconds, and set it before calling `stepper_run()` in place of `stepper_enable_constant_velocity_mode()`.

**migration-4.4 — Stepper motion calls and events.**

Call `stepper_ctrl_*` on the controller for `move_by`, `move_to`, `is_moving`, `run`, `stop`, `set_reference_position`, `get_actual_position`, and `set_microstep_interval`. Use `enum stepper_ctrl_event` and change the `STEPPER_EVENT_` prefix to `STEPPER_CTRL_EVENT_` for controller events.

### TMC50xx and TMC51xx Devicetree layout (migration-4.4)

Update existing `adi,tmc50xx` and `adi,tmc51xx` nodes to use their multifunction-device layout.

### TMC50xx stepper driver

**migration-4.1 — TMC50xx stepper driver.**

The `tmc5041` driver is now `tmc50xx`. Use `CONFIG_STEPPER_ADI_TMC50XX_RAMP_GEN` in place of `CONFIG_STEPPER_ADI_TMC_RAMP_GEN` and configure velocity for `adi,tmc50xx` through `tmc50xx_stepper_set_max_velocity()` or `tmc50xx_stepper_set_ramp()`. Update affected properties to `en-spreadcycle`, `i-scale-analog`, `index-otpw`, `index-step`, `internal-rsense`, `lock-gconf`, `mstep-reg-select`, `pdn-disable`, `poscmp-enable`, and `test-mode`.

**4.1.0-guide — TMC50xx index output property.**

Rename `index_optw` to `index-otpw` in TMC50xx Devicetree overlays. The letter order changes along with the separator.

## USB device, host, and Type-C

### CMSIS-DAP initialization (migration-4.4)

Use the `cmsis-dap` sample as the migration reference for initializing and configuring DAP Link with the USB backend.

### Firmware update, console, and WebUSB on the new USB stack (4.1.0-update-2)

Use `samples/subsys/usb/dfu-next` for a basic USB Device Firmware Upgrade device, `samples/subsys/usb/console-next` for a CDC ACM console, and `samples/subsys/usb/webusb-next` for browser-to-device data exchange.

### STM32U5 USB high-speed PHY reference (migration-4.3)

Set `clock-reference` on `st,stm32u5-otghs-phy` nodes to select the PHY reference clock (`CLKSEL`) that matches the RCC `OTGHSSEL` kernel clock selection.

### USB controller migration (migration-4.4)

Replace `maxim,max3421e_spi` with `maxim,max3421e-spi`. Update out-of-tree UDC drivers for control-transfer buffers allocated by the USB Device Next stack.

### USB Device Next becomes the default (4.3.0)

Zephyr now defaults to the UDC-based USB device stack, which supports multiple active controllers and runtime configuration. The legacy device stack is deprecated and scheduled for removal in 4.5.

### USB host class drivers (4.4.0)

The experimental USB host stack adds a host-class driver framework and can capture from UVC cameras. The `usb-host-uvc` sample demonstrates the host role.

### USB host configuration validation (2026-10-zephyrproject-rtos-zephyr-release-notes)

In 4.3.2, USB host device initialization fails when the device exposes zero configurations.

### USB MIDI 2.0 devices (4.1.0)

Zephyr can expose a USB MIDI 2.0 device to controllers and instruments. The `usb-midi2-device` sample demonstrates the class, which uses the `zephyr,midi2-device` compatible.

### USB networking on the new device stack (4.0.0)

The new USB device stack implements CDC NCM, so it can expose a network interface over USB. Echo Server and zperf demonstrate the use of this class.

### USB Video Class device lifecycle

**4.2.0 — USB Video Class devices.**

Expose a camera or another Zephyr video source over USB with the `zephyr,uvc-device` compatible and use `uvc_set_video_dev()` to associate the source with the USB video device. The `uvc` sample demonstrates the setup.

**migration-4.3 — USB Video Class source format.**

Set the source video device's format and frame rate in the application after the USB host selects the format. The USB Video Class driver previously applied both settings to the source device.

**migration-4.4 — USB video device migration.**

Replace `uvc_set_video_dev()` and `uvc_add_format()` with `uvc_device_init()` and `uvc_device_add_format()`. The device lifecycle uses `uvc_device_enable()` and `uvc_device_shutdown()`.

### USB-C alert callback (migration-4.4)

Remove `alert_handler_cb` from `tcpc_driver_api` initializers and use the callback registered through `tcpc_set_alert_handler_cb()`.

### USB-C dual-role power (4.4.0-update-2-2)

The `zephyr,usb-c-pwrctrl` Devicetree binding supports USB-C power control. The `samples/subsys/usb_c/drp` sample shows a USB Power Delivery application that can act as a power source or sink. [Binding](https://docs.zephyrproject.org/4.4.0/build/dts/api/bindings/usb-c/zephyr%2Cusb-c-pwrctrl.html#std-dtcompatible-zephyr-usb-c-pwrctrl) · [Sample](https://docs.zephyrproject.org/4.4.0/samples/subsys/usb_c/drp/README.html#usb-c-drp)

## Video and media pipelines

### 8-bit Bayer format names (migration-4.2)

Use `VIDEO_PIX_FMT_SBGGR8`, `VIDEO_PIX_FMT_SGBRG8`, `VIDEO_PIX_FMT_SGRBG8`, and `VIDEO_PIX_FMT_SRGGB8` in place of the corresponding constants without the leading `S` before the Bayer pattern.

### Camera sensor configuration (migration-4.4)

Replace `CONFIG_VIDEO_HIMAX_HM01B0` with `CONFIG_VIDEO_HM01B0` and `CONFIG_VIDEO_OV7670` with `CONFIG_VIDEO_OV767X`. Verify the reset GPIO polarity on `ovti,ov2640` nodes because the driver now uses the opposite active level from earlier releases.

### Emulated video pipelines (4.1.0-update-2)

Use `zephyr,video-emul-imager` and `zephyr,video-emul-rx` to describe an emulated imager and receiver when testing a video pipeline without those hardware components.

### ESP32-S3 LCD_CAM topology

**migration-4.4 — ESP32-S3 LCD_CAM nodes.**

Keep common pinctrl, clock, and interrupt properties on the `espressif,esp32-lcd-cam` parent and move camera properties to the `espressif,esp32-lcd-cam-dvp` child, which `zephyr,camera` must reference. Use the `espressif,esp32-lcd-cam-mipi-dbi` child for LCD output.

**4.4.0-guide — ESP32-S3 LCD_CAM node labels.**

Use `&lcd_cam_dvp` to target the camera child and `&lcd_cam_disp` to target the display child in ESP32-S3 Devicetree overlays.

### High-bit-depth video pixel formats (4.2.0-update-2)

Use the `VIDEO_PIX_FMT_Y10`, `VIDEO_PIX_FMT_Y12`, `VIDEO_PIX_FMT_Y14`, and `VIDEO_PIX_FMT_Y16` formats for grayscale video. Packed Bayer formats support 10, 12, and 14 bits for all four Bayer patterns, including `VIDEO_PIX_FMT_SRGGB10P` for packed 10-bit RGGB.

### Multimedia Pipeline (2026-10-zephyrproject-rtos-zephyr-release-notes)

Use the experimental `mpipe` subsystem to link source, transform, and sink elements into a zero-copy media pipeline. [Multimedia Pipeline](https://docs.zephyrproject.org/latest/services/mpipe/index.html#mpipe)

### Software-generated video source

**4.2.0-update-2 — Software-generated video source.**

Use the `video-sw-generator` build snippet to add a software-generated video source when working without a camera. Its Devicetree compatible is `zephyr,video-sw-generator`.

**migration-4.2 — Native simulator video builds.**

Add `--snippet video-sw-generator` to `west build` for video samples and projects targeting `native_sim`.

### STM32 DCMI sensor interface (migration-4.2)

Move bus width and synchronization settings to the video endpoint bindings for `st,stm32-dcmi`. Replace the `capture-rate` Devicetree property with a call to `video_set_frmival()`.

### Video buffer allocation timeouts (migration-4.1)

Supply a timeout to `video_buffer_alloc()` and `video_buffer_aligned_alloc()`.

### Video buffer sizing and placement

**migration-4.3 — Video buffer sizing.**

Remove references to `video_caps.min_line_count` and `video_caps.max_line_count`. Size buffers using `video_format.size`.

**4.4.0 — Video buffer placement and import.**

Use `video_import_buffer()` to bring an existing buffer into the video API. Select the pool heap size with `CONFIG_VIDEO_BUFFER_POOL_HEAP_SIZE`, or use `CONFIG_VIDEO_BUFFER_POOL_ZEPHYR_REGION` and `CONFIG_VIDEO_BUFFER_POOL_ZEPHYR_REGION_NAME` for Devicetree memory placement.

**migration-4.4 — Video buffer size and pixel layouts.**

Replace `CONFIG_VIDEO_BUFFER_POOL_SZ_MAX` with `CONFIG_VIDEO_BUFFER_POOL_HEAP_SIZE`, which sizes the entire pool in bytes. Swap uses of `VIDEO_PIX_FMT_ARGB32` and `VIDEO_PIX_FMT_BGRA32` to preserve the previous byte layout, and use the new `VIDEO_PIX_FMT_XBGR32`, `VIDEO_PIX_FMT_BGRX32`, or `VIDEO_PIX_FMT_RGBX32` for those padding layouts.

### Video controls and selection

**migration-4.1 — Video control IDs.**

Use the V4L2-aligned control IDs from `<zephyr/drivers/video-controls.h>`. For example, replace `VIDEO_CID_CAMERA_GAIN` with `VIDEO_CID_GAIN`.

**4.2.0 — Video control and selection API.**

Remove the `get_ctrl` member from `video_driver_api` initializers and use the `video_api_ctrl_t` interface for driver controls. Applications can inspect available controls with `video_query_ctrl()` and manage selection rectangles with `video_set_selection()` and `video_get_selection()`.

**migration-4.2 — Video control query device.**

Set the `dev` member of your `struct video_ctrl_query` and call `video_query_ctrl(&query)` with only the query pointer.

### Video CSI link frequency (4.2.0-update-2)

Query the CSI link frequency with `video_get_csi_link_freq()`. `VIDEO_CID_LINK_FREQ` identifies the link-frequency control.

### Video endpoint, stream, and format APIs (migration-4.2)

Remove `video_endpoint_id` arguments and supply a `video_buf_type` to `video_stream_start()`, `video_stream_stop()`, and the driver's `set_stream` callback. Use the driver-provided `video_format.pitch` when sizing buffers.

### Video formats and buffer handling (4.3.0)

Use `uvc_add_format()` to add formats to a USB Video Class device. The video format carries a `size` field, and the API exposes `video_estimate_fmt_size()` for size estimation and `video_transfer_buffer()` for buffer transfer.

### Video frame intervals, partial frames, and allocation (4.0.0)

The video API supports frame-rate control and partial transfers through the video buffer's `line_offset` field. Enable `CONFIG_VIDEO_BUFFER_USE_SHARED_MULTI_HEAP=y` for multi-heap allocation and use `video-interfaces.yaml` for common video link properties in bindings.

### Video pixel size and streaming (4.1.0)

Replace `video_pix_fmt_bpp()` with `video_bits_per_pixel()` and update size calculations to use bits per pixel. The replacement supports color depths beyond 8 bits, and video drivers now implement `video_set_stream()` in place of `video_stream_start()` and `video_stream_stop()`.

### Video sample layouts (4.4.0-update-2)

Use `VIDEO_PIX_FMT_SBGGR8P16`, `VIDEO_PIX_FMT_SGBRG8P16`, `VIDEO_PIX_FMT_SGRBG8P16`, `VIDEO_PIX_FMT_SRGGB8P16`, or `VIDEO_PIX_FMT_Y8P16` for 8-bit Bayer or grayscale samples in 16-bit words. Use layout predicates such as `VIDEO_FMT_IS_PADDED`, `VIDEO_FMT_IS_MIPI_PACKED`, `VIDEO_FMT_IS_SEMI_PLANAR`, and `VIDEO_FMT_IS_FULL_PLANAR`, or format iterators such as `VIDEO_FOREACH_BAYER_PADDED` and `VIDEO_FOREACH_YUV_SEMI_PLANAR`, to handle the formats a driver supports.
