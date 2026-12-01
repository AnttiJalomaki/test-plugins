# Language, Traits, Macros, and Diagnostics

## Macro matchers, expansion, and syntax compatibility

### Crate names require a literal attribute value (1.87.0)

Use a string literal in `#![crate_name = "my_crate"]`. A macro invocation in the attribute now causes a compiler error.

### Declarative macro fragment substitution is stricter (1.87.0)

Some previously accepted declarative macros now fail when substituting a fragment where the expansion expects a token. Capturing the input as `tt` can fix those macros.

### Derive helper attribute name collisions (1.95.0)

A derive helper attribute that conflicts with a built-in attribute now triggers a future-incompatibility warning.

### Expression fragments in configuration predicates (1.96.0)

A declarative macro can forward an `expr` metavariable as a `cfg` predicate.

```rust
macro_rules! configured {
    ($predicate:expr) => { cfg!($predicate) };
}

const IS_LINUX: bool = configured!(target_os = "linux");
```

### Inline const expressions in standard macros (1.87.0)

Macros such as `assert_eq!` and `vec!` now accept `const { ... }` as an expression, as in `assert_eq!(const { 2 + 2 }, 4);`.

### Macro fragment specifiers, including unused macros (1.85.0, 1.89.0)

In 1.85.0, a `macro_rules!` matcher metavariable without a fragment specifier causes a hard error. Give it a specifier such as `$value:expr` or `$name:ident`. In 1.89.0, the check also rejects invalid matcher bindings when the macro is never invoked.

### Macro semicolons in expression position (1.91.0)

`semicolon_in_expressions_from_macros` is now deny-by-default. End a value-producing expansion with its value expression, as in `macro_rules! value { () => { 42 }; }`.

### Nested macros use the external crate's edition (1.85.0)

A nested `macro_rules!` macro from another crate now uses that crate's edition. An inner `expr` matcher from a 2021 crate keeps its 2021 matching rules when used in a 2024 crate.

### Open-start ranges after unary operators (1.87.0)

The parser accepts open-start ranges after `!`, `-`, and `*`, so a macro can now match tokens such as `! ..end` as a single `expr` fragment.

### Pinned-reference parsing affects macros (1.84.0)

The parser now recognizes `&pin mut T` and `&pin const T` as type syntax, which can change how a macro matches its input.

### Qualified `derive` attribute (1.98.0)

Use `#[core::derive(Clone)]` or `#[std::derive(Clone)]` when the derive attribute needs a qualified path. The paths first shipped in Rust 1.96 and are now officially stable with an MSRV of 1.96.

### Shebangs in expression includes (1.94.0)

Expression-position `include!` now preserves a leading shebang. Remove the shebang from a file included as an expression if parsing fails.

### Standard macros in the prelude (1.94.0)

A glob-imported macro can now conflict with a standard macro such as `matches!`. Explicitly import the macro you intend to use. Ambiguity between `core::panic!` and `std::panic!` triggers the `ambiguous_panic_imports` warning.

### Stricter macro export arguments (1.92.0)

`invalid_macro_export_arguments` is now deny-by-default, and Cargo reports it in dependencies too. Use bare `#[macro_export]` for exports that need no options.

## Imports, visibility, and name resolution

### Ambiguous glob imports can be hard errors (1.98.0)

Rustc now rejects some imports that previously triggered the `ambiguous_glob_imports` lint.

### Ambiguous glob reexports across crates (1.94.0)

Downstream crates now see ambiguities from overlapping glob reexports. Explicitly reexport the intended item to resolve the conflict at its source.

### Ambiguous trait imports (1.95.0)

Using a trait brought into scope by ambiguous glob imports triggers the `ambiguous_glob_imported_traits` future-incompatibility warning. Explicitly import the intended trait. Rustc also reports more ambiguous import errors involving visibility.

### Braced `self` imports require a module (1.96.0)

A braced `self` import requires a module parent. To alias a struct, replace `use S::{self as Other};` with `use S as Other;`.

### Generic arguments on module segments (1.97.0)

A module segment now rejects generic arguments even when the module reexports a generic enum variant. Put the arguments on the variant, as in `module::Variant::<T>`.

### Imports of path-segment keywords (1.95.0)

Path-segment keywords can be imported under an alias. In a macro, give a `$crate` import an explicit alias, as in `use $crate::{self as defining_crate};`. The unrenamed form `use $crate::{self};` is rejected.

