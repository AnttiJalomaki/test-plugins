# Testing, documentation, and developer tools

## Test scopes, assertions, and execution control

### Custom Swift Testing execution scopes (6.1)

A custom trait that conforms to `TestScoping` can wrap test execution in setup and teardown or bind a task-local value for the duration of a test.

```swift
import Testing

enum TestEnvironment {
    @TaskLocal static var usesMock = false
}

struct UseMock: TestTrait, TestScoping {
    func provideScope(for test: Test, testCase: Test.Case?,
                      performing function: @Sendable () async throws -> Void) async throws {
        try await TestEnvironment.$usesMock.withValue(true) {
            try await function()
        }
    }
}

@Test(UseMock()) func readsMockSetting() {
    #expect(TestEnvironment.usesMock)
}
```

### Inspecting errors caught by Swift Testing (6.1)

`#expect(throws:)` and `#require(throws:)` return the caught error, so you can assert on its value.

```swift
import Testing

enum ParseError: Error, Equatable { case invalid }

@Test func checksParseError() {
    let error = #expect(throws: ParseError.self) { throw ParseError.invalid }
    #expect(error == .invalid)
}
```

### Count ranges for Swift Testing confirmations (6.1-guide)

`confirmation(expectedCount:)` accepts a range with a lower bound. Use `5...` for at least five calls or `0...10` for up to ten.

```swift
import Testing

@Test func receivesAnEvent() async {
    await confirmation(expectedCount: 1...3) { received in
        received()
    }
}
```

### Raw identifiers as test display names (6.2)

Use a backtick-delimited test function or suite type name to give Swift Testing a display name containing spaces or punctuation.

```swift
import Testing

func square(_ x: Int) -> Int { x * x }

@Test func `square() returns x * x`() {
    #expect(square(4) == 16)
}
```

### Warning-severity Swift Testing issues (6.3)

Pass `severity: .warning` to `Issue.record` to report an issue in the test results while allowing the test to pass.

```swift
import Testing

@Test func reportsFallback() {
    Issue.record("Using a fallback fixture", severity: .warning)
}
```

### Cancelling a running test (6.3)

Call `try Test.cancel()` to cancel a running test and its task hierarchy. In a parameterized test, call it in the case you want to skip.

```swift
import Testing

@Test(arguments: [-1, 1]) func checksPositive(_ value: Int) throws {
    if value < 0 { try Test.cancel() }
    #expect(value > 0)
}
```

### Evaluating a condition outside a test (6.2-interop-and-testing)

Tooling can call `try await condition.evaluate()` on a `ConditionTrait` to get its `Bool` result without constructing a `Test`.

## Exit tests and recorded artifacts

### Swift Testing exit tests (6.2-interop-and-testing)

Use `#expect` or `#require` with `processExitsWith:` to check subprocess termination on macOS, Linux, FreeBSD, OpenBSD, or Windows. Request output with `observing:` to capture `standardErrorContent` or `standardOutputContent` as `[UInt8]`.

```swift
import Testing

@Test func invalidInputTerminates() async throws {
    let result = try await #require(processExitsWith: .failure,
                                    observing: [\.standardErrorContent]) {
        fatalError("Invalid input")
    }
    #expect(!result.standardErrorContent.isEmpty)
}
```

### Exit-test value capture (6.3)

