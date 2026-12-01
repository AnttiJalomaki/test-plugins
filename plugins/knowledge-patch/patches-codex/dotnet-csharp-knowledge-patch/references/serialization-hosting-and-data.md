# Serialization, Hosting, Configuration, and Data

## JSON contracts and streaming

### Strict JSON and duplicate properties

*Source: `10.0`.*

`JsonSerializerOptions.Strict` rejects unmapped and duplicate properties, binds property names case-sensitively, and honors nullable annotations and required constructor parameters. To reject duplicates alone, set `AllowDuplicateProperties = false` on `JsonSerializerOptions` or on `JsonDocumentOptions` when parsing with `JsonDocument`.

### JSON contract overrides

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-dotnet-whats-new-current`.*

`System.Text.Json` supports naming-policy overrides on individual members and ignore conditions on whole types.

### JSON union serialization

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-dotnet-whats-new-current`.*

`System.Text.Json` supports serializing C# union types and F# discriminated unions.

### Streaming JSON values

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-dotnet-whats-new-current`.*

`SerializeAsyncEnumerable` can write to a `PipeWriter` and emit top-level newline-delimited JSON values.

## XML and CBOR

### Obsolete XML members

*Source: `10.0-guides`.*

`XmlSerializer` now includes properties marked with `ObsoleteAttribute` in its normal member selection. Use `[XmlIgnore]` when a property must stay out of the XML contract.

### Incremental CBOR reading

*Source: `2026-12-net-and-c-documentation`.*

`CborReader` supports reading CBOR incrementally as data arrives.

## Validation and startup options

### AOT-safe validation contexts

*Source: `10.0`.*

Supply the display name to construct a `ValidationContext` for Native AOT. For example, use `new ValidationContext(instance, "Options", null, null)`.

### Asynchronous data validation

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-dotnet-whats-new-current`.*

Use `AsyncValidationAttribute` for asynchronous attribute validators and `IAsyncValidatableObject` for object-level validation. Invoke validation through `Validator.ValidateObjectAsync`.

### Asynchronous options validation at startup

*Source: `2026-12-net-and-c-documentation`.*

Use `IAsyncStartupValidator` for asynchronous `Microsoft.Extensions.Options` validation during startup.

### Validation message formatting

*Source: `2026-12-net-and-c-documentation`.*

Use `ValidationAttribute.FormatMessage` to format a validation message with the arguments supplied by the attribute.
