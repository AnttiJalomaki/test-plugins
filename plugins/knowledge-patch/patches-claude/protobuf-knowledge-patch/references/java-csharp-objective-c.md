# Java, C#, and Objective-C runtimes

## Java generated APIs and runtime changes

### Java file classes and nesting overrides

(2024)

Edition 2024 replaces `java_multiple_files` with `nest_in_file_class` and generates top-level types in separate files by default. The outer class for `foo/bar_baz.proto` now defaults to `BarBazProto`, so pin the previous name if callers depend on it.

```proto
option java_outer_classname = "BarBaz";
```

(edition-2026-guide)

Import `google/protobuf/java_features.proto` and set `nest_in_file_class = YES` on each message, enum, or service whose generated type should stay inside the Java file class.

```proto
message LegacyRecord {
  option features.(pb.java).nest_in_file_class = YES;
}
```

### Java large enums and option scope

(2024)

Enable `large_enum` to generate Java enums beyond the usual constant limits. Callers must replace enum `switch` statements on these values with comparisons.

(protobuf-editions)

Set `features.(pb.java).large_enum = true` on an individual enum from Edition 2024. The file-level option sets the default for all enums in that file.

```proto
edition = "2024";
import option "google/protobuf/java_features.proto";

enum Status {
  option features.(pb.java).large_enum = true;
  STATUS_UNSPECIFIED = 0;
}
```

(34.0)

The Java lite generator now honors the `large_enum` feature.

### Java initialization checks

(34.0)

Generated Java `isInitialized()` methods are deprecated where the generator can determine that there are no required fields to check.

### Java runtime use of `sun.misc.Unsafe`

(36.0)

