# C++ language and modules

## Language mode, reflection, contracts, and expansion

### Selecting C++2d mode

**Clang C++ implementation status.**

Use `-std=c++2d` to select the draft C++29 language mode.

### Reflection and contracts by compiler

**GCC (`gcc-16.1`).**

Compile with `-std=c++26 -freflection` to use reflection and splicing. The implementation also covers annotations, base-subobject splicing, function parameter reflection, reflection error handling, and `define_static_string`, `define_static_object`, and `define_static_array`.

```cpp
#include <meta>
constexpr auto type = ^^int;
using reflected_int = [:type:];
```

**Clang C++ implementation status.**

Clang's C++2c support still lacks reflection (P2996R13) and contracts (P2900R14).

### C++26 language availability

**GCC (`gcc-16.1`).**

Implementation includes contracts, expansion statements, structured-binding packs, `constexpr` exceptions and virtual inheritance, and erroneous behavior for uninitialized reads. Support for `constexpr` structured bindings is partial.

### Expansion statements

**Clang C++ implementation status.**

Clang 23 supports enumerating and destructuring expansion statements. The iterating form over a constexpr range still produces a diagnostic during expansion. An enumerating form can use `template for (auto x : {1, 'a'}) { (void)x; }`.

### Conditional noexcept in compound requirements

**Clang C++ implementation status.**

Clang's C++2d implementation lacks P3822R2. When a concept needs to require a non-throwing expression only under some conditions, express that condition separately using a nested requirement.

## Initialization, constant evaluation, and object lifetime

### Same-type list initialization

**Clang (`clang-20.1`).**

For a prvalue `e` of class type `T`, `T{e}` now tries initializer-list overload resolution and calls the selected initializer-list constructor if that succeeds. When the class has no initializer-list constructor, guaranteed copy elision applies.

### Constant evaluation of string-literal identity

**Clang (`clang-20.1`).**

Given `constexpr const char *f() { return "hello"; }`, `constexpr bool same = f() == f();` is ill-formed because the calls evaluate the literal separately. Comparing pointers to literals that cannot overlap, such as `"hello"` and `"world"`, can now yield constant false.

### Out-of-range enum constants

**Clang (`clang-21.1`).**

An out-of-range conversion such as `const E x = (E)-1;` no longer qualifies as a constant expression. For Boost `numeric_conversion`, the affected code was fixed in Boost 1.81.

### Deleting incomplete types in C++26

**GCC (`gcc-15.1`).**

A `delete` expression is ill-formed if the pointed-to type is incomplete at that point. For an owning class that forward-declares its implementation type, define the destructor where the implementation type is complete.

### References returned through temporary conversions

**Clang standards status.**

Clang 19 implements the C++26 rule that rejects binding a returned reference to a temporary, including one created by an implicit conversion. Return a `double` by value when converting an `int` argument, since `const double& as_double(const int& n) { return n; }` binds to a temporary.

### Constant-evaluated placement new

**Clang standards status.**

Clang 20 supports C++26 placement new in constant evaluation. For example, it can replace an object of the same type whose lifetime began in that evaluation.

```cpp
#include <new>

constexpr int construct() {
    int value = 0;
    return *::new (&value) int(42);
}
static_assert(construct() == 42);
```

### Unknown references in constant expressions

**Clang C++ implementation status.**

Clang 20 implements P2280R4. Given a function parameter `int (&a)[3]` and a helper `template<class T, unsigned N> constexpr unsigned count(T (&)[N]) { return N; }`, `static_assert(count(a) == 3);` can use the array bound without reading the referenced object.

### Range-for temporary lifetime

**Clang C++ implementation status.**

Clang 20 implements C++23 lifetime extension for temporaries in the range initializer. For example, `for (int x : make_owner().items())` keeps the temporary owner alive if `items()` returns a reference to its member. On older versions, put the owner in the loop's init-statement.

### Constexpr virtual inheritance

**Clang C++ implementation status.**

Clang 24 permits constructing classes with virtual bases during constant evaluation.

```cpp
struct Base { int value = 42; };
struct Derived : virtual Base {};
static_assert(Derived{}.value == 42);
```

### C++26 constant evaluation and initialization

**Clang C++ implementation status.**

Clang's C++2c support lacks exceptions in constant evaluation (P3068R6), the trivial-union and union lifetime changes (P3074R7 and P3726R2), and the erroneous-behavior rules for uninitialized reads (P2795R5). Keep explicit initialization and lifetime management when targeting Clang for code that would rely on those changes.

### Constexpr math and explicit lifetime management

**Clang C++ implementation status.**

Clang's C++23 status lists the `constexpr` math changes in P0533R9 and explicit lifetime management in P2590R2 as unsupported. Check the selected standard library and compiler before relying on constant evaluation in `<cmath>` or on `std::start_lifetime_as`.

