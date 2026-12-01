# Diagnostics and tooling

## Diagnostic errors, suppression, and warning levels

### Extraneous template heads

**Clang (`clang-20.1`).**

Remove redundant template heads such as the leading `template <>` in `template <> template <class T> void f();`. `-Wno-error=extraneous-template-head` downgrades the default error.

### GNU asm lvalue casts

**Clang (`clang-20.1`).**

No-op casts of lvalues in GNU asm operands are diagnosed as errors by default under `-Winvalid-gnu-asm-cast`. The deprecated `-fheinous-gnu-extensions` now has the same effect as `-Wno-error=invalid-gnu-asm-cast`.

### Chained comparisons

**Clang (`clang-21.1`).**

Chained comparisons such as `a < b < c` and folds over a comparison operator are errors by default. Write `a < b && b < c` for a range test, or use `-Wno-error=parentheses` to downgrade the diagnostic.

### Incompatible pointer diagnostics

**Clang (`clang-22.1`).**

`-Wincompatible-pointer-types` now defaults to an error. Use `-Wno-error=incompatible-pointer-types` to keep the diagnostic as a warning during migration.

### Warning suppression precedence

**Clang (`clang-22.1`).**

`--warning-suppression-mappings=` now uses the last matching entry. Put specific patterns after overlapping general patterns when the specific entries should take precedence.

### Unused-but-set warning levels and migration

**GCC (`gcc-16.1`).**

`-Wunused-but-set-variable` and `-Wunused-but-set-parameter` now accept levels, and their unqualified forms select level 3. Builds using `-Wall` or `-Wextra` can therefore report additional cases.

**GCC (`gcc-16.1-porting`).**

Level 2 ignores pre- and post-increment and decrement when deciding whether a variable or parameter was used. Level 3 also ignores compound assignments such as `n += 1` when the right-hand side leaves the previous value unread. Use `-Wunused-but-set-variable=1` or `-Wunused-but-set-parameter=1` to approximate the old behavior during migration.

### Hierarchical C++ diagnostics

**GCC (`gcc-16.1`).**

C++ diagnostics can now show explanations nested beneath the relevant message. Use `-fno-diagnostics-show-nesting` or `-fdiagnostics-plain-output` for flatter output.

## Machine-readable diagnostics

### Additional outputs and JSON migration

**GCC (`gcc-15.1`).**

Use `gcc -fdiagnostics-add-output=sarif -c input.c` to emit SARIF alongside the usual text diagnostics, and use `-fdiagnostics-set-output=` for finer output control. The `json` value of `-fdiagnostics-format=` is deprecated.

**GCC (`gcc-16.1`).**

`-fdiagnostics-format=json` was removed. Switch machine-readable diagnostic output and its consumers to SARIF.

## Strings and format checking

### Unterminated C character arrays

**Clang (`clang-21.1`).**

With `-Wextra`, `char tag[3] = "abc";` triggers `-Wunterminated-string-initialization` because the terminator will not fit. Declare `char tag[3] __attribute__((nonstring)) = "abc";` for intentional fixed-width data. The separate `-Wc++-unterminated-string-initialization` diagnostic still fires under `-Wc++-compat`.

### Checking forwarded format strings

**Clang (`clang-21.1`).**

Apply `format_matches` to a function that receives a format string and supplies the arguments itself. Clang checks callers against the reference format and uses that format to check the forwarding call.

```c
#include <stdio.h>
__attribute__((format_matches(printf, 1, "%d %s")))
void print_status(const char *fmt) {
    printf(fmt, 42, "ready");
}
```

### C23 bit-width format modifiers

**Clang (`2026-07-clang-release-notes`).**

Clang's format checking accepts the C23 `wN` and `wfN` length modifiers. For example, use `%w32d` for an `int32_t` and `%wf32d` for an `int_fast32_t` with a C library that supports the modifiers.

### C23 decimal format diagnostics

**Clang (`2026-07-clang-release-notes`).**

Format checking recognizes `H`, `D`, and `DD` and diagnoses their use because `_Decimal32`, `_Decimal64`, and `_Decimal128` remain unsupported.

## Static Analyzer checker and configuration migration

### Checker selectors and removals

**Clang (`clang-20.1`).**

Update checker selections to use the new names. The tainted-division check now has its own selector, `optin.taint.TaintedDiv`.

- Replace `alpha.unix.Chroot`, `alpha.core.PointerSub`, `alpha.security.MmapWriteExec`, and `alpha.unix.cstring.NotNullTerminated` with `unix.Chroot`, `security.PointerSub`, `security.MmapWriteExec`, and `unix.cstring.NotNullTerminated`, respectively.
- Replace `alpha.security.taint.TaintPropagation` and `alpha.security.taint.GenericTaint` with `optin.taint.TaintPropagation` and `optin.taint.GenericTaint`.
- For the removed `alpha.core.IdenticalExpr`, use the clang-tidy checks `misc-redundant-expression` and `bugprone-branch-clone`. For `alpha.nondeterministic.PointerSorting` and `alpha.nondeterministic.PointerIteration`, use `bugprone-nondeterministic-pointer-iteration-order`. `alpha.security.MallocOverflow` was removed. Use `alpha.taint.TaintedAlloc` to check tainted allocation sizes.

