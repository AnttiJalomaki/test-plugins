# Language and standard library

## Name lookup, imports, and closure captures

### Forward references to local variables in closures

Swift 6.4 rejects forward references to locals from closures, including in lazy local initializers, in initializers that a macro moves into an accessor, and in captures of local computed variables. Declare the local before the closure, or qualify an intended member reference with `self.`.

### Member lookup in closures before local shadowing

In Swift 6.4, an unqualified name in a closure resolves to an instance member before a same-named local is in scope, including inside the local's own initializer. After the declaration, the name resolves to the local.

```swift
struct Counter {
    var count: Int

    func readings() -> [Int] {
        let before = { count }()
        let count: Int = { count + 1 }()
        return [before, count]
    }
}

Counter(count: 2).readings() // [2, 3]
```

### File-scoped visibility for imported members (6.1-guide)

Enable the `MemberImportVisibility` upcoming feature to make extension members from other modules available according to each file's imports. If a member becomes unavailable, import the module that defines it in the file that calls it.

```sh
swiftc -enable-upcoming-feature MemberImportVisibility main.swift
```

### Module name selectors (6.3)

Use `Module::name` to resolve a reference in a specific imported module when modules expose the same name. The `Swift` selector also reaches the concurrency and string-processing APIs.

```swift
let task = Swift::Task { 42 }
```

### Escaping captures of `inout` parameters

In Swift 1.0, a closure captures a local copy of an `inout` parameter, and Swift writes back that copy when the callee returns. Later calls to an escaped closure mutate the captured copy.

```swift
func counter(inout value: Int) -> () -> Int {
    func next() -> Int {
        value += 1
        return value
    }
    next()
    return next
}

var count = 0
let next = counter(&count) // count is now 1
let result = next()       // result is 2, count is still 1
```

### Escaping autoclosures in Swift 1.2

The Swift 1.2 parameter attribute `@autoclosure` implies `@noescape`. Use `@autoclosure(escaping)` to store the closure for later evaluation while callers continue to pass an expression.

```swift
var pending: [() -> Bool] = []

func enqueue(@autoclosure(escaping) condition: () -> Bool) {
    pending.append(condition)
}

enqueue(1 == 2)
```

## Associated types, memory safety, and weak references

### Noncopyable and nonescapable associated types

In Swift 6.4, declare an associated type with `~Copyable` or `~Escapable` to let a conformer supply a type without the corresponding capability. Migrate declarations that use the deprecated `SuppressedAssociatedTypes` experiment, whose syntax is source-incompatible with the accepted feature.

```swift
protocol Storage {
    associatedtype Value: ~Copyable
}
struct TokenStore: Storage {
    struct Value: ~Copyable {}
}
```

### Strict memory-safety checking (6.2-language)

Opt-in strict checking warns at unsafe uses that lack an `unsafe` acknowledgement. Declare unsafe APIs with `@unsafe` and use `@safe` where a declaration needs to override an unsafe classification.

```swift
let count: Int? = 42
unsafe print(count.unsafelyUnwrapped)
```

### Immutable weak properties (6.2-language)

A `weak let` property is initialized once and reads as `nil` after the referent is deallocated. A checked `Sendable` class can store a `weak let` reference to a `Sendable` object.

## Key paths, identifiers, and call syntax

### Key paths to static properties (6.1-guide)

Use the metatype as the root of a key path to a static property. This lets you pass the property to APIs that accept a `KeyPath`.

```swift
struct Limits {
    static let maxConnections = 8
}

let maxConnections = \Limits.Type.maxConnections // KeyPath<Limits.Type, Int>
```

### Method key paths (6.2-language)

A method component with parentheses invokes the method, while a component naming the method produces a bound function. Include argument labels to select an overload, and use synchronous, nonthrowing methods.

```swift
let words = ["hello", "world"]
let uppercase = words.map(\.uppercased())
let deferred = words.map(\.uppercased)
let prefix = \Array<String>.prefix(upTo:)
```

### Numeric raw identifiers (6.2-language)

For a numeric enum case in shorthand member syntax, put the dot outside the backticks. A raw identifier that contains operator characters must also contain a nonoperator character.

```swift
enum HTTPStatus: Int { case `404` = 404 }
let missing: HTTPStatus = .`404`
```

### Trailing commas in capture lists and interpolations (6.1)

Trailing commas are accepted in closure capture lists, string interpolation argument lists, and generic parameter lists.

```swift
let value = 42
let render = { [value,] in "\(value,)" }
```

### String interpolation defaults (6.2-language)

Use `default:` to render a string when an optional is `nil`, even when the wrapped type differs from the fallback string's type.

```swift
let quantity: Int? = nil
print("Quantity: \(quantity, default: "Unknown")")
```

### Trailing closures with collection type shorthand

Swift 6.4 accepts a trailing closure after `[Element]` or `[Key: Value]` when calling a matching initializer.

```swift
extension Array {
    init(single makeElement: () -> Element) {
        self = [makeElement()]
    }
}
let labels = [String] { "Ready" }
```

### Function and method argument labels

Swift 2.0 uses the same argument-label defaults for free functions and methods. The first parameter has no default label, later parameters use their declared names even when they have default values, and `_` suppresses a label in place of the old shorthand rules.

