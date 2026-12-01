# System, Runtime, and Logging

## Public headers and macros

### Variadic argument macros (5.4)

Rename uses of `__VA_NARG__` to `ESP_VA_NARG`. Its related macros also moved to the `ESP` prefix.

### Target-specific ROM header paths (5.4)

Drop the chip-directory prefix from ROM includes after the target headers move. For example, change `#include "esp32s3/rom/efuse.h"` to `#include "rom/efuse.h"`.

### ROM miniz headers (5.4)

The target-specific `rom/miniz.h` headers have been removed.

### RTC time header (5.5)

Replace the deprecated target-specific `{IDF_TARGET_NAME}/rtc.h` include with the public time header.

```c
#include "esp_rtc_time.h"
```

### ROM serial output header (6.0.0)

For ROM serial output, replace deprecated `esp_rom_uart.h` includes with `esp_rom_serial_output.h`.

### Bootloader and system headers (6.0)

Switch bootloader debug builds from the removed `CONFIG_BOOTLOADER_COMPILER_OPTIMIZATION_NONE` to `CONFIG_BOOTLOADER_COMPILER_OPTIMIZATION_DEBUG`. Include `esp_memory_utils.h` and `esp_intr_types.h` in place of `soc_memory_types.h` and `intr_types.h`. Xtensa code using special registers should include `xt_specreg.h` and use the `XT_REG_*` names.

## C library, constructors, and assertions

### Picolibc selection (5.5.0)

Set `CONFIG_LIBC_PICOLIBC=y` to link an application with Picolibc.

### Picolibc default and C library headers (6.0)

Picolibc is the default, with `stdin`, `stdout`, and `stderr` shared across tasks. `CONFIG_LIBC_PICOLIBC_NEWLIB_COMPATIBILITY` defaults on for limited compatibility with libraries built against Newlib, and `CONFIG_LIBC_NEWLIB=y` selects Newlib when task-local stream reassignment is needed. Use `<signal.h>` in Picolibc builds and include `<dirent.h>` for directory function declarations with the new toolchain.

### C++ filesystem support (5.5.0)

Applications can use the C++ standard library’s `<filesystem>` header and `std::filesystem` operations on mounted filesystems.

### Global constructor order (6.0)

Startup processes non-priority global constructors in ascending order on both Xtensa and RISC-V, reversing the earlier order for these constructors. Registration code that relied on reverse execution may need to append entries where it used to prepend them. For explicit ordering, use `__attribute__((constructor(priority)))` with a lower numeric priority for earlier execution.

### Assertions in release builds (6.0)

`CONFIG_COMPILER_ASSERT_NDEBUG_EVALUATE` now defaults to off, so an `assert()` expression is skipped when `NDEBUG` is set. Move any calls or state changes that must occur in release builds outside `assert()`.

## FreeRTOS, ring buffers, and IRAM placement

### FreeRTOS task stacks in external memory (5.4.0)

Replace `CONFIG_SPIRAM_ALLOW_STACK_EXTERNAL_MEMORY=y` with `CONFIG_FREERTOS_TASK_CREATE_ALLOW_EXT_MEM=y`. PSRAM can now serve as stack memory when it is available only through capability-based allocation.

### Allow-split ring buffer receives (5.5.0)

Use `xRingbufferReceiveSplit()` or `xRingbufferReceiveSplitFromISR()` for allow-split ring buffers. `xRingbufferReceive()` and `xRingbufferReceiveFromISR()` now reject this buffer type.

### FreeRTOS compatibility APIs (6.0)

Use `xTaskGetCoreID()`, `xTaskGetIdleTaskHandleForCore()`, and `xTaskGetCurrentTaskHandleForCore()` in place of the affinity and `ForCPU` variants, and use `xTaskDelayUntil()` in place of `vTaskDelayUntil()`. Replace `xQueueGenericReceive()` with `xQueueReceive()`, `xQueuePeek()`, or `xQueueSemaphoreTake()` according to the old call's purpose.

### FreeRTOS task cleanup hook (6.0.0)

