# C language and standards

## Selecting dialects and declaring constant objects

### C23 mode selection and inferred declarations

**Clang standards status.**

Clang 18 is the first release that supports both the `-std=c23` spelling and C23 type inference for object declarations such as `auto count = 3;`. Older releases offer the draft mode under `-std=c2x`.

**Clang (`clang-21.1`).**

Use `-std=iso9899:2024` with `clang` or `/std:clatest` with `clang-cl` to select C23.

### Selecting C2y mode

**Clang C implementation status.**

Use `-std=c2y` with Clang 19 or later.

### Qualified C23 type inference

**Clang (`2026-07-clang-release-notes`).**

C23 `auto` inference now applies `restrict` and `_Atomic` to the inferred type. For example, `auto restrict p = &value;` declares a restrict-qualified pointer, and `_Atomic auto count = 0;` declares an atomic `int`.

### C23 constant objects

**Clang standards status.**

Clang 19 adds C23 `constexpr` object definitions. For example, `constexpr int slots = 4;` lets a subsequent `int table[slots];` use a constant array bound.

### C23 constant struct member access

**Clang (`2026-07-clang-release-notes`).**

C23 constant expressions can read a `constexpr` struct's members through `.`.

```c
struct Limits { int slots; };
constexpr struct Limits limits = {4};
static_assert(limits.slots == 4);
```

## Control flow and deferred actions

### Named loops

**GCC (`gcc-15.1`).**

Label a loop to target it with `break label;` or `continue label;` from a nested loop.

```c
int count_before_zero(const int a[2][2]) {
    int count = 0;
    rows: for (int i = 0; i < 2; ++i)
        for (int j = 0; j < 2; ++j) {
            if (a[i][j] == 0)
                break rows;
            ++count;
        }
    return count;
}
```

**Clang C implementation status.**

Clang implements C2y named loops starting with version 22.

### Declarations in if conditions

**GCC (`gcc-15.1`).**

An `if` can declare a variable for use in its condition and branches. For example, inside a function taking `int n`, use `if (int value = n; value > 0) return value;`.

**Clang C implementation status.**

Clang implements the C2y initializer declaration in an `if` starting with version 24.

### Experimental C defer

**Clang (`clang-22.1`).**

Pass `-fdefer-ts` in C mode to enable the draft `defer` facility from WG14 N3734. Its specification can still change.

### Noncapturing nested functions

**GCC (`gcc-16.1`).**

GNU C guarantees that taking the address of a nested function that captures nothing from the enclosing scope requires no run-time trampoline.

## Generic selection, arrays, and pointer expressions

### Type operands in generic selections

**GCC (`gcc-15.1`).**

Use `-std=c2y` or `-std=gnu2y` to pass a type directly to `_Generic`, as in `static_assert(_Generic(int, int: 1, default: 0));`.

**Clang C implementation status.**

Clang supports a type operand in `_Generic` starting with version 17, before the C2y mode flag was available.

### Array associations and expression-form static assertions

**GCC (`gcc-16.1`).**

C2Y mode supports static assertions in expressions and accepts arrays of unspecified bound and variably modified array types in `_Generic` associations.

**Clang C implementation status.**

Clang's C2y implementation lacks the multidimensional-array matching rules in N3348.

**Clang C implementation status.**

Keep `static_assert` in declaration contexts when targeting Clang. Its C2y implementation lacks the expression form from N3715.

### C2Y alignment of incomplete arrays

**GCC (`gcc-15.1`).**

In C2Y mode, `alignof(int[])` gives the alignment of the element type even though the array bound is unspecified.

### Array element counts in C

**Clang (`clang-21.1`).**

Use `_Countof` in C2y or as an extension in older C modes. Check availability with `__has_feature(c_countof)` or `__has_extension(c_countof)`, and include `<stdcountof.h>` for the `countof` macro.

```c
#include <stdcountof.h>
int values[4];
_Static_assert(countof(values) == 4, "array element count");
```

### C2y subscripting without array decay

**Clang C implementation status.**

Clang still applies array-to-pointer decay for ordinary array subscripting. Its C2y implementation lacks the decay-free subscripting rules in N3517.

### C2Y zero-length operations on null pointers

**GCC (`gcc-15.1`).**

C2Y permits zero-length operations on null pointers. For example, adding zero to a null pointer as in `(char *)0 + 0` yields a null pointer.

### Lifetime of temporary C aggregates

**Clang C implementation status.**

Clang 21 implements the C11 temporary lifetime through the end of the enclosing full expression. A function called in that expression can read through a pointer to an array member of a struct returned by value.

### Qualified arrays in C23 conditional expressions

**Clang C implementation status.**

Clang can compute the wrong result type for `?:` on pointers to differently qualified arrays. Convert both operands to the intended common pointer type before the conditional expression.

### Variable-size compound literals

