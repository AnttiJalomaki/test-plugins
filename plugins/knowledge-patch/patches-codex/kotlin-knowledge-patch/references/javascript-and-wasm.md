# JavaScript and Wasm

[Skill index](../SKILL.md)

## Build environments, dependencies, and npm publication

### JS and Wasm Gradle environment properties (2.1.20-guide)

Migrate direct assignments on legacy extensions such as `NodeJsExtension` to Provider API properties on `*EnvSpec` types such as `NodeJsEnvSpec` and `YarnRootEnvSpec`. Gradle can handle property assignment syntax in build scripts, while plugins built without `kotlin-dsl` need explicit setters. [Guide](https://kotlinlang.org/docs/whatsnew2120.html#migration-to-provider-api-for-kotlin-wasm-and-kotlin-js-properties)

```kotlin
the<NodeJsEnvSpec>().version.set("22.14.0")
```

### Removed JS and Wasm task aliases (2.1.20-guide)

Replace `jsRun` and `jsBrowserRun` with `jsBrowserDevelopmentRun`, `jsNodeRun` with `jsNodeDevelopmentRun`, and `jsBrowserWebpack` with `jsBrowserProductionWebpack` or `jsBrowserDistribution`. For Wasm, use the same mappings with the `wasmJs` prefix in place of `js`. [Guide](https://kotlinlang.org/docs/whatsnew2120.html#migration-to-provider-api-for-kotlin-wasm-and-kotlin-js-properties)

### Separate Kotlin/Wasm build infrastructure (2.2-language-guide)

`wasmJs` now uses `build/wasm`, `kotlinWasmNpmInstall`, and `wasmRootPackageJson`. For Wasm-specific configuration, use `WasmNodeJsEnvSpec` and `WasmYarnRootEnvSpec`, leaving `NodeJsEnvSpec` and `YarnRootEnvSpec` for Kotlin/JS. [Guide](https://kotlinlang.org/docs/whatsnew22.html#build-infrastructure-for-wasm-target-separated-from-javascript-target)

### npm tooling dependencies and lockfiles for wasmJs (2.2-tooling-guide)

Tooling dependencies now install under `<kotlin-user-home>/kotlin-npm-tooling/<yarn|npm>/hash/node_modules`, while project dependencies install under `build/wasm/node_modules`. Project lockfiles track project dependencies only, and the plugin deletes `yarn.lock` when the last npm dependency is removed. [Tooling dependencies](https://kotlinlang.org/docs/whatsnew2220.html#separated-npm-dependencies) · [Yarn lockfiles](https://kotlinlang.org/docs/whatsnew2220.html#elimination-of-empty-yarn-lock-files)

### Wasm tool configuration imports (2.3-language-guide)

Imports for D8 and Binaryen environment specifications and plugins now error under `org.jetbrains.kotlin.gradle.targets.js`. Move the imports to `org.jetbrains.kotlin.gradle.targets.wasm`, for example `org.jetbrains.kotlin.gradle.targets.wasm.binaryen.BinaryenEnvSpec`. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-23.html#deprecate-migrated-d8-and-binaryen-properties)

### Kotlin/JS Yarn lock regeneration (2.4.10)

`kotlinUpgradeYarnLock` now regenerates the lockfile even when `kotlinNpmInstall` is up to date, so `kotlinStoreYarnLock` can store the regenerated file. [KT-86057](https://youtrack.jetbrains.com/issue/KT-86057)

### Publish Kotlin/JS and Kotlin/Wasm artifacts to npm (language-roadmap)

Use the Gradle plugin ID `org.jetbrains.kotlin.npm-publish` to publish Kotlin/JS and Kotlin/Wasm artifacts to npm. [Gradle plugin](https://plugins.gradle.org/plugin/org.jetbrains.kotlin.npm-publish)

## JavaScript exports and TypeScript consumers

### JavaScript exports for expected declarations (2.2-language-guide)

Put `@JsExport` on the `expect` declaration in `commonMain` and on its corresponding `actual` in `jsMain`. The JavaScript implementation must use exportable types. [Guide](https://kotlinlang.org/docs/whatsnew22.html#support-for-jsexport-in-multiplatform-expect-declarations)

### JavaScript `Promise<Unit>` exports (2.2-language-guide)

A function returning `Promise<Unit>` can now use `@JsExport`. Its TypeScript declaration returns `Promise<void>`. [Guide](https://kotlinlang.org/docs/whatsnew22.html#ability-to-use-jsexport-with-the-promise-unit-type)

### Suspend exports to JavaScript (2.3-language-guide)

Enable `-Xenable-suspend-function-exporting` in the Kotlin/JS compiler options to use `@JsExport` on suspend functions and types containing them. For example, `@JsExport suspend fun answer(): Int = 42` is callable as `await answer()` in JavaScript and returns a `Promise<number>` in TypeScript. [Release guide](https://kotlinlang.org/docs/whatsnew23.html#new-export-of-suspend-function-with-jsexport)

### TypeScript declarations for static suspend functions (2.3.0)

Kotlin/JS 2.3.21 fixes the generated `.d.ts` declaration for a suspend function marked `@JsStatic` in a class companion. [KT-85047](https://youtrack.jetbrains.com/issue/KT-85047)

### Exported interface companions in JavaScript (2.3-language-guide)

Call an exported interface companion through `Foo.Companion.bar()` across all module systems, or annotate `bar` with `@JsStatic` in the companion to expose `Foo.bar()`. Collection factories use the direct form `KtList.fromJsArray([1, 2, 3])` even in ES modules. [Companion exports](https://kotlinlang.org/docs/whatsnew23.html#unified-companion-object-access-across-js-module-systems) · [Interface statics](https://kotlinlang.org/docs/whatsnew23.html#support-for-jsstatic-annotations-in-interfaces-with-companion-objects)

### JavaScript default exports (2.3-language-guide)

`@JsExport.Default fun workerName() = "worker"` generates an ES module default export. For other module systems, the annotation behaves like regular `@JsExport`. [Release guide](https://kotlinlang.org/docs/whatsnew23.html#support-for-javascript-default-exports)

### Declaration-level JS qualifiers (2.3-language-guide)

Apply `@JsQualifier` to an individual external function or class alongside ordinary declarations in the same file, for example `@JsQualifier("jsPackage") private external fun jsFun()`. [Release guide](https://kotlinlang.org/docs/whatsnew23.html#jsqualifier-annotation-allowed-in-individual-functions-and-classes)

### JavaScript export for value classes (2.4.0)

Kotlin/JS can export Kotlin value classes to JavaScript.

### JavaScript export of annotation classes (2026-09-jetbrains-kotlin-release-notes)

Kotlin/JS can export annotation classes to JavaScript and TypeScript. [KT-85599](https://youtrack.jetbrains.com/issue/KT-85599)

### Long and LongArray representations

(2.2-tooling-guide) For Kotlin/JS builds targeting ES2020, add `-Xes-long-as-bigint` to `js.compilerOptions.freeCompilerArgs` to represent `Long` as JavaScript `bigint`, and also add `-XXLanguage:+JsAllowLongInExportedDeclarations` to use `Long` in `@JsExport` signatures. [Representation](https://kotlinlang.org/docs/whatsnew2220.html#usage-of-the-bigint-type-to-represent-kotlin-s-long-type) · [Exports](https://kotlinlang.org/docs/whatsnew2220.html#usage-of-long-in-exported-declarations)

(2.3-language-guide) With the experimental `-Xes-long-as-bigint` option, Kotlin/JS now represents a `LongArray` as a JavaScript `BigInt64Array`. Update JavaScript callers to pass typed arrays to affected APIs. [Release guide](https://kotlinlang.org/docs/whatsnew23.html#usage-of-the-bigint64array-type-to-represent-kotlin-s-longarray-type)

### Implementing Kotlin/JS interfaces in TypeScript (2.3-tooling-guide)

In `js { }`, call `generateTypeScriptDefinitions()` and add `-Xenable-implementing-interfaces-from-typescript` to `compilerOptions.freeCompilerArgs`. Implement the exported interface with `readonly [Interface.Symbol] = true` and delegate to Kotlin defaults through `Interface.DefaultImpls` if needed. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#implementing-kotlin-interfaces-from-javascript-typescript)

```kotlin
@JsExport
interface Logger {
    fun log(): String = "default"
}
```

```typescript
import { Logger } from "my-kmp-library"

class ConsoleLogger implements Logger {
    readonly [Logger.Symbol] = true
    log(): string {
        return Logger.DefaultImpls.log(this)
    }
}
```

### Copying plain JavaScript objects (2.2-language-guide)

Call the generated companion function for a `@JsPlainObject` interface, for example `User.copy(user, age = 35)`. [Guide](https://kotlinlang.org/docs/whatsnew22.html#fix-for-copy-in-jsplainobject-interfaces)

### Interface reflection on Kotlin/JS (2.2-tooling-guide)

With `@OptIn(ExperimentalStdlibApi::class)`, Kotlin/JS can use `klass.isInterface` on a `KClass<*>` to identify a Kotlin interface. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#support-for-identifying-interface-types-through-reflection-in-kotlin-js)

### Kotlin/JS inheritance from external classes (2026-10-jetbrains-kotlin-release-notes)

In Kotlin/JS 2.4.21, a regular Kotlin class can extend an `external` class while declaring a companion object. [KT-89363](https://youtrack.jetbrains.com/issue/KT-89363)

## JavaScript compilation and runtime fixes

### SWC transpilation and inline JavaScript syntax

(2.3-tooling-guide) Set `kotlin.js.delegated.transpilation=true` in `gradle.properties` to opt in to SWC as the Kotlin/JS transpiler. Kotlin 2.3.20 still limits inline `js(...)` snippets to ES5 syntax. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#support-for-swc-compilation-platform)

(2.4.0) Kotlin/JS now accepts ES2015 features in inline `js(...)` snippets.

### Compiler-generated declarations in Kotlin/JS incremental builds (2.3.0)

Kotlin/JS 2.3.21 supports top-level declarations generated by compiler plugins when incremental compilation is enabled. [KT-82395](https://youtrack.jetbrains.com/issue/KT-82395)

### Serialization in whole-program Kotlin/JS builds (2.3.0)

Kotlin 2.3.21 fixes the `Serializer for class not found` error with Kotlin/JS IR output granularity set to `whole-program`. [KT-84633](https://youtrack.jetbrains.com/issue/KT-84633)

### Kotlin/JS production member minification (2026-10-jetbrains-kotlin-release-notes)

Kotlin/JS 2.4.21 restores member name minification in production builds. [KT-89449](https://youtrack.jetbrains.com/issue/KT-89449)

### Kotlin/JS standard library on older engines (2.2.0)

Kotlin 2.2.21 removes the accidental requirement for an ES2020-compatible engine introduced by a `BigInt` literal in the Kotlin/JS standard library. [KT-80873](https://youtrack.jetbrains.com/issue/KT-80873)

### Expression returns on Kotlin/JS (2.1.20)

On Kotlin/JS 2.1.20, returning an expression can unexpectedly throw `KotlinNothingValueException`. Kotlin 2.1.21 fixes the regression. [KT-76663](https://youtrack.jetbrains.com/issue/KT-76663)

### Node.js arguments to main (2.2-tooling-guide)

Use `kotlin { js { nodejs { passCliArgumentsToMainFunction() } } }` to pass only user arguments to `main(args: Array<String>)`. Remove any corresponding `args.drop(2)` workaround. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#new-dsl-function-for-cleaner-arguments)

## Browser tests and Wasm debugging

### Kotlin/JS browser tests (2026-09-jetbrains-kotlin-release-notes)

The new Gradle browser-test DSL integrates Playwright and lets you configure a development-server URL or use a custom browser executable. The Kotlin/Wasm plugin rejects this DSL. [KT-86260](https://youtrack.jetbrains.com/issue/KT-86260) [KT-86715](https://youtrack.jetbrains.com/issue/KT-86715) [KT-87023](https://youtrack.jetbrains.com/issue/KT-87023) [KT-87501](https://youtrack.jetbrains.com/issue/KT-87501)

### Wasm browser debugger formatters (2.1.20-guide)

Kotlin/Wasm development builds include custom formatters by default. Enable them in the browser's developer tools, and add `-Xwasm-debugger-custom-formatters` to `wasmJs.compilerOptions.freeCompilerArgs` if you need them in production builds. [Guide](https://kotlinlang.org/docs/whatsnew2120.html#custom-formatters-enabled-by-default)

### Wasm DWARF debugging (2.1.20-guide)

Pass `-Xwasm-generate-dwarf` to embed DWARF data in the Wasm binary for stepping through code and inspecting variables with a compatible VM and debugger. [Guide](https://kotlinlang.org/docs/whatsnew2120.html#support-for-dwarf-to-debug-kotlin-wasm-code)

### Browser debugging for Wasm development runs (2.2-tooling-guide)

Gradle browser development runs now serve Kotlin sources automatically. Remove manual `devServer.static` entries added to expose the project root and use these tasks locally because they serve project sources. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#support-for-debugging-in-browsers-without-configuration)

### Kotlin/Wasm test startup (2.1.20)

Kotlin/Wasm tests can fail to start on 2.1.20 with `export startUnitTests was not found`. Kotlin 2.1.21 fixes the regression. [KT-76161](https://youtrack.jetbrains.com/issue/KT-76161)

## Wasm runtime, interop, and exceptions

### Kotlin/Wasm browser target reaches Beta (language-roadmap)

The Kotlin/Wasm `wasm-js` target is Beta. [KT-75370](https://youtrack.jetbrains.com/issue/KT-75370)

### Browser requirements for Kotlin/Wasm (multiplatform-interop)

For default `wasmJs` builds, check that the browser supports both WebAssembly garbage collection and the legacy WebAssembly exception-handling proposal. [Kotlin/Wasm overview](https://kotlinlang.org/docs/wasm-overview.html)

### Wasm exception handling (2.3-language-guide)

`wasmWasi` now emits the new WebAssembly exception-handling instructions by default, so use a WASI runtime that supports the new proposal. On `wasmJs`, enable the new proposal explicitly with `-Xwasm-use-new-exception-proposal`. [Release guide](https://kotlinlang.org/docs/whatsnew23.html#new-exception-handling-proposal-enabled-by-default-for-wasmwasi)

### Exceptions crossing the Wasm and JavaScript boundary (2.2-tooling-guide)

In browsers with `WebAssembly.JSTag` (Chrome 115+, Firefox 129+, Safari 18.4+), JavaScript can catch Kotlin exceptions as JavaScript errors. A JavaScript exception that propagates through Wasm back to JavaScript keeps its JavaScript representation. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#improved-exception-handling-in-kotlin-wasm-and-javascript-interop)

### Kotlin/Wasm exceptions in JavaScriptCore (2.2.0)

Kotlin 2.2.21 fixes exception handling in JavaScriptCore, including `JsException` failures on Safari 18.2 and 18.3. [KT-81372](https://youtrack.jetbrains.com/issue/KT-81372) · [KT-80018](https://youtrack.jetbrains.com/issue/KT-80018)

### Wrong-type lambda arguments on Wasm (2026-10-jetbrains-kotlin-release-notes)

If a value of the wrong type reaches a `(T) -> R` lambda on Kotlin/Wasm 2.4.21, the call throws a catchable `ClassCastException`. [KT-89267](https://youtrack.jetbrains.com/issue/KT-89267)

### Wasm serialization with class upper bounds (2026-10-jetbrains-kotlin-release-notes)

Kotlin/Wasm 2.4.21 emits valid Wasm for `@Serializable` generic classes whose type parameters have class upper bounds. [KT-89275](https://youtrack.jetbrains.com/issue/KT-89275)

### Wasm initialization during instantiation (2.3-tooling-guide)

Wasm modules now initialize during instantiation, so remove post-instantiation JavaScript calls to `_initialize()`. Review uses of `@EagerInitialization` because initializer code can run before module initialization finishes. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#breaking-changes-and-deprecations)

### Qualified class names

(2.3-language-guide) Both Wasm targets now enable `KClass.qualifiedName` by default, so builds can remove `-Xwasm-kclass-fqn`. [Release guide](https://kotlinlang.org/docs/whatsnew23.html#fully-qualified-names-enabled-by-default)

(2.2-tooling-guide) Calls to `KClass.qualifiedName` now require `-Xwasm-kclass-fqn` in the target's `compilerOptions.freeCompilerArgs`. The flag embeds qualified class names in the Wasm binary. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#new-compiler-error-in-fully-qualified-class-names)

### Calling JavaScript objects from Wasm (2.3-tooling-guide)

In `wasmJs`, annotate an `invoke` operator on an external class or interface with `kotlin.js.nativeInvoke` to call the underlying JavaScript object as a function. Opt in to `ExperimentalWasmJsInterop` and expect a compiler warning for this temporary interop feature. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#support-for-nativeinvoke-annotation)

```kotlin
import kotlin.js.nativeInvoke

@OptIn(ExperimentalWasmJsInterop::class)
external class JsAction {
    @nativeInvoke
    operator fun invoke(data: String)
}

fun run(action: JsAction) = action("Run task")
```

### Wasm range checks (2026-09-jetbrains-kotlin-release-notes)

Kotlin/Wasm enables range checks by default. [KT-73452](https://youtrack.jetbrains.com/issue/KT-73452)

### WebAssembly memory access (2026-09-jetbrains-kotlin-release-notes)

Kotlin/Wasm prohibits using `wasmExports` and provides a dedicated API for obtaining a reference to Wasm memory. [KT-86242](https://youtrack.jetbrains.com/issue/KT-86242) [KT-86245](https://youtrack.jetbrains.com/issue/KT-86245)

### WASI runtime and standard library (2026-09-jetbrains-kotlin-release-notes)

The Kotlin Gradle plugin supports Wasmtime as a runtime for `wasmWasi`. The compiler distribution includes the WASI standard library, whose `readln()` and `readlnOrNull()` now read standard input on WASI. [KT-86633](https://youtrack.jetbrains.com/issue/KT-86633) [KT-83434](https://youtrack.jetbrains.com/issue/KT-83434) [KT-85506](https://youtrack.jetbrains.com/issue/KT-85506)

### WebAssembly Component Model support (2.4.0)

Kotlin/Wasm adds support for the WebAssembly Component Model.

## Wasm compilation and output

### Incremental compilation for Kotlin/Wasm (2.4.0)

Kotlin/Wasm now enables incremental compilation by default.

### Wasm compilation mode (2026-09-jetbrains-kotlin-release-notes)

Set the Gradle property `kotlin.wasm.compilationMode` to control how Wasm output is split into modules. Multimodule compilation can be limited to development builds. [KT-86919](https://youtrack.jetbrains.com/issue/KT-86919) [KT-87583](https://youtrack.jetbrains.com/issue/KT-87583) [KT-87258](https://youtrack.jetbrains.com/issue/KT-87258)

### Kotlin/Wasm incremental compiler output (2.4.10)

Kotlin/Wasm produces the complete set of compiler output files when `multimodule-closed-world` and incremental compilation are both enabled. [KT-87066](https://youtrack.jetbrains.com/issue/KT-87066)
