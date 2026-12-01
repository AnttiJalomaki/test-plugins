# Hosting, Security, Compression, and Observability

> **Version scope:** Guidance attributed to `2026-12-asp.net-core-documentation` comes from Microsoft’s ASP.NET Core in .NET 11 development notes; preview behavior may change. Other explicitly versioned batches retain their own scope.

Items without an explicit batch attribution come from `2026-12-asp.net-core-documentation`.

## Authentication, authorization, and antiforgery

### Cookie authentication responses for APIs (10.0.0)

Cookie authentication returns 401 for unauthenticated requests and 403 for forbidden requests on endpoints marked with `IApiEndpointMetadata`. The framework adds that metadata to `[ApiController]` actions, JSON-reading or JSON-writing Minimal APIs, endpoints using `TypedResults`, and SignalR endpoints. To restore redirects, set `OnRedirectToLogin` and `OnRedirectToAccessDenied` to call `context.Response.Redirect(context.RedirectUri)` and return `Task.CompletedTask`.

### Authorization metadata across hosting models

MVC with endpoint routing, SignalR hub methods, and Blazor's `AuthorizeView` and `AuthorizeRouteView` now apply `IAuthorizeData`, `AuthorizationPolicy`, and `IAuthorizationRequirementData` metadata consistently. Custom integrations can call `AuthorizationPolicy.CombineAsync(policyProvider, metadata)` with an `IEnumerable<object>`. An attribute implementing both interfaces contributes once.

### TLS channel binding

Kestrel Negotiate authentication now uses the TLS endpoint binding for Kerberos or NTLM when it is available. App authentication code can read it with `tls.TryGetChannelBindingBytes(ChannelBindingKind.Endpoint, out var binding)` on `ITlsConnectionFeature`. On HTTP.sys, `HttpAuthenticationHardeningLevel` controls exposure and enforcement. `Legacy` disables both, `Medium` (the default) exposes the token and validates it when supplied, and `Strict` requires a token for authenticated requests and fails startup if the OS cannot apply the setting.

### Experimental device-bound sessions

Install the experimental `Microsoft.AspNetCore.Authentication.DeviceBoundSessions` package and layer it over a cookie scheme. Supported browsers then prove possession of a device key to refresh the short-lived session cookie.

```csharp
builder.Services.AddAuthentication("Application")
    .AddCookie("Application")
    .AddDeviceBoundSession("Application", options =>
        options.ShortLivedCookieExpiration = TimeSpan.FromMinutes(10));
```

### Automatic antiforgery middleware in Blazor Web Apps

CSRF protection middleware is injected by default, so an explicit `app.UseAntiforgery()` is generally optional and the Blazor Web App template omits it.

### Development JWTs for file-based apps

Run `dotnet user-jwts create --file app.cs` to issue a development bearer token and store its signing key in the file-based app's user secrets.

## SignalR connection identity and cancellation

### SignalR authentication refresh

Use `app.MapHub<ChatHub>("/chat", options => options.EnableAuthenticationRefresh = true);` to enable refreshing the connection identity in place. Use `options.OnAuthenticationRefresh` to accept or reject a new principal, and override `Hub.OnAuthenticationRefreshedAsync()` to react after it is applied. The .NET client enables automatic refresh by default and supports `WithAuthenticationRefresh` and `RefreshAuthenticationAsync()`. In TypeScript, configure `withAuthenticationRefresh({ enableAutoRefresh: true, refreshBeforeExpirationInMilliseconds: 120_000 })` and call `refreshAuthentication()` for an immediate refresh. Interactive Server enables refresh on its component hub and client and raises `AuthenticationStateChanged` with the refreshed principal.

### Canceling SignalR hub calls from the client

Cancellation now reaches regular hub methods. Use `connection.InvokeAsync("LongRunningWork", cts.Token)` on the client and accept a `CancellationToken` parameter in the hub method to observe it.

