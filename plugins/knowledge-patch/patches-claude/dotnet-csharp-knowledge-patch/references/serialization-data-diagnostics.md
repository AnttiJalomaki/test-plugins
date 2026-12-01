# Serialization, Data, and Diagnostics

## JSON, XML, and CBOR contracts

### Obsolete XML members (`10.0-guides`)

`XmlSerializer` now includes properties marked with `ObsoleteAttribute` in its normal member selection. Use `[XmlIgnore]` when a property must stay out of the XML contract.

### Strict JSON and duplicate properties (`10.0`)

`JsonSerializerOptions.Strict` rejects unmapped and duplicate properties, binds property names case-sensitively, and honors nullable annotations and required constructor parameters. To reject duplicates alone, set `AllowDuplicateProperties = false` on `JsonSerializerOptions` or on `JsonDocumentOptions` when parsing with `JsonDocument`.

### JSON contract overrides

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

`System.Text.Json` supports naming-policy overrides on individual members and ignore conditions on whole types.

### JSON union serialization

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

`System.Text.Json` supports serializing C# union types and F# discriminated unions.

### Streaming JSON values

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

`SerializeAsyncEnumerable` can write to a `PipeWriter` and emit top-level newline-delimited JSON values.

### Incremental CBOR reading

`CborReader` supports reading CBOR incrementally as data arrives.

## Validation and startup options

### AOT-safe validation contexts (`10.0`)

Supply the display name to construct a `ValidationContext` for Native AOT. For example, use `new ValidationContext(instance, "Options", null, null)`.

### Validation message formatting

Use `ValidationAttribute.FormatMessage` to format a validation message with the arguments supplied by the attribute.

### Asynchronous data validation

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

Use `AsyncValidationAttribute` for asynchronous attribute validators and `IAsyncValidatableObject` for object-level validation. Invoke validation through `Validator.ValidateObjectAsync`.

### Asynchronous options validation at startup

Use `IAsyncStartupValidator` for asynchronous `Microsoft.Extensions.Options` validation during startup.

## Trace propagation, schemas, and collection

### Default trace propagation (`10.0-guides`)

The default trace context propagator now follows the W3C Trace Context standard. Use W3C headers when relying on that default to propagate traces across services.

### Telemetry schema URLs (`10.0`)

Set `ActivitySourceOptions.TelemetrySchemaUrl` when constructing an `ActivitySource` to associate an OpenTelemetry schema with its data. `ActivitySource.TelemetrySchemaUrl` and `Meter.TelemetrySchemaUrl` expose the URLs configured at construction.

### Out-of-process activity traces (`10.0`)

The `Microsoft-Diagnostics-DiagnosticSource` provider now serializes activity events and links. Set its `FilterAndPayloadSpecs` to `[AS]*/-ParentRateLimitingSampler(100)` to limit serialization to 100 root activities per second across all activity sources.

### Declarative activity tracing

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

`Microsoft.Extensions.Diagnostics` supports rules that configure which activities to trace without registering `ActivityListener` instances yourself.

## Cache metrics and console output

### MemoryCache telemetry

`MemoryCache` exposes built-in OpenTelemetry metrics. The release also renames metric attributes, which affects queries and dashboards that filter on the old names.

### Console color override

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

Set `FORCE_COLOR` to request colored console output.