**GCC (`gcc-16.1`).**

GNU C accepts an empty initializer for a compound literal with a run-time array bound.

```c
int first_zero(unsigned n) {
    return n ? ((int[n]){})[0] : 0;
}
```

### C23 storage classes in compound literals

**Clang C implementation status.**

Use a named static object when a block-scope initializer needs static storage duration. Clang's C23 implementation lacks storage-class specifiers inside compound literals such as `(static int){42}`.

## Literals and embedded resources

### C2Y delimited escapes

**GCC (`gcc-15.1`).**

Use braces to delimit the digits in an escape sequence. In `"\x{41}B"`, the escape ends at `}`, so `B` is a separate character.

### Explicit octal literals

**Clang (`clang-21.1`).**

Write `0o52` or `0O52` for octal 52. Clang accepts both spellings in C2y and as extensions in earlier C modes and in C++.

### C23 resource embedding

**Clang standards status.**

Require Clang 19 or later for C23 builds that use `#embed`.

### Missing embedded files in dependency scans

**Clang (`clang-22.1`).**

Use `-MG` during dependency scanning to defer missing-file errors from `#embed`, for example when scanning before the build generates the embedded input.

## Tags, enums, variadic declarations, and type bounds

### C23 tag compatibility and anonymous types

**Clang (`clang-21.1`).**

C23 mode accepts structurally equivalent tag definitions within the same translation unit when the tag kind, name, and members agree. A complete tag defined in a parameter declaration now avoids `-Wvisibility` in C23.

**Clang (`clang-22.1`).**

Separate definitions of unnamed tag types with identical members in the same translation unit are now treated as distinct types for compatibility checks.

### Fixed underlying types for enums

**Clang C implementation status.**

Clang 20 supports C23 declarations such as `enum color : unsigned char { red, green };`. The C2y proposal for bit-precise enum types (N3705) is unsupported.

### C23 enumerators after bit-precise values

**Clang (`2026-07-clang-release-notes`).**

If an implicit enumerator would overflow the previous enumerator's `_BitInt` type, Clang now uses a suitably sized standard integer type. For example, in `enum { last = (unsigned _BitInt(32))4294967295ULL, next };`, `next` can represent `4294967296ULL`.

### C23 variadic functions without named parameters

**Clang C implementation status.**

Clang 16 supports the C23 form with an ellipsis as the entire parameter list and `va_start` with only the `va_list` argument.

```c
#include <stdarg.h>

int read_first(...) {
    va_list ap;
    va_start(ap);
    int value = va_arg(ap, int);
    va_end(ap);
    return value;
}
```

### C23 function effect attributes

**Clang C implementation status.**

Clang's C23 implementation lacks the `[[unsequenced]]` and `[[reproducible]]` function attributes.

### Integer type limits in C

**GCC (`gcc-16.1`).**

Use the GNU C operators `_Maxof` and `_Minof` to get an integer type's bounds, including through a typedef.

```c
typedef unsigned int counter_t;
counter_t counter_max(void) { return _Maxof(counter_t); }
counter_t counter_min(void) { return _Minof(counter_t); }
```

## Complex arithmetic and floating-point conformance

### Incrementing and decrementing complex values

**Clang C implementation status.**

Clang supports the C2y `++` and `--` operators on complex values. They change the real component by one and preserve the imaginary component.

```c
double _Complex advance(double _Complex z) {
    return ++z;
}
```

### Complex arithmetic in MSVC-style builds

**Clang C implementation status.**

Complex arithmetic can require runtime helpers such as `__divsc3`. Supply compiler-rt explicitly when an MSVC-style Clang build needs those helpers.

### Annex F feature detection

**Clang C implementation status.**

C library headers can define `__STDC_IEC_559__` in a Clang build despite gaps in Annex F support. Check the target's exception behavior when it matters, especially for arithmetic constant expressions and 32-bit x86 without SSE2.

## C extension diagnostics and statement expressions

### C2y compatibility diagnostics

**Clang (`clang-20.1`).**

In C modes, `i` and `j` imaginary suffixes and `case lo ... hi:` ranges are treated as C2y features, so `-Wgnu-imaginary-constant` and `-Wgnu-case-range` have no effect there. C2y mode also stops issuing `-Wgnu-empty-struct`, and `register void` in a parameter list is now rejected in every C mode.

### C2y diagnostic changes

**Clang (`clang-22.1`).**

C2y mode allows static functions or variables within an `extern inline` function without `-Wstatic-in-inline`. `__COUNTER__` now follows C2y rules, with a pedantic extension warning in other modes and an error after more than 2147483647 expansions.

### GNU statement expression results

**Clang (`clang-22.1`).**

A final empty statement gives a GNU statement expression type `void`. Remove the trailing empty statement from `({ 1;; })` to use the result, as in `int value = ({ 1; });`.
