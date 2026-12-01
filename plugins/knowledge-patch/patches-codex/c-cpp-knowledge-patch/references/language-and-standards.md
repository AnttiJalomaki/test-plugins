# Language and Standards

## Selecting C and C++ language modes

### C23 inferred declarations

**Source: standards-status.**

Clang 18 is the first release that supports both the `-std=c23` spelling and C23 type inference for object declarations such as `auto count = 3;`. Older releases offer the draft mode under `-std=c2x`.

### C23 mode selectors

**Source: clang-21.1.**

Use `-std=iso9899:2024` with `clang` or `/std:clatest` with `clang-cl` to select C23.

### Selecting C2y mode

**Source: c-and-c-clang-c-status-current.**

Use `-std=c2y` with Clang 19 or later.

### Selecting C++2d mode

**Source: c-and-c-clang-cxx-status-current.**

Use `-std=c++2d` to select the draft C++29 language mode.

## C declarations, types, and initialization

### C23 constant objects and struct members

**Source: standards-status.**

Clang 19 adds C23 `constexpr` object definitions. For example, `constexpr int slots = 4;` lets a subsequent `int table[slots];` use a constant array bound.

**Source: 2026-07-clang-release-notes.**

C23 constant expressions can read a `constexpr` struct's members through `.`.

```c
struct Limits { int slots; };
constexpr struct Limits limits = {4};
static_assert(limits.slots == 4);
```

### Qualified C23 type inference

**Source: 2026-07-clang-release-notes.**

C23 `auto` inference now applies `restrict` and `_Atomic` to the inferred type. For example, `auto restrict p = &value;` declares a restrict-qualified pointer, and `_Atomic auto count = 0;` declares an atomic `int`.

### Named and anonymous C23 tag compatibility

**Source: clang-21.1.**

C23 mode accepts structurally equivalent tag definitions within the same translation unit when the tag kind, name, and members agree. A complete tag defined in a parameter declaration now avoids `-Wvisibility` in C23.

**Source: clang-22.1.**

Separate definitions of unnamed tag types with identical members in the same translation unit are now treated as distinct types for compatibility checks.

### Fixed underlying types for enums

**Source: c-and-c-clang-c-status-current.**

Clang 20 supports C23 declarations such as `enum color : unsigned char { red, green };`. The C2y proposal for bit-precise enum types (N3705) is unsupported.

### C23 enumerators after bit-precise values

**Source: 2026-07-clang-release-notes.**

If an implicit enumerator would overflow the previous enumerator's `_BitInt` type, Clang now uses a suitably sized standard integer type. For example, in `enum { last = (unsigned _BitInt(32))4294967295ULL, next };`, `next` can represent `4294967296ULL`.

### C23 variadic functions without named parameters

**Source: c-and-c-clang-c-status-current.**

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

### Compound literals: storage classes and variable bounds

**Source: c-and-c-clang-c-status-current.**

Use a named static object when a block-scope initializer needs static storage duration. Clang's C23 implementation lacks storage-class specifiers inside compound literals such as `(static int){42}`.

**Source: gcc-16.1.**

GNU C accepts an empty initializer for a compound literal with a run-time array bound.

```c
int first_zero(unsigned n) {
    return n ? ((int[n]){})[0] : 0;
}
```

### C23 function effect attributes

**Source: c-and-c-clang-c-status-current.**

Clang's C23 implementation lacks the `[[unsequenced]]` and `[[reproducible]]` function attributes.

### Noncapturing nested functions

**Source: gcc-16.1.**

GNU C guarantees that taking the address of a nested function that captures nothing from the enclosing scope requires no run-time trampoline.

## C expressions and control flow

### Type operands in generic selections

**Source: gcc-15.1.**

Use `-std=c2y` or `-std=gnu2y` to pass a type directly to `_Generic`, as in `static_assert(_Generic(int, int: 1, default: 0));`.

**Source: c-and-c-clang-c-status-current.**

Clang supports a type operand in `_Generic` starting with version 17, before the C2y mode flag was available.

### Static assertions and array types in generic selections

**Source: gcc-16.1.**

C2Y mode supports static assertions in expressions and accepts arrays of unspecified bound and variably modified array types in `_Generic` associations.

**Source: c-and-c-clang-c-status-current.**

Clang's C2y implementation lacks the multidimensional-array matching rules in N3348.

**Source: c-and-c-clang-c-status-current.**

Keep `static_assert` in declaration contexts when targeting Clang. Its C2y implementation lacks the expression form from N3715.