### Trailing `self` in imports (1.97.0)

An import can now end in an unbraced `self` to select the preceding module, as in `use std::io::self as io;`.

## Procedural macro APIs

### Constructing a `$crate` identifier in a procedural macro (1.90.0)

Use `proc_macro::Ident::new("$crate", span)` to construct a `$crate` identifier.

### Extending procedural macro token streams (1.92.0)

`proc_macro::TokenStream::extend` now accepts iterators of `Group`, `Literal`, `Punct`, or `Ident` directly.

### Source locations in procedural macros (1.88.0)

Stable `proc_macro::Span` now exposes `start()` and `end()` spans whose coordinates are available through `line()` and `column()`. Use `file()` for the display path or `local_file()` for the optional on-disk path.

## Traits, associated types, inference, and coercions

### Array coercion inference (1.95.0)

Array coercions can contribute fewer type inference constraints. Add an explicit element type when surrounding code no longer determines it.

### Associated type bounds in trait checking (1.92.0)

When checking an associated type for `Sized` or an auto trait such as `Send`, rustc now prefers bounds from the associated type declaration over bounds in a use-site `where` clause.

### Common function pointer types (1.93.0)

Coercion sites such as `if` branches now handle distinct function items and mixed safe and unsafe functions when choosing a common type. A safe function can coerce to the common `unsafe fn` pointer when the signatures otherwise match.

### Dropping a trait object's principal trait (1.84.0)

A trait object can coerce to an object containing only its auto traits.

```rust
fn erase(value: &(dyn std::fmt::Debug + Send)) -> &dyn Send {
    value
}
```

### Equality syntax in `where` clauses (1.98.0)

`where` clauses reject `Type = Type` and `Type == Type` during parsing. Express associated type equality in the trait bound, as in `where T: Iterator<Item = U>`.

### Float inference through `From` (1.97.0)

Inferring a float type from a bound such as `f32: From<_>` now triggers a future-compatibility warning. Give the input an explicit type, such as `1.0_f32`.

### Fully elided trait-object lifetime bounds (1.98.0)

Some fully elided trait-object bounds now infer a different lifetime or are rejected. Give the object an explicit bound such as `dyn Trait + 'a` when its lifetime matters to the interface.

### Inferred const arguments (1.89.0)

Use `_` to infer a const generic argument from context in an expression. Function signatures and item types still require an explicit const argument.

```rust
fn all_false<const N: usize>() -> [bool; N] {
    [false; _]
}

let flags: [bool; 4] = all_false::<_>();
```

### Iterator inference regression in Rust 1.100.0 (2026-11-rust-release-notes)

Rust 1.100.1 restores recognition of valid `Iterator` implementations that Rust 1.100.0 could fail to infer.

### Lifetime checks on generic types (1.95.0)

Rustc now checks lifetime bounds on types that mention only type parameters. Supply the required outlives bounds on the affected parameters.

### Mismatched lifetime syntax (1.89.0)

The warn-by-default `mismatched_lifetime_syntaxes` lint supersedes `elided_named_lifetimes`. For a signature that connects a `&[u8]` input to a return type of `Iter<u8>`, write `Iter<'_, u8>` to make the same inferred lifetime visible on both sides.

```rust
fn items(values: &[u8]) -> std::slice::Iter<'_, u8> {
    values.iter()
}
```

### Precise captures in trait return types (1.87.0)

A trait method returning `impl Trait` can use `use<...>` to control which generics the result captures. Here `use<Self>` leaves out the receiver borrow's lifetime.

```rust
trait Snapshot {
    fn snapshot(&self) -> impl Sized + use<Self> {
        0_u8
    }
}
```

### Recursive types with `?Sized` bounds (1.89.0)

Some impls for recursive types with associated type projections no longer accept their existing `?Sized` bounds. Refactor the involved types if an impl stops compiling.

### Relaxed bounds on associated types (1.91.0)

Rust now rejects bounds such as `Trait<Assoc: ?Sized>`. Put `?Sized` on the associated type declaration when defining the trait, as in `type Assoc: ?Sized;`.

### Repeat expression type inference (1.89.0)

An array repeat expression's `Copy` obligation now affects inference only at the end of type checking. Add an explicit type if surrounding code relied on that obligation to infer the element type earlier.

### Repeated associated type bounds (1.92.0)

A generic trait bound can list separate constraints for the same associated type. For a trait object such as `dyn Iterator`, specify its item type once with `Item = u8` or another concrete type.