**Clang (`clang-21.1`).**

Use `security.ArrayBound` in place of `alpha.security.ArrayBoundV2`. The old `alpha.security.ArrayBound` checker and the `optin.cplusplus.VirtualCall:PureOnly` option were removed.

**Clang (`clang-22.1`).**

Replace `valist.*` selections with `security.VAList` and remove `alpha.core.CastSize`. The new `core.NullPointerArithm` checker diagnoses null-pointer arithmetic, and `alpha.core.StoreToImmutable` checks for writes to immutable memory.

### Static Analyzer Z3 cross-check limits

**Clang (`clang-20.1`).**

`crosscheck-with-z3-timeout-threshold` now defaults to 15,000 ms, up from 300 ms, and `crosscheck-with-z3-rlimit-threshold` and `crosscheck-with-z3-eqclass-timeout-threshold` default to zero (disabled). `crosscheck-with-z3-max-attempts-per-query` defaults to three attempts.

### Static Analyzer configuration paths

**Clang (`clang-22.1`).**

The analyzer's `model-path` and the `optin.taint.TaintPropagation` checker's `Config` path now accept virtual paths from `-ivfsoverlay`.

### Static Analyzer partially initialized arguments

**Clang (`clang-22.1`).**

Set `core.CallAndMessage:ArgPointeeInitializednessComplete=true` in the analyzer configuration to suppress that checker's argument-pointee warnings when at least part of the object is initialized. The option defaults to false.

## Formatting configuration

### clang-format comment reflow

**Clang (`clang-20.1`).**

Set `ReflowComments: IndentOnly` to correct multiline comment indentation while preserving the comment text. The named settings for the previous boolean choices are `Never` and `Always`.

### clang-format header language

**Clang (`clang-21.1`).**

C now has its own language mode. Put a comment such as `// clang-format Language: ObjC` near the top of a `.h` file to select its language explicitly.

### clang-format bracket configuration

**Clang (`clang-22.1`).**

`AlignAfterOpenBracket` is now boolean. Migrate `AlwaysBreak` and `BlockIndent` styles using the `BreakAfterOpenBracket*` and `BreakBeforeCloseBracket*` options. Both families have `BracedList`, `Function`, `If`, `Loop`, and `Switch` variants.

```yaml
AlignAfterOpenBracket: false
BreakAfterOpenBracketFunction: true
BreakBeforeCloseBracketFunction: true
```

### clang-format digit separators

**Clang (`clang-22.1`).**

In `IntegerLiteralSeparator`, rename `BinaryMinDigits`, `DecimalMinDigits`, and `HexMinDigits` to their corresponding `MinDigitsInsert` keys. Each base also has a `MaxDigitsSeparator` key.

## Tool APIs, Python bindings, and indexing

### libclang binary operator queries

**Clang (`clang-21.1`).**

Replace `clang_Cursor_GetBinaryOpcode` with `clang_getCursorBinaryOperatorKind` and `clang_Cursor_getBinaryOpcodeStr` with `clang_getBinaryOperatorKindSpelling`.

### AST matcher migration

**Clang (`clang-22.1`).**

Remove uses of the `elaboratedType` and `dependentTemplateSpecializationType` matchers with their removed AST nodes. Set `MatchFinderOptions::IgnoreSystemHeaders` to skip system-header nodes during traversal.

### Plugin diagnostic API migration

**GCC (`gcc-16.1-porting`).**

Diagnostic internals move under `gcc/diagnostics/`. Update plugins that use those internals to include the new headers and use the renamed types.

| Old type | New type |
| --- | --- |
| `diagnostic_context` | `diagnostics::context` |
| `diagnostic_info` | `diagnostics::diagnostic_info` |
| `diagnostic_output_format` | `diagnostics::sink` |
| `diagnostic_path` | `diagnostics::paths::path` |
| `edit_context` | `diagnostics::changes::change_set` |
| `sarif_output_format` | `diagnostics::sarif_sink` |

### Python binding result handling and library selection

**Clang (`clang-20.1`).**

Some absent string results now arrive as `""`, so code testing only for `None` may miss them. Access properties of `CompletionChunk` and `CompletionString` on instances because class-level access now raises an error.

**Clang (`clang-21.1`).**

Test `Cursor.from_location` results against `None` before using them. It now returns `None` for absent cursors, and most `Cursor` methods assert on null cursors.

**Clang (`clang-22.1`).**

Handle `Token.cursor` yielding `None` and exceptions from `TranslationUnit.reparse`. Expect the underlying type in place of `TypeKind.ELABORATED` and remove uses of `AccessSpecifier.NONE`. Set `LIBCLANG_LIBRARY_PATH` to the library directory or `LIBCLANG_LIBRARY_FILE` to the library file.

### clangd indexing of module exports

**Clang (`2026-11-llvm-clang-release-notes`).**

clangd 23.1.6 indexes symbols declared inside C++ module `export` declarations.
