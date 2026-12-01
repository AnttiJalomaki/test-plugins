# Migration and configuration

## Dependencies and toolchain

### Modular widget dependencies (batch `0.30-guide`)

Third-party widget crates can depend on `ratatui-core` for `Widget`, `StatefulWidget`, `Buffer`, and `Rect`. Use `ratatui-widgets` when the library also needs the built-in widgets.

### Toolchain and serialization (batch `0.30-guide`)

Ratatui 0.30 requires Rust 1.86.0. Serde support now covers layout and widget configuration types such as `Layout`, `Constraint`, `Spacing`, `Padding`, `BorderType`, and both alignment types. Serialized `Style` inputs can omit the add and subtract modifier fields.

### Minimum Rust version (batch `0.1.1`)

Ratatui 0.30.1 requires Rust 1.88.0.

### Widget defaults and the calendar dependency (batch `0.1.1`)

Disabling default features on `ratatui` now also disables the defaults of its `ratatui-widgets` dependency. Enabling the widgets crate's `std` feature alone leaves `time` optional. If you enable the calendar and pin `time`, use 0.3.37 or later.

### Prelude and terminal imports

The 0.27 prelude added `Position` and `Size`. Import `Styled` from `ratatui::style` and `Marker` from `ratatui::symbols` explicitly. Since 0.28, import terminal types such as `CompletedFrame`, `TerminalOptions`, and `Viewport` from the crate root.

## Feature selection and embedded targets

### `no_std` and the layout cache (batch `0.30-guide`)

For `no_std` builds, set `default-features = false` on the `ratatui` dependency and enable only features that work without `std`. On `std` builds with defaults disabled, enable `layout-cache` explicitly to use `Layout::init_cache` or `Layout::DEFAULT_CACHE_SIZE`. The cache is opt-in in `ratatui-core`.

### Atomics on embedded targets (batch `0.30.0`)

Enable `portable-atomic` for a `no_std` target without native atomics. Targets with native atomics can leave it disabled, and builds with `std` use standard-library atomics. In Ratatui 0.30.0, the `palette` and `serde` features require `std`.

```toml
[dependencies]
ratatui = { version = "0.30.0", default-features = false, features = ["portable-atomic"] }
```

### Features in `no_std` builds (batch `0.1.1`)

`layout-cache`, `serde`, and `palette` can now be enabled with `std` disabled. For the layout cache, link a `critical-section` implementation appropriate to the target.

```toml
[dependencies]
ratatui = { version = "0.30.1", default-features = false, features = ["layout-cache"] }
```

### Layout cache capacity

Since 0.28, the cache initializer takes a nonzero capacity and returns `()`. For example, call `Layout::init_cache(core::num::NonZeroUsize::new(100).unwrap())`.

### Built-in text macros

The default `macros` feature makes `span!`, `line!`, and `text!` available through `ratatui` via `ratatui-macros`. Add `"macros"` to the dependency's feature list when building with `default-features = false`.

### Widget feature selection

With default features disabled, enable `widget-calendar` to keep the calendar widget, or enable `all-widgets` to opt into the full widget feature group.

### Calendar defaults and embedded builds (batch `0.30.0`)

The calendar widget is now enabled by default. In a `no_std` build, supply the date from your application because `CalendarEventStore::today()` requires `std`.

### Backend Serde features (batch `0.30.0`)

Enabling the top-level `serde` feature also enables Serde support on the selected Crossterm and Termion backend crates.

## Serialized inputs and flags

### Nullable style modifiers (batch `0.30.0`)

With `serde`, explicit `null` values for `Style` fields `add_modifier` and `sub_modifier` deserialize as empty modifier sets.

### Empty border flags (batch `0.30.0`)

`Borders::NONE` is still available in Rust as a constant. For name-based flag parsing, use an empty flag string in place of `"NONE"`.

### Serialized border and modifier flags

Regenerate serialized `Borders` and `Modifier` values when upgrading from a pre-0.22 release because their Serde representation changed.