```rust
fn first<I: Iterator<Item: Copy, Item: Send>>(mut items: I) -> Option<I::Item> {
    items.next()
}
```

### Shortening mutable borrows during unsizing (1.98.0)

An unsizing coercion can now shorten an `&mut` borrow even when it appears in an invariant position such as inside `Cell`.

```rust
use core::cell::Cell;

fn shorten<'short, 'long: 'short>(value: Cell<&'long mut i32>) -> Cell<&'short mut dyn Send> {
    value
}
```

### Trait objects require bindings for each supertrait instantiation (1.85.0)

When a trait object inherits multiple instantiations of a supertrait with an associated type, supplying a binding for only one instantiation now produces an error. Specify each required binding on its corresponding supertrait bound.

### Trait-object lifetime casts (1.94.0)

Rustc rejects casts that arbitrarily change a `dyn Trait` object's lifetime bound. Use an ordinary lifetime-shortening coercion when the source bound outlives the destination bound.

### Unsized implementations can omit `Self: Sized` methods (1.87.0)

An `impl` for an unsized type such as `[u8]` may omit required trait methods that have a `where Self: Sized` bound.

### Unsizing through `Pin` (1.96.0)

Unsizing to `Pin<P>` now requires the destination pointer type `P` to implement `Deref`.

### Visibility of trait method return types (1.96.0)

Rustc rejects a trait method's return-position `impl Trait` when it exposes types that are too private for the trait interface.

### Well-formedness of where clauses (1.94.0)

Rustc checks where clauses for well-formedness before normalizing them. Supply the bounds needed to make any associated type projections in the clause well-formed.

## Patterns, control flow, and destructor timing

### Casts of fieldless enums with destructors are rejected (1.86.0)

Casting a fieldless enum that implements `Drop` to an integer is now a hard error. Use an explicit match if the enum needs to retain its destructor.

### Compile-time selection with `cfg_select!` (1.95.0)

`cfg_select!` expands to the right-hand side of the first matching configuration predicate. Use `_` as a fallback. The selected arm can supply an expression or items.

```rust
const BACKEND: &str = cfg_select! {
    unix => "unix",
    target_pointer_width = "32" => "32-bit",
    _ => "portable",
};
```

### Derived partial and total ordering (1.98.0)

When `PartialOrd` and `Ord` are both derived, the generated partial comparison can take the total-order path. Code that relies on a field type's inconsistent `partial_cmp` and `cmp` results can change behavior.

### Discriminant reads in non-exhaustive matches (1.95.0)

Matching a `#[non_exhaustive]` enum now reads its discriminant even if it has only one variant. This can make a closure capture a value it previously left uncaptured.

### Drop checking for `let ... else` bindings (1.91.0)

Drop checking now rejects `let ... else` bindings whose borrowed data can expire before their destructor runs. Arrange for the borrowed values to outlive the binding.

### Drop order for pattern bindings (1.91.0)

The written order of a pattern’s primary bindings determines their reverse drop order. In `let Pair { right, left } = pair;`, Rust drops `left` before `right` when the scope ends.

### `if let` guards on match arms (1.95.0)

An `if let` guard can bind values for the arm body and can refer to bindings from the arm pattern. Guarded arms do not count toward match exhaustiveness.

```rust
fn parse_number(value: Option<&str>) -> u32 {
    match value {
        Some(text) if let Ok(number) = text.parse::<u32>() => number,
        _ => 0,
    }
}
```

### Irrefutable bindings in let chains (1.95.0)

`irrefutable_let_patterns` no longer warns on let chains, so a chain can include an unconditional binding without triggering this lint.

### Lifetime identifier normalization (1.94.0)

Lifetime identifiers now undergo NFC normalization, so canonically equivalent spellings refer to the same lifetime name.

### `ManuallyDrop` constants in patterns (1.96.0)

Constants of type `ManuallyDrop<T>` can be used as patterns again after the 1.94.0 regression.

### Pattern assertions (1.96.0)

Import `assert_matches!` and `debug_assert_matches!` from `core` or `std`, or call them by qualified name. A failed assertion prints the value's `Debug` representation.

```rust
std::assert_matches!(Some(4), Some(1..=6));
```

### Pattern matching and closure captures (1.94.0)

Pattern matching in a non-`move` closure can now move one part of a variable and borrow other parts where it previously moved the entire variable. This can change borrow-checking results and when fields are dropped.

