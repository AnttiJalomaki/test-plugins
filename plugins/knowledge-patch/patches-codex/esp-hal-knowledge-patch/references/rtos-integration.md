# Embassy integration, scheduling, and RTOS sleep

## Embassy migration and dependency features

### Embassy integration moves to esp-rtos

Source: rtos-integration.

Replace the `esp-hal-embassy` dependency with `esp-rtos` when migrating an Embassy application. The Embassy integration has been part of `esp-rtos` since 0.1.0.

### Dependency feature selection

Source: rtos-integration.

From 0.3.0, `esp-rtos` disables the default features on its `esp-hal` and `esp-alloc` dependencies. Select the features your application needs explicitly.

### Reentrant C runtime hooks

Source: rtos-integration.

From 0.3.0, enable the `esp-rtos` Cargo feature `alloc` to provide the reentrant C runtime hooks `_getreent`, `_malloc_r`, and `_free_r`.

## Scheduler interrupts and multicore scheduling

### Scheduler and executor interrupt arguments

Source: rtos-integration.

From 0.3.0, call `esp_rtos::start` outside interrupt handlers. In 0.3.x it takes `SoftwareInterrupt<'static, 0>` on every CPU, and in 0.4.0 the scheduler start functions and `InterruptExecutor::new` switch from `SoftwareInterrupt` values to the corresponding `FROM_CPU_INTRn` peripheral singletons.

### Second-core scheduling

Source: rtos-integration.

Use `start_on_second_core_only` from 0.4.0 on multicore chips to keep the first core bare metal. With `start_second_core`, a failed scheduler start on the second core panics from 0.2.0, and 0.3.0 removes the `SoftwareInterrupt<'static, 0>` argument.

### Waking core 0 from the application core

Source: rtos-integration.

From 0.3.0, core 1 can wake core 0 when core 1 was started with `CpuControl::start_app_core`.

## Sleep configuration, wake ownership, and time recovery

### Sleep configuration and handles

Source: rtos-integration.

In 0.4.0, `esp_rtos::sleep::configure` replaces `auto_light_sleep` and returns a `Sleep` containing the idle hook and a deep-sleep handle. The idle hook restores timekeeping and rearms the scheduler timer after light sleep.

### Automatic light-sleep threshold

Source: rtos-integration.

Automatic light sleep is available on ESP32-C6 and ESP32-H2 and can also operate with multicore scheduling on supported chips. Set `ESP_RTOS_CONFIG_LIGHT_SLEEP_MIN_US` to skip automatic light sleep when the expected residency falls below that many microseconds.

```toml
[env]
ESP_RTOS_CONFIG_LIGHT_SLEEP_MIN_US = "10000"
```

### Wakeup source ownership

Source: rtos-integration.

In 0.4.0, call `DeepSleep::deep_sleep` without a list of wakeup sources. The automatic light-sleep hook owns the wakeup source for the timer deadline.

### Manual time-base recovery

Source: rtos-integration.

Use `rearm_alarm` from 0.4.0 to adjust the scheduler's time base manually after waking from light sleep.

## Radio timer thread priority

Source: rtos-integration.

In 0.4.0, `esp-rtos` exposes a setting for the priority of the `esp-radio` timer thread.

## Stack-overflow detection and task deletion

### Stack-overflow detection

Source: rtos-integration.

`ESP_RTOS_CONFIG_STACK_POINTER_RANGE_CHECK` enables stack-pointer bounds checks and defaults to enabled from 0.3.0. Idle tasks also perform stack-overflow checking from 0.4.0.

### Task deletion

Source: rtos-integration.

From 0.4.0, the main task on either core is protected from deletion, and a task that deletes itself no longer prevents sleep. Deleting the running task on the other core triggers a context switch there, and stack memory can be reused only after the deleted task stops using it.

## Semaphore availability

Source: rtos-integration.

Semaphore operations are interrupt-safe in 0.2.0. Remove uses of `Semaphore` when upgrading to 0.3.0, which drops the type.

## RTOS chip support

Source: rtos-integration.

`esp-rtos` supports ESP32-C5 and ESP32-C61 from 0.3.0, with initial ESP32-P4 support and ESP32-S31 support added in 0.4.0.