### Named loops

**Source: gcc-15.1.**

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

**Source: c-and-c-clang-c-status-current.**

Clang implements C2y named loops starting with version 22.

### Declarations in if conditions

**Source: gcc-15.1.**

An `if` can declare a variable for use in its condition and branches. For example, inside a function taking `int n`, use `if (int value = n; value > 0) return value;`.

**Source: c-and-c-clang-c-status-current.**

Clang implements the C2y initializer declaration in an `if` starting with version 24.

### C2Y alignment of incomplete arrays

**Source: gcc-15.1.**

In C2Y mode, `alignof(int[])` gives the alignment of the element type even though the array bound is unspecified.

### C2Y delimited escapes

**Source: gcc-15.1.**

Use braces to delimit the digits in an escape sequence. In `"\x{41}B"`, the escape ends at `}`, so `B` is a separate character.

### C2Y zero-length operations on null pointers

**Source: gcc-15.1.**

C2Y permits zero-length operations on null pointers. For example, adding zero to a null pointer as in `(char *)0 + 0` yields a null pointer.

### Incrementing and decrementing complex values

**Source: c-and-c-clang-c-status-current.**

Clang supports the C2y `++` and `--` operators on complex values. They change the real component by one and preserve the imaginary component.

```c
double _Complex advance(double _Complex z) {
    return ++z;
}
```

### C2y subscripting without array decay

**Source: c-and-c-clang-c-status-current.**

Clang still applies array-to-pointer decay for ordinary array subscripting. Its C2y implementation lacks the decay-free subscripting rules in N3517.

### Qualified arrays in C23 conditional expressions

**Source: c-and-c-clang-c-status-current.**

Clang can compute the wrong result type for `?:` on pointers to differently qualified arrays. Convert both operands to the intended common pointer type before the conditional expression.

### Lifetime of temporary C aggregates

**Source: c-and-c-clang-c-status-current.**

Clang 21 implements the C11 temporary lifetime through the end of the enclosing full expression. A function called in that expression can read through a pointer to an array member of a struct returned by value.

### Experimental C defer

**Source: clang-22.1.**

Pass `-fdefer-ts` in C mode to enable the draft `defer` facility from WG14 N3734. Its specification can still change.

## Array counts, literals, and embedded resources

### Array element counts in C

**Source: clang-21.1.**

Use `_Countof` in C2y or as an extension in older C modes. Check availability with `__has_feature(c_countof)` or `__has_extension(c_countof)`, and include `<stdcountof.h>` for the `countof` macro.

```c
#include <stdcountof.h>
int values[4];
_Static_assert(countof(values) == 4, "array element count");
```

### Explicit octal literals

**Source: clang-21.1.**

Write `0o52` or `0O52` for octal 52. Clang accepts both spellings in C2y and as extensions in earlier C modes and in C++.

### Resource embedding and dependency scans

**Source: standards-status.**

Require Clang 19 or later for C23 builds that use `#embed`.

**Source: clang-22.1.**

Use `-MG` during dependency scanning to defer missing-file errors from `#embed`, for example when scanning before the build generates the embedded input.

**Source: c-and-c-clang-cxx-status-current.**

Prepare a sliced resource as a build input when a `#embed` directive needs to start partway through a file. Clang's C++2d implementation lacks the standard `offset` parameter from P3540R3.

## C++ reflection, contracts, and implementation gaps

### C++26 reflection

**Source: gcc-16.1.**

Compile with `-std=c++26 -freflection` to use reflection and splicing. The implementation also covers annotations, base-subobject splicing, function parameter reflection, reflection error handling, and `define_static_string`, `define_static_object`, and `define_static_array`.

```cpp
#include <meta>
constexpr auto type = ^^int;
using reflected_int = [:type:];
```

### C++26 language availability

**Source: gcc-16.1.**

Implementation includes contracts, expansion statements, structured-binding packs, `constexpr` exceptions and virtual inheritance, and erroneous behavior for uninitialized reads. Support for `constexpr` structured bindings is partial.

### C++26 reflection and contracts

**Source: c-and-c-clang-cxx-status-current.**

Clang's C++2c support still lacks reflection (P2996R13) and contracts (P2900R14).

### C++26 constant evaluation and initialization

**Source: c-and-c-clang-cxx-status-current.**

Clang's C++2c support lacks exceptions in constant evaluation (P3068R6), the trivial-union and union lifetime changes (P3074R7 and P3726R2), and the erroneous-behavior rules for uninitialized reads (P2795R5). Keep explicit initialization and lifetime management when targeting Clang for code that would rely on those changes.

