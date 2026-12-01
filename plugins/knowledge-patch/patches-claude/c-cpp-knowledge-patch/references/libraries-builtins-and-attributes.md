# Libraries, builtins, and attributes

## Standard-library headers and iterator requirements

### libstdc++ header dependencies

**GCC (`gcc-15.1-porting`).**

libstdc++ exposes fewer declarations through indirect includes. Add `<stdint.h>` for global fixed-width integer typedefs such as `int32_t`, `<cstdint>` for `std::int32_t` and related typedefs, and `<ostream>` for `std::endl` and `std::flush`.

### Deprecated C++ compatibility headers

**GCC (`gcc-15.1-porting`).**

libstdc++ now warns on `<cstdbool>`, `<cstdalign>`, `<ccomplex>`, and `<ctgmath>`. Remove `<cstdbool>` and `<cstdalign>` from modern C++ code, replace `<ccomplex>` with `<complex>`, and replace `<ctgmath>` with `<cmath>` or `<complex>` as needed.

### C++20 iterator concepts in `std::vector` construction

**GCC (`gcc-15.1-porting`).**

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

## Standard-library facilities and behavioral changes

### Detecting virtual base classes

**GCC (`gcc-15.1`).**

The experimental C++26 library provides `std::is_virtual_base_of` in `<type_traits>`.

```cpp
#include <type_traits>
struct Base {};
struct Derived : virtual Base {};
static_assert(std::is_virtual_base_of<Base, Derived>::value);
```

### Extended integer traits in strict dialects

**GCC (`gcc-16.1`).**

On targets supporting `__int128`, libstdc++ now reports `std::is_integral<__int128>::value` as true in strict ISO C++ modes as well as GNU modes. Trait-based overload selection can change when recompiling.

### Random-number sequence compatibility

**GCC (`gcc-16.1`).**

`std::generate_canonical` uses the P0952R2 algorithm, so seeded runs can produce different results. Define `_GLIBCXX_USE_OLD_GENERATE_CANONICAL` to retain the previous sequence.

### Regular-expression matching stack

**GCC (`gcc-16.1`).**

`std::regex` now uses a heap-based execution stack, so large matches can complete without exhausting the system stack.

### C++23 library availability

**GCC (`gcc-16.1`).**

libstdc++ adds `std::mdspan`, `std::ranges::starts_with` and `ends_with`, `std::ranges::shift_left` and `shift_right`, and `allocate_at_least`.

### C++26 library availability

**GCC (`gcc-16.1`).**

C++26 additions include `std::simd`, `std::inplace_vector`, `std::optional<T&>`, `std::copyable_function`, `std::function_ref`, `std::indirect`, `std::polymorphic`, and `std::owner_equal`. The library also adds `<debugging>`, padded `mdspan` layouts, `std::philox_engine`, and `std::atomic_ref<T>::address()`.

### Consume ordering

**Clang C++ implementation status.**

Use `std::memory_order_acquire` for operations that use consume ordering with Clang. Clang already lowers consume as acquire, and version 24 implements the C++26 deprecation (P3475R2).

## Lifetime and argument contracts

### Lifetime-bound parameters

**Clang (`clang-20.1`).**

Apply `[[clang::lifetimebound]]` to a named parameter, as in `const int& borrow(const int& x [[clang::lifetimebound]]);`. Clang now rejects the attribute on a type, on parameters of a `void`-returning function, and in the member-function position on an explicit-object member function. It also infers the attribute on parameters of `std::span` and `std::string_view` constructors.

### References captured by another parameter

**Clang (`clang-20.1`).**

Use `[[clang::lifetime_capture_by(out)]]` to tell Clang that another parameter can retain a reference to the argument. This lets it diagnose a temporary argument whose lifetime ends while the reference can still be used.

```cpp
struct Holder { const int* ptr; };
void remember(Holder& out, const int& x [[clang::lifetime_capture_by(out)]]) {
    out.ptr = &x;
}
```

### Detecting references that bind to temporaries

**Clang C++ implementation status.**

Clang 19 adds compiler support for the C++23 `std::reference_constructs_from_temporary` and `std::reference_converts_from_temporary` traits. Check `__cpp_lib_reference_from_temporary` for availability in the selected standard library.

### Conditional nonnull parameters

**GCC (`gcc-15.1`).**

`__attribute__((nonnull_if_nonzero(1, 2)))` requires argument 1 to be nonnull when argument 2 is nonzero. For example, declare `void consume(const void *buffer, unsigned size) __attribute__((nonnull_if_nonzero(1, 2)));`.

## Allocation and counted storage

### Initializing a flexible-array count

**Clang (`clang-20.1`).**

`__builtin_counted_by_ref` takes a flexible-array member expression and returns a pointer to its `counted_by` field. Set the count before accessing the array, and use `_Generic` in macros to handle the `void *` result for an unannotated member.

```c
struct buffer { unsigned len; char data[] __attribute__((counted_by(len))); };
void set_buffer_length(struct buffer *b, unsigned n) {
    *__builtin_counted_by_ref(b->data) = n;
}
```

### Counted pointer members in C

**GCC (`gcc-16.1`).**

Apply `counted_by` to a pointer member to associate it with the structure member that stores its element count.

```c
struct samples {
    unsigned count;
    int *values __attribute__((counted_by(count)));
};
```

