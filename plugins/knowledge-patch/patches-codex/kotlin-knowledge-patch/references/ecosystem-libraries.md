# Ecosystem libraries

[Skill index](../SKILL.md)

## Serialization APIs and polymorphism

### Stable JSON APIs in kotlinx.serialization 1.10.0 (ecosystem-changelogs)

Drop the experimental opt-in where it was used only for `decodeEnumsCaseInsensitive`, `allowTrailingComma`, `allowComments`, `prettyPrintIndent`, `@EncodeDefault` and its modes, `JsonUnquotedLiteral`, unsigned `JsonPrimitive` overloads, or JSON DSL overloads that take `Nothing?`. [API stabilization](https://github.com/Kotlin/kotlinx.serialization/blob/master/CHANGELOG.md#stabilization-of-apis)

### Stable descriptor APIs (ecosystem-changelogs)

In kotlinx.serialization 1.8.0, most `SerialDescriptor` APIs and builders are stable. `PolymorphicKind` still requires opt-in, and `@SealedSerializationApi` marks APIs intended for callers whose implementations are reserved by the library. [Descriptor stabilization](https://github.com/Kotlin/kotlinx.serialization/blob/master/CHANGELOG.md#stabilization-of-serialdescriptor-api-and-sealedserializationapi-annotation)

### Registering sealed branches in open polymorphic hierarchies (ecosystem-changelogs)

In kotlinx.serialization 1.10.0, use `subclassesOfSealed` in a `SerializersModule` polymorphic registration to register the known subclasses of a sealed branch. This is useful when the root is an interface and several of its branches are sealed. [Polymorphism changes](https://github.com/Kotlin/kotlinx.serialization/blob/master/CHANGELOG.md#polymorphism-improvements)

### Contextual serializer lookup for interfaces (ecosystem-changelogs)

From kotlinx.serialization 1.7.0, `module.serializer<SomeInterface>()` checks for a contextual registration first when `SomeInterface` is non-sealed. With no registration it falls back to `PolymorphicSerializer`. [Interface serializer lookup](https://github.com/Kotlin/kotlinx.serialization/blob/master/CHANGELOG.md#important-change-priority-of-polymorphicserializer-for-interfaces-during-call-to-serializer-function)

### JSON discriminator collisions (ecosystem-changelogs)

In kotlinx.serialization 1.10.0, encoding throws `SerializationException` when a transformed property name collides with the class discriminator. Collision checks also cover `ClassDiscriminatorMode.ALL_JSON_OBJECTS` and serializers supplied by `polymorphicDefaultSerializer`. Decoding permits the conflicting key in both open and sealed polymorphic hierarchies. [Polymorphism changes](https://github.com/Kotlin/kotlinx.serialization/blob/master/CHANGELOG.md#polymorphism-improvements)

### Unused serialization results (ecosystem-changelogs)

With Kotlin 2.3's unused return value checker enabled, kotlinx.serialization 1.10.0 reports unused results from calls such as `Json.encodeToString(...)`. [Return value checker support](https://github.com/Kotlin/kotlinx.serialization/blob/master/CHANGELOG.md#readiness-for-return-value-checker)

### Serial name on missing-field errors (ecosystem-changelogs)

Read `MissingFieldException.serialName` in kotlinx.serialization 1.10.0 to identify the serial name of the type whose required fields were missing. [Exception change](https://github.com/Kotlin/kotlinx.serialization/blob/master/CHANGELOG.md#general-improvements)

### Keeping a generated serializer alongside a custom one (ecosystem-changelogs)

With kotlinx.serialization 1.7.2 and Kotlin 2.0.20 or later, put `@KeepGeneratedSerializer` beside `@Serializable(with = MySerializer::class)` on the class. The custom serializer can delegate to `MyType.generatedSerializer()` when it needs the plugin-generated behavior. [Generated serializer retention](https://github.com/Kotlin/kotlinx.serialization/blob/master/CHANGELOG.md#keeping-generated-serializers)

### Serialization race fix in Kotlin 2.3.10 (release-catalogs)

Upgrade from Kotlin 2.3.0 to 2.3.10 for the fix to a rare race condition involving `kotlinx.serialization`. [KT-83984](https://youtrack.jetbrains.com/issue/KT-83984)

## Serialization formats and streaming

### Serializing `kotlin.time.Instant` (ecosystem-changelogs)

Use kotlinx.serialization 1.9.0 with Kotlin 2.2 or later to serialize `kotlin.time.Instant`. The default serializer uses the instant's string representation. Select `@Serializable(with = InstantComponentSerializer::class)` on a property to encode its components. [Instant serializers](https://github.com/Kotlin/kotlinx.serialization/blob/master/CHANGELOG.md#add-kotlintimeinstant-serializers)

### Nullable types in JSON transforming serializers (ecosystem-changelogs)

Starting with kotlinx.serialization 1.8.1, the type argument to `JsonTransformingSerializer` can be nullable. For example, `JsonTransformingSerializer<String?>` can delegate to `String.serializer().nullable`. [Serializer changes](https://github.com/Kotlin/kotlinx.serialization/blob/master/CHANGELOG.md#improvements)

### JSON streams with kotlinx-io (ecosystem-changelogs)

Add the `kotlinx-serialization-json-io` artifact, available from 1.7.1, to use `Json.encodeToSink`, `Json.decodeFromSource`, and `Json.decodeSourceToSequence` with kotlinx-io. The sequence API decodes multiple values lazily. [kotlinx-io integration](https://github.com/Kotlin/kotlinx.serialization/blob/master/CHANGELOG.md#add-integration-with-a-kotlinx-io-library)

### Reading large JSON strings in chunks (ecosystem-changelogs)

Custom deserializers can use `ChunkedDecoder` to consume a JSON string incrementally. This interface is available on decoders for string and stream inputs. [Chunked decoding](https://github.com/Kotlin/kotlinx.serialization/blob/master/CHANGELOG.md#ability-to-read-buffered-huge-strings-in-custom-json-deserializers)

### ProtoBuf `oneof` fields (ecosystem-changelogs)

Annotate the property for a ProtoBuf `oneof` with `@ProtoOneOf` and model its alternatives as serializable sealed subtypes. Put each wire field number on its alternative's payload property. [ProtoBuf oneof](https://github.com/Kotlin/kotlinx.serialization/blob/master/CHANGELOG.md#oneof-support-in-protobuf)

```kotlin
import kotlinx.serialization.ExperimentalSerializationApi
import kotlinx.serialization.Serializable
import kotlinx.serialization.protobuf.ProtoNumber
import kotlinx.serialization.protobuf.ProtoOneOf

@OptIn(ExperimentalSerializationApi::class)
@Serializable
sealed interface Contact {
    @Serializable data class Email(@ProtoNumber(1) val address: String) : Contact
    @Serializable data class Phone(@ProtoNumber(2) val number: String) : Contact
}

@OptIn(ExperimentalSerializationApi::class)
@Serializable
data class Entry(@ProtoOneOf val contact: Contact)
```

### Nullable keys and values in ProtoBuf maps (ecosystem-changelogs)

Kotlinx.serialization 1.8.1 can encode null map keys and values in ProtoBuf. Declare the nullable type arguments in the Kotlin model, for example `Map<String?, Int?>`. [ProtoBuf changes](https://github.com/Kotlin/kotlinx.serialization/blob/master/CHANGELOG.md#improvements)

### CBOR settings for COSE (ecosystem-changelogs)

Kotlinx.serialization 1.7.2 adds `Cbor.CoseCompliant`, numeric labels via `@CborLabel` and `preferCborLabelsOverNames`, flags to encode and verify tags, `useDefiniteLengthEncoding`, and `alwaysUseByteString`. Apply any required canonical key ordering yourself. Custom serializers can read the settings through `CborEncoder` and `CborDecoder`. [CBOR configuration](https://github.com/Kotlin/kotlinx.serialization/blob/master/CHANGELOG.md#cbor-feature-set-for-cose-compliance)

### HOCON-specific serializers (ecosystem-changelogs)

Use `HoconEncoder` and `HoconDecoder` in serializers that need to work with HOCON-specific values. The HOCON artifact supplies `ConfigMemorySizeSerializer` and `JavaDurationSerializer`. [HOCON serializers](https://github.com/Kotlin/kotlinx.serialization/blob/master/CHANGELOG.md#hoconencoder-and-hocondecoder-interfaces-and-hocon-specific-serializers)

## Coroutines, flows, and cancellation

### `stateIn` with an empty flow or a cancelled scope (ecosystem-changelogs)

In kotlinx.coroutines 1.10.2, the suspending `flow.stateIn(scope)` call no longer hangs when upstream completes without emitting or when the scope was already cancelled. [Coroutines 1.10.2](https://github.com/Kotlin/kotlinx.coroutines/blob/master/CHANGES.md#version-1102)

### Flow quantifiers (ecosystem-changelogs)

Kotlinx.coroutines 1.10.0 adds `flow.any { ... }`, `flow.all { ... }`, and `flow.none { ... }` as terminal predicate checks on a `Flow`. [Coroutines 1.10.0](https://github.com/Kotlin/kotlinx.coroutines/blob/master/CHANGES.md#version-1100)

### Flow batching (ecosystem-changelogs)

Kotlinx.coroutines 1.9.0 adds `flow.chunked(size)`, which emits lists of upstream elements in batches of the specified size. [Coroutines 1.9.0 features](https://github.com/Kotlin/kotlinx.coroutines/blob/master/CHANGES.md#features)

### Cancellation cleanup for resumed continuations (ecosystem-changelogs)

The `CancellableContinuation.resume` overload with `onCancellation` is stable in kotlinx.coroutines 1.9.0. The callback receives the cause, the undelivered value, and the coroutine context, so it can release a resource without capturing it. For example, `continuation.resume(resource) { _, undelivered, _ -> undelivered.close() }`. [Coroutines 1.9.0 API changes](https://github.com/Kotlin/kotlinx.coroutines/blob/master/CHANGES.md#deprecations-and-promotions)

### Coroutine test timeout (ecosystem-changelogs)

Since kotlinx.coroutines 1.8.0, `runTest` defaults to a 60-second timeout. Set `-Dkotlinx.coroutines.test.default_timeout=10s` on the test JVM to change the default across the suite. [Coroutines 1.8.0](https://github.com/Kotlin/kotlinx.coroutines/blob/master/CHANGES.md#version-180)

### Coroutines debug agent packaging (ecosystem-changelogs)

In kotlinx.coroutines 1.10.0, update direct references to `kotlinx.coroutines.debug.AgentPremain` to `kotlinx.coroutines.debug.internal.AgentPremain`. The `kotlinx-coroutines-debug` artifact no longer shades Byte Buddy. [Coroutines 1.10.0](https://github.com/Kotlin/kotlinx.coroutines/blob/master/CHANGES.md#version-1100)

### Coroutine creation stack traces (ecosystem-changelogs)

Since kotlinx.coroutines 1.8.0, `DebugProbes` leaves creation stack traces disabled by default. Set `DebugProbes.enableCoroutineCreationStackTraces = true` when a debug session needs them. [Coroutines 1.8.0](https://github.com/Kotlin/kotlinx.coroutines/blob/master/CHANGES.md#version-180)

## Ktor networking and OpenAPI

### Ktor WebAssembly target (conference-updates)

Ktor 3 supports targeting WebAssembly. [Ktor release notes](https://blog.jetbrains.com/kotlin/2025/02/ktor-3-1-0-release/)

### Ktor OpenAPI client and server support (language-roadmap)

Ktor supports working with OpenAPI specifications in both client and server applications. [KTOR-8316](https://youtrack.jetbrains.com/issue/KTOR-8316)

### OpenAPI generation in Ktor 3.4.0 (release-catalogs)

Ktor 3.4.0 can generate an OpenAPI specification for a server API. [Release announcement](https://blog.jetbrains.com/kotlin/2026/01/ktor-3-4-0-is-now-available/)

### Zstandard response compression (release-catalogs)

The Ktor 3.4.0 server Compression plugin supports the `zstd` content encoding. [Release announcement](https://blog.jetbrains.com/kotlin/2026/01/ktor-3-4-0-is-now-available/)

### Duplex streaming with OkHttp (release-catalogs)

The Ktor 3.4.0 OkHttp client engine supports duplex streaming, so the client can receive the response while it is still sending the request body. [Release announcement](https://blog.jetbrains.com/kotlin/2026/01/ktor-3-4-0-is-now-available/)

### Structured concurrency for HTTP requests (release-catalogs)

Ktor 3.4.0 integrates structured concurrency with the HTTP request lifecycle so request work can be scoped to that lifecycle. [Release announcement](https://blog.jetbrains.com/kotlin/2026/01/ktor-3-4-0-is-now-available/)

### Android dexing with Ktor 3.2 (release-catalogs)

Ktor 3.2.2 fixes an Android D8 compatibility issue. Use that patch version if D8 fails to dex a Ktor 3.2 dependency because of the issue. [Release announcement](https://blog.jetbrains.com/kotlin/2025/07/ktor-3-2-0-is-now-available-2/)

### Ktor WebRTC client (language-roadmap)

Ktor provides a WebRTC client for peer-to-peer connections. [KTOR-7958](https://youtrack.jetbrains.com/issue/KTOR-7958)

## Database access

### R2DBC in Exposed 1.0 (release-catalogs)

Exposed 1.0 supports R2DBC for non-blocking database access. [Release announcement](https://blog.jetbrains.com/kotlin/2026/01/exposed-1-0-is-now-available/)

## Koog agents and integrations

### Koog agents in IDEs via ACP (release-catalogs)

Koog's native ACP integration lets an ACP-compatible IDE connect to a custom Koog agent. [Integration guide](https://blog.jetbrains.com/ai/2026/02/koog-x-acp-connect-an-agent-to-your-ide-and-more/)

### Agent2Agent support in Koog 0.5.0 (release-catalogs)

Koog 0.5.0 supports the Agent2Agent (A2A) protocol for communication with other A2A-compatible agents. [Release announcement](https://blog.jetbrains.com/ai/2025/10/koog-0-5-0-is-out-smarter-tools-persistent-agents-and-simplified-strategy-design/)

### Ktor integration in Koog 0.4.0 (release-catalogs)

Koog 0.4.0 adds a Ktor integration for deploying agents in a Ktor application. [Release announcement](https://blog.jetbrains.com/ai/2025/08/koog-0-4-0-is-out-observable-predictable-and-deployable-anywhere-you-build/)

### Koog iOS target (release-catalogs)

Koog 0.4.0 adds an iOS target for multiplatform projects that use Koog. [Release announcement](https://blog.jetbrains.com/ai/2025/08/koog-0-4-0-is-out-observable-predictable-and-deployable-anywhere-you-build/)

### Native structured output in Koog 0.4.0 (release-catalogs)

Koog 0.4.0 can use a compatible model's native structured output to request data in a specified shape. [Release announcement](https://blog.jetbrains.com/ai/2025/08/koog-0-4-0-is-out-observable-predictable-and-deployable-anywhere-you-build/)
