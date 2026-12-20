# Language, Traits, Macros, and Diagnostics

- [Traits, generics, and inference](#traits-generics-and-inference)
- [Patterns, expressions, and temporary lifetimes](#patterns-expressions-and-temporary-lifetimes)
- [Macros and conditional compilation](#macros-and-conditional-compilation)
- [Imports and module paths](#imports-and-module-paths)
- [Const evaluation and promotion](#const-evaluation-and-promotion)
- [Diagnostics and lint levels](#diagnostics-and-lint-levels)

## Traits, generics, and inference

### Trait-object coercions can drop the principal trait
Version boundary: Changed in 1.84.0

A trait-object coercion can drop the principal trait while retaining an auto trait.

```rust
fn as_send(value: &(dyn std::fmt::Display + Send)) -> &dyn Send {
    value
}
```

Source: <https://releases.rs/docs/1.84.0/#language>

### Async callable traits in every edition
Version boundary: Added in 1.85.0

The prelude now includes `AsyncFn`, `AsyncFnMut`, and `AsyncFnOnce` in every edition. A callback bound such as `impl for<'a> AsyncFn(&'a str)` needs no import.

Source: <https://releases.rs/docs/1.85.0/#libraries>

### Type inference with mixed where-clauses
Version boundary: Changed in 1.85.0

Rustc disables potentially incorrect type inference in cases with both trivial and nontrivial `where` clauses.

Source: <https://releases.rs/docs/1.85.0/#compatibility-notes>

### Associated types on repeated supertraits
Version boundary: Changed in 1.85.0

Rustc now errors if several instantiations of a supertrait of `dyn Trait` require associated types to be specified and only one is supplied.

Source: <https://releases.rs/docs/1.85.0/#compatibility-notes>

### Precise captures in trait return types
Version boundary: Added in 1.87.0

A trait method can use a `use<...>` bound on its return-position `impl Trait`. Here `use<Self>` leaves the receiver borrow lifetime out of the opaque return type's captures.

```rust
trait Example {
    fn value<'a>(&'a self) -> impl Sized + use<Self>;
}
```

Source: <https://blog.rust-lang.org/2025/05/15/Rust-1.87.0/>

### Methods bounded by Self: Sized in unsized implementations
Version boundary: Changed in 1.87.0

An implementation for an unsized type such as `[u8]` may omit trait methods that require `Self: Sized`, even when the trait provides no default body for those methods.

Source: <https://releases.rs/docs/1.87.0/>

### Explicitly inferred const arguments
Version boundary: Added in 1.89.0

Use `_` to infer a const argument from context, including an array repeat count. Use an explicit const argument in place of `_` in signatures.

```rust
pub fn all_false<const N: usize>() -> [bool; N] {
    [false; _]
}
```

Source: <https://blog.rust-lang.org/2025/08/07/Rust-1.89.0/>

### Mismatched lifetime syntax lint
Version boundary: Added in 1.89.0

The warn-by-default `mismatched_lifetime_syntaxes` lint supersedes `elided_named_lifetimes` and flags a shared input and output lifetime written in different categories (hidden, visibly elided, or named). For an input of type `&[u8]`, write the output type as `std::slice::Iter<'_, u8>` to make its elided lifetime visible too.

Source: <https://blog.rust-lang.org/2025/08/07/Rust-1.89.0/>

### Multiple bounds on an associated item
Version boundary: Changed in 1.92.0

A generic bound can specify multiple bounds for the same associated item, as in `fn inspect<I: Iterator<Item: Copy, Item: std::fmt::Debug>>(_: I) {}`. Trait objects still disallow the repeated form.

Source: <https://releases.rs/docs/1.92.0/>

### Associated type bounds for auto traits and `Sized`
Version boundary: Changed in 1.92.0

When checking auto traits such as `Send` or checking `Sized` for an associated type, rustc now prefers bounds declared on the associated type over `where` bounds.

Source: <https://releases.rs/docs/1.92.0/>

### Code generation attributes on bodyless trait methods
Version boundary: Added in 1.94.0

Code generation attributes on trait methods without a body now trigger a future-compatibility warning. These attributes currently have no effect in that position.

Source: <https://releases.rs/docs/1.94.0/>

### Deprecation of `Eq::assert_receiver_is_total_eq`
Version boundary: Deprecated in 1.95.0

Providing a manual implementation of `Eq::assert_receiver_is_total_eq` now triggers a future-compatibility warning.

Source: <https://releases.rs/docs/1.95.0/>

### Floating-point inference through `From`
Version boundary: Changed in 1.97.0

Relying on `f32: From<{float}>` to determine the type of an otherwise unconstrained floating-point value now produces a future-compatibility warning.

Source: <https://releases.rs/docs/1.97.0/>

### Shortening mutable borrows during unsizing
Version boundary: Changed in 1.98.0

An unsizing coercion can now shorten the lifetime of an `&mut` even in an invariant position such as `Cell`.

```rust
use std::cell::Cell;

fn shorten<'long: 'short, 'short>(value: Cell<&'long mut i32>) -> Cell<&'short mut dyn Send> {
    value
}
```

Source: <https://releases.rs/docs/1.98.0/>

### Deriving `PartialOrd` and `Ord` together
Version boundary: Changed in 1.98.0

A `PartialOrd` derive can now use a fast path when `Ord` is also derived. This can break code that relies on inconsistent `PartialOrd` and `Ord` implementations.

Source: <https://releases.rs/docs/1.98.0/>

### Recognition of existing `Iterator` implementations
Version boundary: Changed in 1.100.1

Rust 1.100.1 fixes a Rust 1.100.0 type inference regression that could cause the compiler to overlook a valid `Iterator` implementation, including in stable code.

Source: <https://blog.rust-lang.org/2026/11/27/Rust-1.100.1/>

## Patterns, expressions, and temporary lifetimes

### Unary operators before ranges with no start
Version boundary: Changed in 1.87.0

Rust now parses `..EXPR` directly after unary `!`, `-`, or `*`. This can change which macro arm matches the input.

```rust
macro_rules! as_text {
    ($value:expr) => { stringify!($value) };
}

fn main() {
    let _ = as_text!(!..3);
}
```

Source: <https://releases.rs/docs/1.87.0/>

### Temporary lifetimes through tuple constructors
Version boundary: Changed in 1.89.0

Temporary lifetime extension in a `let` initializer now applies through tuple struct and tuple variant constructors.

```rust
fn main() {
    let label = Some(&String::from("ready"));
    assert_eq!(label.unwrap().as_str(), "ready");
}
```

Source: <https://releases.rs/docs/1.89.0/>

### Temporary lifetimes in `pin!` and formatting macros
Version boundary: Changed in 1.92.0

Rustc no longer applies temporary lifetime extension to the arguments of `pin!` and formatting macro invocations that are themselves outside a lifetime-extending position.

Source: <https://releases.rs/docs/1.92.0/>

### Pattern matching and closure captures
Version boundary: Changed in 1.94.0

Pattern matching can cause a non-`move` closure that previously moved an entire variable into its captures to move only part of it and borrow other parts. This can introduce borrow-check errors or change when `Drop` runs.

Source: <https://releases.rs/docs/1.94.0/>

### `if let` guards on match arms
Version boundary: Added in 1.95.0

A match arm can use an `if let` guard and use bindings from both patterns in its body. The compiler excludes guard patterns from the match’s exhaustiveness check.

```rust
fn parse_or_zero(value: Option<&str>) -> u32 {
    match value {
        Some(text) if let Ok(n) = text.parse::<u32>() => n,
        _ => 0,
    }
}
```

Source: <https://blog.rust-lang.org/2026/04/16/Rust-1.95.0/>

### Irrefutable patterns in let chains
Version boundary: Changed in 1.95.0

The `irrefutable_let_patterns` lint now skips let chains.

Source: <https://releases.rs/docs/1.95.0/>

### Pattern matching on single-variant non-exhaustive enums
Version boundary: Changed in 1.95.0

Matching a `#[non_exhaustive]` enum now reads its discriminant even if it has only one variant. This can cause a closure to capture a value it previously left uncaptured.

Source: <https://releases.rs/docs/1.95.0/>

### Feature gating for shorthand field patterns
Version boundary: Changed in 1.95.0

In struct pattern field shorthand, `mut ref` and `mut ref mut` are now feature-gated as unstable.

Source: <https://releases.rs/docs/1.95.0/>

### Temporary scope in equality assertions
Version boundary: Changed in 1.98.0

`assert_eq!` and `assert_ne!` now give operand temporaries a scope inside the assertion, which can change when those temporaries are dropped.

Source: <https://releases.rs/docs/1.98.0/>

### Structural equality in constant patterns
Version boundary: Changed in 1.98.0

Rust now rejects constant patterns that would match differently from a manual `PartialEq` implementation in the affected cases where a derived `PartialEq` implementation for the type also exists.

Source: <https://releases.rs/docs/1.98.0/>

## Macros and conditional compilation

### Forward slashes in Windows include paths
Version boundary: Changed in 1.84.0

On Windows, `include!()` now accepts `/` as a path separator in all cases.

Source: <https://releases.rs/docs/1.84.0/#language>

### Unexpected cfgs in external macros
Version boundary: Changed in 1.84.0

The `unexpected_cfgs` lint now also warns in external macros.

Source: <https://releases.rs/docs/1.84.0/#compiler>

### Parsing pinned-reference types in macros
Version boundary: Changed in 1.84.0

The parser now recognizes `&pin mut T` and `&pin const T` as type syntax. This could affect macro expansion in some edge cases.

Source: <https://releases.rs/docs/1.84.0/#compatibility-notes>

### Edition of nested external macros
Version boundary: Changed in 1.85.0

When compiling a nested `macro_rules!` macro from an external crate, rustc now compiles the inner macro's contents using that external crate's edition.

Source: <https://releases.rs/docs/1.85.0/#compatibility-notes>

### Macro invocations in crate_name
Version boundary: Changed in 1.87.0

Rustc now rejects a macro invocation inside `#![crate_name]`, such as `#![crate_name = stringify!(app)]`. Use a string literal such as `#![crate_name = "app"]`.

Source: <https://releases.rs/docs/1.87.0/>

### Expanded cfg(true) in procedural macros
Version boundary: Changed in 1.87.0

Procedural macros can no longer observe expanded `cfg(true)` attributes.

Source: <https://releases.rs/docs/1.87.0/>

### Declarative macros with pasted tokens
Version boundary: Changed in 1.88.0

Rustc now rejects some previously accepted invalid declarative macros involving pasted tokens. A `tt` fragment specifier can often fix affected macros.

Source: <https://releases.rs/docs/1.88.0/>

### Binding interpolated format arguments
Version boundary: Changed in 1.89.0

You can store the result of `format_args!()` with interpolated arguments in a local variable and use it in a later statement.

```rust
fn main() {
    let value = 42;
    let message = format_args!("value = {value}");
    println!("{message}");
}
```

Source: <https://releases.rs/docs/1.89.0/>

### Missing macro fragment specifiers
Version boundary: Changed in 1.89.0

A missing fragment specifier on a `macro_rules!` matcher metavariable is now an unconditional error. For example, use `$name:ident` to match an identifier.

Source: <https://releases.rs/docs/1.89.0/>

### Constructing a $crate identifier in a procedural macro
Version boundary: Changed in 1.90.0

`proc_macro::Ident::new` now accepts `$crate`, as in `proc_macro::Ident::new("$crate", proc_macro::Span::call_site())` inside a procedural macro.

Source: <https://releases.rs/docs/1.90.0/>

### Trailing semicolons in macro expressions
Version boundary: Changed in 1.91.0

`semicolon_in_expressions_from_macros` is now deny-by-default when a `macro_rules!` macro used as an expression expands to tokens ending in `;`. It still reports future incompatibility in dependencies and will become a hard error in a later release.

Source: <https://releases.rs/docs/1.91.0/>

### Invalid `macro_export` arguments
Version boundary: Changed in 1.92.0

The `invalid_macro_export_arguments` future-compatibility lint is now deny-by-default and is also reported for dependencies.

Source: <https://releases.rs/docs/1.92.0/>

### Standard macros in the prelude
Version boundary: Changed in 1.94.0

Standard library macros now come from the prelude, so a custom `matches!` brought in by a glob import can make the name ambiguous and require an explicit import. An ambiguity between `core::panic!` and `std::panic!` triggers the `ambiguous_panic_imports` warning, which can occur when `#![no_std]` code glob-imports `std`.

Source: <https://releases.rs/docs/1.94.0/>

### Shebangs in expression includes
Version boundary: Changed in 1.94.0

When `include!(...)` appears in expression position, the compiler now retains a leading shebang in the included file. Previously accepted includes can therefore fail to compile.

Source: <https://releases.rs/docs/1.94.0/>

### Compile-time selection with `cfg_select!`
Version boundary: Added in 1.95.0

`cfg_select!` expands to the right-hand side of the first matching configuration predicate. Use `_` for a fallback. The selected arm can supply an expression or items.

```rust
const PLATFORM: &str = cfg_select! {
    windows => "windows",
    _ => "other",
};
```

Source: <https://blog.rust-lang.org/2026/04/16/Rust-1.95.0/>

### Standard pattern assertions require an import
Version boundary: Added in 1.96.0

Import `assert_matches!` and `debug_assert_matches!` explicitly, for example with `use std::{assert_matches, debug_assert_matches};`. Both are also available from `core` and show the value's `Debug` representation when a check fails.

Source: <https://blog.rust-lang.org/2026/05/28/Rust-1.96.0/>

### Forwarding an `expr` macro fragment to `cfg`
Version boundary: Added in 1.96.0

A declarative macro can pass an `expr` metavariable to `cfg`.

```rust
macro_rules! declare_if {
    ($predicate:expr) => {
        #[cfg($predicate)]
        fn enabled() {}
    };
}

declare_if!(unix);
```

Source: <https://releases.rs/docs/1.96.0/>

### Namespaced `derive`
Version boundary: Added in 1.98.0

The `derive` macro is explicitly supported at `core::derive` and `std::derive`, as in `#[core::derive(Clone)]`. These paths first became available unintentionally in 1.96.0.

Source: <https://releases.rs/docs/1.98.0/>

## Imports and module paths

### Ambiguous glob reexports across crates
Version boundary: Changed in 1.94.0

Ambiguous glob reexports can now trigger ambiguity errors for downstream users, matching the behavior within the crate that reexports the names.

Source: <https://releases.rs/docs/1.94.0/>

### Renamed imports of path-segment keywords
Version boundary: Changed in 1.95.0

Imports can now rename path-segment keywords with `as`, as in `use $crate as defining_crate;` inside a macro expansion. The unrenamed form `use $crate::{self};` now produces an error.

Source: <https://releases.rs/docs/1.95.0/>

### Ambiguous glob imports of traits
Version boundary: Added in 1.95.0

Using a trait imported ambiguously by glob now triggers the `ambiguous_glob_imported_traits` future-incompatibility warning.

Source: <https://releases.rs/docs/1.95.0/>

### Module parents for braced `self` imports
Version boundary: Changed in 1.96.0

Braced `self` imports now require a module parent. For a struct `S`, both `use S::{self};` and `use S::{self as Other};` are rejected.

Source: <https://releases.rs/docs/1.96.0/>

### Generic arguments on module paths
Version boundary: Changed in 1.97.0

A module path segment cannot take generic arguments, even if the module reexports a generic enum variant.

Source: <https://releases.rs/docs/1.97.0/>

### Ambiguous glob imports
Version boundary: Changed in 1.98.0

Some cases previously reported by `ambiguous_glob_imports` now produce hard errors.

Source: <https://releases.rs/docs/1.98.0/>

## Const evaluation and promotion

### Constants referencing mutable or external memory
Version boundary: Changed in 1.90.0

A constant's final value can contain references to mutable or external memory. Rustc rejects such constants when used as patterns.

Source: <https://releases.rs/docs/1.90.0/>

### Static initializer writes
Version boundary: Changed in 1.90.0

Const evaluation now reports an error if a static's initializer writes to that same static.

Source: <https://releases.rs/docs/1.90.0/>

### Constants with mutable references to statics
Version boundary: Changed in 1.93.0

Rustc now accepts `const` items that contain mutable references to statics. Those references still have to satisfy the safety requirements of `&mut`.

Source: <https://releases.rs/docs/1.93.0/>

### Implicit promotion of expressions with const blocks
Version boundary: Changed in 1.95.0

Expressions involving fallible operations lose implicit constant promotion when eligibility depends on the result of a `const { ... }` block.

Source: <https://releases.rs/docs/1.95.0/>

## Diagnostics and lint levels

### Nested deny under forbid
Version boundary: Changed in 1.84.0

A nested `#[deny(unsafe_code)]` under `#![forbid(unsafe_code)]` is now accepted as a no-op. The outer `forbid` still applies to that lint.

Source: <https://releases.rs/docs/1.84.0/#language>

### Omit a trait impl from diagnostics
Version boundary: Added in 1.85.0

Annotating a trait impl with `#[diagnostic::do_not_recommend]` hints that rustc should omit that impl from diagnostics. With this blanket impl, a diagnostic can report the missing `Bar` implementation directly.

```rust
trait Foo {}
trait Bar {}

#[diagnostic::do_not_recommend]
impl<T: Foo> Bar for T {}
```

Source: <https://blog.rust-lang.org/2025/02/20/Rust-1.85.0/#hiding-trait-implementations-from-diagnostics>

### Diagnostic attribute lint group
Version boundary: Changed in 1.90.0

`unknown_or_malformed_diagnostic_attributes` is now a lint group. To set levels separately, use `unknown_diagnostic_attributes` for attributes unknown to the compiler, `misplaced_diagnostic_attributes` for attributes on the wrong item, `malformed_diagnostic_attributes` for malformed syntax or options, and `malformed_diagnostic_format_literals` for malformed format string literals.

Source: <https://releases.rs/docs/1.90.0/>

### `unused_must_use` and infallible unit results
Version boundary: Changed in 1.92.0

When `E` is uninhabited, such as `Infallible`, `unused_must_use` now exempts discarded `Result<(), E>` and `ControlFlow<E, ()>` values from the check on their return type.

Source: <https://blog.rust-lang.org/2025/12/11/Rust-1.92.0/>

### Dead-code lint inheritance for trait implementations
Version boundary: Changed in 1.94.0

Trait implementations and their items inherit the `dead_code` lint levels of their corresponding traits and trait items, respectively.

Source: <https://releases.rs/docs/1.94.0/>

### Visibility on unnamed constants
Version boundary: Changed in 1.94.0

A visibility modifier on an unnamed constant such as `pub const _: () = ();` now triggers the warn-by-default `unused_visibilities` lint.

Source: <https://releases.rs/docs/1.94.0/>

### `uninhabited_static` lint defaults
Version boundary: Changed in 1.96.0

`uninhabited_static` is now deny-by-default and is also reported in dependencies.

Source: <https://releases.rs/docs/1.96.0/>

### Infallible wrappers in `unused_must_use`
Version boundary: Changed in 1.97.0

The lint now treats `Result<T, E>` and `ControlFlow<E, T>` as their payload type `T` when `E` is uninhabited. A must-use payload still triggers the lint when discarded.

Source: <https://releases.rs/docs/1.97.0/>

### Unused public items in binaries
Version boundary: Added in 1.97.0

Enable `#![warn(dead_code_pub_in_binary)]` to flag unused public items in binary crates. The lint is allow-by-default.

Source: <https://releases.rs/docs/1.97.0/>
