# C, Objective-C, and C++ interoperation

## Implementing declarations and importing completion handlers

### Implementing imported Objective-C classes in Swift (6.1)

Use `@objc @implementation` on a Swift extension to implement an imported Objective-C declaration. Keep the Objective-C header so existing callers can continue to use the class as you migrate its implementation one category at a time.

```objc
#import <Foundation/Foundation.h>

@interface Greeter : NSObject
- (NSInteger)greetingCount;
@end
```

```swift
@objc @implementation extension Greeter {
    func greetingCount() -> Int { 1 }
}
```

### C exports and implementations with `@c` (6.3)

Apply `@c` to a Swift function or enum to expose it in the generated C header. A function can use `@c(Name)` to give its C declaration a different name. Use `@c @implementation` when the C header supplies the declaration and Swift should validate and provide its implementation.

```swift
@c(Library_reset)
func reset() {}

// The imported C header declares `void initialize(void);`.
@c @implementation
func initialize() {}
```

### C signature matching across Swift annotations (6.3-embedded-and-c)

The compiler can keep separate Swift views of the same C function when they vary in nullability or sendability, provided the underlying C signatures agree. For example, an unannotated `void takePointer(const double *);` and a separate Swift definition `@c func takePointer(_ values: UnsafePointer<Double>) {}` can coexist.

### Objective-C completion handlers imported as async (6.2-approachable-concurrency)

Swift imports nonisolated Objective-C completion-handler methods that qualify for async import as `nonisolated(nonsending)`, regardless of the upcoming-feature flag. This allows callers to use actor-owned non-`Sendable` values without an isolation transfer.

### Sendable Objective-C completion handlers (6.2-language)

Imported Objective-C completion-handler parameters are `@Sendable` by default, so Swift applies sendability checks to captures in closures passed to those parameters.

## Borrowed views, lifetime contracts, and bounds

### Escapability of imported C++ types (6.2-interop-and-testing)

Mark a borrowed view `SWIFT_NONESCAPABLE` to import it as `~Escapable`, or mark an independently owned type `SWIFT_ESCAPABLE` so strict memory-safety checking recognizes it as safe. `SWIFT_ESCAPABLE_IF(T, U)` makes a specialization escapable only when both template arguments are escapable.

```cpp
struct SWIFT_NONESCAPABLE View { const int *data; };
struct SWIFT_ESCAPABLE Owner { int value; };
template <class T, class U>
struct SWIFT_ESCAPABLE_IF(T, U) Pair { T first; U second; };
```

### Lifetime contracts for imported views (6.2-interop-and-testing)

Use `__lifetimebound` from `lifetimebound.h` on a parameter to tie the result or constructed object to that argument, or after a method signature to tie the result to `this`. Use `__lifetime_capture_by(target)` when an output or `this` acquires an input's lifetime dependencies, `__noescape` for an input used only during the call, and `SWIFT_RETURNS_INDEPENDENT_VALUE` for an independent nonescapable result such as a view of static storage.

```cpp
View borrowView(const Owner &owner __lifetimebound);
void copyView(View input __lifetime_capture_by(output), View &output);
View emptyView() SWIFT_RETURNS_INDEPENDENT_VALUE;
```

### Experimental span overloads (6.2-interop-and-testing)

Pass `-enable-experimental-feature SafeInteropWrappers` to generate Swift overloads for sufficiently lifetime-annotated, top-level C++ `std::span` parameters and results. The const element form imports as `Span<T>` and the mutable form as `MutableSpan<T>`.

```cpp
void read(std::span<const int> values __noescape); // Swift: read(_: Span<Int32>)
```

### Bounds annotations on imported pointers (6.2-interop-and-testing)

Use `__counted_by` from `ptrcheck.h` for element counts and `__sized_by` for byte counts. With `SafeInteropWrappers`, sufficient lifetime annotations yield `Span`, `MutableSpan`, or `RawSpan`, while bounds-only annotation of a typed pointer yields an `UnsafeBufferPointer` or its mutable counterpart.

```c
void add(const int * __counted_by(n) input __noescape,
         int * __counted_by(n) output __noescape, int n);
```

### Count arguments in pointer overloads (6.2-interop-and-testing)

A shared count such as `n` is inferred from the buffers, and the overload traps if their lengths differ. Bounds expressed as `rows * columns` keep both arguments and check the buffer length against their product.

### Compatibility of generated overloads (6.2-interop-and-testing)

The importer generates one wrapper per function, so add the complete bounds and lifetime contract together to avoid changing the generated signature when you add a later annotation. Bounds checks apply at the Swift interop boundary, and `-fbounds-safety` enables enforcement when compiling the C code.

### Safety annotations through API Notes (6.2-interop-and-testing)

Use `SwiftEscapable`, `Lifetimebound`, and `BoundsSafety` to annotate imported headers through API Notes. On a non-overloaded method, position `-1` denotes `this` and position `0` denotes the first explicit parameter.

```yaml
Tags:
  - Name: View
    SwiftEscapable: false
  - Name: ViewSource
    Methods:
      - Name: view
        Parameters:
          - Position: -1
            Lifetimebound: true
Functions:
  - Name: add
    Parameters:
      - Position: 0
        BoundsSafety:
          Kind: counted_by
          BoundedBy: "n"
```

