# Language and Compiler Features

## API compatibility

### Ref return compatibility

*Source: `net-and-c-dotnet-breaking-changes-current`.*

An ordinary nonvirtual method can change a `ref readonly` return to `ref` compatibly. Changing a virtual or interface method from `ref readonly` to `ref` is breaking, as is changing any writable `ref` return to `ref readonly`.

### Ref readonly parameter compatibility

*Source: `net-and-c-dotnet-breaking-changes-current`.*

Changing a `ref` parameter to `ref readonly` preserves explicit `ref` calls. Changing an `in` parameter to `ref readonly` can break builds that treat warnings as errors because callers that omitted `in` now get a warning.

### Added fields in public-field-only structs

*Source: `net-and-c-dotnet-breaking-changes-current`.*

Adding any instance field to a struct with only public fields or no fields can break callers that initialize a local field by field. Already compiled callers using `[SkipLocalsInit]` can leave the added field uninitialized, so initialize the whole local with `default` before assigning individual fields.

### Moving optional defaults to a new overload

*Source: `net-and-c-dotnet-breaking-changes-current`.*

When adding an overload, you can move the existing default to the new overload to avoid ambiguity. For example, evolve `M(int a = 1)` into `M(int a)` and `M(int a = 1, int b = 2)` so `M()` still compiles and existing binaries keep their original target.

### Union case compatibility

*Source: `net-and-c-dotnet-breaking-changes-current`.*

Adding a union case makes switches that covered all the original cases non-exhaustive and can make existing compiled switch expressions throw on the new value. Removing a case removes its constructor, breaking callers that use it.

### Extension method migration

*Source: `net-and-c-dotnet-breaking-changes-current`.*

Moving a C# 14 extension method from a `this` parameter declaration into an `extension` block preserves source and binary compatibility when the callable signature stays the same.

## Span receivers, parameters, and declarations

### Span extension method receivers

*Source: `10.0-guides`.*

C# 14 can infer `T` and convert an array to `ReadOnlySpan<T>` when binding a span extension method. The new conversions can also change which overload an existing call selects.

```csharp
int first = new[] { 42 }.FirstItem();

static class SpanExtensions
{
    public static T FirstItem<T>(this System.ReadOnlySpan<T> items) => items[0];
}
```

### Modifiers on inferred lambda parameters

*Source: `10.0-guides`.*

Lambda parameters with inferred types can use `scoped`, `ref`, `in`, `out`, or `ref readonly`. Use explicitly typed parameters for a lambda with `params`.

```csharp
TryParse<int> parse = (text, out value) => int.TryParse(text, out value);
delegate bool TryParse<T>(string text, out T value);
```

### Partial constructors and events

*Source: `10.0-guides`.*

Each partial instance constructor or event requires one defining declaration and one implementing declaration. Put any `this(...)` or `base(...)` initializer on the implementing constructor, and pair a field-like event declaration with an implementation that defines both `add` and `remove`.

```csharp
partial class Counter
{
    public partial Counter();
    public partial event System.Action Changed;
}

partial class Counter
{
    private System.Action? _changed;
    public int Value { get; }
    public partial Counter() : this(0) { }
    private Counter(int value) => Value = value;

    public partial event System.Action Changed
    {
        add => _changed += value;
        remove => _changed -= value;
    }
}
```

### Visual Basic runtime API compatibility

*Source: `10.0`.*

The Visual Basic compiler enforces the `unmanaged` constraint from referenced APIs and honors `OverloadResolutionPriorityAttribute` when selecting an overload.

## Collections, types, and control flow

### Collection expression arguments

> **Prerelease (`net-and-c-csharp-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-csharp-whats-new-current`.*

Put `with(...)` first in a collection expression to pass arguments to its target type's constructor or factory method. For example, a set can receive its comparer inline.

```csharp
HashSet<string> names = [with(StringComparer.OrdinalIgnoreCase), "Ada", "ADA"];
```

### Union types

> **Prerelease (`net-and-c-csharp-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-csharp-whats-new-current`.*

Declare the case types with `union` and assign a case value through its implicit conversion. A `switch` expression can cover the union by matching each case type, and the runtime exposes `UnionAttribute` and `IUnion` starting in .NET 11 Preview 5.

```csharp
Pet pet = new Dog("Rex");
string name = pet switch
{
    Cat cat => cat.Name,
    Dog dog => dog.Name,
};

public record class Cat(string Name);
public record class Dog(string Name);
public union Pet(Cat, Dog);
```

### Closed hierarchies

> **Prerelease (`net-and-c-csharp-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-csharp-whats-new-current`.*

A `closed` class is implicitly abstract and permits direct subclasses only in its declaring assembly. To check a `switch` for exhaustiveness through multiple levels of descendants, apply `closed` to each intermediate class you want the compiler to look through.

```csharp
string Describe(GateState state) => state switch
{
    Closed => "closed",
    Open(var percent) => $"{percent}% open",
};

public closed record class GateState;
public record class Closed : GateState;
public record class Open(float Percent) : GateState;
```

### Extension indexers

> **Prerelease (`net-and-c-csharp-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-csharp-whats-new-current`.*

Declare an instance indexer inside an `extension` block with a named receiver. Callers use the usual `receiver[index]` syntax.

```csharp
using System.Collections.Generic;
using System.Linq;

IEnumerable<int> numbers = Enumerable.Range(1, 3);
int third = numbers[2];

public static class SequenceIndexer
{
    extension(IEnumerable<int> sequence)
    {
        public int this[int index] => sequence.ElementAt(index);
    }
}
```

### Labeled `break` and `continue`

> **Prerelease (`net-and-c-csharp-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-csharp-whats-new-current`.*

Put a label directly on an enclosing loop or `switch` to target it with `break label;`, or on an enclosing loop to target it with `continue label;`. Style rule `IDE0410` flags Boolean-flag and `goto` patterns that labeled jumps can replace.

```csharp
outer: for (int row = 0; row < 3; row++)
{
    for (int column = 0; column < 3; column++)
    {
        if (row == 0)
            continue outer;
        if (row == column)
            break outer;
    }
}
```

## Pointer contexts and memory safety

### Pointer operations outside an unsafe context

> **Prerelease (`net-and-c-csharp-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-csharp-whats-new-current`.*

With `<LangVersion>preview</LangVersion>`, you can declare pointers, take a variable's address with `&`, pin variables with `fixed`, convert `stackalloc` to a pointer, and apply `sizeof` to unmanaged types outside an `unsafe` context. Dereferencing, pointer member access, pointer indexing, and calling a function pointer still require an `unsafe` context.

### Unsafe expressions

> **Prerelease (`net-and-c-csharp-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-csharp-whats-new-current`.*

Use `unsafe(expression)` for a single expression that requires an unsafe context, including in an initializer or `catch` filter. Enable `<LangVersion>preview</LangVersion>` and `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>`.

```csharp
int value = 42;
int* pointer = &value;
System.Console.WriteLine(unsafe(*pointer));
```

### Memory safety at member boundaries

> **Prerelease (`net-and-c-csharp-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-csharp-whats-new-current`.*

The preview compiler recognizes `safe` on `extern` members and explicit-layout fields. The assembly opt-in via `System.Runtime.CompilerServices.MemorySafetyRulesAttribute` and enforcement of `unsafe` at call sites are still pending.
