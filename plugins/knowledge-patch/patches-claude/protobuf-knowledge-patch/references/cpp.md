# C++ runtime and generated APIs

## String ownership and reflection

### String-view return types

(30.0)

String-valued descriptor accessors such as `full_name()` now return `absl::string_view`. Remove `PROTOBUF_FUTURE_STRING_VIEW_RETURN_TYPE` from build definitions and make an owned copy when the string needs to outlive the descriptor.

(30.0-migration)

`MessageLite::GetTypeName()` and `UnknownField::length_delimited()` now return `absl::string_view`. Use a view while the backing data is valid, or construct a `std::string` when the caller needs owned storage.

### C++ `ctype` descriptor lookup

(30.0)

Use `FieldDescriptor::cpp_string_type()` to query the C++ string representation after `FieldDescriptor` options stop exposing `ctype`.

### C++ string field representation

(2024)

Edition 2024 changes the default C++ `string_type` from `STRING` to `VIEW` and removes the `ctype` field option. Set `features.(pb.cpp).string_type` to `STRING` to retain the previous accessors. [C++ string feature settings](https://protobuf.dev/editions/features#string_type)

```proto
string title = 1 [features.(pb.cpp).string_type = STRING];
```

### C++ Cord fields in Editions

(protobuf-editions)

In Edition 2023, choose either `ctype` or `features.(pb.cpp).string_type` for a field. Use `CORD` to generate Cord accessors on ordinary fields and choose another representation for extensions.

```proto
edition = "2023";
import "google/protobuf/cpp_features.proto";

message Payload {
  string data = 1 [features.(pb.cpp).string_type = CORD];
}
```

### Enum-name return types and compatibility override

(2024)

Generated functions such as `Foo_Name(int)` return `absl::string_view` by default in Edition 2024. Update callers that expect `const std::string&` and construct a `std::string` when owned storage is needed.

(edition-2026-guide)

With `google/protobuf/cpp_features.proto` imported, set `features.(pb.cpp).enum_name_uses_string_view` to `false` at file or enum scope to retain `const std::string&` from generated enum name helpers.

```proto
option features.(pb.cpp).enum_name_uses_string_view = false;
```

### C++ `absl::Cord` setters for repeated strings

(35.1)

Generated C++ setters for repeated `string` fields now accept `absl::Cord`, so you can pass a cord directly when replacing an element. [C++ setter change](https://github.com/protocolbuffers/protobuf/commit/6efa174ec6d455a4404b37f997daa69770ddde8f)

```cpp
// Given a generated message with a repeated string field named labels.
message.add_labels("old");
message.set_labels(0, absl::Cord("new"));
```

### C++ reflection enum getters

(36.0)

`Reflection::GetEnum()` and `Reflection::GetRepeatedEnum()` now warn about deprecation. Call `GetEnumValue()` or `GetRepeatedEnumValue()` when you only need the numeric value. [Reflection deprecation](https://github.com/protocolbuffers/protobuf/commit/0bca2886d724d6782186ae970a0214b6fcc3e4e0)

## Removed and deprecated APIs

### Removed C++ runtime APIs

(30.0)

Replace `Arena::CreateMessage` with `Arena::Create`, `Arena::GetArena(value)` with `value->GetArena()`, and `JsonOptions` with `JsonPrintOptions`. For code using `RepeatedPtrField::ClearedCount()`, migrate to arena allocation.

### C++ future macros

(34.0-announcement)

Remove these build definitions for v34, when the behavior they enabled becomes the default.

- `PROTOBUF_FUTURE_RENAME_ADD_UNUSED_IMPORT`
- `PROTOBUF_FUTURE_REMOVE_ADD_IGNORE_CRITERIA`
- `PROTOBUF_FUTURE_STRING_VIEW_DESCRIPTOR_DATABASE`
- `PROTOBUF_FUTURE_NO_RECURSIVE_MESSAGE_COPY`
- `PROTOBUF_FUTURE_REMOVE_REPEATED_PTR_FIELD_ARENA_CONSTRUCTOR`
- `PROTOBUF_FUTURE_REMOVE_MAP_FIELD_ARENA_CONSTRUCTOR`
- `PROTOBUF_FUTURE_REMOVE_REPEATED_FIELD_ARENA_CONSTRUCTOR`

### C++ arena-taking container constructors

(34.0-announcement)

v34 plans to remove the `Arena*` constructors of `RepeatedField`, `RepeatedPtrField`, and `Map`.

### C++ unused-import tracking

(34.0-announcement)

Replace `AddUnusedImportTrackFile()` and `ClearUnusedImportTrackFiles()` with `AddDirectInputFile()` and `ClearDirectInputFiles()`.

### C++ message differencer ignore criteria

(34.0-announcement)

Pass a `std::unique_ptr` to `AddIgnoreCriteria()` when transferring ownership of an ignore criterion. v34 is slated to remove the raw-pointer overload.

### C++ field descriptor accessors

(34.0-announcement)

Replace `FieldDescriptor::label()` with `is_repeated()` or `is_required()`, and `is_optional()` with `!is_required() && !is_repeated()`. For field presence checks, migrate from `has_optional_keyword()` to `has_presence()`.

### C++ legacy JSON field conflicts

(34.0-announcement)

Remove calls to `UseDeprecatedLegacyJsonFieldConflicts()` before upgrading to v34.

### C++ constexpr macro removal

(34.0)

Replace uses of `PROTOBUF_CONSTEXPR` with `constexpr`. Protobuf no longer defines the macro.

### C++ error collector callbacks

(protobuf-migration-guide)

Migrate C++ error collector overrides to `RecordError` and `RecordWarning`, which use `absl::string_view` parameters in place of `const std::string&`. v22 still supports the deprecated `AddError` and `AddWarning` overrides. [Callback change](https://github.com/protocolbuffers/protobuf/pull/11555)

### C++ arena construction

(protobuf-migration-guide)

v22 removes the no-op `Arena::Init()`. Drop the call, or construct the arena with `google::protobuf::Arena arena(options);` when you need to apply `ArenaOptions`. [Arena change](https://github.com/protocolbuffers/protobuf/pull/10623)

## Arenas, container semantics, and bounds checks

### Arena oneof clearing under AddressSanitizer

(30.0)

Clearing an arena-allocated oneof message clears its contents in debug builds and poisons its storage under AddressSanitizer. Accessing a retained pointer to that message after clearing it can trigger a use-after-free error.

### C++ CopyFrom into a descendant

(34.0)

Debug builds reject `destination.CopyFrom(source)` when the destination is a descendant of the source. Make an independent copy of the source before copying it into one of its submessages.

### C++ arena smart pointers

(35.0)

Use `Arena::UniquePtr<T>` and `Arena::Ptr<T>` when managing pointers to objects that may be allocated on an arena. Keep the arena alive for as long as a pointer to one of its objects is used.

### C++ `RepeatedPtrField` copy and move semantics

(34.0-migration)

The v34 storage change alters copy and move semantics for some `RepeatedPtrField` APIs. Review callers that rely on those semantics when upgrading.

### C++ container type checks

(protobuf-migration-guide)

v22 adds compile-time type checks to `Map`, `RepeatedField`, and `RepeatedPtrField`. For unsupported application types, use `std::vector` for repeated values or `std::unordered_map` when you need stable pointers to map entries. [Container checks](https://github.com/protocolbuffers/protobuf/pull/11550)

### Arena-safe swaps for repeated scalars

(protobuf-migration-guide)

v22 hides `RepeatedField::UnsafeArenaSwap()`. Use `field.Swap(&other)`, which can also swap fields allocated on different arenas. [Swap change](https://github.com/protocolbuffers/protobuf/pull/10325)

### C++ map entry type

(protobuf-migration-guide)

In v22, `google::protobuf::MapPair` becomes an alias for `std::pair`. Update code that forward-declares `MapPair` as a class or provides separate overloads for the equivalent pair types. [Map change](https://github.com/protocolbuffers/protobuf/pull/11625)

### C++ repeated-field reflection capacity

(30.0)

`MutableRepeatedFieldRef<T>::Reserve()` was removed. Drop reflection-based capacity reservations before appending elements.

### C++ repeated-field access checks

(34.0-announcement)

v34 plans to add bounds checks to repeated-field access, including `RepeatedField::Get()` and `RepeatedPtrField::Get()`.

### C++ repeated-field subrange and capacity checks

(34.0)

`ExtractSubrange()` and `DeleteSubrange()` now check their ranges at runtime. `AddAlreadyReserved()` and `AddNAlreadyReserved()` check that sufficient capacity was reserved.

### C++ bounds-check build setting

(34.0)

Builds that selected `safe_boundary_check` now configure the `bounds_check_mode` Bazel build setting.

### C++ bounds checks for repeated fields

(35.0)

Bounds checking now also covers `UnsafeArenaExtractSubrange()`, `ReleaseLast()`, and `SwapElements()`. Check the range or indexes before calling these APIs, and call `ReleaseLast()` only on a nonempty field.

## Generated accessor and namespace settings

### Repeated-field proxies and per-field fallback

(edition-2026)

Edition 2026 moves C++-specific settings from `descriptor.proto` into dedicated custom-option files. Import `cpp_features.proto` and set `features.(pb.cpp).repeated_type` to `PROXY` to generate repeated-field proxy accessors.

```proto
edition = "2026";

import option "google/protobuf/cpp_features.proto";

option features.(pb.cpp).repeated_type = PROXY;
```

```cpp
// Given a repeated MyMessage field named repeated_message.
auto items = message.mutable_repeated_message();
MyMessage& added = items.emplace_back();
const MyMessage& first = items.get(0);
MyMessage& mutable_first = items[0];
```

Obtain a `RepeatedFieldProxy` from the generated accessor. A shallow copy refers to the same repeated field. For helpers shared by old and new callers, `RepeatedFieldOrProxy` accepts a proxy or a legacy `RepeatedPtrField` or `RepeatedField` reference and exposes the proxy interface. Proxies omit `AddAllocated()`, `ReleaseLast()`, `data()`, `mutable_data()`, `pointer_begin()`, `pointer_end()`, and `GetArena()`.

(edition-2026-guide)

`LEGACY` is the Edition 2026 default for `features.(pb.cpp).repeated_type`. In a file that opts into `PROXY`, set `LEGACY` on an individual field to preserve its old accessor signatures.

```proto
repeated int32 legacy_values = 1 [features.(pb.cpp).repeated_type = LEGACY];
```

### C++ nodiscard annotations

(34.0)

Generated field accessors, including `has_*`, `*_size`, and mutable repeated-field and map accessors, now carry `[[nodiscard]]`, as do many const `Message` and `Reflection` methods.

### C++ namespace override

(edition-2026)

Set `(pb.file.cpp).namespace` to choose the namespace for generated C++ bindings independently of the schema package.

```proto
edition = "2026";
package clock.time;

import option "google/protobuf/cpp_options.proto";

option (pb.file.cpp).namespace = "clock_time";
```

### Removed C++ file options

(edition-2026-guide)

Remove `cc_api_version`, `cc_utf8_verification`, and `cc_enable_arenas` when moving to Edition 2026.

### C++20 keyword mangling

(protobuf-migration-guide)

The v22 C++ generator appends an underscore to identifiers that would use a C++20 keyword. For example, callers of the getter for a field named `concept` must use `message.concept_()` after regenerating. [Generator change](https://github.com/protocolbuffers/protobuf/pull/10796)

## Debug output, JSON, TextFormat, and field masks

### C++ debug redaction

(30.0)

`Message::DebugString()`, `ShortDebugString()`, `Utf8DebugString()`, `AbslStringify`, `proto2::ShortFormat`, and `proto2::Utf8Format` redact fields annotated with `debug_redact`. Their per-process randomized prefix makes the output invalid as TextFormat input, so use `TextFormat` to serialize messages for later parsing.

### C++ JSON parsing and field order

(protobuf-migration-guide)

v22 deprecates parsing invalid JSON, including inputs with missing quotes or nonstandard boolean literals. The C++ serializer emits message fields in field-number order. [JSON change](https://github.com/protocolbuffers/protobuf/pull/10729)

### C++ binary-to-JSON errors

(34.0)

`BinaryToJson()` now reports a parse failure when it cannot skip an unknown field.

### C++ JSON serialization of reflected maps

(protobuf-releases)

In v36.0, C++ JSON serialization can use direct map reflection to serialize map fields when repeated-field reflection is unavailable. [Map reflection change](https://github.com/protocolbuffers/protobuf/commit/e75aac33c3615d22d0cba61e8f9d92939a39a73f)

### C++ field-mask trimming of repeated messages

(34.0)

`FieldMaskUtil::TrimMessage()` now handles nested trimming inside elements of repeated message fields.

### C++ text-format source locations

(35.0)

`TextFormat::ParseInfoTree` can report source locations for field names and values separately. Use those locations to point diagnostics at the relevant part of a field assignment.

### C++ text-format type URLs

(35.0-update-2)

C++ `TextFormat` accepts a wider set of characters in type URLs when parsing expanded `Any` fields. [Parser change](https://github.com/protocolbuffers/protobuf/commit/3a87c6c1fd7fdb7f88540bf3f378f53d3ca1f00d)

### C++ UTF-8 validation for string extensions

(35.0-update-2)

C++ now applies UTF-8 validation to string extensions where the schema requires it. Use a `bytes` extension for arbitrary binary data. [Validation fix](https://github.com/protocolbuffers/protobuf/commit/0936f33595ef736726f191c087eaabbc5d1c5fc6)

### C++ time parsing validates ranges

(36.0)

`TimeUtil::FromString()` now returns failure on `Duration` and `Timestamp` strings that represent values outside the protobuf limits. Check its return value before using the parsed result. [Time validation](https://github.com/protocolbuffers/protobuf/pull/27443)

## Flags, checks, and source integration

### Abseil flags for C++ protobuf types

(35.0)

Generated messages, enums, and vectors of generated enums can be used as Abseil flag types without application-defined flag parsers.

```cpp
ABSL_FLAG(example::Config, config, example::Config{}, "Service configuration");
ABSL_FLAG(std::vector<example::Mode>, modes, {}, "Enabled modes");
```

### Fatal C++ checks

(protobuf-migration-guide)

v22 moves protobuf logging to Abseil, where `ABSL_CHECK` replaces `GOOGLE_CHECK`. Fatal checks terminate the process even if your build previously used `PROTOBUF_USE_EXCEPTIONS` to make them throw. [Logging change](https://github.com/protocolbuffers/protobuf/pull/11623)

### Windows `GetCurrentTime` macro

(protobuf-migration-guide)

From v22, including `google/protobuf/util/time_util.h` preserves the Windows `GetCurrentTime` macro. Parenthesize the qualified protobuf method name to keep the macro available and prevent it from expanding at that call site.

```cpp
#include <google/protobuf/util/time_util.h>

auto CurrentTimestamp() {
  return (google::protobuf::util::TimeUtil::GetCurrentTime)();
}
```

### Source locations inside options

(36.0)

Open-source C++ builds disable option sub-location mapping. Tools that use descriptor source information should allow for missing locations inside option values. [Source mapping change](https://github.com/protocolbuffers/protobuf/commit/1d8a656f5273a3b41afa609cf0f08b65491dbd48)