## Structured bindings

### Constant structured bindings by decomposition kind

**Clang (`clang-22.1`).**

C++26 mode accepts constexpr structured bindings for arrays and aggregates, as in `constexpr auto [x, y] = Point{1, 2};` for `struct Point { int x, y; };`. Tuple-like decomposition and references to constexpr remain unsupported.

**Clang (`2026-07-clang-release-notes`).**

C++26 mode now supports `constexpr` and `constinit` on structured bindings that use tuple-like decomposition.

```cpp
#include <utility>

constexpr auto [x, y] = std::pair{1, 2};
static_assert(x + y == 3);
constinit auto [low, high] = std::pair{1, 2};
```

### Structured bindings as conditions

**Clang C++ implementation status.**

Clang 21 supports a structured binding as the condition itself. For a type with decomposable members and an explicit conversion to `bool`, `if (auto [value, ok] = get_result()) { use(value); }` tests the underlying result object and makes its bindings available in the branch.

### Structured binding packs

**Clang C++ implementation status.**

Clang 21 supports a pack within a structured binding in a template. For example, `template<class T> auto rest_size(T (&a)[3]) { auto [head, ...tail] = a; return sizeof...(tail); }` returns two.

### Prvalue initializers for structured bindings

**Clang (`2026-07-clang-release-notes`).**

Under CWG3135, a tuple-like structured binding uses a non-reference type for the backing variable when its element initializer is a prvalue.

## Template lookup, deduction, constraints, and specialization

### Template lookup diagnostics during parsing

**GCC (`gcc-15.1`).**

Invalid qualified lookup into the current instantiation can fail before the template is used. For example, `template<class T> struct A { void f() { A<T>::missing(); } };` is diagnosed during parsing.

### Exact non-template overload matches

**Clang (`clang-21.1`).**

When a non-template candidate requires only identity conversions, Clang skips instantiation of template candidates in the overload set. Diagnostics from those instantiations disappear, so a call can compile where it previously failed during overload resolution.

### Pack indexing and mangling limits

**Clang (`2026-07-clang-release-notes`).**

Itanium ABI mangling now supports some uses of C++26 pack indexing. Declarations that require mangling a partially substituted pack remain unsupported.

**Clang C++ implementation status.**

Clang 24 partially implements P3670R4, which permits indexing a pack of template names. Keep indexed template names out of dependent signatures that require mangling, since the mangling for this construct is still missing.

### Ordering constraints with folds

**Clang C++ implementation status.**

Clang 19 implements C++26 constraint ordering for folds. Given a `Copyable` concept that refines `Movable`, an overload requiring `(Copyable<Ts> && ...)` can be preferred over one requiring `(Movable<Ts> && ...)`.

### Concept and variable-template template parameters

**Clang C++ implementation status.**

Clang lacks the C++26 support for taking concepts or variable templates as template arguments (P2841R7). Use a class template as a carrier when a template interface needs to pass such a predicate.

### Deduction from inherited constructors

**Clang C++ implementation status.**

Clang lacks C++23 class template argument deduction from inherited constructors (P2582R1). Supply explicit template arguments or write a deduction guide for the derived class.

### Alias-template deduction and feature detection

**Clang C++ implementation status.**

Clang 19 begins supporting class template argument deduction through alias templates, while `__cpp_deduction_guides` still reports the older level. Use a compile probe for the alias form you need.

### Reference template arguments

**Clang C++ implementation status.**

Clang 18 implements part of C++20's generalized non-type template argument rules. Reference arguments naming instantiation-dependent objects or subobjects declared in a template can still fail even when their types and values are non-dependent.

### Variadic friends

**Clang standards status.**

Clang 20 implements C++26 friend packs, which let a class grant friendship to every type in a template parameter pack.

```cpp
template<class... Ts>
struct Access {
    friend Ts...;
};
```

### Deduction through template template parameters

**Clang standards status.**

Spell out template arguments when constructing a class named by a template template parameter, as in `Box<int>{value}`. Clang still lacks P3865R3 deduction for `Box{value}` in this context.

### Abbreviated function templates before C++20

**Clang (`2026-07-clang-release-notes`).**

Clang now accepts `auto` parameters as an extension in every C++ language mode. For example, `int twice(auto value) { return value + value; }` can be declared in C++17 mode.

### Explicit instantiation and specialization of generic lambdas

**Clang (`2026-07-clang-release-notes`).**

Clang now applies CWG1780 to generic lambdas' call operators. Use a named class with a templated `operator()` if you need to explicitly instantiate or specialize the call operator.

### Dependent conversion operators

**Clang (`2026-07-clang-release-notes`).**

CWG2413 allows omitting `typename` before a dependent template name in a conversion operator.