### Struct shorthand pattern gating (1.95.0)

Struct field shorthand containing `mut ref` or `mut ref mut` now requires the unstable match ergonomics feature, closing a hole in the stable syntax checks.

### Structural equality for constant patterns (1.98.0)

Rustc now rejects constant patterns where matching could disagree with a manual `PartialEq` implementation despite the presence of a derived implementation for the type.

### Temporary borrows in tuple constructors (1.89.0)

Temporary lifetime extension now goes through tuple struct and tuple variant constructors in a `let` initializer.

```rust
let value = Some(&String::from("hello"));
assert_eq!(value.unwrap().as_str(), "hello");
```

## Formatting and pinning macro lifetimes

### Deref coercions in `pin!` (1.97.0)

`pin!` no longer applies deref coercions to its argument. If `x` has type `&mut T`, `pin!(x)` now consistently produces `Pin<&mut &mut T>`.

### Downstream mutable dereference impls for Pin (1.92.0)

Rust now rejects a downstream `impl DerefMut for Pin<LocalType>`.

### Storing formatting arguments (1.89.0)

Bind the result of `format_args!` with placeholders directly in a `let` initializer to retain the borrowed formatting arguments for later use.

```rust
let count = 3;
let args = format_args!("count = {}", count);
assert_eq!(args.to_string(), "count = 3");
```

### Temporary lifetime extension in pinning and formatting macros (1.92.0)

Lifetime extension through `pin!` and formatting macro calls now reaches their arguments only when the invocation itself is in a lifetime-extending position.

### Temporary scope in equality assertions (1.98.0)

`assert_eq!` and `assert_ne!` now give operand temporaries a scope local to the assertion. This can change when a value produced by an operand, such as a lock guard, is dropped.

## Constants, statics, and promotion rules

### Bytewise pointer copies in constants (1.93.0)

Const evaluation now supports copying a pointer's representation byte by byte, preserving the pointer through the copy.

### Const blocks and implicit promotion (1.95.0)

A fallible expression can no longer be implicitly promoted if the compiler would need to evaluate a const block to prove promotion safe. Put the calculation in an explicit constant if the code needs a reference with a static lifetime.

### Constants can reference mutable or external memory (1.90.0)

A constant's final value may now contain references to mutable or external memory. Constants with such references are rejected in patterns.

### Generic const parameter defaults are type-checked (1.88.0)

Rust now checks const generic defaults against their declared type. For `const N: usize`, use a default such as `4` or `4usize`.

### Mutable references to statics in constants (1.93.0)

A `const` item can now contain a mutable reference to static storage. Each use can reproduce a reference to the same storage, so keep those mutable references exclusive.

### Mutating an interior-mutable constant (1.93.0)

The warn-by-default `const_item_interior_mutations` lint catches calls that mutate an interior-mutable `const` value. Use a `static` with a suitable synchronized type when the state must persist across uses.

### Pointer bytes in const padding (1.95.0)

Typed copies in const evaluation handle padding more consistently. A `const` or `static` can now fail to compile if the copy leaves part of a pointer in padding bytes.

### Static initializers cannot write to their own static (1.90.0)

Const evaluation now rejects a write to a static from within its own initializer. Compute the value in local variables and return it from the initializer.

### Uninhabited statics (1.96.0)

The `uninhabited_static` lint is now deny-by-default and is reported in dependencies.

## Never type and fallback behavior

### Naming the never type (2026-11-rust-release-notes)

Rust 1.100.0 allows `!` wherever a type can be named, including as a generic argument. `std::convert::Infallible` is now an alias for `!`, so either spelling works with existing infallible APIs.

```rust
fn infallible_unwrap<T>(result: Result<T, !>) -> T {
    let Ok(value) = result;
    value
}
```

### Never-type coercions in tuples (1.96.0)

A diverging expression in a tuple can now coerce to the tuple element's expected type.

### Never-type fallback in older editions (2026-11-rust-release-notes)

In editions 2015, 2018, and 2021, an otherwise unconstrained never-to-any coercion now falls back to `!`. Specify `()` explicitly where code relied on unit fallback.

### Never-type warnings in dependencies (1.89.0)

Future-incompatibility warnings related to the never type `!` now also surface from dependencies.

## Diagnostics, attributes, and removed compiler features

### Caller tracking on unmangled functions (1.92.0)

A Rust-ABI function can combine `#[track_caller]` with `#[unsafe(no_mangle)]`. Put `#[track_caller]` on every declaration of the function.

