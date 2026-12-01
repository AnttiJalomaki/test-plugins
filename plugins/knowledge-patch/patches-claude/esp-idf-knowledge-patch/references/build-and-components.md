# Build, Toolchains, and Components

## Installation, environments, and release support

### Installation Manager commands

*Attribution: 6.1.*

Use the ESP-IDF Installation Manager to install v6.1 by tag or install the build tools for an existing checkout.

```sh
# Install v6.1 and its build tools.
eim install -i v6.1

# Install build tools for the existing esp-idf-v6.1 checkout.
eim install -p esp-idf-v6.1
```

### Toolchain and build requirements

*Attribution: 6.0.*

Build with Python 3.10 or later and CMake 3.22.1 or later. Run `./tools/idf_tools.py install cmake` to install the supported CMake tool when the system version is too old.

### Minimum Python version

*Attribution: 5.5.0.*

Use Python 3.9 or newer to install and run the 5.5 tools.

### Shell environment selection

*Attribution: 5.5.0.*

On Unix, the export script deactivates the previously active ESP-IDF environment before activating another. Set `IDF_PATH_FORCE=1` to make `export.sh` honor a preset `IDF_PATH`, or set `IDF_PYTHON_ENV_PATH` to select a custom Python environment.

### Git history in the release ZIP

*Attribution: 5.4.0-2.*

`esp-idf-v5.4.4.zip` includes all submodules and a `.git` directory with one year of commit history. Run `git fetch` before using `git checkout` to access an older release outside that history.

### ESP-IDF v5.2 end of life

*Attribution: 2026-09-espressif-esp-idf-release-notes.*

