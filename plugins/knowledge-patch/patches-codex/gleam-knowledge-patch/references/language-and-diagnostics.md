# Language and diagnostics

## Deprecated syntax

### Ambiguous pipeline calls are deprecated (1.18.0-update-2)

When `value |> add_by(2)` relies on the fallback meaning `add_by(2)(value)`, write the final call explicitly as `value |> add_by(2)()`. The language server offers a quick fix for the deprecated form.

```gleam
fn add_by(amount: Int) -> fn(Int) -> Int {
  fn(value) { value + amount }
}

pub fn add_two(value: Int) -> Int {
  value |> add_by(2)()
}
```

### Discard aliases are deprecated (1.13.0)

Bind the value directly. The formatter rewrites a pattern such as `let _ as value = read()` to `let value = read()`.

## Records and custom types

### Record updates can change generic type arguments (1.7.0)

A record update can return a different instantiation of a generic type when the updated and retained fields fit the result type.

```gleam
pub type Named(a) {
  Named(name: String, value: a)
}

pub fn replace_value(record: Named(a), value: b) -> Named(b) {
  Named(..record, value:)
}
```

### Record access after matching a variant

After a `case` establishes a value's variant, the branch can use dot access on fields specific to that variant. A known variant also permits destructuring with a plain `let` on a type with multiple variants.

```gleam
pub type Notice {
  Message(text: String)
  Empty
}

pub fn render(notice: Notice) -> String {
  case notice {
    Message(..) -> notice.text
    Empty -> ""
  }
}
```

### Deprecate individual custom type variants (1.7.0)

Put `@deprecated("…")` directly above a constructor to warn on uses of that constructor. Other variants of the type remain available without a warning.

```gleam
pub type Format {
  @deprecated("Use Current instead")
  Legacy
  Current
}
```

## Patterns, guards, and callback expressions

### Alternative patterns belong at the clause level

Use `|` between complete case patterns, repeating the surrounding pattern when the choice is inside a list or record. Each alternative must bind the same names with the same types.

```gleam
pub fn drop_marker(values: List(Int)) -> List(Int) {
  case values {
    [1, ..rest] | [2, ..rest] -> rest
    _ -> values
  }
}
```

### String concatenation in case guards (1.15.0)

Use `<>` to concatenate strings inside a `case` guard.

```gleam
pub fn is_ping(version: String, message: String) -> Bool {
  case message {
    action if version <> ":" <> action == "v1:ping" -> True
    _ -> False
  }
}
```

### Function-valued expressions in `use`

The right side of `<-` can be an expression that yields a callback-taking function. A `case` there can select the function that receives the `use` callback.

```gleam
pub fn select(first: Bool) -> Int {
  use number <- case first {
    True -> fn(next) { next(1) }
    False -> fn(next) { next(2) }
  }
  number + 10
}
```

## Constant expressions

### Constant record updates (1.14.0)

Use `Constructor(..base, field: value)` in a constant definition to derive a record from another constant and override selected fields.

```gleam
pub type HttpConfig {
  HttpConfig(port: Int, use_tls: Bool)
}

pub const base_config = HttpConfig(port: 8080, use_tls: False)
pub const dev_config = HttpConfig(..base_config, port: 4000)
```

### Prepend to a list in a constant (1.16.0)

Use `..` in a constant list to prepend elements to another constant list.

```gleam
pub const default_ports = [80, 443]
pub const local_ports = [8080, ..default_ports]
```

### Use todo in constants (1.17.0)

Use `todo` as a placeholder in a constant initializer to keep the unfinished code available for type checking. Replace it before running the program, since constants are evaluated at compile time.

```gleam
pub const default_port: Int = todo
```

### String constants in bit arrays (1.18.0)

The compiler now generates valid code when a bit-array segment uses a named string constant. For example, with `const prefix = "G"`, `<<prefix:utf8, 1>>` encodes the prefix followed by the byte `1`.

## Assertions, debugging, and placeholders

### Built-in Boolean assertions (1.11.0)

`assert` panics when its expression evaluates to `False`. The panic carries the source expression and values such as operator operands or function arguments, which test frameworks can display alongside an optional `as` message.

```gleam
pub fn total_test() {
  let total = 2 + 2
  assert total == 4 as "Expected a total of four"
}
```

### Custom messages on `echo` (1.12.0)

Add `as "message"` to an `echo` expression to print a label beside its source location, above the value.

```gleam
pub fn main() {
  echo 11 as "lucky number"
}
```

### Empty blocks compile with a warning (1.7.0)

Use `{}` as a placeholder expression while writing code. The compiler reports an incomplete-block warning and continues checking the surrounding code.

```gleam
pub fn label() -> String {
  let text: String = {}
  text
}
```

## Bit-array syntax

### Bit-array segment widths

Use `:bits` to embed a bit array of any length and `:bytes` for a byte-aligned bit array. A `:float` segment defaults to 64 bits.

```gleam
pub fn encode() -> BitArray {
  let tag = <<42>>
  let flags = <<5:size(3)>>
  <<tag:bytes, 1.5:float, flags:bits>>
}
```

