# Concurrency and isolation

## Choosing actor isolation and protocol conformances

### Approachable Concurrency settings in SwiftPM (6.2-approachable-concurrency)

For a target in Swift 6 language mode, enable the two Swift 6.2 features in `swiftSettings`. Swift 6 mode already enables `DisableOutwardActorInference`, `GlobalActorIsolatedTypesUsability`, and `InferSendableFromCaptures`.

```swift
.target(name: "App", swiftSettings: [
    .enableUpcomingFeature("InferIsolatedConformances"),
    .enableUpcomingFeature("NonisolatedNonsendingByDefault"),
])
```

### Default actor isolation per module (6.2-approachable-concurrency)

With Swift tools 6.2, set `.defaultIsolation(MainActor.self)` in a target's `swiftSettings` or pass `-default-isolation MainActor` to the compiler (`nil` and `nonisolated`, respectively, select the ordinary nonisolated default). Default main-actor inference yields to explicit or otherwise inferred isolation and is suppressed by direct conformance to a protocol refining `SendableMetatype` in the primary type declaration.

```swift
// Compiled with -default-isolation MainActor.
nonisolated protocol Shareable: Sendable {}
struct Direct: Shareable {} // nonisolated
struct Extended {}         // @MainActor
extension Extended: Shareable {}
```

### Opting a type out of inferred global-actor isolation (6.1-guide)

Apply `nonisolated` to a struct, class, enum, or protocol to stop it from inheriting global-actor isolation. For example, a type conforming to a `@MainActor` protocol can keep its own methods callable from any actor while implementing the isolated requirement.

```swift
@MainActor protocol Drawable {
    func draw()
}

nonisolated struct Preview: Drawable {
    @MainActor func draw() {}
    func refreshInterval() -> Int { 60 }
}
```

### Global-actor-isolated protocol conformances (6.2-approachable-concurrency)

Put the actor on the conformance to let isolated members satisfy otherwise nonisolated requirements, with use of that conformance limited to the specified actor. A generic use that requires both the protocol and `SendableMetatype` (including through `Sendable`) needs a nonisolated conformance to the protocol.

```swift
@MainActor
final class Selection: @MainActor Equatable {
    var index = 0

    static func == (lhs: Selection, rhs: Selection) -> Bool {
        lhs.index == rhs.index
    }
}
```

### Actors conforming to global-actor protocols

Swift (next) allows an `actor` to conform to a global-actor-isolated protocol. Actors also stop inferring global-actor isolation from property wrappers or protocols with inferred isolation, so annotate any affected static method or initializer that still needs to run on that global actor.

```swift
@MainActor protocol Service {}
actor Worker: Service {
    @MainActor static func refresh() {}
}
```

### Suppressing inferred `Sendable`

In Swift 6.4, `~Sendable` opts a type out of inferred `Sendable` conformance while allowing subclasses to declare their own conformance.

```swift
public class Base: ~Sendable {}
```

## Running and forwarding caller-isolated async work

### Caller isolation for nonisolated async functions (6.2-approachable-concurrency)

`NonisolatedNonsendingByDefault` makes both nonisolated async declarations and function types run on the caller's actor, and explicit `nonisolated(nonsending)` selects that behavior with either flag setting. Mark an existing async function `@concurrent` to preserve the hop off the caller's actor during migration.

```swift
final class Buffer { var count = 0 }

nonisolated(nonsending)
func increment(_ buffer: Buffer) async {
    buffer.count += 1
}

@MainActor
func update(_ buffer: Buffer) async {
    let incrementOnMain: @MainActor (Buffer) async -> Void = increment
    await incrementOnMain(buffer)
}
```

### Forwarding caller isolation (6.2-approachable-concurrency)

Inside a `nonisolated(nonsending)` async function, `#isolation` can forward the caller's actor to an API with an `isolated (any Actor)?` parameter. A plain `Task { ... }` created inside the function starts nonisolated.

```swift
func logActor(isolation: isolated (any Actor)? = #isolation) async {
    print(isolation as Any)
}

nonisolated(nonsending)
func logCaller() async {
    await logActor()
}
```

### Actor isolation checks in async code (6.2-approachable-concurrency)

`Actor` and `MainActor` expose `assertIsolated`, `preconditionIsolated`, and `assumeIsolated` in async contexts, so these checks can be used from caller-isolated async code.