The v5.2 branch reached end of life in August 2026, and v5.2.8 is its final bug-fix release. Upgrade to a supported release such as v6.0.3 to keep receiving bug and security fixes. [v5.2.8 release notes](https://github.com/espressif/esp-idf/releases/tag/v5.2.8)

## Compiler, language, and linker migration

### GCC 15 and default warning errors

*Attribution: 6.0.*

All targets use GCC 15.1.0, and default compiler warnings are errors with `CONFIG_COMPILER_DISABLE_DEFAULT_ERRORS=n`. `CONFIG_COMPILER_DISABLE_GCC15_WARNINGS=y` suppresses the new GCC 15 warnings. For a character array intentionally filled without a terminating NUL, include `esp_attr.h` and use `NONSTRING_ATTR char field[3] = "abc";`.

### GCC 14 warnings

*Attribution: 5.4.*

The toolchain moves from GCC 13.2.0 to 14.2.0 on all targets. Set `CONFIG_COMPILER_DISABLE_GCC14_WARNINGS=y` to suppress the new warnings, or fix `-Wcalloc-transposed-args` by passing the element count first, as in `calloc(n, sizeof(int))`.

### Default C and C++ language modes

*Attribution: 6.0.0.*

The compiler defaults to `gnu23` for C and `gnu++26` for C++. Review code and compiler diagnostics when migrating components that relied on the previous language modes.

### Linker orphan sections

*Attribution: 6.0.*

Unmapped ELF input sections now fail the link by default. Place custom sections with a linker fragment or remove unused sections at the source. The `CONFIG_COMPILER_ORPHAN_SECTIONS` setting offers `warning` and `place` modes for builds that deliberately allow orphan sections.

### Global constructor order

*Attribution: 6.0.*

Startup processes non-priority global constructors in ascending order on both Xtensa and RISC-V, reversing the earlier order for these constructors. Registration code that relied on reverse execution may need to append entries where it used to prepend them. For explicit ordering, use `__attribute__((constructor(priority)))` with a lower numeric priority for earlier execution.

### Kconfig version

*Attribution: 6.0.*

ESP-IDF 6 uses `esp-idf-kconfig` v3. Check custom `Kconfig` files against the [v2-to-v3 migration guide](https://docs.espressif.com/projects/esp-idf-kconfig/en/latest/developer-guide/migration-guide.html).

### ESP32-C5 Zcmp configuration

*Attribution: 6.1.*

Keep `CONFIG_COMPILER_ENABLE_RISCV_ZCMP` disabled when building for ESP32-C5.

### Variadic argument macros

*Attribution: 5.4.*

Rename uses of `__VA_NARG__` to `ESP_VA_NARG`. Its related macros also moved to the `ESP` prefix.

## Component registration and managed dependencies

### Component dependency resolution

*Attribution: 5.4.0.*

Every component listed in `REQUIRES` or `PRIV_REQUIRES` must resolve to a registered component, even if the build would use none of its symbols. Remove unavailable components from those lists.

### Duplicate component names

*Attribution: 5.4.0.*

The build uses `COMPONENT_SOURCE` to determine precedence among components with the same name. Inspect the selected component with `idf_component_get_property(source my_component COMPONENT_SOURCE)`.

### Minimal component build

*Attribution: 5.5.0.*

Enable the `MINIMAL_BUILD` build property to restrict which components are built. Test components selected with `TEST_COMPONENTS` can still be included.

```cmake
cmake_minimum_required(VERSION 3.16)
include($ENV{IDF_PATH}/tools/cmake/project.cmake)
idf_build_set_property(MINIMAL_BUILD ON)
project(my_app)
```

### Kconfig-dependent component dependencies

*Attribution: 5.5.0.*

Dependency rules in `idf_component.yml` can depend on Kconfig values, so a managed dependency can follow the same setting as the feature that needs it.

### Explicit driver and FreeRTOS dependencies

*Attribution: 6.0, 6.1.*

In 6.0, declare each `esp_driver_*` component that your code uses in `REQUIRES` or `PRIV_REQUIRES`. The legacy `driver` component no longer provides most split drivers transitively. Include the FreeRTOS headers your code uses explicitly, including `freertos/queue.h` and `freertos/semphr.h` when their declarations were previously pulled in by `esp_event.h`.

In 6.1, peripheral driver public headers no longer include FreeRTOS headers transitively. Add the FreeRTOS includes directly in source files that relied on those driver headers for FreeRTOS declarations.

### Peripheral components moved to the registry

*Attribution: 6.0.*

Declare the component used by the project with `idf.py add-dependency espressif/usb`, `idf.py add-dependency espressif/touch_element`, or `idf.py add-dependency espressif/esp_lcd_nt35510`.

### Managed cJSON and MQTT

*Attribution: 6.0.*

Remove `json` from CMake's `REQUIRES` or `PRIV_REQUIRES` and declare `espressif/cjson: "^1.7.19"` in the `dependencies` map of `idf_component.yml`. Add MQTT with `idf.py add-dependency espressif/mqtt`. The MQTT TLS reference examples are now `examples/protocols/mqtt` and `examples/protocols/mqtt5`.

### USB CDC ROM console dependency

*Attribution: 6.0.0.*

Declare `REQUIRES esp_usb_cdc_rom_console` in the component registration when using `esp_vfs_cdcacm.h`. The header moved to that component.

## Build targets, bootloader customization, and CLI extensions

### Non-FreeRTOS builds

*Attribution: 5.4.0.*

Build a project configured to run without FreeRTOS with `idf.py -D NON_OS_BUILD=ON build`.

### Extra bootloader components

*Attribution: 5.5.0.*

Set the CMake variable `BOOTLOADER_EXTRA_COMPONENT_DIRS` to include additional component directories in the bootloader build. This lets a project use bootloader components located outside `bootloader_components/`.

### Application binary generation targets

*Attribution: 6.0.0.*

Remove dependencies on `gen_signed_project_binary`. The build creates `gen_project_binary` during binary generation, so register custom post-link processing with the post-ELF dependency hook. Fetch the application ELF target through `idf_build_get_property(app_elf EXECUTABLE)` in scripts that depended on the old global `${elf}` variable. [Build-system change](https://github.com/espressif/esp-idf/commit/c8f68c72a72e1ba7c921e771b494057138405470)

### Flashing and monitor tools in CMake

*Attribution: 6.0.0.*

Read `ESPTOOLPY`, `ESPSECUREPY`, `ESPEFUSEPY`, and `ESPMONITOR` as properties of `esptool_py` after their global CMake variables were removed.

```cmake
idf_component_get_property(esptool_cmd esptool_py ESPTOOLPY)
```

### Encrypted-flash target dependencies

*Attribution: 6.0.0.*

Add a CMake dependency on `encrypted-flash` only when `CONFIG_SECURE_FLASH_ENCRYPTION_MODE_DEVELOPMENT` is enabled.

### Bootloader linker template

*Attribution: 6.0.0.*

Update custom bootloader scripts that reference the source linker script to use `bootloader.ld.in`. The source file was renamed from `bootloader.ld`.

### Project and package extensions for idf.py

*Attribution: 6.0.0.*

`idf.py` can load CLI extensions from the project's component directories and from installed Python packages. [Extension packaging guide](https://developer.espressif.com/blog/2025/10/idf_py_extension/)

## Build diagnostics and development tools

### Build diagnostics tool

*Attribution: 5.5.0.*

Use `idf_diag.py` to collect ESP-IDF environment information and diagnostics for a failed build.

### Debugger and unit-test tooling

*Attribution: 6.0.*

Install `gdbgui` with `pipx` because the installer dropped `--enable-gdbgui`. The in-tree `tools/catch` copy was removed, so use the `espressif/catch2` 3.x component. Fetch the external legacy unit-test application with `idf.py create-project-from-example espressif/unit-test-app:unit-test-app`.

### eFuse command port

*Attribution: 6.0.*

Pass `--port` or set `ESPPORT` for every `idf.py efuse*` command. For example, specify the device with `idf.py -p /dev/ttyUSB0 efuse-summary`.

### Size report CLI and JSON schema

*Attribution: 6.0.*

Run `idf.py size --format json2` and read memory regions from the `layout` array. Each region exposes `name`, `total`, `used`, `free`, and a `parts` map with per-section `size` values. Remove `--legacy` and `ESP_IDF_SIZE_LEGACY` from scripts.
