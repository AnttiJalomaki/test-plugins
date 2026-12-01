# Standard library

[Skill index](../SKILL.md)

## Time and UUIDs

### Clocks, instants, and conversions

(2.3-language-guide) `kotlin.time.Clock` and `kotlin.time.Instant` are stable in 2.3.0. Remove the `ExperimentalTime` opt-in where it was used only for those APIs. [Release guide](https://kotlinlang.org/docs/whatsnew23.html#standard-library)

(2.1.20-guide) Common code can use `kotlin.time.Clock` and `kotlin.time.Instant` with `@OptIn(ExperimentalTime::class)`. JVM code converts between Java and Kotlin instants with `toKotlinInstant()` and `toJavaInstant()`, while JS code can call `toJSDate()` with millisecond precision. [Guide](https://kotlinlang.org/docs/whatsnew2120.html#new-time-tracking-functionality)

### UUID stability, parsing, and ordering

(2.4.0) The standard library's `kotlin.uuid.Uuid` API is stable. Code using the stabilized API can drop its `ExperimentalUuidApi` opt-in.

(2.1.20-guide) `kotlin.uuid.Uuid.parse()` now accepts plain hexadecimal along with hex-and-dash strings. `Uuid` implements `Comparable`, so UUID collections can use `sorted()` directly under the existing `ExperimentalUuidApi` opt-in. [Guide](https://kotlinlang.org/docs/whatsnew2120.html#changes-in-uuid-parsing-formatting-and-comparability)

(2.3-language-guide) With `ExperimentalUuidApi`, `Uuid.parseOrNull(text)` accepts both supported formats and returns `null` for invalid input. Use `Uuid.parseHexDashOrNull(text)` for dashed input or `Uuid.parseHexOrNull(text)` for plain hexadecimal only. [Release guide](https://kotlinlang.org/docs/whatsnew23.html#support-for-returning-null-when-parsing-invalid-uuids)

### Version 7 UUIDs (2.3-language-guide)

With `ExperimentalUuidApi`, `Uuid.generateV7()` generates version 7 UUIDs with monotonic ordering. To encode a specific instant, use `Uuid.generateV7NonMonotonicAt(Instant.fromEpochMilliseconds(1577836800000))`, which can generate IDs out of order for the same timestamp. [Generation](https://kotlinlang.org/docs/whatsnew23.html#new-functions-to-generate-v4-and-v7-uuids) · [Explicit timestamps](https://kotlinlang.org/docs/whatsnew23.html#support-for-generating-v7-uuids-for-specific-timestamps)

## Collections and arrays

### Equality in intersect and subtract (2.3-language-guide)

`Iterable.intersect()` and `Iterable.subtract()` use the argument's membership semantics for each receiver element before deduplicating the result using ordinary equality. This matters when passing an identity-based collection such as `IdentityHashMap.keys`. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-23.html#correct-iterable-t-intersect-and-iterable-t-subtract-behavior)

### Stable snapshots of map entries (2.3-tooling-guide)

With `@OptIn(ExperimentalStdlibApi::class)`, take an immutable snapshot with `val snapshot = map.entries.map { it.copy() }` before changing the mutable map so you can still use the captured entries afterward. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#new-api-for-creating-immutable-copies-of-map-entry)

### Array resizing with an initializer (2.2-tooling-guide)

With `@OptIn(ExperimentalStdlibApi::class)`, use `val names: Array<String> = arrayOf("Ada").copyOf(3) { "unknown" }` to initialize new slots while retaining the original element type. Primitive arrays have the same overload. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#support-for-copyof-overloads-for-arrays)

### Sorted-order checks (2.4.0)

The standard library can test whether elements are already sorted without sorting them first.

### Iterable equality and distinctness checks (2026-09-jetbrains-kotlin-release-notes)

Use `allEqual()` or `allDistinct()` to check whether all elements compare equal or are pairwise distinct. The corresponding `allEqualBy { ... }` and `allDistinctBy { ... }` compare selected keys, for example `listOf("a", "bb").allDistinctBy { it.length }`. [KT-10380](https://youtrack.jetbrains.com/issue/KT-10380) [KT-30270](https://youtrack.jetbrains.com/issue/KT-30270) [KT-87166](https://youtrack.jetbrains.com/issue/KT-87166)

## Atomics

### Common atomics and Java interop (2.1.20-guide)

The standard library provides common atomic types in `kotlin.concurrent.atomics` under `@OptIn(ExperimentalAtomicApi::class)`. On JVM, `asJavaAtomic()` and `asKotlinAtomic()` expose the same atomic object through either API. [Guide](https://kotlinlang.org/docs/whatsnew2120.html#common-atomic-types)

### Atomic array transformations (2.2-tooling-guide)

With `@OptIn(ExperimentalAtomicApi::class)`, common atomic arrays can apply an atomic transform at an index, as in `array.updateAndFetchAt(0) { it * 2 }`. `updateAt` returns `Unit`, `fetchAndUpdateAt` returns the previous value, and `updateAndFetchAt` returns the updated value. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#new-update-functions-for-common-atomic-types)

## Encoding and assertions

### PEM Base64 (2.2-language-guide)

Use `kotlin.io.encoding.Base64.Pem.encode(bytes)` for MIME-style Base64 with 64-character lines. On the JVM, use `output.encodingWith(Base64.Pem)` or `input.decodingWith(Base64.Pem)` to process a stream. [Guide](https://kotlinlang.org/docs/whatsnew22.html#stable-base64-encoding-and-decoding)

### Lazy assertion messages (2026-09-jetbrains-kotlin-release-notes)

`kotlin.test` supports assertion message suppliers, so assertions can build a failure message only when needed. [KT-31305](https://youtrack.jetbrains.com/issue/KT-31305)
