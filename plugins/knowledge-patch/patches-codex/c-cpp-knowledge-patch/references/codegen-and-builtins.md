# Code Generation and Builtins

## Pointer arithmetic, storage, and allocation

### Pointer overflow and null-pointer arithmetic

**Source: clang-20.1.**

Clang can fold `ptr + unsigned_offset < ptr` to false, so check the offset against the available distance before forming the pointer, or use `uintptr_t` arithmetic to check for byte-address wraparound. `-fwrapv` now covers signed integer overflow alone, `-fwrapv-pointer` covers pointer overflow, and `-fno-strict-overflow` enables both.

**Source: clang-21.1.**

Clang now optimizes arithmetic on null pointers more aggressively and explicitly preserves legacy null-based `offsetof` idioms. Use `-fwrapv-pointer` or `-fno-delete-null-pointer-checks` if the program intentionally performs arithmetic on null pointers.

### Pointer arithmetic after a derived-to-base conversion

**Source: 2026-07-clang-release-notes.**

Clang now applies CWG1504 when compiling pointer arithmetic after a derived-to-base conversion. A nonzero subscript through the converted pointer has undefined behavior. Index the derived array first, as in `Base* element = &objects[i];`.

### Union padding after `{0}`

**Source: gcc-15.1.**

Outside static-storage-duration initialization, `{0}` zero-initializes the first member of a union and can leave padding uncleared. Use `{}` where valid or compile with `-fzero-init-padding-bits=unions` when padding must be zero.

### Replacement global allocation functions

**Source: gcc-15.1.**

`-fassume-sane-operators-new-delete` is enabled by default. Compile with `-fno-assume-sane-operators-new-delete` if replacement global allocation functions expose global state that callers depend on.

### Static destructor registration

**Source: clang-20.1.**

`-fc++-static-destructors=thread-local` registers destructors only for thread-local objects. The default `all` registers both static and thread-local destructors, and `none` is equivalent to `-fno-c++-static-destructors`.

### Type-aware allocation

**Source: clang-21.1.**

Type-aware allocation and deallocation overloads from P2719R5 are available as extensions in every C++ language mode.

### Trivial relocation interfaces

**Source: clang-21.1.**

Replace deprecated `__is_trivially_relocatable` with `__builtin_is_cpp_trivially_relocatable` for this release’s C++26 support. Use `__builtin_trivially_relocate` to move a trivially relocatable type that is not trivially copyable.

**Source: clang-22.1.**

Remove `trivially_relocable_if_eligible`, `replaceable_if_eligible`, and `__builtin_is_replaceable`. The compiler retains `__builtin_is_cpp_trivially_relocatable` and `__builtin_trivially_relocate` with P2786 semantics and no syntax for explicitly declaring a type relocatable.

## Allocation counts and contracts

### Initializing a flexible-array count

**Source: clang-20.1.**

`__builtin_counted_by_ref` takes a flexible-array member expression and returns a pointer to its `counted_by` field. Set the count before accessing the array, and use `_Generic` in macros to handle the `void *` result for an unannotated member.

```c
struct buffer { unsigned len; char data[] __attribute__((counted_by(len))); };
void set_buffer_length(struct buffer *b, unsigned n) {
    *__builtin_counted_by_ref(b->data) = n;
}
```

### Counted pointer members in C

**Source: gcc-16.1.**

Apply `counted_by` to a pointer member to associate it with the structure member that stores its element count.

```c
struct samples {
    unsigned count;
    int *values __attribute__((counted_by(count)));
};
```

### Allocation attributes for span-like results

**Source: clang-22.1.**

Apply `malloc_span` to a function returning a span-like structure with either a pointer and an integer size or two pointers. It expresses a malloc-like allocation contract for the returned span.

```c
struct span { char *data; unsigned size; };
__attribute__((malloc_span)) struct span allocate_span(unsigned size);
```

## Compile-time type queries

### Detecting comparisons synthesized from spaceship

**Source: clang-22.1.**

The `__builtin_lt_synthesizes_from_spaceship`, `__builtin_gt_synthesizes_from_spaceship`, `__builtin_le_synthesizes_from_spaceship`, and `__builtin_ge_synthesizes_from_spaceship` queries let generic code detect which comparisons are synthesized from `<=>` before replacing several comparisons with a single three-way comparison.

### Deduplicating a type pack

**Source: clang-22.1.**

Expand `__builtin_dedup_pack` with `...` to keep the first occurrence of each type. Use it in template argument lists or base specifiers within a template context.

```cpp
template<class... Ts> struct types {};
template<class... Ts>
using unique_types = types<__builtin_dedup_pack<Ts...>...>;
```

### Trivial equality for enum types

**Source: 2026-07-clang-release-notes.**

`__is_trivially_equality_comparable(E)` can now return true for an enum. Recheck code that used the trait's result to exclude enum types.

### Integer type limits in C

**Source: gcc-16.1.**

Use the GNU C operators `_Maxof` and `_Minof` to get an integer type's bounds, including through a typedef.