## Server configuration, TLS, and memory

### Local development hostnames (10.0)

Kestrel binds configured `*.localhost` names to loopback, including names set in `applicationUrl` or `ASPNETCORE_URLS`. For HTTPS, the development certificate covers `*.dev.localhost`, and `dotnet new web -n MyApp --localhost-tld` configures that suffix in the generated launch profiles.

### Development certificate trust in WSL

`dotnet dev-certs https --trust` run inside WSL now trusts the certificate in both WSL and Windows.

### HTTP.sys request queue permissions (10.0)

Set `HttpSysOptions.RequestQueueSecurityDescriptor` to a `GenericSecurityDescriptor` to control access when creating a request queue. Existing queues retain their security descriptors.

### Kestrel TLS handshake diagnostics

Read `ITlsHandshakeFeature.Exception` after the handshake fails to inspect the underlying failure. Replace obsolete `TlsClientHelloBytesCallback` configuration with `listenOptions.UseTlsClientHelloListener((connection, bytes) => Console.WriteLine(bytes.Length));` before `listenOptions.UseHttps()`.

### Kestrel trailer header timeouts

`options.Limits.RequestHeadersTimeout` now also applies while Kestrel waits for fragmented HTTP/2 or HTTP/3 trailer headers to complete.

### Evicting memory pools through dependency injection (10.0)

Inject `IMemoryPoolFactory<byte>` and call `factory.Create()` to get an application memory pool with automatic eviction. A replacement registered as `IMemoryPoolFactory<byte>` must implement its own eviction if needed.

## Output caching and HTTP compression

### Dynamic output-cache policies

Implement `IOutputCachePolicyProvider` to select base and named policies dynamically. `GetBasePolicies()` returns `IReadOnlyList<IOutputCachePolicy>` and `GetPolicyAsync(string policyName)` returns `ValueTask<IOutputCachePolicy?>`.

### Zstandard in HTTP compression middleware

Zstandard (`zstd`) is enabled by default in both response compression and request decompression when the respective middleware is used. Configure the response provider's quality through `ZstandardCompressionProviderOptions`.

```csharp
builder.Services.Configure<ZstandardCompressionProviderOptions>(options =>
    options.CompressionOptions = new ZstandardCompressionOptions { Quality = 6 });
```

### Response compression cache variation

Response-compression middleware now emits `Vary: Accept-Encoding` even when it sends an uncompressed response.

## Diagnostics, tracing, and metrics

### Diagnostics for handled exceptions (10.0.0)

Exception handler middleware suppresses diagnostics by default when `IExceptionHandler.TryHandleAsync` returns `true`. Set `ExceptionHandlerOptions.SuppressDiagnosticsCallback` to `_ => false` to emit diagnostics for handled exceptions again.

### Native OpenTelemetry HTTP tracing

Subscribe with `.WithTracing(tracing => tracing.AddSource("Microsoft.AspNetCore"))` to collect built-in server spans with OpenTelemetry HTTP semantic attributes. Set the `Microsoft.AspNetCore.Hosting.SuppressActivityOpenTelemetryData` AppContext switch to `true` to suppress the framework-added attributes.

### Identity instrumentation (10.0)

Subscribe to the `Microsoft.AspNetCore.Identity` meter to collect instruments such as `aspnetcore.identity.user.create.duration`, `aspnetcore.identity.sign_in.check_password_attempts`, and `aspnetcore.identity.sign_in.sign_ins`.

## Testing and server templates

### Testing apps with top-level statements (10.0)

A source generator supplies the public partial `Program` declaration for top-level-statement apps when it is missing, so a separate test project can use `WebApplicationFactory<Program>`. An analyzer flags the redundant manual declaration.

### Bundled MCP server template

Run `dotnet new mcpserver -o MyMcpServer` from the .NET SDK. The separate `Microsoft.McpServer.ProjectTemplates` install is no longer required.