### Defaulted postfix operators

**Source: standards-status.**

Provide a body for postfix `operator++(int)` and `operator--(int)` when targeting Clang. Its C++2d implementation still lacks defaulting them under P3668R4.

### Coroutine promise return hooks

**Source: standards-status.**

Give a Clang coroutine promise type either `return_value` or `return_void`. Clang's C++2d implementation still lacks the P3950R1 change that permits both on one promise type.

## C++ initialization and constant evaluation

### Constant evaluation of string-literal identity

**Source: clang-20.1.**

Given `constexpr const char *f() { return "hello"; }`, `constexpr bool same = f() == f();` is ill-formed because the calls evaluate the literal separately. Comparing pointers to literals that cannot overlap, such as `"hello"` and `"world"`, can now yield constant false.

### Same-type list initialization

**Source: clang-20.1.**

For a prvalue `e` of class type `T`, `T{e}` now tries initializer-list overload resolution and calls the selected initializer-list constructor if that succeeds. When the class has no initializer-list constructor, guaranteed copy elision applies.

### Constant structured bindings

**Source: clang-22.1.**

C++26 mode accepts constexpr structured bindings for arrays and aggregates, as in `constexpr auto [x, y] = Point{1, 2};` for `struct Point { int x, y; };`. Tuple-like decomposition and references to constexpr remain unsupported.

**Source: 2026-07-clang-release-notes.**

C++26 mode now supports `constexpr` and `constinit` on structured bindings that use tuple-like decomposition.

```cpp
#include <utility>

constexpr auto [x, y] = std::pair{1, 2};
static_assert(x + y == 3);
constinit auto [low, high] = std::pair{1, 2};
```

### Prvalue initializers for structured bindings

**Source: 2026-07-clang-release-notes.**

Under CWG3135, a tuple-like structured binding uses a non-reference type for the backing variable when its element initializer is a prvalue.

### Constexpr virtual inheritance

**Source: c-and-c-clang-cxx-status-current.**

Clang 24 permits constructing classes with virtual bases during constant evaluation.

```cpp
struct Base { int value = 42; };
struct Derived : virtual Base {};
static_assert(Derived{}.value == 42);
```

### Unknown references in constant expressions

**Source: c-and-c-clang-cxx-status-current.**

Clang 20 implements P2280R4. Given a function parameter `int (&a)[3]` and a helper `template<class T, unsigned N> constexpr unsigned count(T (&)[N]) { return N; }`, `static_assert(count(a) == 3);` can use the array bound without reading the referenced object.

### Constant-evaluated placement new

**Source: standards-status.**

Clang 20 supports C++26 placement new in constant evaluation. For example, it can replace an object of the same type whose lifetime began in that evaluation.

```cpp
#include <new>

constexpr int construct() {
    int value = 0;
    return *::new (&value) int(42);
}
static_assert(construct() == 42);
```

### Range-for temporary lifetime

**Source: c-and-c-clang-cxx-status-current.**

Clang 20 implements C++23 lifetime extension for temporaries in the range initializer. For example, `for (int x : make_owner().items())` keeps the temporary owner alive if `items()` returns a reference to its member. On older versions, put the owner in the loop's init-statement.

### Constexpr evaluation limit

**Source: clang-22.1.**

Pass `-fconstexpr-steps=0` to disable the constexpr step limit.

## C++ templates, constraints, and bindings

### Structured bindings as conditions

**Source: c-and-c-clang-cxx-status-current.**

Clang 21 supports a structured binding as the condition itself. For a type with decomposable members and an explicit conversion to `bool`, `if (auto [value, ok] = get_result()) { use(value); }` tests the underlying result object and makes its bindings available in the branch.

### Structured binding packs

**Source: c-and-c-clang-cxx-status-current.**

Clang 21 supports a pack within a structured binding in a template. For example, `template<class T> auto rest_size(T (&a)[3]) { auto [head, ...tail] = a; return sizeof...(tail); }` returns two.

### Variadic friends

**Source: standards-status.**

Clang 20 implements C++26 friend packs, which let a class grant friendship to every type in a template parameter pack.

```cpp
template<class... Ts>
struct Access {
    friend Ts...;
};
```

### Indexing a pack of templates

**Source: c-and-c-clang-cxx-status-current.**

Clang 24 partially implements P3670R4, which permits indexing a pack of template names. Keep indexed template names out of dependent signatures that require mangling, since the mangling for this construct is still missing.

