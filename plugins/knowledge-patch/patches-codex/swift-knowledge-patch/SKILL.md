---
name: swift-knowledge-patch
description: Swift
version: "6.4"
license: MIT
metadata:
  author: Nevaberry
---


# Swift knowledge patch

Load this skill for Swift migration, actor isolation, language and library APIs,
C-family interoperation, SwiftPM configuration, Embedded Swift, testing, and tools.
Use the topic references for complete guidance, examples, and historical behavior.

| Reference | Topics |
| --- | --- |
| [C-family interoperation](references/c-family-interop.md) | C exports, Objective-C implementations, completion handlers, C++ lifetimes, bounds, API Notes, bridging, pointers |
| [Concurrency and isolation](references/concurrency.md) | Actor defaults, isolated conformances, caller isolation, task execution, cleanup, messages, observation, subprocesses |
| [Embedded Swift](references/embedded-swift.md) | Library support, key paths, restriction diagnostics, registers, LLDB, object sections, linkage |
| [Language and library](references/language-and-library.md) | Imports, closure lookup, syntax, key paths, associated types, properties, spans, collections, historical language behavior |
| [Packages, builds, and platforms](references/packages-builds-and-platforms.md) | Traits, build engines, macros, generated C inputs, interfaces, optimization, deployment, availability |
| [Testing, documentation, and tools](references/testing-documentation-and-tools.md) | Warning controls, test scopes, exit tests, attachments, DocC, editors, source queries, debugging |

## Migration and changed behavior

### Deprecated associated-type experiment

In Swift 6.4, declare an associated type with `~Copyable` or `~Escapable` to let a
conformer supply a type without the corresponding capability. Migrate declarations
that use the deprecated `SuppressedAssociatedTypes` experiment, whose syntax is
source-incompatible with the accepted feature.

### Closure references and local shadowing

Swift 6.4 rejects forward references to locals from closures, including in lazy
local initializers, in initializers that a macro moves into an accessor, and in
captures of local computed variables. Declare the local before the closure, or
qualify an intended member reference with `self.`.

In Swift 6.4, an unqualified name in a closure resolves to an instance member before
a same-named local is in scope, including inside the local's own initializer. After
the declaration, the name resolves to the local.

### Caller isolation and imported completion handlers

`NonisolatedNonsendingByDefault` makes both nonisolated async declarations and
function types run on the caller's actor. Explicit `nonisolated(nonsending)` selects
that behavior with either flag setting. Mark an existing async function `@concurrent`
to preserve the hop off the caller's actor during migration.

Swift imports nonisolated Objective-C completion-handler methods that qualify for
async import as `nonisolated(nonsending)`, regardless of the upcoming-feature flag.
This allows callers to use actor-owned non-`Sendable` values without an isolation
transfer. Imported Objective-C completion-handler parameters are `@Sendable` by
default, so Swift applies sendability checks to captures in closures passed to those
parameters.

### Import visibility and migration diagnostics

Enable the `MemberImportVisibility` upcoming feature to make extension members from
other modules available according to each file's imports. If a member becomes unavailable,
import the module that defines it in the file that calls it.

Use migration diagnostics to find code that would stop compiling or change behavior
when enabling an upcoming feature. Apply suggested fix-its to preserve behavior.

### Memory-safety acknowledgements

Opt-in strict checking warns at unsafe uses that lack an `unsafe` acknowledgement.
Declare unsafe APIs with `@unsafe` and use `@safe` where a declaration needs to
override an unsafe classification.

Swift 6.3 marks the raw-byte accessors `bytes` and `mutableBytes` on spans and the
generic `OutputRawSpan.append` overloads `@unsafe`. Use element or appended value
types without internal or trailing padding. When mutated bytes will be read back
as elements, ensure every bit pattern is a valid element value.

## Actor isolation and task execution

For a target in Swift 6 language mode, enable the two Swift 6.2 Approachable
Concurrency features in `swiftSettings`. Swift 6 mode already enables
`DisableOutwardActorInference`, `GlobalActorIsolatedTypesUsability`, and
`InferSendableFromCaptures`.

```swift
.target(name: "App", swiftSettings: [
    .enableUpcomingFeature("InferIsolatedConformances"),
    .enableUpcomingFeature("NonisolatedNonsendingByDefault"),
])
```

With Swift tools 6.2, set `.defaultIsolation(MainActor.self)` in a target's
`swiftSettings` or pass `-default-isolation MainActor` to the compiler. `nil` and
`nonisolated`, respectively, select the ordinary nonisolated default. Default main-actor
inference yields to explicit or otherwise inferred isolation and is suppressed by
direct conformance to a protocol refining `SendableMetatype` in the primary type
declaration.

Apply `nonisolated` to a struct, class, enum, or protocol to stop it from inheriting
global-actor isolation. Put the actor on a conformance to let isolated members
satisfy otherwise nonisolated requirements; that conformance is usable only on the
specified actor. A generic use requiring both the protocol and `SendableMetatype`
(including through `Sendable`) needs a nonisolated conformance to the protocol.

Inside a `nonisolated(nonsending)` async function, `#isolation` can forward the
caller's actor to an API with an `isolated (any Actor)?` parameter. A plain
`Task { ... }` created inside the function starts nonisolated.

`withTaskGroup` and `withThrowingTaskGroup` can infer child result types from the body,
letting you omit `of:`. `Task.immediate` runs inline up to the first suspension when
the caller is already on the task's executor. Task groups offer `addImmediateTask`
and `addImmediateTaskUnlessCancelled` for child tasks.

