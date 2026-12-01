# Tasks, resources, and app macros

## Local tasks and spawn restrictions

RTIC 2.3.0 adds `#[task(local_task = true)]` for tasks that take arguments
that are `!Send` or `!Sync`. Only the same executor can spawn a local task.
Starting with `rtic-macros` 2.3.1, the arguments can use patterns and
`local_task = true` can appear anywhere in the task attribute.

```rust
#[task(local_task = true, priority = 1)]
async fn read(_cx: read::Context<'_>, (_port, _pin): (u8, u8)) {}
```

## Send requirements for local resources

RTIC 2.3.0 requires `Send` for `Local` resources initialized by `init`,
including resources used by local tasks. The macro also takes task-local
external resources into account when deciding which resources require `Send`.

## Shared-resource mutex handles

In `rtic-macros` 2.3.0, generated shared-resource mutex handles are `!Send`.
Keep the handles in the task that uses them.

## Diverging tasks and context lifetimes

RTIC 2.1.3 supports software tasks that return `!` and gives them a
`'static` context. In 2.3.1, a non-diverging task declared in an
`extern "Rust"` block must use a non-static context lifetime such as
`task_name::Context<'_>`.

## Backend feature selection

When upgrading to RTIC 2.3.1, remove `cortex-m`, `esp32c3`, `esp32c6`,
`riscv`, and `riscv-slic` from the `rtic` feature list and select the target
backend. Also remove the deleted `test-critical-section` feature.
The macro crate drops its shared `riscv-slic` feature used by `riscv-clint`
and `riscv-mecall`, and its build script checks that exactly one
implementation is selected.

## ESP32 and RISC-V backends

RTIC 2.1.0 adds unstable support for ESP32-C3 and RISC-V targets compatible
with `riscv-slic`. RTIC 2.1.3 adds unstable ESP32-C6 support and adds support
for compatible RISC-V targets that use machine-level environment call
exceptions (`mecall`).

## Async task priorities

Since RTIC 2.0.1, the async task priority range starts at zero.
Use `priority = 0` for the lowest async priority.

The `rtic-macros` 2.1.1/2.1.2 releases remove the Cortex-M `NVIC_PRIO_BITS`
limit on async task priorities when targeting ESP32-C3. Set those priorities
according to the ESP32-C3 backend.

## Conditional hardware and software tasks

RTIC and `rtic-macros` 2.3.0 correctly apply `#[cfg]` attributes on both
hardware and software tasks. This lets a feature or target condition exclude
a task from the generated app.

## App-module attributes

RTIC and `rtic-macros` 2.3.0 forward outer attributes on the RTIC app module
to generated code. Module-level attributes therefore also affect the
generated items.

## Names resolved by the app macro

The `rtic-macros` 2.1.1/2.1.2 releases qualify the generated `Result` type,
allowing code in the app to define its own `Result`. In 2.3.0, generated
panics resolve independently of an app-local `panic!` macro.

## Rust 2024 link sections

Starting in `rtic-macros` 2.2.0, use the Rust 2024 attribute form
`#[unsafe(link_section = ".custom")]` to place an item in a custom linker section.

## Stable Rust support

RTIC v2 can be built with stable Rust starting in 2.1.0.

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