```c
typedef unsigned int counter_t;
counter_t counter_max(void) { return _Maxof(counter_t); }
counter_t counter_min(void) { return _Minof(counter_t); }
```

## Floating-point behavior and bit operations

### Floating-point fast modes

**Source: clang-20.1.**

Use `-ffp-model=aggressive` to retain the old `-ffp-model=fast` behavior. The revised `fast` allows infinities and NaNs and uses promoted complex division where possible.

### Vector math libraries and `errno`

**Source: clang-20.1.**

`-fveclib=ArmPL` and `-fveclib=SLEEF` now enable `-fno-math-errno`, so selecting either library changes the compiler’s assumptions about math calls setting `errno`.

### Complex arithmetic in MSVC-style builds

**Source: c-and-c-clang-c-status-current.**

Complex arithmetic can require runtime helpers such as `__divsc3`. Supply compiler-rt explicitly when an MSVC-style Clang build needs those helpers.

### Annex F feature detection

**Source: c-and-c-clang-c-status-current.**

C library headers can define `__STDC_IEC_559__` in a Clang build despite gaps in Annex F support. Check the target's exception behavior when it matters, especially for arithmetic constant expressions and 32-bit x86 without SSE2.

### C2y bit rotations

**Source: 2026-07-clang-release-notes.**

The type-specific `<stdbit.h>` functions with prefixes `stdc_rotate_left_` and `stdc_rotate_right_` and suffixes `uc`, `us`, `ui`, `ul`, and `ull` support constant evaluation. For example, `constexpr unsigned int mask = stdc_rotate_left_ui(1u, 3u);` initializes `mask` to 8.

### C2y byte reversal

**Source: 2026-07-clang-release-notes.**

`stdc_memreverse8` and `__builtin_stdc_memreverse8` reverse a byte array in place. The `<stdbit.h>` functions `stdc_memreverse8u8`, `stdc_memreverse8u16`, `stdc_memreverse8u32`, and `stdc_memreverse8u64` byte-swap exact-width unsigned values in constant expressions, as in `constexpr uint16_t swapped = stdc_memreverse8u16(0x1234u);`.

## GNU assembly and link-time compilation

### File-scope extended assembly

**Source: gcc-15.1.**

Extended `asm` can take operands at file scope. On x86 with GNU assembler syntax, an immediate input can pass a C constant to an assembler directive.

```c
enum { record_size = 16 };
asm (".set record_size_asm, %c0" : : "i" (record_size));
```

### Constant-expression assembly strings and constraints

**Source: gcc-15.1.**

A parenthesized constant-expression string can supply an extended assembly constraint. For example, use a `constexpr std::string_view` in C++17 or later.

```cpp
#include <string_view>
void example() {
    constexpr std::string_view immediate = "i";
    asm volatile ("" : : (immediate) (0));
}
```

**Source: clang-21.1.**

Clang accepts parenthesized constant expressions for the GNU `asm` template and clobber strings.

```cpp
#include <string_view>
void example() {
    asm((std::string_view("nop")) ::: (std::string_view("memory")));
}
```

### GNU asm lvalue casts

**Source: clang-20.1.**

No-op casts of lvalues in GNU asm operands are diagnosed as errors by default under `-Winvalid-gnu-asm-cast`. The deprecated `-fheinous-gnu-extensions` now has the same effect as `-Wno-error=invalid-gnu-asm-cast`.

### Branch protection and `asm goto`

**Source: clang-21.1.**

Use direct branches to `asm goto` labels under branch target enforcement. Clang no longer guarantees `bti` or `endbr64` at those labels, so a register-controlled branch can fault.

### Top-level assembly with LTO

**Source: gcc-16.1.**

Use `-flto-toplevel-asm-heuristics` with `-flto` for builds that need the new handling of file-scope assembly.

### Distributed ThinLTO

**Source: clang-21.1.**

Use `-fthinlto-distributor=` to select an external distributor for ThinLTO backend compilations at link time. Pass distributor arguments with `-Xthinlto-distributor=`.

### Incremental linker compatibility default

**Source: 2026-11-llvm-clang-release-notes.**

Clang 23.1.6 corrects the target-dependent default for `-mincremental-linker-compatible`. Pass the option explicitly when your build requires incremental linker compatibility.

## Optimized debugging

### Variable liveness and DWARF stepping

**Source: clang-20.1.**

With debug info enabled, `-fextend-variable-liveness=this` helps keep `this` visible in optimized C++ member functions. Use `-fextend-variable-liveness=all` or the bare flag to extend the treatment to all user variables.

**Source: clang-21.1.**

`-Og` now automatically extends variable liveness. `-gkey-instructions` enables DWARF information for steadier stepping in optimized code with a supporting debugger. Both `-gkey-instructions` and `-gno-key-instructions` imply `-g`.

**Source: clang-22.1.**

`-gkey-instructions` now defaults on when emitting DWARF for optimized plain C or C++.