### Ordering constraints with folds

**Source: c-and-c-clang-cxx-status-current.**

Clang 19 implements C++26 constraint ordering for folds. Given a `Copyable` concept that refines `Movable`, an overload requiring `(Copyable<Ts> && ...)` can be preferred over one requiring `(Movable<Ts> && ...)`.

### Conditional noexcept in compound requirements

**Source: c-and-c-clang-cxx-status-current.**

Clang's C++2d implementation lacks P3822R2. When a concept needs to require a non-throwing expression only under some conditions, express that condition separately using a nested requirement.

### Concept and variable-template template parameters

**Source: c-and-c-clang-cxx-status-current.**

Clang lacks the C++26 support for taking concepts or variable templates as template arguments (P2841R7). Use a class template as a carrier when a template interface needs to pass such a predicate.

### Deduction from inherited constructors

**Source: c-and-c-clang-cxx-status-current.**

Clang lacks C++23 class template argument deduction from inherited constructors (P2582R1). Supply explicit template arguments or write a deduction guide for the derived class.

### Deduction through template template parameters

**Source: standards-status.**

Spell out template arguments when constructing a class named by a template template parameter, as in `Box<int>{value}`. Clang still lacks P3865R3 deduction for `Box{value}` in this context.

### Alias-template deduction and feature detection

**Source: c-and-c-clang-cxx-status-current.**

Clang 19 begins supporting class template argument deduction through alias templates, while `__cpp_deduction_guides` still reports the older level. Use a compile probe for the alias form you need.

### Reference template arguments

**Source: c-and-c-clang-cxx-status-current.**

Clang 18 implements part of C++20's generalized non-type template argument rules. Reference arguments naming instantiation-dependent objects or subobjects declared in a template can still fail even when their types and values are non-dependent.

### Exact non-template overload matches

**Source: clang-21.1.**

When a non-template candidate requires only identity conversions, Clang skips instantiation of template candidates in the overload set. Diagnostics from those instantiations disappear, so a call can compile where it previously failed during overload resolution.

### Template lookup diagnostics during parsing

**Source: gcc-15.1.**

Invalid qualified lookup into the current instantiation can fail before the template is used. For example, `template<class T> struct A { void f() { A<T>::missing(); } };` is diagnosed during parsing.

### Abbreviated function templates before C++20

**Source: 2026-07-clang-release-notes.**

Clang now accepts `auto` parameters as an extension in every C++ language mode. For example, `int twice(auto value) { return value + value; }` can be declared in C++17 mode.

### Explicit instantiation and specialization of generic lambdas

**Source: 2026-07-clang-release-notes.**

Clang now applies CWG1780 to generic lambdas' call operators. Use a named class with a templated `operator()` if you need to explicitly instantiate or specialize the call operator.

### Dependent conversion operators

**Source: 2026-07-clang-release-notes.**

CWG2413 allows omitting `typename` before a dependent template name in a conversion operator.

```cpp
template<class T>
struct Converter {
    operator T::template result<int>() const;
};
```

### Member specializations in class scope

**Source: 2026-07-clang-release-notes.**

Explicit member specializations can now be declared inside the enclosing class, as in `struct Traits { template<class T> struct Value; template<> struct Value<int>; };`. CWG727 support remains partial.

### Expansion statements

**Source: c-and-c-clang-cxx-status-current.**

Clang 23 supports enumerating and destructuring expansion statements. The iterating form over a constexpr range still produces a diagnostic during expansion. An enumerating form can use `template for (auto x : {1, 'a'}) { (void)x; }`.

## C++ attributes, identifiers, and character literals

### Attribute syntax in C++98 mode

**Source: gcc-15.1.**

GCC accepts C++11 attribute syntax in C++98 mode. A codebase shared with newer dialects can use declarations such as `[[noreturn]] void stop();` when compiling with GCC.

### Unicode identifiers and named character escapes

**Source: c-and-c-clang-cxx-status-current.**

Clang 14 accepts UAX 31 identifiers and leaves NFC validation to other tools. Clang 23 implements the additional named escapes from P3733R1, and Clang 24 implements the identifier changes from P3658R1.

**Source: 2026-07-clang-release-notes.**

The P3733R1 additions to named universal character escapes also apply in earlier C++ modes as a defect report.

### UTF-8 literals in byte arrays

**Source: standards-status.**

Clang 16 implements the C++ `char8_t` defect report that allows a UTF-8 literal to initialize a `char` or `unsigned char` array, as in `unsigned char bytes[] = u8"ok";`.
