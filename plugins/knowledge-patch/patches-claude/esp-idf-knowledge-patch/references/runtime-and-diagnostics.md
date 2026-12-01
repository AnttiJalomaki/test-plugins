# Runtime and Diagnostics

## FreeRTOS, ring buffers, memory allocation, and attributes

### FreeRTOS task stacks in external memory

*Attribution: 5.4.0.*

Replace `CONFIG_SPIRAM_ALLOW_STACK_EXTERNAL_MEMORY=y` with `CONFIG_FREERTOS_TASK_CREATE_ALLOW_EXT_MEM=y`. PSRAM can now serve as stack memory when it is available only through capability-based allocation.

### Allow-split ring buffer receives

*Attribution: 5.5.0.*

Use `xRingbufferReceiveSplit()` or `xRingbufferReceiveSplitFromISR()` for allow-split ring buffers. `xRingbufferReceive()` and `xRingbufferReceiveFromISR()` now reject this buffer type.

### FreeRTOS compatibility APIs

*Attribution: 6.0.*

Use `xTaskGetCoreID()`, `xTaskGetIdleTaskHandleForCore()`, and `xTaskGetCurrentTaskHandleForCore()` in place of the affinity and `ForCPU` variants, and use `xTaskDelayUntil()` in place of `vTaskDelayUntil()`. Replace `xQueueGenericReceive()` with `xQueueReceive()`, `xQueuePeek()`, or `xQueueSemaphoreTake()` according to the old call's purpose.

### FreeRTOS task cleanup hook

*Attribution: 6.0.0.*

The port no longer calls application-defined `vPortCleanUpTCB()`, and `CONFIG_FREERTOS_ENABLE_STATIC_TASK_CLEAN_UP` was removed. Move cleanup that relied on this hook into the application's task lifecycle.

### Public task snapshots

*Attribution: 6.0.*

Use `freertos/freertos_debug.h` in place of `freertos/task_snapshot.h`. When taking snapshots while the scheduler is running, suspend it with `vTaskSuspendAll()` before the calls and resume it with `xTaskResumeAll()` afterward.

### Flash placement for system routines

*Attribution: 5.5.0.*

With `CONFIG_SPI_FLASH_AUTO_SUSPEND` enabled, `CONFIG_ESP_INTR_IN_IRAM`, `CONFIG_LOG_IN_IRAM`, and `CONFIG_LIBC_MISC_IN_IRAM` let a project choose IRAM or flash for selected interrupt, logging, and libc routines. `CONFIG_FREERTOS_PLACE_ISR_FUNCTIONS_INTO_FLASH=y` also lets FreeRTOS APIs called from ISR context reside in flash.

### FreeRTOS, ring buffer, and SPI IRAM settings

*Attribution: 6.0.*

Most FreeRTOS and ring-buffer functions now default to flash. Use `CONFIG_FREERTOS_IN_IRAM=y` and `CONFIG_RINGBUF_IN_IRAM=y` for code that needs the corresponding functions in IRAM. The old `*_PLACE_FUNCTIONS_INTO_FLASH` settings were removed. `CONFIG_SPI_MASTER_IN_IRAM` now depends on `CONFIG_FREERTOS_IN_IRAM`.

### SIMD-capable heap allocations

*Attribution: 5.5.0.*

Request `MALLOC_CAP_SIMD` when a buffer will be used with SIMD instructions on supported targets.

```c
void *buffer = heap_caps_malloc(256, MALLOC_CAP_SIMD);
```

### Per-task peak heap usage

*Attribution: 5.5.0.*

Enable heap task tracking to report peak heap usage per task in addition to current usage.

### Executable heap capability

*Attribution: 6.0.*

`MALLOC_CAP_EXEC` can be absent at compile time with memory protection enabled. Guard code that requests this capability with `#ifdef MALLOC_CAP_EXEC` and handle the configurations where executable heap allocation is unavailable.

### External RAM and RTC attributes

*Attribution: 6.0.*

Use `EXT_RAM_BSS_ATTR` in place of `EXT_RAM_ATTR` for data in PSRAM-backed BSS. Guard `RTC_*_ATTR` uses for the targets that have RTC memory.

### PSRAM encryption exemption

*Attribution: 5.5.0-2, releases.*

In v5.5.5, enable `CONFIG_SPIRAM_ENC_EXEMPT` to reserve an unencrypted region of PSRAM. Allocate from it with `MALLOC_CAP_SPIRAM_NO_ENC` for buffers that need to avoid PSRAM encryption's alignment constraints.

```c
#include "esp_heap_caps.h"

void *buffer = heap_caps_malloc(256, MALLOC_CAP_SPIRAM_NO_ENC);
```

