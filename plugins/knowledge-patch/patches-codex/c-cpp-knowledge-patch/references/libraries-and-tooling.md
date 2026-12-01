# Libraries and Tooling

## libstdc++ headers and iterator contracts

### libstdc++ header dependencies

**Source: gcc-15.1-porting.**

libstdc++ exposes fewer declarations through indirect includes. Add `<stdint.h>` for global fixed-width integer typedefs such as `int32_t`, `<cstdint>` for `std::int32_t` and related typedefs, and `<ostream>` for `std::endl` and `std::flush`.

### Deprecated C++ compatibility headers

**Source: gcc-15.1-porting.**

libstdc++ now warns on `<cstdbool>`, `<cstdalign>`, `<ccomplex>`, and `<ctgmath>`. Remove `<cstdbool>` and `<cstdalign>` from modern C++ code, replace `<ccomplex>` with `<complex>`, and replace `<ctgmath>` with `<cmath>` or `<complex>` as needed.

### C++20 iterator concepts in `std::vector` construction

**Source: gcc-15.1-porting.**

The iterator-pair constructor of `std::vector` now recognizes C++20 iterator concepts, so an adaptor can appear to satisfy a stronger concept and fail when the constructor instantiates an unsupported operation. Constrain optional operations such as decrement, indexing, and subtraction to the wrapped iterator’s capabilities.

```cpp
#include <iterator>

template<class Iter>
struct iterator_adaptor {
    Iter current;

    iterator_adaptor& operator--() requires std::bidirectional_iterator<Iter> {
        --current;
        return *this;
    }

    decltype(auto) operator[](std::iter_difference_t<Iter> n) const
        requires std::random_access_iterator<Iter> {
        return current[n];
    }
};
```

## Library facilities and availability checks

### Detecting virtual base classes

**Source: gcc-15.1.**

The experimental C++26 library provides `std::is_virtual_base_of` in `<type_traits>`.

```cpp
#include <type_traits>
struct Base {};
struct Derived : virtual Base {};
static_assert(std::is_virtual_base_of<Base, Derived>::value);
```

### Extended integer traits in strict dialects

**Source: gcc-16.1.**

On targets supporting `__int128`, libstdc++ now reports `std::is_integral<__int128>::value` as true in strict ISO C++ modes as well as GNU modes. Trait-based overload selection can change when recompiling.

### Regular-expression matching stack

**Source: gcc-16.1.**

`std::regex` now uses a heap-based execution stack, so large matches can complete without exhausting the system stack.

### C++23 library availability

**Source: gcc-16.1.**

libstdc++ adds `std::mdspan`, `std::ranges::starts_with` and `ends_with`, `std::ranges::shift_left` and `shift_right`, and `allocate_at_least`.

### C++26 library availability

**Source: gcc-16.1.**

C++26 additions include `std::simd`, `std::inplace_vector`, `std::optional<T&>`, `std::copyable_function`, `std::function_ref`, `std::indirect`, `std::polymorphic`, and `std::owner_equal`. The library also adds `<debugging>`, padded `mdspan` layouts, `std::philox_engine`, and `std::atomic_ref<T>::address()`.

### Constexpr math and explicit lifetime management

**Source: c-and-c-clang-cxx-status-current.**

Clang's C++23 status lists the `constexpr` math changes in P0533R9 and explicit lifetime management in P2590R2 as unsupported. Check the selected standard library and compiler before relying on constant evaluation in `<cmath>` or on `std::start_lifetime_as`.

### Detecting references that bind to temporaries

**Source: c-and-c-clang-cxx-status-current.**

Clang 19 adds compiler support for the C++23 `std::reference_constructs_from_temporary` and `std::reference_converts_from_temporary` traits. Check `__cpp_lib_reference_from_temporary` for availability in the selected standard library.

### C++23 extended floating-point types

**Source: standards-status.**

Clang's C++23 implementation lacks the extended floating-point type rules in P1467R9. Check the target and standard library before relying on optional `<stdfloat>` types such as `std::float16_t` and their overload-resolution rules.

### Consume ordering

**Source: c-and-c-clang-cxx-status-current.**

Use `std::memory_order_acquire` for operations that use consume ordering with Clang. Clang already lowers consume as acquire, and version 24 implements the C++26 deprecation (P3475R2).

## C++ modules and dependency discovery

### Reduced BMIs for C++20 modules

**Source: clang-22.1.**

Reduced BMI mode is now the default. Check that two-phase builds support reduced BMIs when compiling module interfaces to object files.

### Building standard-library modules from the driver

**Source: gcc-16.1.**

With experimental C++20 modules enabled, `g++ -std=c++20 -fmodules --compile-std-module -c main.cc` builds the `<bits/stdc++.h>` header unit and the `std` and `std.compat` modules before compiling `main.cc`. Once the header unit exists, importable standard header includes can be translated to imports.

### Preprocessing module declarations

**Source: c-and-c-clang-cxx-status-current.**

