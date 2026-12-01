# OpenAPI, Minimal APIs, and JSON

> **Version scope:** Guidance attributed to `2026-12-asp.net-core-documentation` comes from Microsoft’s ASP.NET Core in .NET 11 development notes; preview behavior may change. Other explicitly versioned batches retain their own scope.

The ASP.NET Core 10.0 and 10.0.11 guidance below applies to those releases. The `2026-12-asp.net-core-documentation` source is the ASP.NET Core in .NET 11 development release notes; its OpenAPI 3.2 and dependency guidance must not be applied to 10.0.11 without verification.

## Dependency and transformer compatibility

### gRPC Swagger package deprecation (2026-12-asp.net-core-documentation)

`Microsoft.AspNetCore.Grpc.Swagger` is deprecated.

### OpenAPI 3.2 and dependency upgrade (2026-12-asp.net-core-documentation)

In the ASP.NET Core in .NET 11 development notes, `Microsoft.AspNetCore.OpenApi` defaults to OpenAPI 3.2 and depends on `Microsoft.OpenApi` 3.3.1, so custom transformers may need to adapt to OpenAPI.NET 3. Select an older document format with `builder.Services.AddOpenApi(o => o.OpenApiVersion = Microsoft.OpenApi.OpenApiSpecVersion.OpenApi3_1);`.

### OpenAPI dependency version constraint (10.0.11)

For 10.0.11, ASP.NET Core updates its `Microsoft.OpenApi` dependency to 2.7.5 and excludes version 3.0 and later. If your app uses `Microsoft.AspNetCore.OpenApi` and directly references `Microsoft.OpenApi`, keep that reference on a compatible 2.x version.

### OpenAPI.NET 2 transformer migration (10.0)

Transformer code uses interfaces such as `IOpenApiSchema` with separate concrete and reference implementations, `JsonSchemaType.Null` in the type flags for nullability, and `JsonNode` for values previously represented by `OpenApiAny`. HTTP methods use `HttpMethod` objects, and these API changes apply even when generating OpenAPI 3.0.

## JSON parsing, patching, and unions

### PipeReader-based JSON request parsing (10.0)

MVC, Minimal APIs, and `HttpRequest.ReadFromJsonAsync()` can now pass segmented JSON tokens to custom converters, so check `reader.HasValueSequence` and read `reader.ValueSequence` for those tokens. Temporarily restore stream-based parsing with `AppContext.SetSwitch("Microsoft.AspNetCore.UseStreamBasedJsonParsing", true);`.

### JSON Patch with System.Text.Json (10.0.0)

Install `Microsoft.AspNetCore.JsonPatch.SystemTextJson` to deserialize `JsonPatchDocument<T>` with `JsonSerializer`. `ApplyTo` selects properties from the target's runtime type and can leave it partially modified on failure. Apply the patch to a copy and discard it if an operation fails. Keep the legacy implementation for dynamic targets such as `ExpandoObject`.

### C# unions in ASP.NET Core (2026-12-asp.net-core-documentation)

C# unions work with `System.Text.Json` for Minimal API and MVC bodies, the SignalR JSON hub protocol, and Blazor JS interop and persisted state. Route, query, header, and form binding require other types. OpenAPI generates `anyOf` for the cases, and a `[JsonUnion]` classifier can disambiguate cases with overlapping JSON shapes.

```csharp
app.MapGet("/value", () => new UnionIntString(42));

public union UnionIntString(int, string);
```

## Minimal API binding failures and event streams

### Minimal API filters on binding failures (2026-12-asp.net-core-documentation)

Endpoint filters now run when parameter binding fails, so a filter can detect `HttpContext.Response.StatusCode == 400` and provide an error result. In Development, configure `builder.Services.Configure<RouteHandlerOptions>(options => options.ThrowOnBadRequest = false);` to surface the 400 to the filter.

### Server-sent event metadata (10.0.0)

`TypedResults.ServerSentEvents(events)` accepts an `IAsyncEnumerable<SseItem<T>>` in Minimal APIs and controllers, so each event can carry its own event type and ID. To give a stream of plain values one shared event type, use `TypedResults.ServerSentEvents(values, eventType: "update")`.

## OpenAPI operation and response descriptions

### HTTP QUERY in OpenAPI (2026-12-asp.net-core-documentation)

In the ASP.NET Core in .NET 11 development notes, `app.MapMethods("/search", ["QUERY"], (SearchRequest request) => SearchService.Run(request));` generates a `query` operation in OpenAPI 3.2. OpenAPI 3.0 and 3.1 emit it under `x-oai-additionalOperations` instead.

### HTTP methods omitted from OpenAPI (10.0.0)

