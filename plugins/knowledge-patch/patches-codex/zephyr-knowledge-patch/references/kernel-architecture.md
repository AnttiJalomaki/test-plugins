# Kernel, Architecture, and Core APIs

## Contents

- [Architecture, interrupts, and execution context](#architecture-interrupts-and-execution-context)
- [Core utilities and assertions](#core-utilities-and-assertions)
- [Memory, userspace, and loadable extensions](#memory-userspace-and-loadable-extensions)
- [POSIX and C library integration](#posix-and-c-library-integration)
- [Threads, scheduling, and pipes](#threads-scheduling-and-pipes)

## Architecture, interrupts, and execution context

### Architecture exception frames (4.1.0)

Use `struct arch_esf` in place of the removed `struct z_arch_esf_t`.

### Cortex-M low-power timer companion

**4.4.0 — Cortex-M low-power timer companion.**

Migrate platform hooks from `z_cms_lptim_hook_on_lpm_entry` and `z_cms_lptim_hook_on_lpm_exit` to `z_sys_clock_lpm_enter` and `z_sys_clock_lpm_exit` in `<zephyr/drivers/timer/system_timer_lpm.h>`. Replace the `CONFIG_CORTEX_M_SYSTICK_LPM_TIMER_{NONE,COUNTER,HOOKS}` choices with `CONFIG_SYSTEM_TIMER_LPM_COMPANION_{NONE,COUNTER,HOOKS}`, use `CONFIG_SYSTEM_TIMER_RESET_BY_LPM` in place of `CONFIG_CORTEX_M_SYSTICK_RESET_BY_LPM`, and rename the chosen property from `zephyr,cortex-m-idle-timer` to `zephyr,system-timer-companion`.

**4.4.0-guide — Cortex-M SysTick companion compatibility.**

The compatibility shim in `drivers/timer/cortex_m_systick.h` is deprecated in 4.4 and scheduled for removal in 4.6.

### Cortex-M system context save and restore (4.3.0-update-2)

Cortex-M suspend and resume code can save and restore System Control Block context with `z_arm_save_scb_context()` and `z_arm_restore_scb_context()`. Use `z_arm_save_mpu_context()` and `z_arm_restore_mpu_context()` for MPU context.

### Exception dump hooks (4.4.0-update-2)

Set `CONFIG_EXCEPTION_DUMP_HOOK_ONLY=y` to produce exception dumps through the hook alone.

### Exception stack walking on ARM64 and x86 (4.0.0-update-2)

`arch_stack_walk()` can unwind from an exception stack frame on ARM64 and x86. The initial implementation requires that frame.

### Hardware shadow stacks and x86 CET

**4.3.0 — Hardware shadow stacks and x86 CET.**

On targets with `CONFIG_ARCH_HAS_HW_SHADOW_STACK`, enable `CONFIG_HW_SHADOW_STACK` and set sizing with `CONFIG_HW_SHADOW_STACK_MIN_SIZE` and `CONFIG_HW_SHADOW_STACK_PERCENTAGE_SIZE`. Define a thread shadow stack with `K_THREAD_HW_SHADOW_STACK_DEFINE` and attach it with `K_THREAD_HW_SHADOW_STACK_ATTACH` or `k_thread_hw_shadow_stack_attach()`. On x86, enable CET with `CONFIG_X86_CET` and indirect branch tracking with `CONFIG_X86_CET_IBT`.

**4.3.0-update-2 — Hardware shadow stack reuse.**

Set `CONFIG_HW_SHADOW_STACK_ALLOW_REUSE=y` to allow reuse of hardware shadow stacks. On x86, `CONFIG_X86_CET_SHADOW_STACK_ALIGNMENT` controls alignment and `CONFIG_X86_CET_VERIFY_KERNEL_SHADOW_STACK` enables kernel shadow stack verification.

**4.3.0-update-2-2 — Hardware shadow stack arrays.**

Allocate an array of thread shadow stacks with `K_THREAD_HW_SHADOW_STACK_ARRAY_DEFINE`. Use `K_KERNEL_HW_SHADOW_STACK_ARRAY_DECLARE` to declare a kernel shadow stack array defined in another translation unit. [Thread stack API](https://docs.zephyrproject.org/4.3.0/doxygen/html/group__thread__stack__api.html#gaec292361c5f7e59771fff901e1600c9c)

### In-memory core dumps (4.2.0)

Enable `CONFIG_DEBUG_COREDUMP_BACKEND_IN_MEMORY` and set `CONFIG_DEBUG_COREDUMP_BACKEND_IN_MEMORY_SIZE` to store core dumps in RAM. On Cortex-M, `CONFIG_DEBUG_COREDUMP_THREAD_STACK_TOP` defaults to enabled with `CONFIG_DEBUG_COREDUMP_MEMORY_DUMP_MIN`.

### Nios II architecture removal (4.2.0-update-2)

Zephyr 4.2 removes Nios II support. Remove Nios II targets from build and test matrices when upgrading.

### RISC-V fatal exception frames

**4.0.0 — RISC-V fatal exception frames.**

With `CONFIG_EXTRA_EXCEPTION_INFO=y`, a `k_sys_fatal_error_handler` implementation can read callee-saved registers through `esf->csf`. SoCs selecting `RISCV_SOC_HAS_ISR_STACKING` must add the `csf` member to their `SOC_ISR_STACKING_ESF_DECLARE` definition.

**4.3.0 — RISC-V exception diagnostics.**

Replace the deprecated `CONFIG_EXTRA_EXCEPTION_INFO` with `CONFIG_EXCEPTION_DEBUG`.

### RISC-V ISA configuration (migration-4.4)

Provide a RISC-V CPU node and put the ISA base and extensions in `riscv,isa-base` and `riscv,isa-extensions` in place of `riscv,isa` or SoC Kconfig selections. Replace `CONFIG_SOC_CV64A6_IMAFDC` or `CONFIG_SOC_CV64A6_IMAC` with `CONFIG_SOC_CV64A6`, and migrate AE350's `CONFIG_{RV32I_CPU,RV32E_CPU,RV64I_CPU,NO_FPU,SINGLE_PRECISION_FPU,DOUBLE_PRECISION_FPU}` settings to the CPU node.

### SRAM software ISR table (4.3.0)

Use `CONFIG_SRAM_SW_ISR_TABLE=y` to place the software ISR table in SRAM on supported targets.

### SRAM vector table relocation

**4.2.0-update-2 — SRAM vector table relocation.**

`CONFIG_SRAM_VECTOR_TABLE` moved to `arch/Kconfig` and gained dependencies. Check the target architecture's `ARCH_HAS_VECTOR_TABLE_RELOCATION` capability when carrying an SRAM vector table configuration forward.

**migration-4.2 — SRAM vector table dependencies.**

Check `CONFIG_XIP` and `CONFIG_ROMSTART_RELOCATION_ROM` when resolving the new `CONFIG_SRAM_VECTOR_TABLE` dependencies.

### Stack canary coverage (migration-4.1)

Enable `CONFIG_STACK_CANARIES_ALL=y` to retain `-fstack-protector-all` coverage from a previous `CONFIG_STACK_CANARIES=y` configuration.

### STM32 custom interrupt sizing (migration-4.4)

STM32 derives `CONFIG_NUM_IRQS` from enabled Devicetree devices. Set it explicitly high enough to cover any custom `IRQ_CONNECT()` entries outside the derived range.

### Suspend-to-RAM configuration (4.3.0)

Enable a `"suspend-to-ram"` power state in Devicetree. `CONFIG_PM_S2RAM` is now promptless, and SoCs select the renamed, promptless `HAS_PM_S2RAM_CUSTOM_MARKING` when their implementation needs custom marking.

### x86 debug information Kconfig (migration-4.2)

Replace `CONFIG_DEBUG_INFO` with the x86-only `CONFIG_X86_DEBUG_INFO`.

### x86 speculative execution settings (migration-4.1)

Replace the removed `CONFIG_DISABLE_SSBD` and `CONFIG_ENABLE_EXTENDED_IBRS` with `CONFIG_X86_DISABLE_SSBD` and `CONFIG_X86_ENABLE_EXTENDED_IBRS`.

### Xtensa HiFi context sharing (4.3.0)

Under `CONFIG_XTENSA_HIFI_SHARING_MODEL`, select eager sharing with `CONFIG_XTENSA_EAGER_HIFI_SHARING` or lazy sharing with `CONFIG_XTENSA_LAZY_HIFI_SHARING`. `CONFIG_XTENSA_EXCEPTION_ENTER_GDB` enables entry into GDB on an exception.

### Xtensa MMU configuration (4.4.0)

Remove `CONFIG_XTENSA_MMU_DOUBLE_MAP`, `CONFIG_XTENSA_RPO_CACHE`, `CONFIG_XTENSA_CACHED_REGION`, and `CONFIG_XTENSA_UNCACHED_REGION` from project configuration. `CONFIG_XTENSA_MMU_USE_DEFAULT_MAPPINGS` is available for selecting the default MMU mappings.

## Core utilities and assertions

### Minimum, maximum, and clamp macros (migration-4.3)

Replace `Z_MIN`, `Z_MAX`, and `Z_CLAMP` with `min`, `max`, and `clamp`, respectively.

### Module and file assertion levels (2026-10-zephyrproject-rtos-zephyr-release-notes)

Use `ZASSERT()` where assertion levels need to be controlled per module or per file. [Assertions](https://docs.zephyrproject.org/latest/kernel/services/other/assert.html#assert)

### Removed core interfaces (4.0.0)

Replace `K_THREAD_STACK_MEMBER` with `K_KERNEL_STACK_MEMBER`, `ceiling_fraction` with `DIV_ROUND_UP`, `zephyr/random/rand32.h` with `zephyr/random/random.h`, and the architecture-specific CMSIS headers with `cmsis_core.h`. The `CBPRINTF_PACKAGE_COPY_*` macros and generated `_ENUM_TOKEN` and `_ENUM_UPPER_TOKEN` macros are gone, and device definitions can no longer use the `EARLY`, `APPLICATION`, or `SMP` initialization levels.

### Scope-based cleanup in C (4.4.0)

Define cleanup with `SCOPE_VAR_DEFINE`, `SCOPE_GUARD_DEFINE`, or `SCOPE_DEFER_DEFINE`, then attach it to a scope with `scope_var`, `scope_var_init`, `scope_guard`, or `scope_defer`. Cleanup runs on scope exit.

### UTF-8 utility header (migration-4.3)

Include `<zephyr/sys/util_utf8.h>` for `utf8_trunc()` and `utf8_lcpy()`, which moved out of `<zephyr/sys/util.h>`.

## Memory, userspace, and loadable extensions

### Cache configuration and coherency (migration-4.4)

Replace `CONFIG_CACHE_DOUBLEMAP` with `CONFIG_CACHE_HAS_MIRRORED_MEMORY_REGIONS` and `CONFIG_ARCH_HAS_COHERENCE` with `CONFIG_CACHE_CAN_SAY_MEM_COHERENCE`. Call `sys_cache_is_mem_coherent()` in place of `arch_mem_coherent()`.

### Heap hardening (4.4.0)

Choose Basic, Moderate, Full, or Extreme hardening under `CONFIG_SYS_HEAP_HARDENING` for progressively stronger corruption checks in `sys_heap_alloc()` and `sys_heap_free()`. The checks include double-free detection, neighbor consistency checks, and optional per-chunk canaries.

### Heap sanitizers (2026-10-zephyrproject-rtos-zephyr-release-notes)

For heap memory error detection, set `CONFIG_SYS_HEAP_SANITIZER_ASAN=y` on `native_sim` or `CONFIG_SYS_HEAP_KASAN=y` on a hardware target. [ASan option](https://docs.zephyrproject.org/latest/kconfig.html#CONFIG_SYS_HEAP_SANITIZER_ASAN) · [KASAN option](https://docs.zephyrproject.org/latest/kconfig.html#CONFIG_SYS_HEAP_KASAN)

### Loadable extensions and demand paging

**4.0.0 — Loadable extensions and demand paging.**

Devicetree devices are exported to loadable extensions, and ARM64 now supports both LLEXT and demand paging. Demand paging supports SMP and on-demand memory mapping through `CONFIG_DEMAND_MAPPING=y`.

**4.4.0-update-2 — Kernel demand paging.**

The kernel image is now always resident in physical memory, and demand paging is limited to anonymous `k_mem_map()` mappings and explicit `__ondemand_*` linker sections. Remove `CONFIG_LINKER_USE_PINNED_SECTION`, `CONFIG_LINKER_GENERIC_SECTIONS_PRESENT_AT_BOOT`, the `__pinned_{func,data,rodata,bss,noinit}` attributes, and the `PINNED_{TEXT,RODATA,DATA,BSS,NOINIT}` assembly aliases, and replace `K_KERNEL_PINNED_STACK_*` and `K_THREAD_PINNED_STACK_*` with their unpinned counterparts.

### Privileged execution from relocated ARM code (4.2.0)

On Armv8.1-M, enabling `CONFIG_ARM_MPU_PXN` and `CONFIG_USERSPACE` sets Privileged Execute Never on the `__ramfunc` and `__ram_text_reloc` regions. Privileged code cannot execute functions placed in those regions under this configuration.

### Userspace object access and memory domains (4.4.0)

Use `k_object_access_check()` to check kernel-object access and `k_mem_domain_deinit()` to deinitialize a memory domain.

## POSIX and C library integration

### File descriptor table sizing (migration-4.3)

`ZVFS_OPEN_SIZE` now determines the file descriptor table size, and subsystems declare their capacity requirements through `CONFIG_ZVFS_OPEN_ADD_SIZE_*` symbols. Those requirements can raise the effective size above `CONFIG_ZVFS_OPEN_MAX`. Set `CONFIG_ZVFS_OPEN_IGNORE_MIN=y` to enforce the configured size even when it is below the required minimum.

### POSIX application headers (migration-4.3)

Replace `<zephyr/posix/time.h>` and `<zephyr/posix/signal.h>` with the C library's `<time.h>` and `<signal.h>`. Get POSIX limits from `<limits.h>` or query them with `sysconf()` when needed, since `<zephyr/posix/posix_features.h>` no longer defines them.

### POSIX definitions for C library ports (migration-4.3)

Maintainers of non-POSIX C libraries can use `<zephyr/posix/posix_time.h>`, `<zephyr/posix/posix_signal.h>`, and `<zephyr/posix/posix_limits.h>` for Zephyr's definitions.

### POSIX filesystem and time functions (4.0.0)

POSIX `open()` supports `O_TRUNC`, and Zephyr adds `rmdir()`, `remove()`, `asctime_r()`, `ctime_r()`, and `localtime_r()`.

### POSIX locks and Newlib limits (4.3.0)

Replace `CONFIG_POSIX_READER_WRITER_LOCKS` with `CONFIG_POSIX_RW_LOCKS`. For Newlib builds, `CONFIG_NEWLIB_LIBC_USE_POSIX_LIMITS_H=y` selects the POSIX limits header.

### POSIX option coverage (4.0.0-update-2)

Zephyr adds the `POSIX_DEVICE_IO` and `POSIX_SIGNALS` option groups and supports `_POSIX_SYNCHRONIZED_IO` and `_POSIX_THREAD_PRIO_PROTECT`.

### POSIX XSI Streams (4.4.0)

Use `CONFIG_XSI_STREAMS` in place of the deprecated `CONFIG_XOPEN_STREAMS`.

## Threads, scheduling, and pipes

### Architecture current-thread implementation (4.1.0)

Architectures can indicate a custom current-thread implementation with `CONFIG_ARCH_HAS_CUSTOM_CURRENT_IMPL`. On RISC-V, `CONFIG_RISCV_CURRENT_VIA_GP` provides the current-thread pointer through the `gp` register.

### Main thread floating-point state (4.4.2)

With `CONFIG_FPU=y` and `CONFIG_FPU_SHARING=y`, the main thread starts with `K_FP_REGS` set for floating-point context sharing.

### Maximum CPU count (4.0.0-guide)

Replace `CONFIG_MP_NUM_CPUS` with `CONFIG_MP_MAX_NUM_CPUS` in application Kconfig fragments. Zephyr 4.0 removed the deprecated setting.

### Reworked kernel pipes

**4.1.0 — Reworked kernel pipes.**

The new pipe API is enabled by default with `CONFIG_MULTITHREADING=y`, and `CONFIG_PIPES` is deprecated. Map `k_pipe_put()` and `k_pipe_get()` to `k_pipe_write()` and `k_pipe_read()`, map both flush calls to `k_pipe_reset()`, and use `k_pipe_close()` to close a pipe. Replace dynamic allocation with caller-provided storage and remove uses of `k_pipe_alloc_init()`, `k_pipe_cleanup()`, `k_pipe_read_avail()`, and `k_pipe_write_avail()`.

**migration-4.1 — Kernel pipe transfer and close semantics.**

`k_pipe_write()` and `k_pipe_read()` return the transferred byte count and drop the `min_xfer` argument, so callers must handle any minimum-transfer requirement themselves. `k_pipe_reset()` discards buffered data without blocking. Closing a pipe wakes pending readers and writers with an error, permits readers to drain buffered data, and requires `k_pipe_init()` before it accepts writes or reads beyond the buffered data.

**4.3.0 — Removed legacy pipe API.**

The legacy pipe object API has been removed. The reworked pipe API is now required.

**4.4.2 — Interrupt-context pipe reads.**

4.4.2 fixes nonblocking `k_pipe_read()` calls from interrupt handlers.

**4.4.2 — Userspace pipe initialization.**

With `CONFIG_USERSPACE` enabled, the kernel rejects attempts by a user thread to reinitialize an in-use pipe (CVE-2026-10671).

### Scheduler and wait-queue Kconfig names

**4.2.0 — Scheduler and wait-queue Kconfig names.**

Replace `CONFIG_SCHED_DUMB` with `CONFIG_SCHED_SIMPLE` and `CONFIG_WAITQ_DUMB` with `CONFIG_WAITQ_SIMPLE`.

**4.4.0 — Scheduler and wait-queue aliases.**

Zephyr 4.4 removes the deprecated `CONFIG_SCHED_DUMB` and `CONFIG_WAITQ_DUMB` aliases.
