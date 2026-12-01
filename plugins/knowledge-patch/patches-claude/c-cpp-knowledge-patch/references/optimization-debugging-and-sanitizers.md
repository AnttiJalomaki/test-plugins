# Optimization, debugging, and sanitizers

## Pointer arithmetic and allocation assumptions

### Pointer overflow checks and `-fwrapv`

**Clang (`clang-20.1`).**

Clang can fold `ptr + unsigned_offset < ptr` to false, so check the offset against the available distance before forming the pointer, or use `uintptr_t` arithmetic to check for byte-address wraparound. `-fwrapv` now covers signed integer overflow alone, `-fwrapv-pointer` covers pointer overflow, and `-fno-strict-overflow` enables both.

### Null-pointer arithmetic

**Clang (`clang-21.1`).**

Clang now optimizes arithmetic on null pointers more aggressively and explicitly preserves legacy null-based `offsetof` idioms. Use `-fwrapv-pointer` or `-fno-delete-null-pointer-checks` if the program intentionally performs arithmetic on null pointers.

### Pointer arithmetic after a derived-to-base conversion

**Clang (`2026-07-clang-release-notes`).**

Clang now applies CWG1504 when compiling pointer arithmetic after a derived-to-base conversion. A nonzero subscript through the converted pointer has undefined behavior. Index the derived array first, as in `Base* element = &objects[i];`.

### Replacement global allocation functions

**GCC (`gcc-15.1`).**

`-fassume-sane-operators-new-delete` is enabled by default. Compile with `-fno-assume-sane-operators-new-delete` if replacement global allocation functions expose global state that callers depend on.

## Floating-point behavior and vector libraries

### Floating-point fast modes

**Clang (`clang-20.1`).**

Use `-ffp-model=aggressive` to retain the old `-ffp-model=fast` behavior. The revised `fast` allows infinities and NaNs and uses promoted complex division where possible.

### Vector math libraries and `errno`

**Clang (`clang-20.1`).**

`-fveclib=ArmPL` and `-fveclib=SLEEF` now enable `-fno-math-errno`, so selecting either library changes the compiler’s assumptions about math calls setting `errno`.

## Destructors, precompiled headers, and link-time optimization

### Static destructor registration

**Clang (`clang-20.1`).**

`-fc++-static-destructors=thread-local` registers destructors only for thread-local objects. The default `all` registers both static and thread-local destructors, and `none` is equivalent to `-fno-c++-static-destructors`.

### Precompiled-header override

**Clang (`clang-21.1`).**

The frontend option `-ignore-pch` overrides both `-include-pch` and `-emit-pch`.

### Distributed ThinLTO

**Clang (`clang-21.1`).**

Use `-fthinlto-distributor=` to select an external distributor for ThinLTO backend compilations at link time. Pass distributor arguments with `-Xthinlto-distributor=`.

### File-scope assembly and LTO

**GCC (`gcc-15.1`).**

Extended `asm` can take operands at file scope. On x86 with GNU assembler syntax, an immediate input can pass a C constant to an assembler directive.

```c
enum { record_size = 16 };
asm (".set record_size_asm, %c0" : : "i" (record_size));
```

**GCC (`gcc-16.1`).**

Use `-flto-toplevel-asm-heuristics` with `-flto` for builds that need the new handling of file-scope assembly.

## Optimized debugging and constant-evaluation limits

### Variable liveness and DWARF stepping

**Clang (`clang-20.1`).**

With debug info enabled, `-fextend-variable-liveness=this` helps keep `this` visible in optimized C++ member functions. Use `-fextend-variable-liveness=all` or the bare flag to extend the treatment to all user variables.

**Clang (`clang-21.1`).**

`-Og` now automatically extends variable liveness. `-gkey-instructions` enables DWARF information for steadier stepping in optimized code with a supporting debugger. Both `-gkey-instructions` and `-gno-key-instructions` imply `-g`.

**Clang (`clang-22.1`).**

`-gkey-instructions` now defaults on when emitting DWARF for optimized plain C or C++.

### Constexpr evaluation limit

**Clang (`clang-22.1`).**

Pass `-fconstexpr-steps=0` to disable the constexpr step limit.

## Sanitizer selection, merging, and trap reasons

### UBSan overflow-pattern exclusions

**Clang (`clang-20.1`).**

Use `-fsanitize-undefined-ignore-overflow-pattern=add-unsigned-overflow-test` to skip instrumentation of idioms such as `a + b < a` for unsigned operands. Other selectors are `add-signed-overflow-test`, `negated-unsigned-const`, and `unsigned-post-decr-while`, with `all` excluding every recognized pattern and the default `none` excluding none.

### UBSan check controls

**Clang (`clang-20.1`).**

Use `-fno-sanitize-merge=bool,enum,array-bounds,local-bounds` to prevent merging those checks, which is allowed by default. The `local-bounds` check now accepts both trap and recovery controls, such as `-fsanitize-trap=local-bounds` and `-fno-sanitize-recover=local-bounds`.

### UBSan vptr checks

**Clang (`clang-21.1`).**

Pass `-fsanitize=undefined,vptr` to keep vptr checking alongside the undefined-behavior group. The group now excludes `vptr`.

### Trap reasons in UBSan debug information

**Clang (`clang-22.1`).**

Trapping UBSan emits detailed trap reasons in debug info by default. Use `-fsanitize-debug-trap-reasons=basic` for one message per trap kind or `-fno-sanitize-debug-trap-reasons` to disable the messages. Optimized builds can merge traps and lose individual reasons, so disable merging for the relevant checks with `-fno-sanitize-merge=` to preserve them.

### Explicit sanitizer inclusion rules

**Clang (`clang-21.1`).**

Sanitizer ignorelists accept entries such as `src:*=sanitize` to explicitly include matches for instrumentation. The same suffix works with `type:`, `fun:`, `global:`, and `mainfile:`.

### Per-function sanitizer checks

**Clang (`clang-22.1`).**

Use `__builtin_allow_sanitize_check("address")` to condition code on sanitizer enablement for the current function after inlining, including `no_sanitize` attributes. Accepted names also include `kernel-address`, `hwaddress`, `kernel-hwaddress`, `memory`, `kernel-memory`, and `thread`.

## Allocation token instrumentation

### Allocation token instrumentation

**Clang (`clang-22.1`).**

`-fsanitize=alloc-token` instruments allocation calls with token IDs. `__builtin_infer_alloc_token` takes the allocation arguments to query the ID at compile time. The instrumentation also exposes `-falloc-token-max=`, `-fsanitize-alloc-token-fast-abi`, and `-fsanitize-alloc-token-extended`.