The port no longer calls application-defined `vPortCleanUpTCB()`, and `CONFIG_FREERTOS_ENABLE_STATIC_TASK_CLEAN_UP` was removed. Move cleanup that relied on this hook into the application's task lifecycle.

### Public task snapshots (6.0)

Use `freertos/freertos_debug.h` in place of `freertos/task_snapshot.h`. When taking snapshots while the scheduler is running, suspend it with `vTaskSuspendAll()` before the calls and resume it with `xTaskResumeAll()` afterward.

### Flash placement for system routines (5.5.0)

With `CONFIG_SPI_FLASH_AUTO_SUSPEND` enabled, `CONFIG_ESP_INTR_IN_IRAM`, `CONFIG_LOG_IN_IRAM`, and `CONFIG_LIBC_MISC_IN_IRAM` let a project choose IRAM or flash for selected interrupt, logging, and libc routines. `CONFIG_FREERTOS_PLACE_ISR_FUNCTIONS_INTO_FLASH=y` also lets FreeRTOS APIs called from ISR context reside in flash.

### FreeRTOS, ring buffer, and SPI IRAM settings (6.0)

Most FreeRTOS and ring-buffer functions now default to flash. Use `CONFIG_FREERTOS_IN_IRAM=y` and `CONFIG_RINGBUF_IN_IRAM=y` for code that needs the corresponding functions in IRAM. The old `*_PLACE_FUNCTIONS_INTO_FLASH` settings were removed. `CONFIG_SPI_MASTER_IN_IRAM` now depends on `CONFIG_FREERTOS_IN_IRAM`.

## Heap capabilities and memory attributes

### SIMD-capable heap allocations (5.5.0)

Request `MALLOC_CAP_SIMD` when a buffer will be used with SIMD instructions on supported targets.

```c
void *buffer = heap_caps_malloc(256, MALLOC_CAP_SIMD);
```

### Per-task peak heap usage (5.5.0)

Enable heap task tracking to report peak heap usage per task in addition to current usage.

### Executable heap capability (6.0)

`MALLOC_CAP_EXEC` can be absent at compile time with memory protection enabled. Guard code that requests this capability with `#ifdef MALLOC_CAP_EXEC` and handle the configurations where executable heap allocation is unavailable.

### External RAM and RTC attributes (6.0)

Use `EXT_RAM_BSS_ATTR` in place of `EXT_RAM_ATTR` for data in PSRAM-backed BSS. Guard `RTC_*_ATTR` uses for the targets that have RTC memory.

### Unencrypted PSRAM allocations (5.5.0-2; releases)

In v5.5.5, v6.0.3, and v6.1, enable `CONFIG_SPIRAM_ENC_EXEMPT` to reserve an unencrypted region of PSRAM. Allocate from it with `MALLOC_CAP_SPIRAM_NO_ENC` for buffers that need to avoid PSRAM encryption's alignment constraints.

```c
#include "esp_heap_caps.h"

void *buffer = heap_caps_malloc(256, MALLOC_CAP_SPIRAM_NO_ENC);
```