The PSRAM encryption exemption documented for v5.5.5 is also available in v6.0.3 and v6.1. [v6.0.3 change](https://github.com/espressif/esp-idf/commit/255cce5d1f4054f4540bc597871485c7a6bb20ff) · [v6.1 change](https://github.com/espressif/esp-idf/commit/48113889108f32ed1634d52bcf121add72681faf)

## C library, VFS, and filesystem behavior

### Picolibc selection, defaults, and C library headers

*Attribution: 5.5.0, 6.0.*

In 5.5.0, set `CONFIG_LIBC_PICOLIBC=y` to link an application with Picolibc.

In 6.0, Picolibc is the default, with `stdin`, `stdout`, and `stderr` shared across tasks. `CONFIG_LIBC_PICOLIBC_NEWLIB_COMPATIBILITY` defaults on for limited compatibility with libraries built against Newlib, and `CONFIG_LIBC_NEWLIB=y` selects Newlib when task-local stream reassignment is needed. Use `<signal.h>` in Picolibc builds and include `<dirent.h>` for directory function declarations with the new toolchain.

### C++ filesystem support

*Attribution: 5.5.0.*

Applications can use the C++ standard library’s `<filesystem>` header and `std::filesystem` operations on mounted filesystems.

### VFS operation types and driver APIs

*Attribution: 6.0.*

Migrate legacy `esp_vfs_t` registrations to the `esp_vfs_fs_ops_t` API. Replace `esp_vfs_dev_uart_*` with `uart_vfs_dev_*` and `esp_vfs_dev_usb_serial_jtag_*` with `usb_serial_jtag_vfs_*`. Remove explicit `esp_vfs_console` dependencies after its move to the common `esp_stdio` component.

### UART VFS short reads

*Attribution: 5.5.0.*

UART VFS `read()` can return the available bytes before filling the requested buffer. An end-of-line byte no longer forces an early return, so accumulate bytes or parse line delimiters in the caller as needed.

### USB CDC VFS polling

*Attribution: 5.5.0.*

USB CDC supports `select()`. A nonblocking VFS `read()` can return the bytes already available before filling the requested buffer.

### VFS termios default

*Attribution: 6.0.0.*

Termios support in VFS defaults to disabled. Enable it explicitly in the project configuration if the application uses termios APIs.

### FAT free-space calculation

*Attribution: 5.5.0.*

Set `CONFIG_FATFS_DONT_TRUST_FREE_CLUSTER_CNT=y` or `CONFIG_FATFS_DONT_TRUST_LAST_ALLOC=y` to ignore the corresponding stored FAT metadata when calculating free space or locating free clusters.

### Runtime FAT volume mapping

*Attribution: 5.5.0.*

FatFs exposes a writable `VolToPart` table, so applications using volume-to-partition mapping can change it at runtime.

### FatFs buffer and filename defaults

*Attribution: 6.0.0.*

FatFs enables dynamically allocated buffers and long filenames by default.

### FatFs SD mount arguments

*Attribution: 6.0.0.*

Supply all arguments to `esp_vfs_fat_sdmmc_mount()` and `esp_vfs_fat_sdspi_mount()`. Missing arguments now return `ESP_ERR_INVALID_ARG`.

### LittleFS images on Windows

*Attribution: 5.5.0.*

LittleFS filesystem images can now be generated on Windows as part of the build.

## NVS storage and bootloader reads

### Small read-only NVS partitions

*Attribution: 5.5.0.*

To use an NVS partition smaller than `0x3000`, mark it `readonly` in the partition table CSV and use an image with no empty pages.

```csv
settings, data, nvs, , 0x2000, readonly
```

### Bootloader NVS reads

*Attribution: 5.5.0.*

Custom bootloaders can use limited NVS support to read stored data before starting the application, including from encrypted NVS partitions.

## Logging, assertions, and monitor output

### Buffer logging macros

*Attribution: 5.4.*

Replace deprecated `esp_log_buffer_hex` and `esp_log_buffer_char` calls with `ESP_LOG_BUFFER_HEX` and `ESP_LOG_BUFFER_CHAR`, respectively.

### Log coloring

*Attribution: 5.4.*

`CONFIG_LOG_COLORS` now defaults to off, and IDF Monitor adds color on the host by default. Set `CONFIG_LOG_COLORS=y` for device-generated colors in other monitors. Run `idf.py monitor --disable-auto-color` to disable IDF Monitor’s automatic coloring.

### Log V2 formatting and binary output

*Attribution: 5.5, 5.5.0.*

For 5.5, select Log V2 with `CONFIG_LOG_VERSION` and guard V2-specific formatting with `ESP_LOG_VERSION == 2` in code that also supports V1. For direct writes, migrate `esp_log_write()` and `esp_log_writev()` to `esp_log()` and `esp_log_va()` with a configuration argument such as `ESP_LOG_CONFIG_INIT(ESP_LOG_ERROR)`, or let `ESP_LOG_LEVEL_LOCAL()` apply V2 formatting.

```c
#if ESP_LOG_VERSION == 2
    ESP_LOG_LEVEL_LOCAL(ESP_LOG_ERROR, "app", "Initialization failed");
#endif
```

In 5.5.0, Log V2 supports binary log output. Select V2 before enabling binary logging in the project configuration.

### Assertions in release builds

*Attribution: 6.0.*

`CONFIG_COMPILER_ASSERT_NDEBUG_EVALUATE` now defaults to off, so an `assert()` expression is skipped when `NDEBUG` is set. Move any calls or state changes that must occur in release builds outside `assert()`.

### Monitor without resetting the device

*Attribution: 5.4.0.*

Supply an explicit port with `--no-reset`, for example `idf.py -p /dev/ttyUSB0 monitor --no-reset`.

### Monitor decoding for other binaries

*Attribution: 5.5.0.*

IDF Monitor can decode addresses and panics in the bootloader, ULP, and TEE binaries as well as in the main application.

## Debugging, tracing, core dumps, and wakeup diagnosis

### GDB startup commands

*Attribution: 5.5.0.*

Pass startup commands with `-ex` or a command file with `-x` or `--gdb-commands` when using `idf.py gdb`, `gdbgui`, or `gdbtui`.

```sh
idf.py gdb -ex 'set print pretty on'
```

### Frame-pointer backtraces

*Attribution: 5.5.0.*

Set `CONFIG_ESP_SYSTEM_USE_FRAME_POINTER=y` to generate frame pointers for runtime backtracing.

### LP-core debugging and output

*Attribution: 5.4.0.*

OpenOCD can debug the LP core. LP-core print output can be routed to the HP-core console UART, and ULP and LP-core builds now generate `compile_commands.json`.

### App Trace transport and API

*Attribution: 6.0.*

Depend on `esp_trace` and select the App Trace transport explicitly. App Trace calls no longer accept a destination argument. Configure the destination in menuconfig or override it with `esp_apptrace_get_user_params()` and `esp_trace_get_user_params()`. For standalone App Trace over UART0, use the following settings.

```kconfig
CONFIG_ESP_TRACE_ENABLE=y
CONFIG_ESP_TRACE_LIB_NONE=y
CONFIG_ESP_TRACE_TRANSPORT_APPTRACE=y
CONFIG_APPTRACE_DEST_UART=y
CONFIG_APPTRACE_DEST_UART_NUM=0
```

### SystemView trace library

*Attribution: 6.0.*

Declare `espressif/esp_sysview: "^1"` in the component manifest and select `External library from component registry` in the ESP Trace Configuration menu. SystemView now shares the transport's JTAG or UART destination.

### GNU coverage component

*Attribution: 6.0.*

Declare `espressif/esp_gcov: "^1"` in the component manifest, include `esp_gcov.h`, and switch from `CONFIG_APPTRACE_GCOV_ENABLE` to `CONFIG_ESP_GCOV_ENABLE`.

### Core dump formats and empty partitions

*Attribution: 6.0.*

Use ELF dumps with SHA-256 integrity checks. Binary dumps and CRC32 are gone. Treat `ESP_ERR_NOT_FOUND` from `esp_core_dump_partition_and_size_get()` as an erased partition.

### Simultaneous sleep wakeup causes

*Attribution: 6.0.*

Use `esp_sleep_get_wakeup_causes()` and check each source separately. The result is a bitmap indexed by the `esp_sleep_wakeup_cause_t` values.

```c
uint32_t causes = esp_sleep_get_wakeup_causes();
bool woke_from_timer = (causes & BIT(ESP_SLEEP_WAKEUP_TIMER)) != 0;
bool woke_from_ext1 = (causes & BIT(ESP_SLEEP_WAKEUP_EXT1)) != 0;
```

## ROM and system header migration

### Target-specific ROM header paths

*Attribution: 5.4.*

Drop the chip-directory prefix from ROM includes after the target headers move. For example, change `#include "esp32s3/rom/efuse.h"` to `#include "rom/efuse.h"`.

### ROM miniz headers

*Attribution: 5.4.*

The target-specific `rom/miniz.h` headers have been removed.

### RTC time header

*Attribution: 5.5.*

Replace the deprecated target-specific `{IDF_TARGET_NAME}/rtc.h` include with the public time header.

```c
#include "esp_rtc_time.h"
```

### Bootloader and system headers

*Attribution: 6.0.*

Switch bootloader debug builds from the removed `CONFIG_BOOTLOADER_COMPILER_OPTIMIZATION_NONE` to `CONFIG_BOOTLOADER_COMPILER_OPTIMIZATION_DEBUG`. Include `esp_memory_utils.h` and `esp_intr_types.h` in place of `soc_memory_types.h` and `intr_types.h`. Xtensa code using special registers should include `xt_specreg.h` and use the `XT_REG_*` names.

### ROM serial output header

*Attribution: 6.0.0.*

For ROM serial output, replace deprecated `esp_rom_uart.h` includes with `esp_rom_serial_output.h`.