## Inspecting and shaping C interfaces with API Notes

### Inspecting the Swift interface of a C module (6.3-embedded-and-c)

Run `swift-synthesize-interface` (Swift 6.2 or later) with the module-map directory and a target triple from `swiftc -print-target-info`. On macOS, use `xcrun` and supply the SDK path.

```sh
xcrun swift-synthesize-interface -I . -module-name WebGPU \
  -target arm64-apple-macos15 -sdk "$(xcrun --sdk macosx --show-sdk-path)"
```

### Importing a C enum through API Notes (6.3-embedded-and-c)

Place a `<Module>.apinotes` YAML file alongside `module.modulemap`, using the Clang module name for the filename and its `Name` field. A `Tags` entry with `EnumExtensibility: closed` imports the tagged C enum as a Swift enum with cases.

```yaml
Name: WebGPU
Tags:
  - Name: WGPUAdapterType
    EnumExtensibility: closed
```

### Automatic reference counting for C handles (6.3-embedded-and-c)

Apply `SWIFT_SHARED_REFERENCE(retain, release)` to the pointed-to C struct to import its handle as a Swift class. Use `SWIFT_RETURNS_RETAINED` for functions that transfer ownership to the caller, or put both contracts in API Notes so Swift ARC balances those references.

```yaml
Tags:
  - Name: WGPUBindGroupImpl
    SwiftImportAs: reference
    SwiftRetainOp: wgpuBindGroupAddRef
    SwiftReleaseOp: wgpuBindGroupRelease
Functions:
  - Name: wgpuDeviceCreateBindGroup
    SwiftReturnOwnership: retained
```

### Importing C functions as Swift members (6.3-embedded-and-c)

Use `SWIFT_NAME` in a C header or `SwiftName` under `Functions` in API Notes. Qualify the name with the Swift type and mark the receiver's C argument position with `self:`, use `getter:` for a computed property, or use `init` for a factory.

```yaml
Functions:
  - Name: wgpuQueueWriteBuffer
    SwiftName: WGPUQueueImpl.writeBuffer(self:buffer:bufferOffset:data:size:)
  - Name: wgpuQuerySetGetCount
    SwiftName: getter:WGPUQuerySetImpl.count(self:)
  - Name: wgpuCreateInstance
    SwiftName: WGPUInstanceImpl.init(descriptor:)
    SwiftReturnOwnership: retained
```

### Pointer nullability through API Notes (6.3-embedded-and-c)

Set `Nullability` on zero-based `Parameters` entries using `O` for optional, `N` for nonoptional, or `U` for unspecified (implicitly unwrapped). To annotate a result, give `ResultType` the C type with its Clang nullability qualifier. Adding these fields to the `wgpuCreateInstance` entry makes the initializer accept a nil descriptor and return a nonoptional instance.

```yaml
    Parameters:
      - Position: 0
        Nullability: O
    ResultType: "WGPUInstance _Nonnull"
```

### Typed wrappers for C typedefs and flags (6.3-embedded-and-c)

Under `Typedefs`, `SwiftWrapper: struct` imports a C typedef as a distinct `RawRepresentable` type. Integer flag typedefs can use `SwiftConformsTo: Swift.OptionSet`, and `SwiftName` under `Globals` gives the imported static constants names usable as `[.mapRead, .mapWrite]`.

```yaml
Typedefs:
  - Name: WGPUBufferUsage
    SwiftWrapper: struct
    SwiftConformsTo: Swift.OptionSet
Globals:
  - Name: WGPUBufferUsage_MapRead
    SwiftName: WGPUBufferUsage.mapRead
  - Name: WGPUBufferUsage_MapWrite
    SwiftName: WGPUBufferUsage.mapWrite
```

### Consistent opaque C pointers across targets

Swift 6.4 API Notes accept `SwiftImportAs: opaque_pointer` on C struct tags. Pointers to the struct import as `OpaquePointer` even on targets whose headers expose the struct definition.

```yaml
Name: _stdio
Tags:
  - Name: __sFILE
    SwiftImportAs: opaque_pointer
```

## Objective-C API names, bridging, and ownership

### Refining Objective-C APIs for Swift

Swift 2.0 preserves the original implementation of declarations marked `NS_REFINED_FOR_SWIFT` under a renamed Swift entry point, so a Swift extension can provide the public-facing API. The importer adds `__` to an initializer's first argument label, to a method's base name, or to a property's name, and imports refined subscripts as ordinary methods.

```objc
#import <Foundation/Foundation.h>

@interface Display : NSObject
- (instancetype)initWithClassName:(NSString *)name NS_REFINED_FOR_SWIFT;
@end
```

The Swift initializer is `Display(__className:)`.

### Boolean types in imported declarations

In Swift 2.0, a C typedef for a block with a `BOOL` parameter imports as a Swift closure type alias with a `Bool` parameter. The `Boolean` type from `MacTypes.h` imports as `Bool` where bridging is supported and as `DarwinBoolean` where the C representation matters.