## Creating, observing, and naming tasks

### Task-group child-result inference (6.1)

`withTaskGroup` and `withThrowingTaskGroup` can infer the child result type from the body, which lets you omit `of:`.

```swift
let values = await withTaskGroup { group in
    group.addTask { 42 }
    var values: [Int] = []
    for await value in group { values.append(value) }
    return values
}
```

### Starting a task immediately (6.2-language)

`Task.immediate` runs inline up to the first suspension when the caller is already on the task's executor. Task groups offer `addImmediateTask` and `addImmediateTaskUnlessCancelled` for child tasks.

```swift
@MainActor func start() {
    Task.immediate { @MainActor in print("Task started") }
    print("Caller continued")
}
```

### Observing and raising task priority (6.2-language)

Use `task.escalatePriority(to:)` to request a higher priority and `withTaskPriorityEscalationHandler` to observe increases from within the task. The handler receives both priorities and can run for each increase.

```swift
let job = Task(priority: .low) {
    await withTaskPriorityEscalationHandler {
        await Task.yield()
    } onPriorityEscalated: { _, newPriority in
        print(newPriority)
    }
}
job.escalatePriority(to: .high)
```

### Reading the current task's name (6.2-language)

Pass `name:` when creating a task or adding a child to a task group. Within the running task, `Task.name` gives its optional name.

### Discarded throwing tasks

In Swift 6.4, throwing unstructured task initializers support typed errors and diagnose discarded throwing tasks under `NoUseUnstructuredThrowingTask`. Keep the task handle to observe its result, or explicitly discard it with `_ =` when intentional.

```swift
enum ParseError: Error { case invalid }
let parseTask = Task { () throws(ParseError) -> Int in
    throw .invalid
}
```

## Actor teardown and cancellation-aware cleanup

### Actor-isolated deinitializers (6.2-language)

Use `isolated deinit` to run a synchronous deinitializer on the class's actor and access actor-isolated state during teardown.

```swift
import Foundation

@MainActor final class TimerOwner {
    var timer: Timer?
    isolated deinit { timer?.invalidate() }
}
```

### Asynchronous cleanup in `defer`

Swift 6.4 permits `await` in a `defer` body in an async scope. The body shares the enclosing scope's isolation, so cleanup can access the same actor-isolated state.

```swift
func runWithCleanup(_ work: () async throws -> Void,
                    cleanup: () async -> Void) async rethrows {
    defer { await cleanup() }
    try await work()
}
```

### Task cancellation shields

In Swift 6.4, `withTaskCancellationShield` masks observation of task cancellation inside its scope. Use it around deferred cleanup that would otherwise exit early when it checks cancellation.

```swift
func runWithCleanup(_ work: () throws -> Void, cleanup: () -> Void) rethrows {
    defer { withTaskCancellationShield { cleanup() } }
    try work()
}
```

## Task-local values and distributed interfaces

### Optional defaults for task locals

In Swift 6 language mode, a task local declared with an optional type alias needs an explicit `= nil` default. Task locals can also be declared as globals.

```swift
typealias RequestID = Int?
@TaskLocal var requestID: RequestID = nil
```

### Shared interfaces for distributed actors

In Swift 6.0, put an `@Resolvable` protocol in a module shared by the client and server. Clients resolve the synthesized type with `$Greeter.resolve` and can call its distributed methods without importing the server's concrete actor.

```swift
import Distributed

@Resolvable
protocol Greeter where ActorSystem: DistributedActorSystem<any Codable> {
    distributed func greet(name: String) -> String
}
```

## Messages, observation, and subprocesses

### Typed NotificationCenter messages (6.2)

Define a message type with stored properties for its payload. Conform it to `NotificationCenter.MainActorMessage` for synchronous main-actor delivery or `NotificationCenter.AsyncMessage` for asynchronous delivery.

### Transactional observation streams (6.2)

`Observations` is an async sequence of snapshots derived from observable state. It batches synchronous mutations into one transaction, which ends at the next `await` that suspends.

### Async subprocess execution (6.2)

The separate `Subprocess` package (0.1 at release) provides an async `run` API with captured output on the result.

```swift
import Subprocess

let result = try await run(.path(FilePath("/usr/bin/swift")), arguments: ["--version"])
let output = result.standardOutput
```