```rust
#[track_caller]
#[unsafe(no_mangle)]
pub fn caller_line() -> u32 {
    std::panic::Location::caller().line()
}
```

### Codegen attributes on trait declarations (1.94.0)

Ineffective codegen attributes on trait methods declared without a body now trigger a future-incompatibility warning. Apply the attribute to the method definition that should receive it.

### Configuration checks in external macros (1.84.0)

`unexpected_cfgs` now also reports unexpected configuration conditions introduced by macros from other crates.

### Dead-code lint levels on trait implementations (1.94.0)

An impl or impl item now inherits the `dead_code` lint level of the corresponding trait or trait item.

### Diagnostic attribute lint levels (1.90.0)

`unknown_or_malformed_diagnostic_attributes` is now a group. Set levels independently with `unknown_diagnostic_attributes` for unrecognized attributes, `misplaced_diagnostic_attributes` for placement, `malformed_diagnostic_attributes` for syntax or options, and `malformed_diagnostic_format_literals` for format strings.

### Direct function-to-integer casts (1.93.0)

The warn-by-default `function_casts_as_integer` lint catches casts from a function item directly to an integer. To use the function address as an integer, write `handler as *const () as usize`.

### Direct rustc invocations must register the `test` cfg (1.85.0)

When using check-cfg with `rustc` directly, pass `--check-cfg='cfg(test)'` if `cfg(test)` should be accepted. Cargo still registers it automatically.

### Double negation is linted by rustc (1.86.0)

The compiler's `double_negations` lint catches expressions such as `--x`. Use `x -= 1` for decrement.

### Empty representation attributes are validated (1.86.0)

Remove empty `#[repr()]` attributes from items that cannot take a representation attribute.

### Function pointer comparison warnings in external macros (1.89.0)

`unpredictable_function_pointer_comparisons` now also checks function pointer comparisons expanded from macros defined in other crates.

### Hiding blanket implementations from diagnostics (1.85.0-guide)

Add `#[diagnostic::do_not_recommend]` to a trait impl to ask the compiler to omit it from diagnostics. When callers should implement `Bar` directly, this can keep a missing `Bar` bound from being reported through the blanket impl's `Foo` bound.

```rust
pub trait Foo {}
pub trait Bar {}

#[diagnostic::do_not_recommend]
impl<T: Foo> Bar for T {}
```

### Keywords in configuration predicates (1.93.0)

Rustc now rejects some bare keywords in `cfg` predicates. Use a raw identifier for a custom flag named after a keyword, as in `#[cfg(r#type)]`.

### Manual implementations of the `Eq` helper (1.95.0)

`Eq::assert_receiver_is_total_eq` is deprecated and overriding it triggers a future-compatibility warning. Omit the helper method from manual `Eq` implementations.

### Must-use checking for control flow and infallible wrappers (1.87.0, 1.92.0, 1.97.0)

`ControlFlow` is `#[must_use]` in 1.87.0. Handle the result or discard it explicitly with `let _ = …` to avoid an `unused_must_use` warning.

In 1.92.0, the type-based `unused_must_use` check permits discarding `Result<(), E>` and `ControlFlow<E, ()>` when `E` is uninhabited, such as `std::convert::Infallible`. In 1.97.0, that check treats `Result<T, E>` and `ControlFlow<E, T>` like their success or continuation type `T` when `E` is uninhabited. A `#[must_use]` payload still triggers the check.

### Nested `deny` under `forbid` (1.84.0)

An inner `#[deny(...)]` is now permitted for a lint that an enclosing `#[forbid(...)]` already covers. The lint stays forbidden.

### Obsolete crate attributes are removed (1.86.0)

Delete `#![no_start]` and `#![crate_id]` from crate roots.

### Removed legacy derives (1.86.0)

The compiler-provided `RustcDecodable` and `RustcEncodable` derives have been removed.

### Unused public items in binaries (1.97.0)

Enable `#![warn(dead_code_pub_in_binary)]` to diagnose unused `pub` items in binary crates. The lint is allowed by default.

### Visibility on unnamed constants (1.94.0)

The warn-by-default `unused_visibilities` lint flags visibility qualifiers on unnamed constants. Write `const _: () = ();` in place of `pub const _: () = ();`.

### Well-formed types in field offsets (1.93.0)

Rust now checks the type supplied to `offset_of!(Type, field)` for well-formedness. Supply any generic bounds the type requires.