### Allocation attributes for span-like results

**Clang (`clang-22.1`).**

Apply `malloc_span` to a function returning a span-like structure with either a pointer and an integer size or two pointers. It expresses a malloc-like allocation contract for the returned span.

```c
struct span { char *data; unsigned size; };
__attribute__((malloc_span)) struct span allocate_span(unsigned size);
```

### Type-aware allocation

**Clang (`clang-21.1`).**

Type-aware allocation and deallocation overloads from P2719R5 are available as extensions in every C++ language mode.

## Type queries, pack manipulation, and relocation

### Trivial relocation interfaces and semantics

**Clang (`clang-21.1`).**

Replace deprecated `__is_trivially_relocatable` with `__builtin_is_cpp_trivially_relocatable` for this release’s C++26 support. Use `__builtin_trivially_relocate` to move a trivially relocatable type that is not trivially copyable.

**Clang (`clang-22.1`).**

Remove `trivially_relocable_if_eligible`, `replaceable_if_eligible`, and `__builtin_is_replaceable`. The compiler retains `__builtin_is_cpp_trivially_relocatable` and `__builtin_trivially_relocate` with P2786 semantics and no syntax for explicitly declaring a type relocatable.

### Detecting comparisons synthesized from spaceship

**Clang (`clang-22.1`).**

The `__builtin_lt_synthesizes_from_spaceship`, `__builtin_gt_synthesizes_from_spaceship`, `__builtin_le_synthesizes_from_spaceship`, and `__builtin_ge_synthesizes_from_spaceship` queries let generic code detect which comparisons are synthesized from `<=>` before replacing several comparisons with a single three-way comparison.

### Deduplicating a type pack

**Clang (`clang-22.1`).**

Expand `__builtin_dedup_pack` with `...` to keep the first occurrence of each type. Use it in template argument lists or base specifiers within a template context.

```cpp
template<class... Ts> struct types {};
template<class... Ts>
using unique_types = types<__builtin_dedup_pack<Ts...>...>;
```

### Trivial equality for enum types

**Clang (`2026-07-clang-release-notes`).**

`__is_trivially_equality_comparable(E)` can now return true for an enum. Recheck code that used the trait's result to exclude enum types.

## Attributes for layout, enums, and language interoperation

### Per-structure layout overrides

**Clang (`clang-22.1`).**

On Itanium C++ ABI targets, `[[gnu::gcc_struct]]` requests Itanium layout for an individual structure when Microsoft-compatible layout is active, including with `-mms-bitfields`. For example, declare `struct [[gnu::gcc_struct]] Bits { unsigned value : 3; };`.

### Flag enums in switch statements

**GCC (`gcc-15.1`).**

Mark a bitmask enum with `[[gnu::flag_enum]]` so switch warnings account for combinations of flags. With `enum [[gnu::flag_enum]] Mode { Read = 1, Write = 2 };`, a switch on `Mode` can use `case Read | Write:`.

### Attribute syntax in C++98 mode

**GCC (`gcc-15.1`).**

GCC accepts C++11 attribute syntax in C++98 mode. A codebase shared with newer dialects can use declarations such as `[[noreturn]] void stop();` when compiling with GCC.

### Swift attributes on Objective-C types

**Clang (`clang-20.1`).**

Apply `swift_attr` to a type to expose Swift concurrency information at that position, such as the sendability of a block parameter.

```objc
@interface Service
- (void)handle:(void (^ __attribute__((swift_attr("@Sendable"))))(id))handler;
@end
```

## Thread-safety annotations and analysis

### Scoped capability parameters

**Clang (`clang-20.1`).**

With `-Wthread-safety`, a lock requirement on a scoped guard parameter describes which mutex it manages and the expected lock state at the call. Given an annotated `MutexLocker` class, a mutex `mu`, and a `REQUIRES` macro, declare `void inspect(MutexLocker& guard REQUIRES(mu));`.

### Guarded pointers in thread-safety analysis

**Clang (`clang-21.1`).**

Enable `-Wthread-safety-pointer` explicitly to diagnose passing or returning pointers to guarded variables. The check tracks direct accesses without alias analysis.

### Thread-safety analysis

**Clang (`clang-22.1`).**

`ACQUIRED_BEFORE` and `ACQUIRED_AFTER` now work with stable thread-safety analysis. Enable `-Wthread-safety-beta` for experimental alias analysis of capability pointers.

## Bit rotations and byte reversal

### C2y bit rotations

**Clang (`2026-07-clang-release-notes`).**

The type-specific `<stdbit.h>` functions with prefixes `stdc_rotate_left_` and `stdc_rotate_right_` and suffixes `uc`, `us`, `ui`, `ul`, and `ull` support constant evaluation. For example, `constexpr unsigned int mask = stdc_rotate_left_ui(1u, 3u);` initializes `mask` to 8.

### C2y byte reversal

**Clang (`2026-07-clang-release-notes`).**

`stdc_memreverse8` and `__builtin_stdc_memreverse8` reverse a byte array in place. The `<stdbit.h>` functions `stdc_memreverse8u8`, `stdc_memreverse8u16`, `stdc_memreverse8u32`, and `stdc_memreverse8u64` byte-swap exact-width unsigned values in constant expressions, as in `constexpr uint16_t swapped = stdc_memreverse8u16(0x1234u);`.
