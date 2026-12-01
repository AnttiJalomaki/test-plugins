# Targets and FFI

## External declarations and source files

### Gleam fallbacks for externals

A function can have both an `@external` attribute and a Gleam body. The compiler calls the external implementation on its declared target and uses the Gleam body on the other target.

```gleam
@external(erlang, "lists", "reverse")
pub fn reverse_list(items: List(a)) -> List(a) {
  reverse_and_prepend(items, [])
}

fn reverse_and_prepend(items: List(a), reversed: List(a)) -> List(a) {
  case items {
    [] -> reversed
    [first, ..rest] -> reverse_and_prepend(rest, [first, ..reversed])
  }
}
```

### External type annotations

(1.14.0) Put `@external` on an external type declaration to name the type used in generated Erlang type specs or TypeScript declarations. The annotation names an Erlang module or a TypeScript declaration file, followed by the type name. Type parameters are carried through to the referenced type.

```gleam
@external(erlang, "erlang", "map")
@external(javascript, "../dict.d.mts", "Dict")
pub type Dict(key, value)
```

### External modules in subdirectories

(1.7.0) Place foreign source files referenced by `@external` in subdirectories of `src/` or `test/`. The build tool discovers them there as well as at the roots of those directories.

### CommonJS external modules

(1.12.0) The JavaScript target accepts `.cjs` files for foreign functions. For example, put this code in `src/counter.cjs` and reference it from a Gleam module in `src/`.

```javascript
exports.increment = (value) => value + 1;
```

```gleam
@external(javascript, "./counter.cjs", "increment")
pub fn increment(value: Int) -> Int
```

### TypeScript and JSX external files

(1.16.0) Gleam includes `.mts`, `.cts`, `.jsx`, and `.tsx` external files from project source directories in the JavaScript build. To run these files directly, use a runtime that supports their syntax.

## JavaScript module imports and values

### Importing Gleam modules from JavaScript

A JavaScript external can import a built Gleam module by its relative `.mjs` path. Compiled packages occupy sibling directories, so a file at `src/app/web.mjs` can reach `gleam/option` in the `gleam_stdlib` dependency as follows.

```javascript
import * as option from "../../gleam_stdlib/gleam/option.mjs";
```

### JavaScript representation of Nil

Return `undefined` from a JavaScript external declared to return Gleam's `Nil`.

### JSDoc in generated JavaScript

(1.12.0) When compiling to JavaScript, Gleam emits documentation comments as JSDoc so JavaScript editors and tools can read them.

### Custom type constructors, tests, and field accessors

(1.13.0) JavaScript externals can import supported constructors, variant tests, and field accessors from the compiled `.mjs` module. A field shared by every variant has a type-level accessor.

```gleam
// src/person.gleam
pub type Person {
  Teacher(name: String, subject: String)
  Student(name: String)
}
```

```javascript
// A JavaScript external in src/
import { Person$Teacher, Person$Student, Person$isTeacher,
  Person$Teacher$subject, Person$name } from "./person.mjs";

const teacher = Person$Teacher("Ada", "Math");
const student = Person$Student("Grace");
Person$isTeacher(teacher); // true
Person$Teacher$subject(teacher); // "Math"
Person$name(student); // "Grace"
```

JavaScript variant accessors also accept zero-based field indexes in their generated names. For a variant `Student(name: String, year: Int)` of `SchoolPerson`, `SchoolPerson$Student$1(student)` reads `year`. A type-level accessor requires the shared label to appear at the same position in every variant.

### Bit-array FFI construction, checks, and data access

(1.15.0) Import `BitArray$isBitArray` and `BitArray$BitArray$data` from the generated `gleam.mjs` prelude to check values and read their bit-array data. For example, a JavaScript external one directory below the prelude can use these functions as follows.

```javascript
import { BitArray$isBitArray, BitArray$BitArray$data } from "../gleam.mjs";

export function bitArrayData(value) {
  if (BitArray$isBitArray(value)) return BitArray$BitArray$data(value);
  return null;
}
```

Pass a `Uint8Array` to `BitArray$BitArray` from the generated prelude. The prelude's `BitArray$data` returns a `DataView` and throws if the bit length is indivisible by eight.

```javascript
// src/app/bytes.mjs
import { BitArray$BitArray } from "../gleam.mjs";

export const sample = () => BitArray$BitArray(new Uint8Array([30, 56, 10]));
```

(1.15.0) Generated FFI type checks such as `BitArray$isBitArray` have a TypeScript return type of the form `value is TypeName`. A successful check narrows the value to the corresponding Gleam type.

### Gleam lists in JavaScript

Build lists with `List$Empty()` and `List$NonEmpty(first, rest)` from the generated prelude. Use `List$isEmpty` and `List$isNonEmpty` to check the shape, then use `List$NonEmpty$first` and `List$NonEmpty$rest` only on a nonempty list.

```javascript
// src/items.mjs
import { List$Empty, List$NonEmpty, List$isNonEmpty, List$NonEmpty$first }
  from "./gleam.mjs";

const items = List$NonEmpty(42, List$Empty());
if (List$isNonEmpty(items)) List$NonEmpty$first(items); // 42
```

### Gleam results in JavaScript

The prelude exports `Result$Ok(value)` and `Result$Error(value)`. Use `Result$isOk` or `Result$isError` on a Gleam result before reading its payload with the matching `Result$Ok$0` or `Result$Error$0` accessor.

```javascript
// src/lookup.mjs
import { Result$Ok, Result$isOk, Result$Ok$0 } from "./gleam.mjs";

const result = Result$Ok(42);
if (Result$isOk(result)) Result$Ok$0(result); // 42
```

