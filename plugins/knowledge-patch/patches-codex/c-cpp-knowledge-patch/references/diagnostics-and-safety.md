# Diagnostics and Safety

## Warning behavior and diagnostic output

### Warning suppression precedence

**Source: clang-22.1.**

`--warning-suppression-mappings=` now uses the last matching entry. Put specific patterns after overlapping general patterns when the specific entries should take precedence.

### Incompatible pointer diagnostics

**Source: clang-22.1.**

`-Wincompatible-pointer-types` now defaults to an error. Use `-Wno-error=incompatible-pointer-types` to keep the diagnostic as a warning during migration.

### Chained comparisons

**Source: clang-21.1.**

Chained comparisons such as `a < b < c` and folds over a comparison operator are errors by default. Write `a < b && b < c` for a range test, or use `-Wno-error=parentheses` to downgrade the diagnostic.

### Unterminated C character arrays

**Source: clang-21.1.**

With `-Wextra`, `char tag[3] = "abc";` triggers `-Wunterminated-string-initialization` because the terminator will not fit. Declare `char tag[3] __attribute__((nonstring)) = "abc";` for intentional fixed-width data. The separate `-Wc++-unterminated-string-initialization` diagnostic still fires under `-Wc++-compat`.

### Flag enums in switch statements

**Source: gcc-15.1.**

Mark a bitmask enum with `[[gnu::flag_enum]]` so switch warnings account for combinations of flags. With `enum [[gnu::flag_enum]] Mode { Read = 1, Write = 2 };`, a switch on `Mode` can use `case Read | Write:`.

### C2y compatibility and extension diagnostics

**Source: clang-20.1.**

In C modes, `i` and `j` imaginary suffixes and `case lo ... hi:` ranges are treated as C2y features, so `-Wgnu-imaginary-constant` and `-Wgnu-case-range` have no effect there. C2y mode also stops issuing `-Wgnu-empty-struct`, and `register void` in a parameter list is now rejected in every C mode.

**Source: clang-22.1.**

C2y mode allows static functions or variables within an `extern inline` function without `-Wstatic-in-inline`. `__COUNTER__` now follows C2y rules, with a pedantic extension warning in other modes and an error after more than 2147483647 expansions.

### SARIF outputs and JSON migration

**Source: gcc-15.1.**

Use `gcc -fdiagnostics-add-output=sarif -c input.c` to emit SARIF alongside the usual text diagnostics, and use `-fdiagnostics-set-output=` for finer output control. The `json` value of `-fdiagnostics-format=` is deprecated.

**Source: gcc-16.1.**

`-fdiagnostics-format=json` was removed. Switch machine-readable diagnostic output and its consumers to SARIF.

### Unused-but-set levels and counted uses

**Source: gcc-16.1.**

`-Wunused-but-set-variable` and `-Wunused-but-set-parameter` now accept levels, and their unqualified forms select level 3. Builds using `-Wall` or `-Wextra` can therefore report additional cases.

**Source: gcc-16.1-porting.**

Level 2 ignores pre- and post-increment and decrement when deciding whether a variable or parameter was used. Level 3 also ignores compound assignments such as `n += 1` when the right-hand side leaves the previous value unread. Use `-Wunused-but-set-variable=1` or `-Wunused-but-set-parameter=1` to approximate the old behavior during migration.

### Hierarchical C++ diagnostics

**Source: gcc-16.1.**

C++ diagnostics can now show explanations nested beneath the relevant message. Use `-fno-diagnostics-show-nesting` or `-fdiagnostics-plain-output` for flatter output.

### C23 bit-width format modifiers

**Source: 2026-07-clang-release-notes.**

Clang's format checking accepts the C23 `wN` and `wfN` length modifiers. For example, use `%w32d` for an `int32_t` and `%wf32d` for an `int_fast32_t` with a C library that supports the modifiers.

### C23 decimal format diagnostics

**Source: 2026-07-clang-release-notes.**

Format checking recognizes `H`, `D`, and `DD` and diagnoses their use because `_Decimal32`, `_Decimal64`, and `_Decimal128` remain unsupported.

## Lifetime, nullability, and format annotations

### Lifetime-bound parameters

**Source: clang-20.1.**

Apply `[[clang::lifetimebound]]` to a named parameter, as in `const int& borrow(const int& x [[clang::lifetimebound]]);`. Clang now rejects the attribute on a type, on parameters of a `void`-returning function, and in the member-function position on an explicit-object member function. It also infers the attribute on parameters of `std::span` and `std::string_view` constructors.

### References captured by another parameter

**Source: clang-20.1.**

Use `[[clang::lifetime_capture_by(out)]]` to tell Clang that another parameter can retain a reference to the argument. This lets it diagnose a temporary argument whose lifetime ends while the reference can still be used.

```cpp
struct Holder { const int* ptr; };
void remember(Holder& out, const int& x [[clang::lifetime_capture_by(out)]]) {
    out.ptr = &x;
}
```

### Conditional nonnull parameters

**Source: gcc-15.1.**

`__attribute__((nonnull_if_nonzero(1, 2)))` requires argument 1 to be nonnull when argument 2 is nonzero. For example, declare `void consume(const void *buffer, unsigned size) __attribute__((nonnull_if_nonzero(1, 2)));`.

### Checking forwarded format strings

**Source: clang-21.1.**

Apply `format_matches` to a function that receives a format string and supplies the arguments itself. Clang checks callers against the reference format and uses that format to check the forwarding call.

```c
#include <stdio.h>
__attribute__((format_matches(printf, 1, "%d %s")))
void print_status(const char *fmt) {
    printf(fmt, 42, "ready");
}
```

## Thread-safety analysis

### Scoped capability parameters

**Source: clang-20.1.**

