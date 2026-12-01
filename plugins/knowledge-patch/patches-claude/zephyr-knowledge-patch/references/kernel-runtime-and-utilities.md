# Kernel, Runtime, and Utilities

Guidance is grouped by task. Parenthetical batch identifiers scope each change;
retain that scope when applying a migration or interpreting a default.

## Kernel APIs, pipes, and scheduling

### Architecture current-thread implementation

(4.1.0)

Architectures can indicate a custom current-thread implementation with `CONFIG_ARCH_HAS_CUSTOM_CURRENT_IMPL`. On RISC-V, `CONFIG_RISCV_CURRENT_VIA_GP` provides the current-thread pointer through the `gp` register.

### Main thread floating-point state

(4.4.2)

With `CONFIG_FPU=y` and `CONFIG_FPU_SHARING=y`, the main thread starts with `K_FP_REGS` set for floating-point context sharing.

### Maximum CPU count

(4.0.0-guide)

Replace `CONFIG_MP_NUM_CPUS` with `CONFIG_MP_MAX_NUM_CPUS` in application Kconfig fragments. Zephyr 4.0 removed the deprecated setting.

### Pipe migration, transfer semantics, and initialization

(4.1.0)

The new pipe API is enabled by default with `CONFIG_MULTITHREADING=y`, and `CONFIG_PIPES` is deprecated. Map `k_pipe_put()` and `k_pipe_get()` to `k_pipe_write()` and `k_pipe_read()`, map both flush calls to `k_pipe_reset()`, and use `k_pipe_close()` to close a pipe. Replace dynamic allocation with caller-provided storage and remove uses of `k_pipe_alloc_init()`, `k_pipe_cleanup()`, `k_pipe_read_avail()`, and `k_pipe_write_avail()`.

(migration-4.1)

`k_pipe_write()` and `k_pipe_read()` return the transferred byte count and drop the `min_xfer` argument, so callers must handle any minimum-transfer requirement themselves. `k_pipe_reset()` discards buffered data without blocking. Closing a pipe wakes pending readers and writers with an error, permits readers to drain buffered data, and requires `k_pipe_init()` before it accepts writes or reads beyond the buffered data.

(4.3.0)

The legacy pipe object API has been removed. The reworked pipe API is now required.

(4.4.2)

4.4.2 fixes nonblocking `k_pipe_read()` calls from interrupt handlers.

(4.4.2)

With `CONFIG_USERSPACE` enabled, the kernel rejects attempts by a user thread to reinitialize an in-use pipe (CVE-2026-10671).

### Removed core interfaces

(4.0.0)

Replace `K_THREAD_STACK_MEMBER` with `K_KERNEL_STACK_MEMBER`, `ceiling_fraction` with `DIV_ROUND_UP`, `zephyr/random/rand32.h` with `zephyr/random/random.h`, and the architecture-specific CMSIS headers with `cmsis_core.h`. The `CBPRINTF_PACKAGE_COPY_*` macros and generated `_ENUM_TOKEN` and `_ENUM_UPPER_TOKEN` macros are gone, and device definitions can no longer use the `EARLY`, `APPLICATION`, or `SMP` initialization levels.

### Scheduler and wait-queue Kconfig migration

(4.2.0)

Replace `CONFIG_SCHED_DUMB` with `CONFIG_SCHED_SIMPLE` and `CONFIG_WAITQ_DUMB` with `CONFIG_WAITQ_SIMPLE`.

(4.4.0)

Zephyr 4.4 removes the deprecated `CONFIG_SCHED_DUMB` and `CONFIG_WAITQ_DUMB` aliases.

## Architecture, memory, and exception handling

### Architecture exception frames

(4.1.0)

Use `struct arch_esf` in place of the removed `struct z_arch_esf_t`.

### Cache configuration and coherency

(migration-4.4)

Replace `CONFIG_CACHE_DOUBLEMAP` with `CONFIG_CACHE_HAS_MIRRORED_MEMORY_REGIONS` and `CONFIG_ARCH_HAS_COHERENCE` with `CONFIG_CACHE_CAN_SAY_MEM_COHERENCE`. Call `sys_cache_is_mem_coherent()` in place of `arch_mem_coherent()`.

