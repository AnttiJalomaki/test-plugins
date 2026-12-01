# Editions, Schema, and Descriptors

## Schema naming and symbol visibility

### Naming rules and declaration-level exceptions (2024; protobuf-editions)

(2024) Edition 2024 enforces strict naming rules by default. Schemas that need to retain older names can opt into legacy naming with `enforce_naming_style`. [Naming feature settings](https://protobuf.dev/editions/features#enforce_naming)

(protobuf-editions) Apply `STYLE_LEGACY` to an individual field or enclosing declaration to keep a legacy identifier while enforcing the edition’s naming rules elsewhere.

```proto
edition = "2024";

message Record {
  int32 legacy_1 = 1 [features.enforce_naming_style = STYLE_LEGACY];
}
```

### Field-name collisions with extension fields and enum values (edition-2024-guide)

A message field cannot reuse the name of a value in one of its nested enums or of an extension field declared inside the message, even when the extension targets a different message.

### Generated field-name collisions (35.0; edition-2026)

(35.0) The compiler implements a new `enforce_naming_style` enum value for Edition 2026 that prevents field-name collisions. Check schemas for fields whose names conflict in generated code before migrating them to Edition 2026.

(edition-2026) Edition 2026 is slated to default `features.enforce_naming_style` to `STYLE2026`. A message with a field named `x` cannot also have `has_x`, `set_x`, `get_x`, `clear_x`, or `x_value`, and `descriptor` is forbidden as a field name.

### Top-level exports and generated local types (2024; edition-2024-announcement)

(2024) The Edition 2024 default `EXPORT_TOP_LEVEL` makes top-level messages and enums importable and keeps nested ones file-local. Use `export` and `local` to override which symbols other `.proto` files can reference, subject to the `default_symbol_visibility` setting.

```proto
edition = "2024";

local message InternalRequest {
  export enum Status {
    STATUS_UNSPECIFIED = 0;
  }
}
```

(edition-2024-announcement) Symbol visibility leaves code generation unchanged. For example, a `local` message still gets a generated class that application code can use.

### File-local symbols by default (protobuf-editions)

Set the file option `features.default_symbol_visibility = LOCAL_ALL` to make every message and enum file-local unless explicitly exported.

```proto
edition = "2024";
option features.default_symbol_visibility = LOCAL_ALL;

export message PublicRecord {}
message InternalRecord {}
```

### Strict visibility and earlier naming policies (edition-2026; edition-2026-guide)

Edition 2026 is slated to default `features.default_symbol_visibility` to `STRICT`. Use `export` for top-level types that other files should be able to import. Under this default, nested types cannot be exported except for the guide’s case of a nested enum in a wrapper message that declares `reserved 1 to max;`. [Symbol visibility guide](https://protobuf.dev/programming-guides/symbol_visibility/)

Set these file options to retain the Edition 2024 naming and export policies in an Edition 2026 schema.

```proto
edition = "2026";

option features.enforce_naming_style = STYLE2024;
option features.default_symbol_visibility = EXPORT_TOP_LEVEL;
```

### Visibility of RPC request and response types (35.0)

The compiler now applies Edition 2024 visibility rules to RPC input and output types. If a service references a nested message from another file, make that message importable, for example by marking its declaration `export`.

## Schema limits, imports, and compiler validation

### Edition 2026 schema limits (edition-2026-guide)

`PROTO_LIMITS2026` caps each message at 1,500 fields and 1,000 oneofs, each oneof at 1,200 fields, and each enum at 1,700 values. To migrate an oversized definition, set `LEGACY_NO_EXPLICIT_LIMITS` in the affected message, oneof, or enum. This feature is scoped to declarations.

```proto
edition = "2026";

message LegacyRecord {
  option features.enforce_proto_limits = LEGACY_NO_EXPLICIT_LIMITS;
}
```

### Reserved field number limit (36.0)

`protoc` rejects reservations of field number `INT_MAX` (2,147,483,647). Remove that number from explicit reservations and adjust ranges that include it. [Reservation check](https://github.com/protocolbuffers/protobuf/commit/933c522f9e9a09d30f370dc885640af248e52469)

### Compiler entity-name lengths (34.0-announcement; 34.0)

(34.0-announcement) The v34 compiler is slated to reject field names longer than 65,536.

(34.0) The compiler’s length checks extend to entity names beyond fields, including message and enum names.

### Custom-option feature support (34.0)

The compiler now checks feature-support declarations when parsing custom options. An option use can fail if it falls outside the option’s supported editions.

### Unverified lazy extensions (34.0)

Remove `[unverified_lazy = true]` from extension declarations. The compiler now rejects it on extensions.

### Option-only imports (2024)

Edition 2024 removes `import weak`. Use `import option` after all other imports to bring custom options into scope, including message-valued options whose types remain unavailable for field declarations in the importing file.

```proto
// bar.proto
edition = "2024";
package example;

import "google/protobuf/descriptor.proto";

message AuditPolicy {
  bool require_reason = 1;
}

extend google.protobuf.FileOptions {
  AuditPolicy audit = 50001;
}
```

```proto
// foo.proto
edition = "2024";

import option "bar.proto";

option (example.audit) = { require_reason: true };
```

Bazel 8 or later supports `proto_library.option_deps` for these schema-only dependencies.

```starlark
proto_library(
    name = "foo_proto",
    srcs = ["foo.proto"],
    option_deps = [":bar_proto"],
)
```

### Code generator name validation (36.0)

The C#, PHP, and Ruby generators validate language-specific namespace options. Java also validates package and class names, so check the schema’s name overrides if generation starts failing after upgrading. [Namespace checks](https://github.com/protocolbuffers/protobuf/pull/28667) [Java checks](https://github.com/protocolbuffers/protobuf/commit/f8514d8c42af41fbaaa73cd095e5e16cf347a23f)

### Generic service generation warnings (36.0)

`protoc` now warns about `cc_generic_services`, `java_generic_services`, and `py_generic_services`. Use the compiler plugin for your RPC framework when migrating away from generic service bindings. [Compiler change](https://github.com/protocolbuffers/protobuf/commit/517be42cfe43c9e2c69f5ee40e437a9d8cbd3f99)

### Source locations inside options (36.0)

Open-source C++ builds disable option sub-location mapping. Tools that use descriptor source information should allow for missing locations inside option values. [Source mapping change](https://github.com/protocolbuffers/protobuf/commit/1d8a656f5273a3b41afa609cf0f08b65491dbd48)

### upb Edition 2024 generation (34.0)

The upb code generators now accept Edition 2024 schemas.

### upb descriptor validation (34.0)

upb checks `syntax` and `edition` more strictly when loading descriptors. Check those fields if an upb-backed runtime starts rejecting a hand-built descriptor.

## Descriptor cardinality and presence

### Label deprecation and language-specific replacements (31.0; fielddescriptor-label-deprecation; 34.0-announcement)

(31.0) `FieldDescriptor.label` and its `LABEL_*` constants are deprecated, so use separate accessors for cardinality, requiredness, and presence. In Editions, `getLabel()` reports `LABEL_OPTIONAL` for every singular field and `LABEL_REPEATED` for every repeated field, while `hasOptionalKeyword()` always returns `false`.

```java
boolean repeated = field.isRepeated();
boolean required = field.isRequired(); // For proto2 and Editions.
boolean tracksPresence = field.hasPresence(); // Includes fields in oneofs.
boolean usesOptionalKeyword = field.hasOptionalKeyword(); // For proto3 syntax checks.
boolean inDeclaredOneof = field.getRealContainingOneof() != null;
```

(fielddescriptor-label-deprecation) `getLabel()` still works for proto2 and proto3 fields as of this announcement. The deprecation takes effect immediately, and removal is planned for a future release.

(34.0-announcement) For Python's `FieldDescriptor.label`, use `is_repeated` or `is_required`. For PHP's `FieldDescriptor::getLabel()`, use `isRepeated()` or `isRequired()`.

## JSON names and compatibility

### Custom enum JSON names and runtime support (edition-2026; 36.0)

(edition-2026) Set `(pb.enumvalue.json).string` on an enum value to customize its JSON string representation. With the enum-value option in scope, `STATUS_READY` has the JSON string `"ready"`.

```proto
enum Status {
  STATUS_UNSPECIFIED = 0;
  STATUS_READY = 1 [(pb.enumvalue.json).string = "ready"];
}
```

(36.0) C++, Java, and Python release artifacts now include `json_options.proto`, `json_enumvalue_options.proto`, or their generated bindings, depending on the artifact. Java, C#, PHP, and upb now support custom enum JSON strings at runtime. [Release artifacts](https://github.com/protocolbuffers/protobuf/commit/15e93345f8b821ad74334fd503318f8860b774bb) [Runtime support](https://github.com/protocolbuffers/protobuf/releases/tag/v36.0)

### Scoped JSON compatibility (edition-2026-guide)

Set `LEGACY_BEST_EFFORT` on a message or enum to allow ambiguous legacy JSON mappings in that declaration, while retaining the default `ALLOW` checks elsewhere. Ambiguous mappings can still yield unspecified behavior at runtime.

```proto
message LegacyRecord {
  option features.json_format = LEGACY_BEST_EFFORT;
}
```

### Compiler checks for JSON name conflicts (protobuf-migration-guide)

In v22, `protoc` rejects case-sensitive collisions in proto3 JSON field names, including names set by `json_name`. In proto2, duplicate explicit `json_name` values produce errors and collisions between implicit camel-case names produce warnings. [Compiler changes](https://github.com/protocolbuffers/protobuf/pull/11349) [Explicit name checks](https://github.com/protocolbuffers/protobuf/pull/10750)

Set `deprecated_legacy_json_field_conflicts` on the affected message or enum if you need to keep the legacy behavior temporarily.

```proto
syntax = "proto2";

message LegacyRecord {
  option deprecated_legacy_json_field_conflicts = true;
  optional int32 first_id = 1 [json_name = "id"];
  optional int32 second_id = 2 [json_name = "id"];
}
```

## Language features and proto2 migration

### C++ and Java legacy closed enum fields (edition-2026-guide)

When migrating a proto2 field that references an open enum, set the language-specific `legacy_closed_enum` flags to retain closed-enum behavior in C++ and Java. Import `google/protobuf/cpp_features.proto` and `google/protobuf/java_features.proto`, then apply the overrides to the field or the whole file.

```proto
Mode mode = 1 [features.(pb.cpp).legacy_closed_enum = true,
               features.(pb.java).legacy_closed_enum = true];
```

### Proto2 group capitalization (edition-2026-guide)

A `DELIMITED` message field can retain proto2 group capitalization in generated APIs and TextFormat when its message type is declared in the same scope as the field and the field name is exactly the lowercased type name.

```proto
message Record {
  message LegacyItem {}
  LegacyItem legacyitem = 1 [features.message_encoding = DELIMITED];
}
```

### Go API defaults and per-message migration (protobuf-editions; edition-2026-guide)

(protobuf-editions) Edition 2023 defaults to `API_OPEN`, and Edition 2024 and later default to `API_OPAQUE`. Pin `API_OPEN` at file scope during migration if Go callers still access the generated struct fields directly.

```proto
edition = "2024";
import option "google/protobuf/go_features.proto";

option features.(pb.go).api_level = API_OPEN;
```

(edition-2026-guide) Import `google/protobuf/go_features.proto` and set `api_level` inside a message to migrate generated Go APIs one message at a time. For example, retain exported fields and add accessors with `API_HYBRID` in a file that defaults to `API_OPAQUE`.

```proto
message LegacyRecord {
  option features.(pb.go).api_level = API_HYBRID;
}
```

### Go enum prefix migration (edition-2026-guide)

From Edition 2024, `strip_enum_prefix` can be set per file, enum, or enum value. `STRIP_ENUM_PREFIX_KEEP` is the default, `STRIP_ENUM_PREFIX_STRIP` emits the shorter Go names, and `STRIP_ENUM_PREFIX_GENERATE_BOTH` emits both names for source compatibility.

```proto
import "google/protobuf/go_features.proto";

option features.(pb.go).strip_enum_prefix = STRIP_ENUM_PREFIX_GENERATE_BOTH;
```