Clang 21 permits `#line` before a module declaration, as needed in generated module sources. Clang 23 implements the restrictions from P3034R1, so spell module declarations directly in the source and keep macros out of their names.

### The module attachment of main

**Source: c-and-c-clang-cxx-status-current.**

Clang 21 implements P3618R0, which attaches `main` to the global module even if its definition appears in the purview of a named module.

### Module interfaces and translation-unit-local entities

**Source: c-and-c-clang-cxx-status-current.**

Clang's C++20 modules support implements only part of P1815R2. Keep translation-unit-local entities out of exported interfaces, and check the importing translation unit when adopting modules.

### C++20 module dependency discovery

**Source: 2026-07-clang-release-notes.**

C++20 module builds can use the dependency-discovery rules from P1857R3 starting with Clang 23.

### clangd indexing of module exports

**Source: 2026-11-llvm-clang-release-notes.**

clangd 23.1.6 indexes symbols declared inside C++ module `export` declarations.

## Compiler libraries, bindings, and plugins

### GCC installation discovery

**Source: clang-22.1.**

Clang warns when the auto-selected GCC installation lacks libstdc++ headers and another candidate has them. Run `clang -v` to list the candidates, then select an installation with `--gcc-install-dir=/path/to/gcc-installation` or suppress the warning with `-Wno-gcc-install-dir-libstdcxx`.

### Clang library dependencies

**Source: clang-22.1.**

Link `clangOptions` if you use options APIs previously supplied by `clangDriver`. Link `clangDriver` explicitly if you use driver APIs and previously obtained that dependency through `clangFrontend`.

### Precompiled-header override

**Source: clang-21.1.**

The frontend option `-ignore-pch` overrides both `-include-pch` and `-emit-pch`.

### AST matcher migration

**Source: clang-22.1.**

Remove uses of the `elaboratedType` and `dependentTemplateSpecializationType` matchers with their removed AST nodes. Set `MatchFinderOptions::IgnoreSystemHeaders` to skip system-header nodes during traversal.

### libclang binary operator queries

**Source: clang-21.1.**

Replace `clang_Cursor_GetBinaryOpcode` with `clang_getCursorBinaryOperatorKind` and `clang_Cursor_getBinaryOpcodeStr` with `clang_getBinaryOperatorKindSpelling`.

### Python strings, cursors, types, and library discovery

**Source: clang-20.1.**

Some absent string results now arrive as `""`, so code testing only for `None` may miss them. Access properties of `CompletionChunk` and `CompletionString` on instances because class-level access now raises an error.

**Source: clang-21.1.**

Test `Cursor.from_location` results against `None` before using them. It now returns `None` for absent cursors, and most `Cursor` methods assert on null cursors.

**Source: clang-22.1.**

Handle `Token.cursor` yielding `None` and exceptions from `TranslationUnit.reparse`. Expect the underlying type in place of `TypeKind.ELABORATED` and remove uses of `AccessSpecifier.NONE`. Set `LIBCLANG_LIBRARY_PATH` to the library directory or `LIBCLANG_LIBRARY_FILE` to the library file.

### Plugin diagnostic API migration

**Source: gcc-16.1-porting.**

Diagnostic internals move under `gcc/diagnostics/`. Update plugins that use those internals to include the new headers and use the renamed types.

| Old type | New type |
| --- | --- |
| `diagnostic_context` | `diagnostics::context` |
| `diagnostic_info` | `diagnostics::diagnostic_info` |
| `diagnostic_output_format` | `diagnostics::sink` |
| `diagnostic_path` | `diagnostics::paths::path` |
| `edit_context` | `diagnostics::changes::change_set` |
| `sarif_output_format` | `diagnostics::sarif_sink` |

## clang-format configuration

### clang-format comment reflow

**Source: clang-20.1.**

Set `ReflowComments: IndentOnly` to correct multiline comment indentation while preserving the comment text. The named settings for the previous boolean choices are `Never` and `Always`.

### clang-format header language

**Source: clang-21.1.**

C now has its own language mode. Put a comment such as `// clang-format Language: ObjC` near the top of a `.h` file to select its language explicitly.

### clang-format bracket configuration

**Source: clang-22.1.**

`AlignAfterOpenBracket` is now boolean. Migrate `AlwaysBreak` and `BlockIndent` styles using the `BreakAfterOpenBracket*` and `BreakBeforeCloseBracket*` options. Both families have `BracedList`, `Function`, `If`, `Loop`, and `Switch` variants.

```yaml
AlignAfterOpenBracket: false
BreakAfterOpenBracketFunction: true
BreakBeforeCloseBracketFunction: true
```

### clang-format digit separators

**Source: clang-22.1.**

In `IntegerLiteralSeparator`, rename `BinaryMinDigits`, `DecimalMinDigits`, and `HexMinDigits` to their corresponding `MinDigitsInsert` keys. Each base also has a `MaxDigitsSeparator` key.
