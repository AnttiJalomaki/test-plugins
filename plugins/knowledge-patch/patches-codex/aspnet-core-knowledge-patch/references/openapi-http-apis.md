# OpenAPI, HTTP APIs, and JSON

> **Version scope:** Guidance attributed to `2026-12-asp.net-core-documentation` comes from Microsoft’s ASP.NET Core in .NET 11 development notes; preview behavior may change. Other explicitly versioned batches retain their own scope.

Items without an explicit batch attribution come from `2026-12-asp.net-core-documentation`.

## Deprecation and document compatibility

### gRPC Swagger package deprecation

`Microsoft.AspNetCore.Grpc.Swagger` is deprecated.

### Document defaults and dependency compatibility

**ASP.NET Core in .NET 11 development guidance (`2026-12-asp.net-core-documentation`):**

In the ASP.NET Core in .NET 11 development notes, `Microsoft.AspNetCore.OpenApi` defaults to OpenAPI 3.2 and depends on `Microsoft.OpenApi` 3.3.1, so custom transformers may need to adapt to OpenAPI.NET 3. Select an older document format with `builder.Services.AddOpenApi(o => o.OpenApiVersion = Microsoft.OpenApi.OpenApiSpecVersion.OpenApi3_1);`.

**Earlier schema guidance (`10.0`):**

OpenAPI 3.1 is the new default, and nullable complex types and collections can be emitted as `oneOf` with the concrete schema and a null schema. The web JSON defaults allow numeric strings, so generated `int` and `long` schemas can use a digit pattern without `type: integer`, and setting JSON `NumberHandling` to `JsonNumberHandling.Strict` generates an integer schema.

**Earlier dependency constraint (`10.0.11`):**

ASP.NET Core updates its `Microsoft.OpenApi` dependency to 2.7.5 and excludes version 3.0 and later. If your app uses `Microsoft.AspNetCore.OpenApi` and directly references `Microsoft.OpenApi`, keep that reference on a compatible 2.x version.

### HTTP methods and QUERY document generation

**ASP.NET Core in .NET 11 development guidance (`2026-12-asp.net-core-documentation`):**

In the ASP.NET Core in .NET 11 development notes, `app.MapMethods("/search", ["QUERY"], (SearchRequest request) => SearchService.Run(request));` generates a `query` operation in OpenAPI 3.2. OpenAPI 3.0 and 3.1 emit it under `x-oai-additionalOperations` instead.

**Earlier method-omission guidance (`10.0.0`):**

The generator skips endpoints whose methods the OpenAPI version doesn't recognize. For example, an endpoint mapped to `QUERY` is absent from the generated document.

### OpenAPI.NET 2 transformer migration (10.0)

Transformer code uses interfaces such as `IOpenApiSchema` with separate concrete and reference implementations, `JsonSchemaType.Null` in the type flags for nullability, and `JsonNode` for values previously represented by `OpenApiAny`. HTTP methods use `HttpMethod` objects, and these API changes apply even when generating OpenAPI 3.0.

## Document access, configuration, and generation

### OpenAPI documents outside requests (10.0)

Inject `IOpenApiDocumentProvider` to access the generated document from application code such as a background service, where there is no OpenAPI endpoint request.

### Selecting the build-time OpenAPI version (10.0.0)

Pass `--openapi-version` in the project file when the build-time generator needs a specific OpenAPI version.
```xml
<PropertyGroup>
  <OpenApiGenerateDocumentsOptions>--openapi-version OpenApi3_0</OpenApiGenerateDocumentsOptions>
</PropertyGroup>
```

### Build-time OpenAPI hosting environment

Set `<OpenApiGenerationEnvironment>Development</OpenApiGenerationEnvironment>` in the project file to select the hosting environment used to generate OpenAPI documents at build time.

### Serving OpenAPI as YAML (10.0.0)

Use a `.yaml` or `.yml` route suffix, for example `app.MapOpenApi("/openapi/{documentName}.yaml");`. YAML output is available through the HTTP endpoint, and the build-time generator produces JSON.

### OpenAPI in the Native AOT template (10.0.0)

The `webapiaot` template includes OpenAPI generation by default. To omit it when scaffolding, run `dotnet new webapiaot --no-openapi`.

## Schema transformation and documentation

### Schema generation inside OpenAPI transformers (10.0)

Call `context.GetOrCreateSchemaAsync(typeof(ProblemDetails))` from a document, operation, or schema transformer to generate a type's schema, optionally supplying an `ApiParameterDescription` for parameter metadata. In an operation or schema transformer, use `context.Document?.AddComponent("ProblemDetails", schema)` to add it to the document.

