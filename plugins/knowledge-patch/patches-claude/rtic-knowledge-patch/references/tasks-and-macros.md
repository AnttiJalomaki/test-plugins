# Task definitions and builds

## Backend feature selection

When upgrading to RTIC 2.3.1, remove `cortex-m`, `esp32c3`, `esp32c6`,
`riscv`, and `riscv-slic` from the `rtic` feature list and select the target
backend. Also remove the deleted `test-critical-section` feature.

The macro crate drops its shared `riscv-slic` feature used by `riscv-clint`
and `riscv-mecall`. Its build script checks that exactly one implementation
is selected.

## Local tasks and spawn restrictions

RTIC 2.3.0 adds `#[task(local_task = true)]` for tasks whose arguments are
`!Send` or `!Sync`. Only the same executor can spawn a local task.
Starting with `rtic-macros` 2.3.1, arguments can use patterns and
`local_task = true` can appear anywhere in the task attribute.

```rust
#[task(local_task = true, priority = 1)]
async fn read(_cx: read::Context<'_>, (_port, _pin): (u8, u8)) {}
```

## Send requirements for local resources

RTIC 2.3.0 requires `Send` for `Local` resources initialized by `init`,
including resources used by local tasks. The macro also takes task-local
external resources into account when deciding which resources require `Send`.

For generated shared-resource mutex handles, see
[Executors and resource locks](runtime-and-locks.md#shared-resource-mutex-handles).

## Diverging tasks and context lifetimes

RTIC 2.1.3 supports software tasks that return `!` and gives them a
`'static` context. In RTIC 2.3.1, a non-diverging task declared in an
`extern "Rust"` block must use a non-static context lifetime such as
`task_name::Context<'_>`.

## External init and idle definitions

Starting in RTIC 2.0.1, declare `#[init]` and `#[idle]` in the app's
`extern "Rust"` block and keep their implementations separate.

```rust
extern "Rust" {
    #[init]
    fn init(cx: init::Context) -> (Shared, Local);

    #[idle]
    fn idle(cx: idle::Context) -> !;
}
```

## Async task priorities

Since RTIC 2.0.1, the async task priority range starts at zero. Use
`priority = 0` for the lowest async priority.

The `rtic-macros` 2.1.1/2.1.2 releases remove the Cortex-M
`NVIC_PRIO_BITS` limit on async task priorities when targeting ESP32-C3.
Set those priorities according to the ESP32-C3 backend.

## Conditional tasks and app-module attributes

RTIC and `rtic-macros` 2.3.0 correctly apply `#[cfg]` attributes on both
hardware and software tasks. A feature or target condition can therefore
exclude a task from the generated app.

RTIC and `rtic-macros` 2.3.0 forward outer attributes on the RTIC app module
to generated code. Module-level attributes therefore also affect generated
items.

## Names resolved by the app macro

The `rtic-macros` 2.1.1/2.1.2 releases qualify the generated `Result` type,
allowing code in the app to define its own `Result`. In `rtic-macros`
2.3.0, generated panics resolve independently of an app-local `panic!`
macro.

## Rust 2024 link sections

Starting in `rtic-macros` 2.2.0, use the Rust 2024 attribute form
`#[unsafe(link_section = ".custom")]` to place an item in a custom linker
section.

## Target and compiler support

RTIC 2.1.0 adds unstable support for ESP32-C3 and RISC-V targets compatible
with `riscv-slic`. RTIC 2.1.3 adds unstable ESP32-C6 support and adds
support for compatible RISC-V targets that use machine-level environment
call exceptions (`mecall`).

RTIC v2 can be built with stable Rust starting in 2.1.0.