### Creating Gleam dictionaries in JavaScript

Import the regular Gleam dictionary functions from the compiled standard library. Pass `from_list` a Gleam list whose entries are two-element JavaScript arrays representing key-value tuples.

```javascript
// src/counts.mjs
import { from_list } from "../gleam_stdlib/gleam/dict.mjs";
import { List$Empty, List$NonEmpty } from "./gleam.mjs";

export const counts = () => from_list(List$NonEmpty(["Lucy", 2], List$Empty()));
```

## Erlang interoperability and analysis

### Generated Erlang record headers

The compiler emits Erlang record definitions for Gleam custom types. Include the generated headers to use record syntax in Erlang, or use Elixir's `Record` module to extract the definitions.

### Look up Gleam documentation from the Erlang shell

(1.8.0) Gleam emits OTP 27 `-doc` attributes in generated Erlang code that also compiles on older OTP releases. In the Erlang shell, use `h/2` to look up a documented Gleam function.

```erlang
h(gleam@list, map).
```

### Erlang output for Dialyzer

(2026-10-gleam-release-notes) Gleam 1.19.2 fixes invalid Erlang output for user-defined types that could crash Dialyzer. Rebuild affected projects with 1.19.2 or later before running Dialyzer.

## Bit-array construction and matching

### Segment widths and inferred float types

Use `:bits` to embed a bit array of any length and `:bytes` for a byte-aligned bit array. A `:float` segment defaults to 64 bits.

```gleam
pub fn encode() -> BitArray {
  let tag = <<42>>
  let flags = <<5:size(3)>>
  <<tag:bytes, 1.5:float, flags:bits>>
}
```

(1.10.0) A float literal in a bit array can omit the `:float` annotation. For example, `<<1.11>>` is equivalent to `<<1.11:float>>`.

### Runtime pattern sizes and arithmetic

(1.9.0) On the JavaScript target, bit arrays can contain partial bytes and pattern segments can take their size from a runtime value. Calling `read_field(<<5:size(3)>>, 3)` returns `Ok(5)`.

```gleam
pub fn read_field(input: BitArray, width: Int) -> Result(Int, Nil) {
  case input {
    <<value:size(width)>> -> Ok(value)
    _ -> Error(Nil)
  }
}
```

(1.12.0) A bit-array pattern can use arithmetic inside `size(...)`, including values bound by earlier segments. Here the first byte gives the packet length in bits, including the header itself.

```gleam
pub fn payload(packet: BitArray) -> BitArray {
  let assert <<size, data:bytes-size(size / 8 - 1)>> = packet
  data
}
```

### UTF encodings and codepoint byte order

(1.11.0) The JavaScript target supports UTF-16 and UTF-32 segments in bit arrays.

```gleam
pub fn encoded() -> #(BitArray, BitArray) {
  #(<<"Hi":utf16>>, <<"Hi":utf32>>)
}
```

(1.12.0) Specify byte order with `little` or `big` on UTF-16 and UTF-32 codepoint segments when constructing or matching a bit array.

```gleam
pub fn encode(codepoint: UtfCodepoint) -> BitArray {
  <<codepoint:utf16_codepoint-little>>
}
```

### JavaScript units and 16-bit float segments

(1.10.0) On JavaScript, bit-array literals support `unit(n)` to specify how many bits each unit of `size` represents. They also support 16-bit float segments.

```gleam
pub fn segments() -> #(BitArray, BitArray) {
  #(<<258:size(2)-unit(8)>>, <<1.5:float-size(16)>>)
}
```

(1.18.0) On the JavaScript target, 16-bit float segments round exact midpoints to the nearest value whose significand is even. For example, `<<1.00048828125:float-size(16)>>` encodes `1.0`. Values whose fraction rounds up also retain the correct magnitude.

### String constants in bit arrays

(1.18.0) The compiler now generates valid code when a bit-array segment uses a named string constant. For example, with `const prefix = "G"`, `<<prefix:utf8, 1>>` encodes the prefix followed by the byte `1`.

### Zero-width bit-array segments on JavaScript

(1.18.0) A segment with size zero contributes no bits on the JavaScript target. For example, `<<0:size(0), 42>>` encodes the same bytes as `<<42>>`.

## Bit-array diagnostics

### Literal bit-array truncation warnings

(1.11.0) The compiler warns when an integer literal will be truncated to fit its segment and reports the resulting value. For example, `<<258>>` stores `2` in its one-byte segment.

### Unreachable bit-array segments

(1.13.0) The compiler warns when a bit-array pattern contains a segment that can never match. For example, `<<404, _:bits>>` is unreachable because the first segment defaults to an unsigned eight-bit integer.

### Unreachable integer bit-array patterns

(1.14.0) The compiler can warn when an earlier bit-array pattern covers a later pattern containing integer segments. For example, `<<"a">>` covers a later `<<97>>` clause, and `<<0b1:1, _:1>>` covers a later `<<0b11:2>>` clause.

### Oversized integer bit-array patterns on JavaScript

(1.16.0) The JavaScript target warns when a bit-array pattern reads an integer segment wider than 52 bits, such as `number:152`, because it truncates the value to the first 52 bits. Use a `bytes` segment to retain the original data when its size is a whole number of bytes.

## Floating-point behavior

### Float overflow differs by target

On BEAM, `Float` overflow raises an error. On JavaScript, it produces `Infinity` or `-Infinity`, and dividing two infinite values produces `NaN`.