### XML documentation from external assemblies in OpenAPI (10.0)

The OpenAPI source generator can consume a referenced assembly's XML documentation when the file is included as an MSBuild `AdditionalFiles` item. In a target that runs before `CoreCompile`, add an item such as `<AdditionalFiles Include="$(PkgSome_Package)/lib/net10.0/Some.Package.xml" />`, where the package reference sets `GeneratePathProperty="true"`.

### OpenAPI XML comments for expanded parameters (10.0.0)

Document the properties of a type used with `[AsParameters]` to populate metadata for the expanded parameters in generated OpenAPI documents. Enable XML documentation with `<GenerateDocumentationFile>true</GenerateDocumentationFile>` in the project.

### OpenAPI descriptions on schema references (10.0.0)

Generated OpenAPI 3.1 schemas can carry a property's description next to its `$ref`, preserving descriptions even when the property uses a shared schema.

### OpenAPI deprecation from .NET metadata

`[Obsolete]` now generates `deprecated: true` for operations, schema types, and schema properties. Override the generated value with an operation or schema transformer.

## Binding and response schemas

### MVC form enums in OpenAPI (10.0.0)

OpenAPI describes enum-valued MVC form parameters using the actual enum type. Regenerated clients can pick up enum metadata where the document previously declared a string.

### OpenAPI binding and response schemas

Non-body enums use C# member names even when JSON uses a naming policy, and array component IDs use names like `TodoArray`. Multiple `.Produces()` calls or `[ProducesResponseType]` attributes for the same status now generate separate media type entries, with `anyOf` when multiple types share a media type.

### Binary file results in OpenAPI

Annotate file endpoints with the result type, such as `.Produces<FileStreamHttpResult>(contentType: "application/pdf")` or `[ProducesResponseType<FileStreamResult>(200, "application/pdf")]`. `FileStreamHttpResult`, `FileContentHttpResult`, `FileStreamResult`, and `FileContentResult` are described as binary strings.

## Server-sent events

### Server-sent event metadata (10.0.0)

`TypedResults.ServerSentEvents(events)` accepts an `IAsyncEnumerable<SseItem<T>>` in Minimal APIs and controllers, so each event can carry its own event type and ID. To give a stream of plain values one shared event type, use `TypedResults.ServerSentEvents(values, eventType: "update")`.

### OpenAPI schemas for server-sent events

OpenAPI 3.2 describes `TypedResults.ServerSentEvents` streams of `SseItem<T>` using `text/event-stream` with an `itemSchema` for the event shape. The schema describes the typed `data` payload and the `event` and `id` string fields.

## Request binding, JSON, and patching

### Empty nullable fields in Minimal API forms (10.0.0)

When a Minimal API binds a complex `[FromForm]` model, an empty form value binds to `null` for nullable value-type properties such as `DateOnly? DueDate`.

### Minimal API filters on binding failures

Endpoint filters now run when parameter binding fails, so a filter can detect `HttpContext.Response.StatusCode == 400` and provide an error result. In Development, configure `builder.Services.Configure<RouteHandlerOptions>(options => options.ThrowOnBadRequest = false);` to surface the 400 to the filter.

### PipeReader-based JSON request parsing (10.0)

MVC, Minimal APIs, and `HttpRequest.ReadFromJsonAsync()` can now pass segmented JSON tokens to custom converters, so check `reader.HasValueSequence` and read `reader.ValueSequence` for those tokens. Temporarily restore stream-based parsing with `AppContext.SetSwitch("Microsoft.AspNetCore.UseStreamBasedJsonParsing", true);`.

### JSON Patch with System.Text.Json (10.0.0)

Install `Microsoft.AspNetCore.JsonPatch.SystemTextJson` to deserialize `JsonPatchDocument<T>` with `JsonSerializer`. `ApplyTo` selects properties from the target's runtime type and can leave it partially modified on failure. Apply the patch to a copy and discard it if an operation fails. Keep the legacy implementation for dynamic targets such as `ExpandoObject`.

### C# unions in ASP.NET Core

C# unions work with `System.Text.Json` for Minimal API and MVC bodies, the SignalR JSON hub protocol, and Blazor JS interop and persisted state. Route, query, header, and form binding require other types. OpenAPI generates `anyOf` for the cases, and a `[JsonUnion]` classifier can disambiguate cases with overlapping JSON shapes.

```csharp
app.MapGet("/value", () => new UnionIntString(42));

public union UnionIntString(int, string);
```