[v6.0.3 change](https://github.com/espressif/esp-idf/commit/255cce5d1f4054f4540bc597871485c7a6bb20ff) · [v6.1 change](https://github.com/espressif/esp-idf/commit/48113889108f32ed1634d52bcf121add72681faf)

## VFS and serial console I/O

### UART VFS short reads (5.5.0)

UART VFS `read()` can return the available bytes before filling the requested buffer. An end-of-line byte no longer forces an early return, so accumulate bytes or parse line delimiters in the caller as needed.

### USB CDC VFS polling (5.5.0)

USB CDC supports `select()`. A nonblocking VFS `read()` can return the bytes already available before filling the requested buffer.

### VFS operation types and driver APIs (6.0)

Migrate legacy `esp_vfs_t` registrations to the `esp_vfs_fs_ops_t` API. Replace `esp_vfs_dev_uart_*` with `uart_vfs_dev_*` and `esp_vfs_dev_usb_serial_jtag_*` with `usb_serial_jtag_vfs_*`. Remove explicit `esp_vfs_console` dependencies after its move to the common `esp_stdio` component.

### USB CDC ROM console dependency (6.0.0)

Declare `REQUIRES esp_usb_cdc_rom_console` in the component registration when using `esp_vfs_cdcacm.h`. The header moved to that component.

### VFS termios default (6.0.0)

Termios support in VFS defaults to disabled. Enable it explicitly in the project configuration if the application uses termios APIs.

## NVS and filesystems

### Small read-only NVS partitions (5.5.0)

To use an NVS partition smaller than `0x3000`, mark it `readonly` in the partition table CSV and use an image with no empty pages.

```csv
settings, data, nvs, , 0x2000, readonly
```

### Bootloader NVS reads (5.5.0)

Custom bootloaders can use limited NVS support to read stored data before starting the application, including from encrypted NVS partitions.

### FAT free-space calculation (5.5.0)

Set `CONFIG_FATFS_DONT_TRUST_FREE_CLUSTER_CNT=y` or `CONFIG_FATFS_DONT_TRUST_LAST_ALLOC=y` to ignore the corresponding stored FAT metadata when calculating free space or locating free clusters.

### Runtime FAT volume mapping (5.5.0)

FatFs exposes a writable `VolToPart` table, so applications using volume-to-partition mapping can change it at runtime.

### LittleFS images on Windows (5.5.0)

LittleFS filesystem images can now be generated on Windows as part of the build.

### FatFs buffer and filename defaults (6.0.0)

FatFs enables dynamically allocated buffers and long filenames by default.

### FatFs SD mount arguments (6.0.0)

Supply all arguments to `esp_vfs_fat_sdmmc_mount()` and `esp_vfs_fat_sdspi_mount()`. Missing arguments now return `ESP_ERR_INVALID_ARG`.

## OTA, rollback, and boot compatibility

### Pre-encrypted OTA example (5.5)

Find the `pre_encrypted_ota` example at `esp_encrypted_img/examples/pre_encrypted_ota` in the `idf-extra-components` repository.

### Resumable OTA downloads (5.5.0)

An OTA updater can resume a partially downloaded image after an error or reboot.

### OTA updates for data and boot partitions (5.5.0)

OTA can update partitions such as the bootloader, partition table, and NVS in addition to application slots. The partition table also supports the `primary` subtype for the `bootloader` and `partition_table` types.

### OTA chip-revision checks (5.5.0)

HTTPS OTA validates an image’s minimum and maximum chip revisions. Set both bounds to match the hardware revisions intended to receive the image.

### OTA begin and the previous boot slot (5.5.0)

`esp_ota_begin()` invalidates the OTA-data slot for the last booted app. Account for this if an update flow relies on that slot’s previous boot selection.

### Rollback without an immediate restart (5.5.0)

Use `esp_ota_mark_app_invalid_rollback()` to mark the application invalid for rollback and let the application choose when to restart.

### HTTPS OTA and application metadata (6.0)

Set `CONFIG_ESP_HTTPS_OTA_ENABLE_PARTIAL_DOWNLOAD=y` before enabling partial HTTP downloads in the OTA configuration. For application metadata, include `esp_app_desc.h` from `esp_app_format` and use `esp_app_get_description()` and `esp_app_get_elf_sha256()` in place of the removed OTA wrappers.

### Plain HTTP in HTTPS OTA (2026-11-espressif-esp-idf-release-notes)

In v6.1.1 and v5.4.5, `esp_https_ota` rejects `http://` URLs by default. Explicitly enable HTTP downloads if your update server uses plain HTTP. [v6.1.1 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.1.1) · [v5.4.5 release notes](https://github.com/espressif/esp-idf/releases/tag/v5.4.5)

### ESP32-P4 v3.x boot with PSRAM XIP (2026-11-espressif-esp-idf-release-notes)

ESP-IDF v6.1.1 fixes repeated `CHIP_LP_WDT_RESET` on ESP32-P4 v3.x when an application uses PSRAM XIP and the bootloader was built with ESP-IDF v5.5.2 through v5.5.4. [v6.1.1 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.1.1)

### ESP32-P4 boot after flash remapping (2026-11-espressif-esp-idf-release-notes)

ESP-IDF v6.1.1 and v5.4.5 fix ESP32-P4 boot failures caused by stale L1 flash data after the bootloader remaps flash. Affected boots can fail in `esp_mmu_map_init` or `pmu_init`. [v6.1.1 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.1.1) · [v5.4.5 release notes](https://github.com/espressif/esp-idf/releases/tag/v5.4.5)

## Sleep clocks, wakeup, and retention

### RTC slow-clock selection (5.4.0; 6.0.0)

**5.4.0:** On ESP32-C6, set `CONFIG_RTC_CLK_SRC_USE_DANGEROUS_RC32K_ALLOWED=y` before selecting RC32K as the RTC slow clock. ESP32-H2 and ESP32-P4 no longer offer RC32K as an RTC slow-clock choice.

**6.0.0:** Select another RTC slow-clock source on ESP32-C6. The RC32K selection `CONFIG_RTC_CLK_SRC_INT_RC32K` and its opt-in `CONFIG_RTC_CLK_SRC_USE_DANGEROUS_RC32K_ALLOWED` were removed.

### ESP32-P4 light-sleep storage (5.4.0)

ESP32-P4 supports PSRAM retention in light sleep. Keep the default `CONFIG_ESP_SLEEP_KEEP_DCDC_ALWAYS_ON=y` when Flash or PSRAM must read correctly after light sleep.

### ESP32-P4 deep-sleep GPIO hold (5.4.0)

ESP32-P4 no longer supports holding GPIO state through deep sleep. Account for this if external hardware depends on a pin retaining its level while the chip sleeps.

### ETM light-sleep retention (5.4.0)

Set `allow_pd` in the ETM driver configuration to allow power-down in light sleep while retaining the ETM configuration across wake.

### Peripheral state retention in light sleep (5.5.0)

MCPWM supports sleep retention. SPI slave and SPI slave HD support retention on ESP32-C6, ESP32-H2, ESP32-P4, ESP32-C5, and ESP32-C61.

### Battery-backed sleep and RTC (5.5.0)

ESP32-P4 can switch to VBAT during deep sleep. ESP32-H2 adds RTC battery backup support.

### Simultaneous sleep wakeup causes (6.0)

Use `esp_sleep_get_wakeup_causes()` and check each source separately. The result is a bitmap indexed by the `esp_sleep_wakeup_cause_t` values.

```c
uint32_t causes = esp_sleep_get_wakeup_causes();
bool woke_from_timer = (causes & BIT(ESP_SLEEP_WAKEUP_TIMER)) != 0;
bool woke_from_ext1 = (causes & BIT(ESP_SLEEP_WAKEUP_EXT1)) != 0;
```

### GPIO wakeup with peripheral power-down (6.0)

Use `esp_sleep_enable_gpio_wakeup_on_hp_periph_powerdown()` with `esp_sleep_gpio_wake_up_mode_t` for a pin mask, or `gpio_wakeup_enable_on_hp_periph_powerdown_sleep()` and `gpio_wakeup_disable_on_hp_periph_powerdown_sleep()` for an individual GPIO. Test pin eligibility with `GPIO_IS_HP_PERIPH_PD_WAKEUP_VALID_IO()`. These replace the deep-sleep-specific interfaces and also support light sleep with `CONFIG_PM_POWER_DOWN_PERIPHERAL_IN_LIGHT_SLEEP=y`.

### Runtime sleep retention (6.1)

Applications can attach and detach sleep-retention modules while running. [Sleep retention change](https://github.com/espressif/esp-idf/commit/d7a2e1516428ae0fbe67a57dadbc3c4c6c00730e)

## LP-core and ULP programs

### LP-core wake sources and peripherals (5.4.0)

LP-core programs can wake on LP-IO and ETM events. The LP voice activity detector can wake either the HP or LP core, and ESP32-P4 LP-core programs can now use LP ADC and LP SPI.

### Cross-core critical sections (5.4.0)

Use the new LP-core critical section for data shared between the main CPU and the LP CPU. Both cores can enter the same critical section.

### Multiple ULP binaries (5.5.0)

Use binary-specific prefixes when embedding more than one ULP binary in an application so that the generated variable names stay distinct.

### LP-core debugging and output (5.4.0)

OpenOCD can debug the LP core. LP-core print output can be routed to the HP-core console UART, and ULP and LP-core builds now generate `compile_commands.json`.

### LP-core timer and UART wakeup (5.5.0)

The LP core supports LP Timer interrupts and LP UART wakeup modes.

### LP-core exceptions during deep sleep (6.0)

An LP-core exception now wakes the main CPU by default. Set `CONFIG_ULP_TRAP_WAKEUP=n` to disable this behavior.

### ESP32-P4 LP-SPI transfer modes (releases)

On ESP32-P4 with v6.0 through v6.0.3, LP-SPI full-duplex and LSB-first master/slave transfers can return stale or zero data on MISO. Use 3-wire (SIO) transfers on those releases or upgrade to v6.1 for the fix. [v6.0.3 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.0.3)

## Logging and runtime diagnostics

### Buffer logging macros (5.4)

Replace deprecated `esp_log_buffer_hex` and `esp_log_buffer_char` calls with `ESP_LOG_BUFFER_HEX` and `ESP_LOG_BUFFER_CHAR`, respectively.

### Log coloring (5.4)

`CONFIG_LOG_COLORS` now defaults to off, and IDF Monitor adds color on the host by default. Set `CONFIG_LOG_COLORS=y` for device-generated colors in other monitors. Run `idf.py monitor --disable-auto-color` to disable IDF Monitor’s automatic coloring.

### Optional Log V2 and formatting (5.5)

Select Log V2 with `CONFIG_LOG_VERSION` and guard V2-specific formatting with `ESP_LOG_VERSION == 2` in code that also supports V1. For direct writes, migrate `esp_log_write()` and `esp_log_writev()` to `esp_log()` and `esp_log_va()` with a configuration argument such as `ESP_LOG_CONFIG_INIT(ESP_LOG_ERROR)`, or let `ESP_LOG_LEVEL_LOCAL()` apply V2 formatting.

```c
#if ESP_LOG_VERSION == 2
    ESP_LOG_LEVEL_LOCAL(ESP_LOG_ERROR, "app", "Initialization failed");
#endif
```

### Binary logging (5.5.0)

Log V2 supports binary log output. Select V2 before enabling binary logging in the project configuration.

### Frame-pointer backtraces (5.5.0)

Set `CONFIG_ESP_SYSTEM_USE_FRAME_POINTER=y` to generate frame pointers for runtime backtracing.

### App Trace transport and API (6.0)

Depend on `esp_trace` and select the App Trace transport explicitly. App Trace calls no longer accept a destination argument. Configure the destination in menuconfig or override it with `esp_apptrace_get_user_params()` and `esp_trace_get_user_params()`. For standalone App Trace over UART0, use the following settings.

```kconfig
CONFIG_ESP_TRACE_ENABLE=y
CONFIG_ESP_TRACE_LIB_NONE=y
CONFIG_ESP_TRACE_TRANSPORT_APPTRACE=y
CONFIG_APPTRACE_DEST_UART=y
CONFIG_APPTRACE_DEST_UART_NUM=0
```

### SystemView trace library (6.0)

Declare `espressif/esp_sysview: "^1"` in the component manifest and select `External library from component registry` in the ESP Trace Configuration menu. SystemView now shares the transport's JTAG or UART destination.

### GNU coverage component (6.0)

Declare `espressif/esp_gcov: "^1"` in the component manifest, include `esp_gcov.h`, and switch from `CONFIG_APPTRACE_GCOV_ENABLE` to `CONFIG_ESP_GCOV_ENABLE`.

### Core dump formats and empty partitions (6.0)

Use ELF dumps with SHA-256 integrity checks. Binary dumps and CRC32 are gone. Treat `ESP_ERR_NOT_FOUND` from `esp_core_dump_partition_and_size_get()` as an erased partition.
