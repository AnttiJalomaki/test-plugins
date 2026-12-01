# Generated configuration and procedural macros

## Configuration and macro toolchains

Source: configuration-and-macros.

`esp-config` 0.3 and `esp-hal-procmacros` 0.16 require Rust 1.84. Both move to edition 2024 and Rust 1.86 in versions 0.4 and 0.18 respectively, and `esp-hal-procmacros` 0.19 raises its minimum to Rust 1.88.

## Generated keys, integer parsing, and typed definitions

### Generated configuration key names

Source: configuration-and-macros.

Starting with `esp-config` 0.3, use `<CRATE_PREFIX>_CONFIG_<KEY>` for build settings generated for a crate.

### Integer configuration parsing

Source: configuration-and-macros.

Starting with `esp-config` 0.3, remove manual imports of `esp_config_int_parse` from code that reads generated integer settings.

### Typed configuration definitions

Source: configuration-and-macros.

In `esp-config` 0.4, pass a slice of `ConfigOption` values to `generate_config` and use owned `String` values for the definition's string fields. Use `Stability` to mark unstable settings or record the version in which an option became stable.

## Configuration validation and conditions

### Configuration validators

Source: configuration-and-macros.

`esp-config` 0.3.1 adds the `Enumeration` validator for settings with a fixed set of choices. Version 0.4 removes the `Custom` validator.

### Symbol-based configuration conditions

Source: configuration-and-macros.

In `esp-config` 0.8, chip symbols supply boolean and string variables for `if` conditions. Replace `chip == "esp32"` with `esp32`, and `feature("soc_has_foobar")` with `soc_has_foobar`.

## Macro feature gates and handler checks

### Removed procedural macro features

Source: configuration-and-macros.

Remove `enum-dispatch`, `interrupt`, and `ram` from direct `esp-hal-procmacros` dependencies when upgrading to 0.16.

### Handler constants and priority checks

Source: configuration-and-macros.

From `esp-hal-procmacros` 0.16, a function annotated with `#[handler]` can be referenced in a const initializer. Version 0.18 rejects `Priority::None` at compile time, and version 0.22 stops generating code that checks the priority.

## BuilderLite field controls and generic derives

### BuilderLite field controls

Source: configuration-and-macros.

From `esp-hal-procmacros` 0.17, `into` makes the setter take `impl Into<T>` for field type `T`. Use `skip_setter` or `skip_getter` to suppress one accessor and `skip` to suppress both.

```rust
#[derive(esp_hal_procmacros::BuilderLite)]
struct Settings {
    #[builder_lite(into)]
    timeout_ms: u32,
    #[builder_lite(skip_setter)]
    fixed: bool,
    #[builder_lite(skip_getter)]
    hidden: bool,
    #[builder_lite(skip)]
    internal: bool,
}
```

### Generic BuilderLite derives

Source: configuration-and-macros.

From `esp-hal-procmacros` 0.20, `BuilderLite` can derive accessors for structs with lifetime and generic parameters.

## HAL, RTOS, and low-power entry points

### HAL and RTOS entry points

Source: configuration-and-macros.

`esp-hal-procmacros` 0.20 replaces `embassy_main` with `rtos_main`, exposed as `#[esp_rtos::main]`. In 0.23, a single `#[main]` implementation serves both `esp-hal` and `esp-rtos`, replacing the separate `#[rtos_main]` macro.

### Returning low-power entry points

Source: configuration-and-macros.

From `esp-hal-procmacros` 0.22, a ULP or LP core `main()` can return.

### Open-drain low-power GPIO arguments

Source: configuration-and-macros.

On ESP32-S2 and ESP32-S3, `esp-hal-procmacros` 0.22 allows `OutputOpenDrain` GPIO arguments in the low-power core's `entry!` macro.

## Documentation and diagnostic macros

### Inline documentation replacements

Source: configuration-and-macros.

`doc_replace` can substitute inline `__placeholder__` text from `esp-hal-procmacros` 0.22. In 0.23 the replacement can be an expression that expands to a string literal, such as `concat!("ESP32", "-S3")`.

### Conditional documentation

Source: configuration-and-macros.

Use `#[enable_doc_switch]` from `esp-hal-procmacros` 0.19 to enable conditional documentation.

### Diagnostic macro imports

Source: configuration-and-macros.

From 0.19, import `error!` and `warning!` from `esp_hal_procmacros` after their move from `esp-build`.