### Exception dump hooks

(4.4.0-update-2)

Set `CONFIG_EXCEPTION_DUMP_HOOK_ONLY=y` to produce exception dumps through the hook alone.

### Exception stack walking on ARM64 and x86

(4.0.0-update-2)

`arch_stack_walk()` can unwind from an exception stack frame on ARM64 and x86. The initial implementation requires that frame.

### Hardware shadow stack arrays

(4.3.0-update-2-2)

Allocate an array of thread shadow stacks with `K_THREAD_HW_SHADOW_STACK_ARRAY_DEFINE`. Use `K_KERNEL_HW_SHADOW_STACK_ARRAY_DECLARE` to declare a kernel shadow stack array defined in another translation unit. [Thread stack API](https://docs.zephyrproject.org/4.3.0/doxygen/html/group__thread__stack__api.html#gaec292361c5f7e59771fff901e1600c9c)

### Hardware shadow stack reuse

(4.3.0-update-2)

Set `CONFIG_HW_SHADOW_STACK_ALLOW_REUSE=y` to allow reuse of hardware shadow stacks. On x86, `CONFIG_X86_CET_SHADOW_STACK_ALIGNMENT` controls alignment and `CONFIG_X86_CET_VERIFY_KERNEL_SHADOW_STACK` enables kernel shadow stack verification.

### Hardware shadow stacks and x86 CET

(4.3.0)

On targets with `CONFIG_ARCH_HAS_HW_SHADOW_STACK`, enable `CONFIG_HW_SHADOW_STACK` and set sizing with `CONFIG_HW_SHADOW_STACK_MIN_SIZE` and `CONFIG_HW_SHADOW_STACK_PERCENTAGE_SIZE`. Define a thread shadow stack with `K_THREAD_HW_SHADOW_STACK_DEFINE` and attach it with `K_THREAD_HW_SHADOW_STACK_ATTACH` or `k_thread_hw_shadow_stack_attach()`. On x86, enable CET with `CONFIG_X86_CET` and indirect branch tracking with `CONFIG_X86_CET_IBT`.

### Heap hardening

(4.4.0)

Choose Basic, Moderate, Full, or Extreme hardening under `CONFIG_SYS_HEAP_HARDENING` for progressively stronger corruption checks in `sys_heap_alloc()` and `sys_heap_free()`. The checks include double-free detection, neighbor consistency checks, and optional per-chunk canaries.

### Heap sanitizers

(2026-10-zephyrproject-rtos-zephyr-release-notes)

For heap memory error detection, set `CONFIG_SYS_HEAP_SANITIZER_ASAN=y` on `native_sim` or `CONFIG_SYS_HEAP_KASAN=y` on a hardware target. [ASan option](https://docs.zephyrproject.org/latest/kconfig.html#CONFIG_SYS_HEAP_SANITIZER_ASAN) · [KASAN option](https://docs.zephyrproject.org/latest/kconfig.html#CONFIG_SYS_HEAP_KASAN)

### In-memory core dumps

(4.2.0)

Enable `CONFIG_DEBUG_COREDUMP_BACKEND_IN_MEMORY` and set `CONFIG_DEBUG_COREDUMP_BACKEND_IN_MEMORY_SIZE` to store core dumps in RAM. On Cortex-M, `CONFIG_DEBUG_COREDUMP_THREAD_STACK_TOP` defaults to enabled with `CONFIG_DEBUG_COREDUMP_MEMORY_DUMP_MIN`.

### Kernel demand paging

(4.4.0-update-2)

The kernel image is now always resident in physical memory, and demand paging is limited to anonymous `k_mem_map()` mappings and explicit `__ondemand_*` linker sections. Remove `CONFIG_LINKER_USE_PINNED_SECTION`, `CONFIG_LINKER_GENERIC_SECTIONS_PRESENT_AT_BOOT`, the `__pinned_{func,data,rodata,bss,noinit}` attributes, and the `PINNED_{TEXT,RODATA,DATA,BSS,NOINIT}` assembly aliases, and replace `K_KERNEL_PINNED_STACK_*` and `K_THREAD_PINNED_STACK_*` with their unpinned counterparts.

### Loadable extensions and demand paging

(4.0.0)

Devicetree devices are exported to loadable extensions, and ARM64 now supports both LLEXT and demand paging. Demand paging supports SMP and on-demand memory mapping through `CONFIG_DEMAND_MAPPING=y`.

### Privileged execution from relocated ARM code

(4.2.0)

On Armv8.1-M, enabling `CONFIG_ARM_MPU_PXN` and `CONFIG_USERSPACE` sets Privileged Execute Never on the `__ramfunc` and `__ram_text_reloc` regions. Privileged code cannot execute functions placed in those regions under this configuration.

### RISC-V exception diagnostics

(4.3.0)

Replace the deprecated `CONFIG_EXTRA_EXCEPTION_INFO` with `CONFIG_EXCEPTION_DEBUG`.

### RISC-V fatal exception frames

(4.0.0)

With `CONFIG_EXTRA_EXCEPTION_INFO=y`, a `k_sys_fatal_error_handler` implementation can read callee-saved registers through `esf->csf`. SoCs selecting `RISCV_SOC_HAS_ISR_STACKING` must add the `csf` member to their `SOC_ISR_STACKING_ESF_DECLARE` definition.

### SRAM software ISR table

(4.3.0)

Use `CONFIG_SRAM_SW_ISR_TABLE=y` to place the software ISR table in SRAM on supported targets.

### SRAM vector table relocation and dependencies

(4.2.0-update-2)

`CONFIG_SRAM_VECTOR_TABLE` moved to `arch/Kconfig` and gained dependencies. Check the target architecture's `ARCH_HAS_VECTOR_TABLE_RELOCATION` capability when carrying an SRAM vector table configuration forward.

(migration-4.2)

Check `CONFIG_XIP` and `CONFIG_ROMSTART_RELOCATION_ROM` when resolving the new `CONFIG_SRAM_VECTOR_TABLE` dependencies.

### Stack canary coverage

(migration-4.1)

Enable `CONFIG_STACK_CANARIES_ALL=y` to retain `-fstack-protector-all` coverage from a previous `CONFIG_STACK_CANARIES=y` configuration.

### Userspace object access and memory domains

(4.4.0)

Use `k_object_access_check()` to check kernel-object access and `k_mem_domain_deinit()` to deinitialize a memory domain.

### x86 debug information Kconfig

(migration-4.2)

Replace `CONFIG_DEBUG_INFO` with the x86-only `CONFIG_X86_DEBUG_INFO`.

### x86 speculative execution settings

(migration-4.1)

Replace the removed `CONFIG_DISABLE_SSBD` and `CONFIG_ENABLE_EXTENDED_IBRS` with `CONFIG_X86_DISABLE_SSBD` and `CONFIG_X86_ENABLE_EXTENDED_IBRS`.

### Xtensa HiFi context sharing

(4.3.0)

Under `CONFIG_XTENSA_HIFI_SHARING_MODEL`, select eager sharing with `CONFIG_XTENSA_EAGER_HIFI_SHARING` or lazy sharing with `CONFIG_XTENSA_LAZY_HIFI_SHARING`. `CONFIG_XTENSA_EXCEPTION_ENTER_GDB` enables entry into GDB on an exception.

### Xtensa MMU configuration

(4.4.0)

Remove `CONFIG_XTENSA_MMU_DOUBLE_MAP`, `CONFIG_XTENSA_RPO_CACHE`, `CONFIG_XTENSA_CACHED_REGION`, and `CONFIG_XTENSA_UNCACHED_REGION` from project configuration. `CONFIG_XTENSA_MMU_USE_DEFAULT_MAPPINGS` is available for selecting the default MMU mappings.

## Power policies and CPU frequency

### CPU load and dynamic frequency scaling

(4.3.0)

Enable the experimental frequency-scaling subsystem with `CONFIG_CPU_FREQ=y` and see the `cpu_freq_on_demand` sample for a policy example. The `cpu_load` subsystem measures CPU usage from scheduler statistics and can feed a frequency policy.

### Pressure-based CPU frequency scaling

(4.4.0)

Select `CONFIG_CPU_FREQ_POLICY_PRESSURE=y` to scale CPU frequency according to scheduler load. The `cpu_freq_pressure` sample demonstrates the policy.

## POSIX and file descriptors

### File descriptor table sizing

(migration-4.3)

`ZVFS_OPEN_SIZE` now determines the file descriptor table size, and subsystems declare their capacity requirements through `CONFIG_ZVFS_OPEN_ADD_SIZE_*` symbols. Those requirements can raise the effective size above `CONFIG_ZVFS_OPEN_MAX`. Set `CONFIG_ZVFS_OPEN_IGNORE_MIN=y` to enforce the configured size even when it is below the required minimum.

### POSIX application headers

(migration-4.3)

Replace `<zephyr/posix/time.h>` and `<zephyr/posix/signal.h>` with the C library's `<time.h>` and `<signal.h>`. Get POSIX limits from `<limits.h>` or query them with `sysconf()` when needed, since `<zephyr/posix/posix_features.h>` no longer defines them.

### POSIX definitions for C library ports

(migration-4.3)

Maintainers of non-POSIX C libraries can use `<zephyr/posix/posix_time.h>`, `<zephyr/posix/posix_signal.h>`, and `<zephyr/posix/posix_limits.h>` for Zephyr's definitions.

### POSIX filesystem and time functions

(4.0.0)

POSIX `open()` supports `O_TRUNC`, and Zephyr adds `rmdir()`, `remove()`, `asctime_r()`, `ctime_r()`, and `localtime_r()`.

### POSIX locks and Newlib limits

(4.3.0)

Replace `CONFIG_POSIX_READER_WRITER_LOCKS` with `CONFIG_POSIX_RW_LOCKS`. For Newlib builds, `CONFIG_NEWLIB_LIBC_USE_POSIX_LIMITS_H=y` selects the POSIX limits header.

### POSIX option coverage

(4.0.0-update-2)

Zephyr adds the `POSIX_DEVICE_IO` and `POSIX_SIGNALS` option groups and supports `_POSIX_SYNCHRONIZED_IO` and `_POSIX_THREAD_PRIO_PROTECT`.

### POSIX XSI Streams

(4.4.0)

Use `CONFIG_XSI_STREAMS` in place of the deprecated `CONFIG_XOPEN_STREAMS`.

## Zbus, RTIO, and state machines

### RTIO callback chains

(migration-4.3)

Update RTIO callbacks to take an additional argument carrying the first error result in the chain. Callbacks now run even when an earlier submission failed, so check that result before processing data from the chain.

### State Machine Framework run actions

(migration-4.2)

Change run actions to return `enum smf_state_result` and replace `smf_set_handled()` with a return of `SMF_EVENT_HANDLED`. Return `SMF_EVENT_PROPAGATE` when a parent run action should handle the event. Flat machines ignore the result.

### State Machine Framework state queries

(4.3.0-update-2)

Use `smf_get_current_leaf_state()` to query the active leaf and `smf_get_current_executing_state()` to identify the state whose action is running. If an event propagates to a parent, the parent's run action can execute while the leaf remains active.

### Zbus async listeners

(4.4.0)

Enable `CONFIG_ZBUS_ASYNC_LISTENER` and declare listeners with `ZBUS_ASYNC_LISTENER_DEFINE` or `ZBUS_ASYNC_LISTENER_DEFINE_WITH_ENABLE` to invoke observers in workqueue context. Choose a workqueue with `zbus_async_listener_set_work_queue()` and configure the execution timeout with `CONFIG_ZBUS_ASYNC_LISTENER_EXEC_TIMEOUT`.

### Zbus lookup and publication age

(4.4.0-update-2)

Use `zbus_chan_from_name()` to resolve a channel from its name string and `zbus_chan_pub_stats_msg_age()` to measure the time since a channel last published, in milliseconds.

### Zbus proxy agents

(4.4.0)

Use experimental proxy agents to forward channel data across domains. Enable `CONFIG_ZBUS_PROXY_AGENT=y` and `CONFIG_ZBUS_PROXY_AGENT_IPC=y` for IPC, then use `ZBUS_PROXY_AGENT_DEFINE`, `ZBUS_PROXY_ADD_CHAN`, and `ZBUS_SHADOW_CHAN_DEFINE` or `ZBUS_SHADOW_CHAN_DEFINE_WITH_ID` as shown by `zbus-proxy-agent-ipc`.

### Zbus runtime observer allocation

(4.2.0)

Zbus API 1.0.0 is stable. Select `CONFIG_ZBUS_RUNTIME_OBSERVERS_NODE_ALLOC_DYNAMIC` for heap allocation or `CONFIG_ZBUS_RUNTIME_OBSERVERS_NODE_ALLOC_STATIC` for a pool sized by `CONFIG_ZBUS_RUNTIME_OBSERVERS_NODE_POOL_SIZE`. With `CONFIG_ZBUS_RUNTIME_OBSERVERS_NODE_ALLOC_NONE`, supply your own node through `zbus_chan_add_obs_with_node()`.

## Logging, instrumentation, and tracing

### Compiler instrumentation, capture limits, and UART output

(4.3.0)

Enable `CONFIG_INSTRUMENTATION=y` and select `CONFIG_INSTRUMENTATION_MODE_CALLGRAPH` for call traces or `CONFIG_INSTRUMENTATION_MODE_STATISTICAL` for profiles. Limit capture with `CONFIG_INSTRUMENTATION_TRIGGER_FUNCTION` and `CONFIG_INSTRUMENTATION_STOPPER_FUNCTION`, or set the functions at runtime with `instr_set_trigger_func()` and `instr_set_stop_func()`.

```conf
CONFIG_INSTRUMENTATION=y
CONFIG_INSTRUMENTATION_MODE_CALLGRAPH=y
CONFIG_INSTRUMENTATION_MODE_CALLGRAPH_BUFFER_SIZE=4096
```

(4.3.0-update-2)

Set `CONFIG_INSTRUMENTATION_MODE_CALLGRAPH_BUFFER_OVERWRITE=y` to overwrite older call-graph records when the buffer fills. Bound statistical profiling with `CONFIG_INSTRUMENTATION_MODE_STATISTICAL_MAX_NUM_FUNC` and `CONFIG_INSTRUMENTATION_MODE_STATISTICAL_MAX_CALL_DEPTH`.

(4.3.0-update-2)

Use `CONFIG_INSTRUMENTATION_EXCLUDE_FUNCTION_LIST` and `CONFIG_INSTRUMENTATION_EXCLUDE_FILE_LIST` to exclude selected functions or files from compiler instrumentation.

(4.3.0-update-2-2)

Use `instr_dump_buffer_uart()` to send the instrumentation buffer over UART or `instr_dump_deltas_uart()` to send the instrumentation deltas.

### CTF event ID compatibility

(migration-4.4)

Use a CTF decoder and metadata schema that read event IDs as `uint16_t`. Traces recorded with the previous 8-bit event header are incompatible with that schema.

### Dictionary log parser migration and deprecation

(migration-4.3)

Migrate invocations of `scripts/logging/dictionary/log_parser_uart.py` to `scripts/logging/dictionary/live_log_parser.py`. The replacement uses different command-line arguments.

(4.3.0-guide)

The legacy UART dictionary parser `scripts/logging/dictionary/log_parser_uart.py` remains available in 4.3 as a deprecated script.

### Log backend output

(4.3.0)

Disable timestamp or level output with `CONFIG_LOG_BACKEND_SHOW_TIMESTAMP=n` or `CONFIG_LOG_BACKEND_SHOW_LEVEL=n`. Configure SWO synchronization packets with `CONFIG_LOG_BACKEND_SWO_SYNC_PACKETS`.

### Nordic ETR configuration

(migration-4.3)

Replace `CONFIG_NRF_ETR` and its related `CONFIG_NRF_ETR_*` options with their `CONFIG_DEBUG_NRF_ETR` counterparts. Enable `CONFIG_DEBUG_DRIVER=y` explicitly to build the driver.

### Rate-limited logging

(4.3.0)

Use `LOG_INF_RATELIMIT()` and its other level and hexdump variants to limit logging independently at each call site. The convenience macros use `CONFIG_LOG_RATELIMIT_INTERVAL_MS`, and the `_RATELIMIT_RATE` variants take a custom interval.

```c
LOG_WRN_RATELIMIT("Sensor read failed (%d)", err);
```

Enable rate limiting with `CONFIG_LOG_RATELIMIT=y`. When it is disabled, `CONFIG_LOG_RATELIMIT_FALLBACK` controls whether these calls log every message or drop them all.

### Trace viewing and backends

(2026-10-zephyrproject-rtos-zephyr-release-notes)

Zephyr tracing adds a terminal viewer, Perfetto export, shell support, and an ITM backend. [Tracing](https://docs.zephyrproject.org/latest/services/tracing/index.html#tracing)

## Shell and utility APIs

### Clock skew correction

(4.4.0-update-2)

Select `CONFIG_TIMEUTIL_APPLY_SKEW=y` to apply clock skew correction in the time utility library.

### Disjoint sets

(4.4.0-update-2)

Use `struct sys_set_node` for union-find data. Initialize each singleton with `sys_set_makeset()`, combine sets with `sys_set_union()`, and get a set representative with `sys_set_find()`.

### Kernel shell command changes

(4.0.0)

Use `kernel thread list` and `kernel thread stacks` in place of `kernel threads` and `kernel stacks`, see `kernel thread -h` for CPU affinity commands, and expect a cold reboot from bare `kernel reboot`.

### Minimum, maximum, and clamp macros

(migration-4.3)

Replace `Z_MIN`, `Z_MAX`, and `Z_CLAMP` with `min`, `max`, and `clamp`, respectively.

### Module and file assertion levels

(2026-10-zephyrproject-rtos-zephyr-release-notes)

Use `ZASSERT()` where assertion levels need to be controlled per module or per file. [Assertions](https://docs.zephyrproject.org/latest/kernel/services/other/assert.html#assert)

### Scope-based cleanup in C

(4.4.0)

Define cleanup with `SCOPE_VAR_DEFINE`, `SCOPE_GUARD_DEFINE`, or `SCOPE_DEFER_DEFINE`, then attach it to a scope with `scope_var`, `scope_var_init`, `scope_guard`, or `scope_defer`. Cleanup runs on scope exit.

### Shell bypass callback context

(migration-4.4)

Pass a user data pointer to `shell_set_bypass()` and update the `shell_bypass_cb_t` handler signature to accept it.

### Shell device-memory loading

(4.4.0-update-2)

Use `devmem load` to load data into device memory from the shell. The `devmem_load` sample demonstrates the command.

### Shell line input

(4.4.0-update-2)

Use `shell_readline()` to read interactive line input from a shell session, for example when a command needs an additional response from the user.

### Streaming COBS

(4.4.0)

COBS can encode and decode in chunks. Use the `cobs_encoder_init()`, `cobs_encoder_write()`, and `cobs_encoder_close()` sequence or the corresponding `cobs_decoder_*` functions.

### UTF-8 utility header

(migration-4.3)

Include `<zephyr/sys/util_utf8.h>` for `utf8_trunc()` and `utf8_lcpy()`, which moved out of `<zephyr/sys/util.h>`.

### zcbor decoding and generated headers

(4.0.0)

With zcbor 0.9.0, callers can choose at runtime whether the decoder enforces canonical encoding. The generator's `--file-header` argument can take a path to a file containing the header text.

### zcbor generated identifiers

(migration-4.0)

After regenerating code, check references to identifiers derived from C keywords and to `bstr` fields with a `.size` specifier. More keywords are capitalized, and the generated names for sized byte strings can change.

### zcbor simple values

(migration-4.0)

Replace calls to the removed `zcbor_simple_*()` API with `zcbor_bool_*()`, `zcbor_nil_*()`, or `zcbor_undefined_*()` for the type being encoded or decoded.
