# PHP, Ruby, and JRuby runtimes

## Numeric JSON validation in Ruby and PHP

### Ruby and PHP numeric JSON validation

(30.0)

Ruby and PHP now reject nonnumeric JSON strings such as `""`, `"12abc"`, and `"abc"` in numeric fields. The 29.x releases warn for these inputs.

## PHP runtime and generated APIs

### PHP runtime class names

(34.0-announcement)

Replace `Google\Protobuf\Field_Kind` with `Google\Protobuf\Field\Kind`, `Google\Protobuf\Field_Cardinality` with `Google\Protobuf\Field\Cardinality`, and `Google\Protobuf\Internal\RepeatedField` with `Google\Protobuf\RepeatedField`.

### PHP setter parameter types

(34.0)

Generated PHP setters now declare parameter types and use PHP’s argument type checks in place of redundant `GPBUtil` checks.

### PHP field presence

(34.0)

Use `hasPresence()` to check whether a field tracks presence. The previous `hasOptionalKeyword()` helper was removed.

### PHP scalar defaults

(34.0-announcement)

The PHP runtime is slated to honor declared scalar defaults in proto2 and Editions. Review code that relied on the runtime silently ignoring those defaults.

### PHP null string assignments

(34.0-announcement)

The pure-PHP runtime is slated to reject `null` for string fields, matching the upb-backed runtime.

### PHP generator rejects Edition 2026

(protobuf-releases)

The PHP generator in v36.0-rc2 rejects schemas that declare `edition = "2026"`. [PHP edition check](https://github.com/protocolbuffers/protobuf/commit/020b9dbf530de51603344f73c021db1f9da96dea)

## PHP serialization and parsing

### PHP JSON validation

(34.0-announcement)

The parser is slated to reject out-of-range values, non-integer numbers for integer fields, multiple fields from the same oneof, and non-string values for string fields. The serializer is slated to reject `Infinity` and `NaN` as numeric values.

### PHP JSON default-value emission

(34.0)

PHP’s JSON serializer has a print option to emit default-valued fields.

### PHP binary recursion limits

(36.0)

Both PHP runtimes accept an optional recursion limit in `mergeFromString()` and `serializeToString()`. Pass it to bound the depth of nested messages during binary parsing and serialization. [Recursion limit](https://github.com/protocolbuffers/protobuf/pull/27874)

```php
$message->mergeFromString($input, 64);
$output = $message->serializeToString(64);
```

### Pure-PHP binary input size limit

(36.0)

The pure-PHP `CodedInputStream` removes `total_bytes_limit`. Enforce any application-specific byte limit on the payload before parsing. [Limit removal](https://github.com/protocolbuffers/protobuf/commit/e171c67582a00aef3a04449f05273f31929a8250)

## Ruby and JRuby APIs

### JRuby FFI default

(30.0)

JRuby now uses the FFI implementation by default.

### Ruby RBS generation

(34.0)

The Ruby generator can emit companion `.rbs` signatures for use with Ruby type checkers.

### Ruby oversized payload handling

(35.0-update-2)

The Ruby C extension now handles payloads over 2 GB gracefully when rejecting them. [Payload handling change](https://github.com/protocolbuffers/protobuf/commit/918ad5bff3f174a417dded6b58ceab4cf6720e65)