### Explicit bridging from Foundation objects

In Swift 1.2, cast a value explicitly typed as `NSString`, `NSArray`, or `NSDictionary` with `as` to get its corresponding Swift value type. Swift values still bridge implicitly to their Objective-C counterparts, and types in imported headers still receive the usual bridging.

```swift
import Foundation

let title: NSString = "Report"
let text = title as String
```

### Unmanaged references in C structs

Swift 2.0 imports `__unsafe_unretained` fields of C structs as `Unmanaged`. Use the C API's ownership contract to determine whether the reference is retained (+1) or unretained (+0).

### Lifetime of imported interior pointers

Swift 1.0 applies ARC's interior-pointer lifetime extension to Objective-C methods and properties annotated with `NS_RETURNS_INNER_POINTER`, including `NSData.bytes` and the `CGColor` properties of `NSColor` and `UIColor`.

### Swift subclasses in Objective-C headers

Swift 2.0 allows generic subclasses of Objective-C classes. Expose a class outside the generic inheritance chain when Objective-C needs to name it, since applying `@objc` to a generic subclass or to one of its descendants is a compiler error.

### Access levels in generated Objective-C headers

Swift 1.0 includes eligible `public` declarations in a framework's generated Objective-C header. An application's generated header also includes eligible `internal` declarations.

### Dynamic member access through `AnyObject`

Swift 1.0 allows direct calls such as `view.updateLayer()` on `AnyObject`, with an implicit runtime check that traps if the object lacks the member. Use `view.updateLayer?()` to skip the call when it is unavailable. The same rules apply to dynamic lookup through `AnyClass`.

## Imported factories and initializer inheritance

### Objective-C factory names imported as initializers

Swift 1.0 recognizes a factory when a class method returns `instancetype` or the class type and its selector begins with words matching the end of the class name. It drops a leading `with` from the first initializer label, so `+[NSColor colorWithRed:green:blue:alpha:]` imports as `NSColor(red:green:blue:alpha:)`.

### Designated initializers imported from Objective-C

Swift 1.0 uses `NS_DESIGNATED_INITIALIZER` annotations to distinguish designated initializers from convenience initializers. For an Objective-C class without those annotations, every imported initializer is treated as designated, which affects initializer inheritance in Swift subclasses.

### Imported Objective-C initializers in Swift 1.1

Objective-C initializers and factories known to return `nil` import as `init?`, while an unspecified result imports as `init!`. A fallible factory that reports errors through `NSError **`, such as `stringWithContentsOfFile:encoding:error:`, imports as a failable initializer with an explicit `NSErrorPointer` argument.

## Imported enum cases, option sets, aggregates, and pointers

### Raw values of imported enums

In Swift 1.2, the failable `init(rawValue:)` on an imported `NS_ENUM` preserves undocumented values, so `UIViewAnimationCurve(rawValue: raw)!` can replace an `unsafeBitCast`. Swift 2.0 also makes plain imported C enums `RawRepresentable` and renames their `value` property to `rawValue`.

### Common prefixes in imported enum cases

When matching prefixes for imported enum and option-set cases, Swift 1.0 ignores a leading `k` shared by all enumerators if the type name lacks it, and can match a singular enumerator prefix against a plural type name. It keeps an extra word when stripping the prefix would leave an invalid identifier, yielding `Behavior10_4` in place of `10_4`.

### Empty imported option sets

Swift 1.0 imports `NS_OPTIONS` as `RawOptionSetType` values with bitwise assignment operators `|=`, `&=`, and `^=`. Compare an option set with `nil` to test for emptiness.

```swift
import Foundation

var options = NSJSONWritingOptions()
options |= NSJSONWritingOptions.PrettyPrinted
let isEmpty = options == nil
```

### C aggregate initialization

Swift 1.2 can pass and return imported C aggregates that contain unsupported fields such as bitfields, with direct Swift access limited to supported fields. Use the zero-argument initializer to zero all fields when available, and expect it to be absent if a field such as a `__nonnull` pointer prevents zero initialization.

### Pointer arguments to imported C functions

Swift 5.6 accepts typed or raw pointers directly for imported C parameters of type `char *`, `signed char *`, or `unsigned char *` when mutability permits. Direct calls can also pass a typed integer pointer whose pointee differs from the imported parameter's pointee only in signedness.

### Mutable and immutable C pointers

Swift 1.0 renamed the old writable `UnsafePointer<T>` to `UnsafeMutablePointer<T>`, `ConstUnsafePointer<T>` to `UnsafePointer<T>`, and `AutoreleasingUnsafePointer<T>` to `AutoreleasingUnsafeMutablePointer<T>`. Dereference through `.memory`, and use `UnsafeMutablePointer<Void>` and `UnsafePointer<Void>` for imported `void *` and `const void *`, respectively.

```swift
func clear(pointer: UnsafeMutablePointer<Int>) {
    pointer.memory = 0
}
```

### Imported C function pointers

Swift 1.0 imports C callbacks as `CFunctionPointer<T>`, where `T` is the Swift function type. Convert between `CFunctionPointer` and `COpaquePointer` explicitly, and supply a C function pointer when the API expects a callback.