Exit-test closures can capture values from the parent test for use in the subprocess. [ST-0012](https://github.com/swiftlang/swift-evolution/blob/main/proposals/testing/0012-exit-test-value-capturing.md)

### Swift Testing attachments (6.2-interop-and-testing)

`Attachment.record("diagnostic output")` adds a string to the test results, and byte arrays, slices, and contiguous arrays are also attachable. Import `Foundation` alongside `Testing` to attach `Data` or to use `Encodable` or `NSSecureCoding` with `Attachable`.

### Swift Testing image attachments (6.3)

Swift Testing supports image attachments through cross-import overlays for UI frameworks such as UIKit, with image attachment support also available on Windows.

### Source file paths in Swift Testing (6.3)

`SourceLocation.filePath` exposes the path of a recorded source location. [ST-0020](https://github.com/swiftlang/swift-evolution/blob/main/proposals/testing/0020-sourcelocation-filepath.md)

## XCTest diagnostics and UI performance

### XCTest warnings (6.2-interop-and-testing)

Record a warning-severity `XCTIssue` to surface a diagnostic while allowing the test to pass.

```swift
// Inside an XCTestCase method
record(XCTIssue(type: .assertionFailure, compactDescription: "Image differs",
                severity: .warning))
```

### Runtime issue detection in test plans (6.2-interop-and-testing)

Xcode 26 reports runtime diagnostics such as Main Thread Checker and Thread Performance Checker findings as test warnings by default. In the test plan editor, change Runtime Issue Detection to fail tests on these findings or disable it.

### UI hitch measurements (6.2-interop-and-testing)

Pass `XCTHitchMetric(application:)` to `measure` in a UI test to measure hitches during an interaction. Set `.manuallyStop` on `XCTMeasureOptions.invocationOptions` to call `stopMeasuring()` before resetting the UI for the next iteration.

```swift
// Inside a @MainActor XCTestCase method, after launching app
let options = XCTMeasureOptions()
options.invocationOptions = .manuallyStop
let scrollView = app.scrollViews.firstMatch
measure(metrics: [XCTHitchMetric(application: app)], options: options) {
    scrollView.swipeUp(velocity: .fast)
    stopMeasuring()
    scrollView.swipeDown(velocity: .fast)
}
```

## DocC links, output, and symbol graphs

### Type-based DocC overload links (6.1)

Disambiguate a symbol link with parameter types, a return type, or both. Use `_` for a parameter type you can omit, and check ambiguous-link warnings for the shortest suffix that identifies each overload.

```markdown
``doSomething(first:second:)-(String?,_)->Double``
```

### DocC Markdown output (6.3)

Pass `--enable-experimental-markdown-output` to `docc convert` to generate Markdown for symbols, articles, and tutorials alongside the rendered JSON.

### DocC static HTML summaries (6.3)

Pass `--transform-for-static-hosting --experimental-transform-for-static-hosting-with-content` to `docc convert` to embed each page's summary in a `<noscript>` element in its `index.html`, where it is available without JavaScript.

### DocC code-block annotations (6.3)

Pass `--enable-experimental-code-block-annotations` to `docc convert`, then add comma-separated options after the language name. Use `nocopy` to disable copying, `highlight` to mark line numbers, `showLineNumbers` to display them, and `wrap` to choose a wrapping column.

````markdown
```swift, highlight=[1, 3], showLineNumbers, wrap=80, nocopy
let name = "World"
let greeting = "Hello"
print("\(greeting), \(name)!")
```
````

### Inherited documentation in symbol graphs (6.3)

SwiftPM command plugins that generate symbol graphs can control whether the graphs include inherited documentation. [SwiftPM 6.3 release notes](https://github.com/swiftlang/swift-package-manager/blob/main/Documentation/ReleaseNotes/6.3.md)

## Editor indexing, SourceKit, and debugging

### Swift extension for VS Code (6.2)

Install the official `swiftlang.swift-vscode` extension to debug with LLDB, browse targets, dependencies, and tasks in the Swift project panel, and preview rendered DocC pages live.

### Background indexing for SwiftPM projects (6.1)

SourceKit-LSP enables background indexing by default for SwiftPM projects, so cross-module features such as jump to definition stay current between builds.

### Syntactic SourceKit queries and inactive branches

Swift 6.1 omits inactive `#if` branches from syntactic SourceKit results. Tools that need to inspect all branches can parse the source with SwiftSyntax.

### LLDB support for async tasks (6.2)

LLDB can step into an async function across a thread switch and shows the current task at a breakpoint or in the current thread's backtrace. Task names appear in debugger and profiler task context.

### Capturing a backtrace (6.2-language)

Import `Runtime` and call `Backtrace.capture()` to capture the current stack. Call `symbolicated()` to resolve the frames to symbols when available.

```swift
import Runtime

if let frames = try? Backtrace.capture().symbolicated()?.frames {
    print(frames)
}
```

### Debug information when linking object files

For a debuggable Swift 1.0 binary, compile and link in one step with `swiftc -g`, or pass the corresponding `.swiftmodule` files alongside the object files when linking separately.