```cpp
template<class T>
struct Converter {
    operator T::template result<int>() const;
};
```

### Member specializations in class scope

**Clang (`2026-07-clang-release-notes`).**

Explicit member specializations can now be declared inside the enclosing class, as in `struct Traits { template<class T> struct Value; template<> struct Value<int>; };`. CWG727 support remains partial.

## Operators, variadic declarations, and coroutines

### Direct array comparisons

**Clang standards status.**

Clang 20 implements the C++26 removal of direct comparisons between arrays. Use `std::ranges::equal(a, b)` for element-wise equality or `std::data(a) == std::data(b)` for pointer equality.

### Commas before C-style variadic ellipses

**Clang standards status.**

Clang 20 implements the C++26 deprecation of omitting the comma before a C-style variadic ellipsis. Declare a variadic function as `void log(const char*, ...);`.

### Defaulted postfix operators

**Clang standards status.**

Provide a body for postfix `operator++(int)` and `operator--(int)` when targeting Clang. Its C++2d implementation still lacks defaulting them under P3668R4.

### Windows coroutine support

**Clang C++ implementation status.**

Clang still has coroutine stability and ABI limitations on Windows. On 32-bit x86 Windows, coroutine use emits a warning and `__cpp_impl_coroutine` is undefined.

### Coroutine promise return hooks

**Clang standards status.**

Give a Clang coroutine promise type either `return_value` or `return_void`. Clang's C++2d implementation still lacks the P3950R1 change that permits both on one promise type.

## Assembly strings, Unicode, and extended types

### Constant-expression GNU assembly strings and constraints

**GCC (`gcc-15.1`).**

A parenthesized constant-expression string can supply an extended assembly constraint. For example, use a `constexpr std::string_view` in C++17 or later.

```cpp
#include <string_view>
void example() {
    constexpr std::string_view immediate = "i";
    asm volatile ("" : : (immediate) (0));
}
```

**Clang (`clang-21.1`).**

Clang accepts parenthesized constant expressions for the GNU `asm` template and clobber strings.

```cpp
#include <string_view>
void example() {
    asm((std::string_view("nop")) ::: (std::string_view("memory")));
}
```

### Unicode identifiers and named character escapes

**Clang C++ implementation status.**

Clang 14 accepts UAX 31 identifiers and leaves NFC validation to other tools. Clang 23 implements the additional named escapes from P3733R1, and Clang 24 implements the identifier changes from P3658R1.

**Clang (`2026-07-clang-release-notes`).**

The P3733R1 additions to named universal character escapes also apply in earlier C++ modes as a defect report.

### UTF-8 literals in byte arrays

**Clang standards status.**

Clang 16 implements the C++ `char8_t` defect report that allows a UTF-8 literal to initialize a `char` or `unsigned char` array, as in `unsigned char bytes[] = u8"ok";`.

### C++23 extended floating-point types

**Clang standards status.**

Clang's C++23 implementation lacks the extended floating-point type rules in P1467R9. Check the target and standard library before relying on optional `<stdfloat>` types such as `std::float16_t` and their overload-resolution rules.

## Module builds and interface restrictions

### Reduced BMIs for C++20 modules

**Clang (`clang-22.1`).**

Reduced BMI mode is now the default. Check that two-phase builds support reduced BMIs when compiling module interfaces to object files.

### Building standard-library modules from the driver

**GCC (`gcc-16.1`).**

With experimental C++20 modules enabled, `g++ -std=c++20 -fmodules --compile-std-module -c main.cc` builds the `<bits/stdc++.h>` header unit and the `std` and `std.compat` modules before compiling `main.cc`. Once the header unit exists, importable standard header includes can be translated to imports.

### C++20 module dependency discovery

**Clang (`2026-07-clang-release-notes`).**

C++20 module builds can use the dependency-discovery rules from P1857R3 starting with Clang 23.

### Preprocessing module declarations

**Clang C++ implementation status.**

Clang 21 permits `#line` before a module declaration, as needed in generated module sources. Clang 23 implements the restrictions from P3034R1, so spell module declarations directly in the source and keep macros out of their names.

### The module attachment of main

**Clang C++ implementation status.**

Clang 21 implements P3618R0, which attaches `main` to the global module even if its definition appears in the purview of a named module.

### Module interfaces and translation-unit-local entities

**Clang C++ implementation status.**

Clang's C++20 modules support implements only part of P1815R2. Keep translation-unit-local entities out of exported interfaces, and check the importing translation unit when adopting modules.

## Embedded resource offsets

### Starting offsets for embedded files

**Clang C++ implementation status.**

Prepare a sliced resource as a build input when a `#embed` directive needs to start partway through a file. Clang's C++2d implementation lacks the standard `offset` parameter from P3540R3.