Standard generated Java code can run with the new runtime without using `sun.misc.Unsafe`. The Lite runtime paths still use it, so account for Lite dependencies when moving to a JVM that restricts Unsafe access. [Java release notes](https://github.com/protocolbuffers/protobuf/releases/tag/v36.0)

### Java `FieldOrder` removal

(36.0)

Java removes the experimental `FieldOrder` enum. Update callers that reference it before switching runtimes. [Enum removal](https://github.com/protocolbuffers/protobuf/commit/ec52338ef068245df952ecbfcfee8ad3fb44a180)

### Java oneof descriptor collision warnings

(36.0)

Java warns about potential `OneofDescriptor` collisions ahead of planned Q1 2027 breaking changes. Resolve reported collisions before upgrading to that release. [Oneof warning](https://github.com/protocolbuffers/protobuf/commit/ab6983138057ae4e2bc7ce4a7e8d853d5403913a)

### Kotlin/Native scalar type names

(35.0-update-2)

The Kotlin/Native generator fully qualifies scalar types, so a schema type named `String` can no longer shadow generated references to the Kotlin scalar. [Generator change](https://github.com/protocolbuffers/protobuf/commit/adc8d22a30cc8369d5976c8b2685374e938640a5)

## Java validation and serialization

### Java UTF-8 validation and per-field fallback

(edition-2026-guide)

Replace `java_string_check_utf8` with `features.(pb.java).utf8_validation = VERIFY` at file or field scope to require validation in Java. Java still validates string map keys with `features.utf8_validation = NONE`, so a wire-compatible repeated entry message is an option when migrating maps that need to preserve invalid key bytes.

```proto
import "google/protobuf/java_features.proto";

option features.utf8_validation = NONE;
option features.(pb.java).utf8_validation = VERIFY;
```

(protobuf-editions)

With the Java features schema imported, set `features.(pb.java).utf8_validation = DEFAULT` on a string field to follow its resolved `features.utf8_validation` setting even when the file sets the Java override to `VERIFY`.

```proto
string legacy_text = 1 [features.(pb.java).utf8_validation = DEFAULT];
```

### Strict JSON parsing in Java

(36.0)

Java `JsonFormat` adds an opt-in strict parsing mode. Enable it when your application should reject input accepted by lenient parsing. [Parser option](https://github.com/protocolbuffers/protobuf/commit/40825a1df7f87857560a03bf901fdd7649930010)

### Java JSON map-key order

(36.0)

When sorting map keys, Java `JsonFormat` now uses natural `String` order, which compares UTF-16 code units. This can change the order of non-ASCII keys in serialized output that tests compare byte for byte. [Sorting change](https://github.com/protocolbuffers/protobuf/commit/ae1faeedfd57b2cdc4c26e7befe4d34138210494)

### Java timestamp parsing warnings

(36.0)

`Timestamps.parse()` attempts strict parsing first and warns when it falls back to lenient parsing. Use the warning to identify timestamp inputs that rely on leniency. [Timestamp parser change](https://github.com/protocolbuffers/protobuf/commit/d5e039a3021524ea1f1d68b2cf910f2379403a0e)

### Java numeric strings in ProtoJSON

(protobuf-releases)

In v36.0, Java limits numeric string length before parsing with `BigDecimal`. ProtoJSON input with an excessively long numeric string can now fail parsing. [Numeric string length check](https://github.com/protocolbuffers/protobuf/pull/26908)

### Java length-delimited message parsing

(protobuf-releases)

In v36.0, Java's `mergeDelimitedFrom()` rejects a negative size decoded from the message's length prefix. [Length check](https://github.com/protocolbuffers/protobuf/pull/28097)

## C# generated APIs and serialization

### C# nullable reference types

(edition-2026)

Edition 2026 adds opt-in generation of C# bindings that use nullable reference types.

### C# length-delimited writes to buffer writers

(35.0-update-2)

`WriteDelimitedTo()` now takes an `IBufferWriter<byte>` and writes the message with its varint length prefix. [Buffer-writer overload](https://github.com/protocolbuffers/protobuf/pull/21325)

```csharp
using System.Buffers;
using Google.Protobuf;
using Google.Protobuf.WellKnownTypes;

var buffer = new ArrayBufferWriter<byte>();
var message = new StringValue { Value = "ready" };
message.WriteDelimitedTo(buffer);
```

### C# custom JSON names for enum aliases

(36.1)

When enum aliases share a numeric value, a later alias's custom JSON name can overwrite the earlier mapping. C# can then serialize that value using the later alias's name. [Enum alias mapping](https://github.com/protocolbuffers/protobuf/commit/cc7e6bd557dc9a9d4b984314d6456f2a3ad78570)

## Validation across runtimes

### C# and Ruby UTF-8 enforcement

(30.0)

C# and Ruby can report invalid UTF-8 in protobuf string fields earlier.

### JSON recursion limits

(34.0)

Java applies its JSON recursion limit when parsing an `Any` nested in another `Any`. C# applies its limit to deeply nested arrays in well-known types.

### Recursion limits for nested payloads

(36.0)

Existing depth limits now account for nested `Any` during C# JSON parsing, `Struct` and `Value` during Python JSON parsing, and `MessageSet` items during Objective-C binary parsing. Deep payloads on these paths can now be rejected. [C# limit](https://github.com/protocolbuffers/protobuf/pull/26835) [Python limit](https://github.com/protocolbuffers/protobuf/commit/cfcc4337aee2ce3a584210320152ae0c97c86894) [Objective-C limit](https://github.com/protocolbuffers/protobuf/pull/27571)

## Objective-C unknown fields and runtime APIs

### Ordered unknown fields and message integration

(30.0)

`GPBUnknownFields` replaces `GPBUnknownFieldSet` and preserves input and insertion order when a message is written back. Each `GPBUnknownField` represents one occurrence with a `type` and a matching accessor such as `varint` or `lengthDelimited`, and the collection’s `add*` methods replace the old per-field initializer and mutators.

(30.0)

Replace `GPBMessage.unknownFields` with `initFromMessage:` to extract unknown fields and `mergeUnknownFields:extensionRegistry:error:` to apply them. Call `clearUnknownFields` before the merge when replacing a message’s unknown fields.

```objc
GPBUnknownFields *fields = [[GPBUnknownFields alloc] initFromMessage:source];
NSError *error = nil;
if (![target mergeUnknownFields:fields extensionRegistry:nil error:&error]) {
  NSLog(@"Could not merge unknown fields: %@", error);
}
```

(30.0-migration)

`GPBUnknownField` deprecates `varintList`, `fixed32List`, `fixed64List`, `lengthDelimitedList`, and `groupList`. Migrate callers of these properties to iteration over `GPBUnknownFields`.

### Removed Objective-C runtime APIs

(30.0)

Use `mergeFrom:extensionRegistry:error:` for message merges, `GPBDuration.timeInterval` for durations, and `GPBTextFormatForMessage()` to format a message with its unknown fields. `GPBFileDescriptor.syntax` was removed.

### Objective-C dictionary nullability

(34.0-announcement)

Some `GPB*Dictionary` return types are slated to gain nullable annotations. Swift callers of those APIs will receive `Optional<T>` and need to handle `nil`.

### Objective-C field descriptor optional accessor

(34.0-announcement)

Replace `-[GPBFieldDescriptor optional]` with a check such as `!field.required && field.fieldType == GPBFieldTypeSingle`.

## Objective-C generated APIs

### Objective-C extension generation

(34.0)

The Objective-C generator now supports three modes for generating extension code.

### Objective-C oneof presence

(34.0)

Generated Objective-C messages now expose presence accessors for oneofs.

### Objective-C generated root classes

(35.0)

Generated root classes can no longer be instantiated. Access the extension registry through the root class's class method.

### Objective-C C extension accessor names

(35.0-update-2)

The Objective-C generator changes the naming convention for extension accessors in `c_function` mode. Use the function names in the regenerated headers when updating call sites. [Naming change](https://github.com/protocolbuffers/protobuf/commit/e3bee077db853dc0d6e8e04d1e3071018e222faf)