### Float literals infer their bit-array segment type (1.10.0)

A float literal in a bit array can omit the `:float` annotation. For example, `<<1.11>>` is equivalent to `<<1.11:float>>`.

### Endianness for UTF codepoint segments (1.12.0)

Specify byte order with `little` or `big` on UTF-16 and UTF-32 codepoint segments when constructing or matching a bit array.

```gleam
pub fn encode(codepoint: UtfCodepoint) -> BitArray {
  <<codepoint:utf16_codepoint-little>>
}
```

### Arithmetic in bit-array pattern sizes (1.12.0)

A bit-array pattern can use arithmetic inside `size(...)`, including values bound by earlier segments. Here the first byte gives the packet length in bits, including the header itself.

```gleam
pub fn payload(packet: BitArray) -> BitArray {
  let assert <<size, data:bytes-size(size / 8 - 1)>> = packet
  data
}
```

## Unreachable patterns and truncated literals

### Unreachable string patterns (1.10.0)

The compiler warns when an earlier string pattern covers a later clause. Here the prefix pattern already matches `"Hi, Sam"`.

```gleam
pub fn greeting_name(greeting: String) -> String {
  case greeting {
    "Hi, " <> name -> name
    "Hi, Sam" -> "Sam"
    _ -> "Stranger"
  }
}
```

### Impossible `let assert` patterns (1.10.0)

The compiler warns when the inferred variant makes a `let assert` pattern impossible to match. For example, `let assert Ok(_) = value` warns if `value` was bound to `Error("failed")`.

### Unreachable bit-array segments (1.13.0)

The compiler warns when a bit-array pattern contains a segment that can never match. For example, `<<404, _:bits>>` is unreachable because the first segment defaults to an unsigned eight-bit integer.

### Unreachable integer bit-array patterns (1.14.0)

The compiler can warn when an earlier bit-array pattern covers a later pattern containing integer segments. For example, `<<"a">>` covers a later `<<97>>` clause, and `<<0b1:1, _:1>>` covers a later `<<0b11:2>>` clause.

### Literal bit-array truncation warnings (1.11.0)

The compiler warns when an integer literal will be truncated to fit its segment and reports the resulting value. For example, `<<258>>` stores `2` in its one-byte segment.

## Unused results, recursion, and comparisons

### Warnings for discarded pure results (1.11.0)

The compiler warns when a standalone call it recognizes as side-effect-free discards its result. For example, pass the request returned by `request.set_header` to the HTTP client to use the updated headers.

### Arguments used only in recursive calls (1.13.0)

The compiler warns when a function only forwards an argument to itself and never otherwise uses its value.

### List-length warnings cover ordering comparisons (1.13.0)

The compiler also warns about non-emptiness tests such as `0 < list.length(items)`. Use `items != []` to check without traversing the list.

### Warnings for redundant comparisons (1.12.0)

The compiler warns when it can determine a comparison always succeeds or fails, such as `x == x`.

## Imports, names, labels, and diagnostic types

### Warnings for shadowed unqualified imports (1.12.0)

The compiler warns when a local function or constant makes an unqualified import of the same name inaccessible. Qualify or alias the import to refer to the imported value.

### Hints for discarded bindings (1.12.0)

When an unknown variable such as `x` corresponds to a discarded binding such as `_x`, the diagnostic can point to the binding and suggest removing the underscore.

### Get qualifier suggestions for unknown values (1.17.0)

When an unqualified name is out of scope, the compiler looks for it in modules already imported by the file. With `import gleam/io` in scope, an unknown-variable error for `println` can suggest `io.println`.

### Missing labels in arity errors (1.12.0)

When a call supplies too few arguments, the arity diagnostic lists the labels of omitted arguments that the call accepts.

### Field labels in missing patterns (1.11.0)

Nonexhaustive `case` diagnostics and the code action that adds missing clauses include record field labels in their patterns, such as `Student(name:, age:)`.

### Missing patterns follow definition order (1.14.0)

Exhaustiveness errors and Add Missing Patterns list missing variants in the order they were declared in the custom type.

### Type names in warnings follow imports (1.17.0)

Warnings display type names using the current module's qualifications and aliases. For example, with `import user as visitor`, a `todo` type hint can display `visitor.User`.

### Result wrapping hints (1.8.0)

When an expression produces a plain value where a `Result` is expected, the compiler can point to the expression and suggest wrapping it in `Ok(...)` or `Error(...)`.

### Detached documentation warnings (1.14.0)

A regular `//` comment can interrupt a `///` documentation block, keeping the preceding documentation out of the generated docs. The compiler now warns when this happens.

## Continue analysis after errors

### Package-level fault tolerance (1.16.0)

When a module fails to compile, Gleam skips the modules that depend on it and continues compiling modules that can still build. In a skipped module, the language server marks the import that leads to the failure.

### Record update fault tolerance (1.16.0)

The compiler continues analysing surrounding code after an invalid record update and gives a more specific diagnostic when the variant has no labelled fields.

### Continue analysis after a list-prepend error (1.17.0)

The compiler can recover from errors in list-prepend expressions so the language server can keep analysing surrounding code while you fix the expression.