In Swift 6.4, throwing unstructured task initializers support typed errors and
diagnose discarded throwing tasks under `NoUseUnstructuredThrowingTask`. Keep the
handle to observe its result, or explicitly discard it with `_ =` when intentional.

Swift 6.4 permits `await` in a `defer` body in an async scope; the body shares the
enclosing scope's isolation. `withTaskCancellationShield` masks observation of task
cancellation inside its scope. Use it around deferred cleanup that would otherwise
exit early when it checks cancellation.

## Package traits and diagnostic policies

Package traits can control conditional compilation and optional dependencies. Include
`.default` alongside named dependency traits to keep the dependency defaults enabled.
Declare package defaults with `.default(enabledTraits:)`; one trait can activate
others through its `enabledTraits` list. Use `.when(traits:)` to forward a local
trait to a dependency. Dependency trait names are scoped to their package.

Run `swift package show-traits` to list supported traits. `swift build`, `swift run`,
and `swift test` accept comma-separated names with `--traits`, can enable all traits,
or can disable defaults.

```sh
swift test --traits Images,Animation
swift test --enable-all-traits
swift test --disable-default-traits
```

Use `-print-diagnostic-groups` to find group names, `-Werror <group>` to promote a
group's warnings, and `-Wwarning <group>` to keep them as warnings. Flag order matters:
put `-Wwarning` after `-warnings-as-errors` to exempt a group. In `Package.swift`, put
`.treatWarning(_:as:)` after `.treatAllWarnings(as:)` for the same kind of exception.

Swift 6.1 treats implicit existential `any` diagnostics, including those from
`ExistentialAny`, as warnings until a later language mode. Use `-Werror ExistentialAny`
to enforce explicit `any` as an error. Swift 6.4's `@diagnose` sets a diagnostic group
to `error`, `warning`, or `ignored` within the declaration's lexical scope; use
`reason:` to record the rationale.

## Collections, memory views, and C-family APIs

An `InlineArray` literal can infer its integer count and diagnoses a mismatched
explicit count at compile time. Initialize each element from its index or use
`init(first:next:)` to derive it from a borrow of the previous element, including
when elements are noncopyable.

`Span<Element>` is a read-only view constrained by its backing storage's lifetime.
Use its zero-based `indices` and bounds-checked subscript. `RawSpan` describes
initialized bytes and exposes `byteCount`. Checked-offset loads validate bounds;
the caller must ensure a valid representation for the requested type and proper
alignment for `unsafeLoad`.
Use `unsafeLoadUnaligned` with `BitwiseCopyable` types when the offset may be unaligned.

Use `@objc @implementation` on a Swift extension to implement an imported Objective-C
declaration, keeping its header while migrating one category at a time. Apply `@c`
to a Swift function or enum to expose it in the generated C header; use
`@c @implementation` when the C header supplies the declaration.

The experimental `-enable-experimental-feature SafeInteropWrappers` generates Swift
overloads for sufficiently lifetime-annotated, top-level C++ `std::span` parameters
and results. Const elements import as `Span<T>` and mutable elements as
`MutableSpan<T>`. Add complete bounds and lifetime contracts together: the importer
generates one wrapper per function, and later annotations can change its signature.

## Testing, documentation, and tools

Custom `TestScoping` traits can wrap test execution in setup and teardown or bind a
task-local value. `#expect(throws:)` and `#require(throws:)` return the caught error.
`confirmation(expectedCount:)` accepts a range with a lower bound, such as `5...`
for at least five calls or `0...10` for up to ten.

Use `#expect` or `#require` with `processExitsWith:` to check subprocess termination
on macOS, Linux, FreeBSD, OpenBSD, or Windows. `observing:` captures
`standardErrorContent` or `standardOutputContent` as `[UInt8]`. Exit-test closures
can capture values from the parent test for use in the subprocess.

Pass `severity: .warning` to `Issue.record` to report an issue while allowing the
test to pass. Call `try Test.cancel()` to cancel a running test and its task hierarchy;
in a parameterized test, call it in the case to skip.

Disambiguate DocC symbol links with parameter types, a return type, or both. Use `_`
for a parameter type you can omit, and check ambiguous-link warnings for the shortest
suffix identifying each overload. `docc convert` offers experimental Markdown output,
static HTML summaries, and code-block annotations; see the tools reference for flags.

SourceKit-LSP enables background indexing by default for SwiftPM projects. LLDB can
step into an async function across a thread switch and shows the current task at a
breakpoint or in the current thread's backtrace. Task names appear in debugger and
profiler task context.

## Platforms and Embedded Swift

Swift 6.2 supports client and server WebAssembly applications deployed to browsers
or other Wasm runtimes. Swift 6.3 ships the first official Swift SDK for Android;
use `swift-java` and `swift-java-jni-core` to integrate Swift into Kotlin or Java apps.

Embedded Swift supports the full `String` API, class-constrained protocol existential
values, `InlineArray`, and `Span`. Swift (next) supports Embedded key paths, including
ones that survive compile-time evaluation. Capturing a runtime value can allocate;
the `KeyPathAllocation` diagnostic group identifies those sites.

Embedded builds enable `EmbeddedRestrictions` diagnostics by default. In a regular
build, pass `-Wwarning EmbeddedRestrictions` or add the group to SwiftPM settings.