```swift
func format(value: String, prefix: String = "", _ suffix: String = "") -> String {
    return prefix + value + suffix
}
let label = format("ready", prefix: "[", "]")
```

### Argument labels on curried functions

Swift 1.2 allows each parameter group in a curried function to declare external argument labels.

```swift
func add(first a: Int)(second b: Int) -> Int { return a + b }
let total = add(first: 1)(second: 2)
```

## Initialization, property observers, and wrapper arguments

### Previous values of lazy properties

Since Swift 5.3, a `lazy` property can have `willSet` and `didSet` observers. If `didSet` requests `oldValue`, the first assignment forces the lazy initializer when the property has never been read.

### Projected arguments to wrapped parameters

In Swift 6.1, a call such as `checkValue($value: binding)` to `func checkValue(@Binding value: Int)` invokes `Binding.init(projectedValue:)` even when `binding` already has the matching wrapper type. Account for the initializer's validation or other effects at the call site.

### Early failure in initializers

In Swift 2.0, a failable convenience initializer can return `nil` before calling `self.init`. A designated initializer in that release must initialize all its stored properties before returning `nil`.

### Delegating from failable class initializers

In Swift 1.0, a failable class initializer must finish initializing its stored properties and calling `self.init` or `super.init` as appropriate before it can explicitly `return nil`. Failure from a delegated failable initializer propagates automatically.

## Collections, spans, and arithmetic

### Inline-array literals and initialization (6.2-language)

A literal in an `InlineArray` context can infer the integer count and diagnoses a mismatched explicit count at compile time. Initialize each element from its index or use `init(first:next:)` to derive it from a borrow of the previous element, including when elements are noncopyable.

```swift
let values: InlineArray<_, UInt8> = [2, 4, 8]
let squares = InlineArray<4, Int> { $0 * $0 }
let powers = InlineArray<4, Int>(first: 1) { $0 * 2 }
for i in powers.indices { print(powers[i]) }
```

### Indexing a borrowed span (6.2-language)

`Span<Element>` is a read-only view whose lifetime is constrained by its backing storage. Iterate over its zero-based `indices` and use the bounds-checked subscript to read elements.

```swift
func sum(_ values: Span<Int>) -> Int {
    var total = 0
    for i in values.indices { total += values[i] }
    return total
}
```

### Loading typed values from raw spans (6.2-language)

`RawSpan` describes initialized bytes and exposes their length as `byteCount`. Its checked-offset loads validate bounds, while the caller must ensure a valid representation for the requested type and proper alignment for `unsafeLoad`. Use `unsafeLoadUnaligned` with `BitwiseCopyable` types when the byte offset may be unaligned.

```swift
func readWord(_ bytes: RawSpan) -> UInt16? {
    guard bytes.byteCount >= MemoryLayout<UInt16>.size else { return nil }
    let word = unsafe bytes.unsafeLoadUnaligned(as: UInt16.self)
    return UInt16(bigEndian: word)
}
```

### Raw-byte access to spans

Swift 6.3 marks the raw-byte accessors `bytes` and `mutableBytes` on spans and the generic `OutputRawSpan.append` overloads `@unsafe`. Use element or appended value types without internal or trailing padding, and when mutated bytes will be read back as elements, ensure every bit pattern is a valid element value.

### Selecting discontiguous collection ranges

Swift 6.0's `indices(where:)` returns a `RangeSet` that can select elements with a subscript or move them as a group with `moveSubranges(_:to:)`.

```swift
var numbers = [1, 2, 3, 4]
let evens = numbers.indices(where: { $0.isMultiple(of: 2) })
let moved = numbers.moveSubranges(evens, to: numbers.startIndex)
print(Array(numbers[moved])) // [2, 4]
```

### Swift 2.0 collection names

Replace `ExtensibleCollectionType` constraints with `RangeReplaceableCollectionType`, and migrate `extend()` and `splice()` to `appendContentsOf()` and `insertContentsOf()`. Use `sortInPlace()` for an in-place sort and `sort()` for the sorted copy formerly returned by `sorted()`.

### Deferred checks in forced array casts

Swift 1.0 checks each element of a forced cast between arrays of class or `@objc` protocol types when the element is accessed. Reading an incompatible element can trap after the cast itself has succeeded.

```swift
class Base {}
class Child: Base {}

let objects: [Base] = [Child(), Base()]
let children = objects as [Child]
let first = children[0]
// Reading children[1] traps.
```

### Integer SIMD operators

Swift 2.0 imports Clang extended vectors. For integer vectors from `simd`, use the wrapping operators `&+`, `&-`, and `&*` for addition, subtraction, and multiplication.

### Removed division and remainder operators

Swift 1.2 removes `&/` and `&%`. When migrating code that relied on their special-case behavior, check for a zero divisor and for the signed minimum divided by `-1` before using `/` or `%`.

## Library API optimization

### Optimization attributes for library APIs (6.3)

Use `@specialize` to provide concrete specializations of a generic API and `@inline(always)` to require inlining at direct call sites. In an ABI-stable library, use `@export(implementation)` to make a function body available for client-side optimization.

```swift
@export(implementation)
public func doubled(_ value: Int) -> Int { value * 2 }
```