In ASP.NET Core 10.0.0, the generator skips endpoints whose methods the OpenAPI version does not recognize, including the documented `QUERY` example. The ASP.NET Core in .NET 11 development notes instead describe the `QUERY` representation above; verify the installed runtime rather than assuming it applies to 10.0.0.

### Binary file results in OpenAPI (2026-12-asp.net-core-documentation)

Annotate file endpoints with the result type, such as `.Produces<FileStreamHttpResult>(contentType: "application/pdf")` or `[ProducesResponseType<FileStreamResult>(200, "application/pdf")]`. `FileStreamHttpResult`, `FileContentHttpResult`, `FileStreamResult`, and `FileContentResult` are described as binary strings.

### OpenAPI binding and response schemas (2026-12-asp.net-core-documentation)

Non-body enums use C# member names even when JSON uses a naming policy, and array component IDs use names like `TodoArray`. Multiple `.Produces()` calls or `[ProducesResponseType]` attributes for the same status now generate separate media type entries, with `anyOf` when multiple types share a media type.

### OpenAPI schemas for server-sent events (2026-12-asp.net-core-documentation)

OpenAPI 3.2 describes `TypedResults.ServerSentEvents` streams of `SseItem<T>` using `text/event-stream` with an `itemSchema` for the event shape. The schema describes the typed `data` payload and the `event` and `id` string fields.

### OpenAPI deprecation from .NET metadata (2026-12-asp.net-core-documentation)

`[Obsolete]` now generates `deprecated: true` for operations, schema types, and schema properties. Override the generated value with an operation or schema transformer.

## OpenAPI schema generation and transformation

### OpenAPI 3.1 schema generation (10.0)

For 10.0, OpenAPI 3.1 is the default, and nullable complex types and collections can be emitted as `oneOf` with the concrete schema and a null schema. The web JSON defaults allow numeric strings, so generated `int` and `long` schemas can use a digit pattern without `type: integer`, and setting JSON `NumberHandling` to `JsonNumberHandling.Strict` generates an integer schema.

### MVC form enums in OpenAPI (10.0.0)

OpenAPI describes enum-valued MVC form parameters using the actual enum type. Regenerated clients can pick up enum metadata where the document previously declared a string.

### OpenAPI descriptions on schema references (10.0.0)

Generated OpenAPI 3.1 schemas can carry a property's description next to its `$ref`, preserving descriptions even when the property uses a shared schema.

### Schema generation inside OpenAPI transformers (10.0)

Call `context.GetOrCreateSchemaAsync(typeof(ProblemDetails))` from a document, operation, or schema transformer to generate a type's schema, optionally supplying an `ApiParameterDescription` for parameter metadata. In an operation or schema transformer, use `context.Document?.AddComponent("ProblemDetails", schema)` to add it to the document.

### OpenAPI documents outside requests (10.0)

Inject `IOpenApiDocumentProvider` to access the generated document from application code such as a background service, where there is no OpenAPI endpoint request.

## OpenAPI documentation and build output

### XML documentation from external assemblies in OpenAPI (10.0)

The OpenAPI source generator can consume a referenced assembly's XML documentation when the file is included as an MSBuild `AdditionalFiles` item. In a target that runs before `CoreCompile`, add an item such as `<AdditionalFiles Include="$(PkgSome_Package)/lib/net10.0/Some.Package.xml" />`, where the package reference sets `GeneratePathProperty="true"`.

### OpenAPI XML comments for expanded parameters (10.0.0)

Document the properties of a type used with `[AsParameters]` to populate metadata for the expanded parameters in generated OpenAPI documents. Enable XML documentation with `<GenerateDocumentationFile>true</GenerateDocumentationFile>` in the project.

### Selecting the build-time OpenAPI version (10.0.0)

Pass `--openapi-version` in the project file when the build-time generator needs a specific OpenAPI version.
```xml
<PropertyGroup>
  <OpenApiGenerateDocumentsOptions>--openapi-version OpenApi3_0</OpenApiGenerateDocumentsOptions>
</PropertyGroup>
```

### Build-time OpenAPI hosting environment (2026-12-asp.net-core-documentation)

Set `<OpenApiGenerationEnvironment>Development</OpenApiGenerationEnvironment>` in the project file to select the hosting environment used to generate OpenAPI documents at build time.

### Serving OpenAPI as YAML (10.0.0)

Use a `.yaml` or `.yml` route suffix, for example `app.MapOpenApi("/openapi/{documentName}.yaml");`. YAML output is available through the HTTP endpoint, and the build-time generator produces JSON.

### OpenAPI in the Native AOT template (10.0.0)

The `webapiaot` template includes OpenAPI generation by default. To omit it when scaffolding, run `dotnet new webapiaot --no-openapi`.