With `-Wthread-safety`, a lock requirement on a scoped guard parameter describes which mutex it manages and the expected lock state at the call. Given an annotated `MutexLocker` class, a mutex `mu`, and a `REQUIRES` macro, declare `void inspect(MutexLocker& guard REQUIRES(mu));`.

### Guarded pointers in thread-safety analysis

**Source: clang-21.1.**

Enable `-Wthread-safety-pointer` explicitly to diagnose passing or returning pointers to guarded variables. The check tracks direct accesses without alias analysis.

### Thread-safety analysis

**Source: clang-22.1.**

`ACQUIRED_BEFORE` and `ACQUIRED_AFTER` now work with stable thread-safety analysis. Enable `-Wthread-safety-beta` for experimental alias analysis of capability pointers.

## Static Analyzer selection and configuration

### Checker renames, removals, and replacements

**Source: clang-20.1.**

Update checker selections to use the new names. The tainted-division check now has its own selector, `optin.taint.TaintedDiv`.

- Replace `alpha.unix.Chroot`, `alpha.core.PointerSub`, `alpha.security.MmapWriteExec`, and `alpha.unix.cstring.NotNullTerminated` with `unix.Chroot`, `security.PointerSub`, `security.MmapWriteExec`, and `unix.cstring.NotNullTerminated`, respectively.
- Replace `alpha.security.taint.TaintPropagation` and `alpha.security.taint.GenericTaint` with `optin.taint.TaintPropagation` and `optin.taint.GenericTaint`.
- For the removed `alpha.core.IdenticalExpr`, use the clang-tidy checks `misc-redundant-expression` and `bugprone-branch-clone`. For `alpha.nondeterministic.PointerSorting` and `alpha.nondeterministic.PointerIteration`, use `bugprone-nondeterministic-pointer-iteration-order`. `alpha.security.MallocOverflow` was removed. Use `alpha.taint.TaintedAlloc` to check tainted allocation sizes.

**Source: clang-21.1.**

Use `security.ArrayBound` in place of `alpha.security.ArrayBoundV2`. The old `alpha.security.ArrayBound` checker and the `optin.cplusplus.VirtualCall:PureOnly` option were removed.

**Source: clang-22.1.**

Replace `valist.*` selections with `security.VAList` and remove `alpha.core.CastSize`. The new `core.NullPointerArithm` checker diagnoses null-pointer arithmetic, and `alpha.core.StoreToImmutable` checks for writes to immutable memory.

### Static Analyzer Z3 cross-check limits

**Source: clang-20.1.**

`crosscheck-with-z3-timeout-threshold` now defaults to 15,000 ms, up from 300 ms, and `crosscheck-with-z3-rlimit-threshold` and `crosscheck-with-z3-eqclass-timeout-threshold` default to zero (disabled). `crosscheck-with-z3-max-attempts-per-query` defaults to three attempts.

### Static Analyzer configuration paths

**Source: clang-22.1.**

The analyzer's `model-path` and the `optin.taint.TaintPropagation` checker's `Config` path now accept virtual paths from `-ivfsoverlay`.

### Static Analyzer partially initialized arguments

**Source: clang-22.1.**

Set `core.CallAndMessage:ArgPointeeInitializednessComplete=true` in the analyzer configuration to suppress that checker's argument-pointee warnings when at least part of the object is initialized. The option defaults to false.

## Sanitizer instrumentation

### UBSan overflow-pattern exclusions

**Source: clang-20.1.**

Use `-fsanitize-undefined-ignore-overflow-pattern=add-unsigned-overflow-test` to skip instrumentation of idioms such as `a + b < a` for unsigned operands. Other selectors are `add-signed-overflow-test`, `negated-unsigned-const`, and `unsigned-post-decr-while`, with `all` excluding every recognized pattern and the default `none` excluding none.

### UBSan check merging, trap reasons, and recovery

**Source: clang-20.1.**

Use `-fno-sanitize-merge=bool,enum,array-bounds,local-bounds` to prevent merging those checks, which is allowed by default. The `local-bounds` check now accepts both trap and recovery controls, such as `-fsanitize-trap=local-bounds` and `-fno-sanitize-recover=local-bounds`.

**Source: clang-22.1.**

Trapping UBSan emits detailed trap reasons in debug info by default. Use `-fsanitize-debug-trap-reasons=basic` for one message per trap kind or `-fno-sanitize-debug-trap-reasons` to disable the messages. Optimized builds can merge traps and lose individual reasons, so disable merging for the relevant checks with `-fno-sanitize-merge=` to preserve them.

### UBSan vptr checks

**Source: clang-21.1.**

Pass `-fsanitize=undefined,vptr` to keep vptr checking alongside the undefined-behavior group. The group now excludes `vptr`.

### Explicit sanitizer inclusion rules

**Source: clang-21.1.**

Sanitizer ignorelists accept entries such as `src:*=sanitize` to explicitly include matches for instrumentation. The same suffix works with `type:`, `fun:`, `global:`, and `mainfile:`.

### Allocation token instrumentation

**Source: clang-22.1.**

`-fsanitize=alloc-token` instruments allocation calls with token IDs. `__builtin_infer_alloc_token` takes the allocation arguments to query the ID at compile time. The instrumentation also exposes `-falloc-token-max=`, `-fsanitize-alloc-token-fast-abi`, and `-fsanitize-alloc-token-extended`.

### Per-function sanitizer checks

**Source: clang-22.1.**

Use `__builtin_allow_sanitize_check("address")` to condition code on sanitizer enablement for the current function after inlining, including `no_sanitize` attributes. Accepted names also include `kernel-address`, `hwaddress`, `kernel-hwaddress`, `memory`, `kernel-memory`, and `thread`.
