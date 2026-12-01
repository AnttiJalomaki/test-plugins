# Python and upb runtime

## Removed APIs and generated classes

### Python dynamic message lookup

(30.0)

Use `message_factory.GetMessageClass(descriptor)` in place of `reflection.MakeClass` and the old `GetPrototype` and `CreatePrototype` methods on `MessageFactory` and `SymbolDatabase`. For `reflection.ParseMessage` callers, parse the bytes using the returned class. Replace the factory and symbol database `GetMessages` methods with `message_factory.GetMessageClassesForFiles()`.

### Python RPC interfaces

(30.0)

`service.RpcException`, `service.Service`, `service.RpcController`, and `service.RpcChannel` were removed. Generate RPC bindings with the RPC implementation’s own compiler plugin.

### Python C++ descriptor debug API

(30.0)

The old Python C++ runtime’s descriptor `GetDebugString()` API was removed.

### Python nested message qualified names

(30.0)

A nested generated class such as `test_pb2.Foo.Bar` now has `__qualname__ == "Foo.Bar"` and `__name__ == "Bar"`.

### Python extension-number return annotation

(35.0-update-2)

`FindAllExtensionNumbers()` now declares a list of extension numbers as its return type. Wrap the result with `iter()` when passing it to code that requires an iterator. [Annotation change](https://github.com/protocolbuffers/protobuf/commit/3edd61508bed8b58e5190b6c28884d3e21cf5bdc)

## Assignments, maps, and conversion errors

### Edition 2023 closed-enum assignment

(30.0)

Python and upb now reject invalid numeric values when setting closed enum fields under Edition 2023.

### Python map `setdefault`

(30.0)

Scalar maps require both arguments, as in `msg.counts.setdefault("hits", 0)`. Message-valued maps reject `setdefault()`.

### Python Timestamp and Duration conversion errors

(34.0-announcement)

Catch `TypeError` when handling wrong-type conversions to `Timestamp` or `Duration`. v34 changes the exception from `AttributeError`.

### Python boolean assignments to numeric fields

(34.0-announcement)

v34 plans to reject `True` and `False` assignments to enum and integer fields. Convert an intentional boolean-to-integer assignment explicitly and use a valid enum value for enum fields.

### Python repeated-field initialization errors

(34.0)

Keyword construction of messages now propagates errors when populating repeated fields that could previously be swallowed.

## Descriptor validation and ownership

### upb descriptor validation

(34.0)

upb checks `syntax` and `edition` more strictly when loading descriptors. Check those fields if an upb-backed runtime starts rejecting a hand-built descriptor.

### Python descriptor options are moving to read-only

(36.0)

Treat `GetOptions()` results as read-only and copy the options message before editing it. The release includes a future warning for mutation and a `TypeError` path for immutable scalar options in upb. [Mutation warning](https://github.com/protocolbuffers/protobuf/commit/22555418e7f3cc4e339134f0cbcea28931258ade) [upb immutability](https://github.com/protocolbuffers/protobuf/commit/403d429eab9355a861fd20c1ddecf34c065e3533)

### Python descriptor container comparisons

(36.0)

Comparing a descriptor container with an unrecognized type now emits a deprecation warning. Convert both operands to ordinary Python containers of the same kind for such comparisons. [Comparison warning](https://github.com/protocolbuffers/protobuf/commit/5865e6b18c04b9276c8aeed4ed011a645cf06777)

### Python C API for shared descriptor pools

(36.0)

C++ extensions can use `PyDescriptorPool_FromSharedPool` to wrap a descriptor pool held by a `std::shared_ptr` for Python. [Pool API](https://github.com/protocolbuffers/protobuf/commit/abdf212e92115bda18485e606a79c073e4d462de)

### Python symbol lookup with a leading dot

(36.0)

`DescriptorDatabase.FindFileContainingSymbol()` now accepts a leading dot, so a registered symbol can be looked up as `db.FindFileContainingSymbol(".example.Record")`. [Lookup change](https://github.com/protocolbuffers/protobuf/commit/e86e536349fae60486f12a4b6fdb893e49ca520c)

## Repeated scalar fields and NumPy

### Python NumPy bindings

(34.0)

Python now supports NumPy bindings for repeated scalar fields.

### Python compatibility with NumPy 2.3rc1

(25.9)

Protobuf v25.9 fixes a compatibility break for Python applications running NumPy `2.3rc1`. [NumPy compatibility fix](https://github.com/protocolbuffers/protobuf/pull/22172)

### Python buffers for repeated scalar fields

(36.0)

Repeated scalar fields can be populated from compatible objects that implement the Python buffer protocol. [Buffer support](https://github.com/protocolbuffers/protobuf/commit/ea40f1d32a5e67b996ee487c1976e11535963cdc)

### Python repeated-field `pop()` warnings

(protobuf-releases)

The upb-backed Python runtime in v36.0-rc1 warns when `pop(index)` is called with an out-of-range index on a repeated field. [Index warning](https://github.com/protocolbuffers/protobuf/commit/a70d12186520fabc0a5a1266cc8ec9e1981a9a80)

## Serialization settings and depth limits

### Python serializer options

(34.0-announcement)

Remove `float_precision` from calls to the `json_format` serializer and `float_format` and `double_format` from calls to the `text_format` serializer before updating to 7.34.

### Python text-format recursion limit

(35.0)

Python's `text_format` parser accepts an optional recursion-depth limit for nested messages. Set a limit when parsing text whose nesting depth you need to bound.

### Python JSON recursion through Any

(35.0)

`json_format.ParseDict()` now counts nesting through `Any` toward its recursion limit. Deeply nested inputs through those fields can now fail parsing.

## upb generation and free-threaded execution

### upb Edition 2024 generation

(34.0)

The upb code generators now accept Edition 2024 schemas.

### Free-threaded Python with upb

(35.0)

The upb-backed Python runtime now supports free-threaded CPython builds.
