# Rust 2024 Edition

- [Workspace migration and dependencies](#workspace-migration-and-dependencies)
- [Temporary scopes](#temporary-scopes)
- [Never type and fallback](#never-type-and-fallback)
- [Patterns, captures, and macros](#patterns-captures-and-macros)
- [Unsafe process APIs](#unsafe-process-apis)
- [Doctests and style edition](#doctests-and-style-edition)

## Workspace migration and dependencies

### Ignored `default-features = false` on inherited dependencies
Version boundary: Changed in 1.85.0

In Rust 2024, Cargo rejects `default-features = false` on an inherited workspace dependency when that setting would be ignored.

Source: <https://blog.rust-lang.org/2025/02/20/Rust-1.85.0/#rust-2024>

### Cargo resolver 3 in virtual workspaces
Version boundary: Changed in Rust 2024

A workspace root package with `edition = "2024"` defaults to resolver 3, which enables fallback based on Rust-version compatibility when selecting dependencies. A virtual workspace must set `resolver` explicitly to opt in.

```toml
[workspace]
resolver = "3"
```

Source: <https://doc.rust-lang.org/stable/edition-guide/print.html>

### Removed Cargo manifest aliases
Version boundary: Removed in Rust 2024

Use `[package]` for `[project]`, `default-features` for `default_features`, `crate-type` for `crate_type`, `proc-macro` for `proc_macro`, `dev-dependencies` for `dev_dependencies`, and `build-dependencies` for `build_dependencies`. `cargo fix --edition` updates these spellings in `Cargo.toml`.

```toml
[dev-dependencies]
rand = { version = "0.8.5", default-features = false }
```

Source: <https://doc.rust-lang.org/stable/edition-guide/print.html>

### Setting the edition of an individual Cargo target
Version boundary: unversioned, documented as of 2026-12-20

For an incremental migration within one package, use a target selection flag such as `--bin my-binary` with `cargo fix --edition`, then set the edition on that target in `Cargo.toml`.

```toml
[[bin]]
name = "my-binary"
edition = "2024"
```

Source: <https://doc.rust-lang.org/stable/edition-guide/print.html>

### Overriding workspace dependency default features
Version boundary: Changed in 1.99

A Rust 2024 package can override an inherited dependency's `default-features` setting. When several workspace members are built together, Cargo still unifies their features, so another member can enable the defaults.

For example, with `regex = "1"` under `[workspace.dependencies]`, set this in the Rust 2024 member's manifest:

```toml
[dependencies]
regex = { workspace = true, default-features = false }
```

When migrating with `cargo fix --edition`, Cargo removes a previously ignored `default-features = false` in this situation. Add it back after changing editions if you want to disable the default features.

Source: <https://doc.rust-lang.org/stable/edition-guide/print.html>

## Temporary scopes

- [Temporary lifetimes in pin! and formatting macros](language-and-macros.md#temporary-lifetimes-in-pin-and-formatting-macros)

### Review if let rewrites that retain temporary lifetimes
Version boundary: Changed in Rust 2024

Rust 2024 drops `if let` scrutinee temporaries before entering `else`, and `cargo fix --edition` can apply the `if_let_rescope` rewrite to a `match` to retain the old drop scope. Review each rewrite to decide which scope you need, since a retained read guard can deadlock when the fallback arm acquires a write lock.

Source: <https://doc.rust-lang.org/edition-guide/rust-2024/temporary-if-let-scope.html>

### Tail-expression temporaries can drop at the end of a block
Version boundary: Changed in Rust 2024

Rust 2024 may drop tail-expression temporaries at the end of a block before its locals, so an expression such as `{ &String::from("1234") }.len()` can require lifting the block into a `let` initializer to extend the temporary's lifetime. The `tail_expr_drop_order` lint warns about tail-expression temporaries with custom, nontrivial destructors during `cargo fix --edition` and leaves the code for manual review.

```rust
fn main() {
    let text = { &String::from("1234") };
    let length = text.len();
    assert_eq!(length, 4);
}
```

Source: <https://doc.rust-lang.org/edition-guide/rust-2024/temporary-tail-expr-scope.html>

### Rust 2024 if let temporaries from macros
Version boundary: Changed in 1.91.0

Rust 2024’s `if let` scrutinee scope now also covers temporaries created by `pin!`, `format_args!`, `write!`, and `writeln!`. Those temporaries previously could live past the `if` expression in any edition.

Source: <https://releases.rs/docs/1.91.0/>

## Never type and fallback

### Never-type fallback into unsafe code
Version boundary: Changed in 1.85.0

The Rust 2024 edition sets `never_type_fallback_flowing_into_unsafe` to deny.

Source: <https://blog.rust-lang.org/2025/02/20/Rust-1.85.0/#rust-2024>

### Never-type fallback in diverging branches
Version boundary: Changed in Rust 2024

When one branch diverges, Rust 2024 can infer `!` for an otherwise unconstrained branch that previously inferred `()`. Specify the type explicitly in code that relied on unit.

```rust
fn main() {
    () = if true { Default::default() } else { return };
}
```

Source: rust-edition-2024-never-type-fallback.md

### Never-type fallback lint defaults
Version boundary: Changed in 1.92.0

Rustc now denies `dependency_on_unit_never_type_fallback` by default and extends the `never_type_fallback_flowing_into_unsafe` deny default to earlier editions. You can still use `#[allow]` for either lint, and Cargo reports affected dependencies with a future-incompatibility warning.

Source: <https://blog.rust-lang.org/2025/12/11/Rust-1.92.0/>

### The never type in all type positions
Version boundary: Added in 1.100.0

You can now name `!` anywhere a type is allowed, including as a type argument. `std::convert::Infallible` is now an alias for `!`, so existing APIs using `Infallible` accept the same type.

```rust
fn unwrap_infallible<T>(result: Result<T, !>) -> T {
    let Ok(value) = result;
    value
}
```

Source: <https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/>

### Never-type fallback in pre-2024 editions
Version boundary: Changed in 1.100.0

Rust 2015, 2018, and 2021 now fall back to `!` in places where never-type coercion previously fell back to `()`. This can affect inference when a generic return value is ignored and can make more code detectable as unreachable.

Source: <https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/>

### Never-type migration lint removed
Version boundary: Removed in 1.100

Rust removed the `dependency_on_unit_never_type_fallback` lint. When updating legacy code that relied on unit fallback, specify the type explicitly, for example `f::<()>()?` when an otherwise unconstrained generic return value must be unit.

Source: <https://doc.rust-lang.org/stable/edition-guide/print.html>

## Patterns, captures, and macros

### Adjacent hashes are reserved in macro input
Version boundary: Changed in Rust 2024

Rust 2024 reserves one or more `#` characters immediately followed by a string literal, as well as runs of two or more adjacent `#` characters. Insert spaces where the macro needs separate tokens.

```rust
fn main() {
    macro_rules! tokens {
        ($a:tt $b:tt $c:tt) => {};
    }
    tokens!(# "text" #);
    tokens!(# # #);
}
```

Source: rust-2024-edition.md

### Precise captures with argument-position impl Trait
Version boundary: Changed in Rust 2024

Without a `use<...>` bound, a return-position `impl Trait` implicitly captures all in-scope generic parameters in Rust 2024, including parameters from an outer `impl`, though capturing higher-ranked lifetimes in nested opaque types is still unsupported. To omit an input lifetime when the function takes an `impl Trait` argument, give the argument's type parameter a name so it can appear in `use<...>`, which also lets callers supply that type explicitly.

```rust
fn keep_value<T>(_: &(), value: T) -> impl Sized + use<T> {
    value
}
```

Source: rust-edition-2024-rpit-lifetime-capture.md

### Explicit reference patterns after implicit dereferencing
Version boundary: Changed in Rust 2024

Within a pattern, `&` and `&mut` patterns and the binding modifiers `mut`, `ref`, and `ref mut` are allowed only while the default binding mode is still `move`. The `rust_2024_incompatible_pat` lint can make the skipped references explicit during `cargo fix --edition`.

```rust
fn main() {
    let &[&x, ref y] = &[&(), &()];
    let _: ((), &&()) = (x, y);
}
```

Source: <https://doc.rust-lang.org/stable/edition-guide/print.html>

## Unsafe process APIs

### `CommandExt::before_exec` requires unsafe in Rust 2024
Version boundary: Changed in 1.85.0

In Rust 2024, `std::os::unix::process::CommandExt::before_exec` is an unsafe function.

Source: <https://blog.rust-lang.org/2025/02/20/Rust-1.85.0/#rust-2024>

## Doctests and style edition

### Separate builds for doctests
Version boundary: Changed in Rust 2024

For a Rust 2024 crate, rustdoc can compile eligible doctests into one executable and still run each test in its own process. Add the `standalone_crate` fence tag to build a doctest separately if it relies on exact source locations or module paths.

````markdown
```standalone_crate
println!("{}", std::panic::Location::caller());
```
````

Source: <https://doc.rust-lang.org/stable/edition-guide/print.html>

### Paths inside included Markdown doctests
Version boundary: Changed in Rust 2024

In Markdown brought in by `#[doc = include_str!(...)]`, a doctest’s `include!`, `include_str!`, and `include_bytes!` paths resolve relative to the Markdown file. For example, with `src/lib.rs` including `../README.md`, update a doctest in `README.md` to use `include_bytes!("examples/data.bin")` for a file under the crate root’s `examples/` directory.

Source: <https://doc.rust-lang.org/stable/edition-guide/print.html>

### Rustfmt style edition
Version boundary: Added in Rust 2024

Rustfmt defaults to the style for its parsing edition, with `cargo fmt` taking the edition from `Cargo.toml` and direct `rustfmt` defaulting to 2015. Set `style_edition` in `rustfmt.toml` or `.rustfmt.toml`, or pass `--style-edition 2024` directly to `rustfmt`, to select formatting independently.

```toml
style_edition = "2024"
```

Source: <https://doc.rust-lang.org/stable/edition-guide/print.html>

### Rustfmt sorting rules
Version boundary: Changed in Rust 2024

Style edition 2024 uses version-like sorting with lexicographic Unicode comparison and numeric ordering of ASCII digit runs, so `NonZeroU8` sorts before `NonZeroU16`. It also sorts raw identifiers by the identifier after `r#`.

Source: <https://doc.rust-lang.org/stable/edition-guide/print.html>
