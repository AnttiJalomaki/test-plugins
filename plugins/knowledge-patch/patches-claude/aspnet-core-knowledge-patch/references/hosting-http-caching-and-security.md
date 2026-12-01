# Hosting, HTTP, Caching, and Security

> **Version scope:** Guidance attributed to `2026-12-asp.net-core-documentation` comes from Microsoft’s ASP.NET Core in .NET 11 development notes; preview behavior may change. Other explicitly versioned batches retain their own scope.

## Authentication and authorization behavior

### Cookie authentication responses for APIs (10.0.0)

Cookie authentication returns 401 for unauthenticated requests and 403 for forbidden requests on endpoints marked with `IApiEndpointMetadata`. The framework adds that metadata to `[ApiController]` actions, JSON-reading or JSON-writing Minimal APIs, endpoints using `TypedResults`, and SignalR endpoints. To restore redirects, set `OnRedirectToLogin` and `OnRedirectToAccessDenied` to call `context.Response.Redirect(context.RedirectUri)` and return `Task.CompletedTask`.

### Authorization metadata across hosting models (2026-12-asp.net-core-documentation)

MVC with endpoint routing, SignalR hub methods, and Blazor's `AuthorizeView` and `AuthorizeRouteView` now apply `IAuthorizeData`, `AuthorizationPolicy`, and `IAuthorizationRequirementData` metadata consistently. Custom integrations can call `AuthorizationPolicy.CombineAsync(policyProvider, metadata)` with an `IEnumerable<object>`. An attribute implementing both interfaces contributes once.

### TLS channel binding (2026-12-asp.net-core-documentation)

Kestrel Negotiate authentication now uses the TLS endpoint binding for Kerberos or NTLM when it is available. App authentication code can read it with `tls.TryGetChannelBindingBytes(ChannelBindingKind.Endpoint, out var binding)` on `ITlsConnectionFeature`. On HTTP.sys, `HttpAuthenticationHardeningLevel` controls exposure and enforcement. `Legacy` disables both, `Medium` (the default) exposes the token and validates it when supplied, and `Strict` requires a token for authenticated requests and fails startup if the OS cannot apply the setting.

### Experimental device-bound sessions (2026-12-asp.net-core-documentation)

Install the experimental `Microsoft.AspNetCore.Authentication.DeviceBoundSessions` package and layer it over a cookie scheme. Supported browsers then prove possession of a device key to refresh the short-lived session cookie.

```csharp
builder.Services.AddAuthentication("Application")
    .AddCookie("Application")
    .AddDeviceBoundSession("Application", options =>
        options.ShortLivedCookieExpiration = TimeSpan.FromMinutes(10));
```

### Automatic antiforgery middleware in Blazor Web Apps (2026-12-asp.net-core-documentation)

CSRF protection middleware is injected by default, so an explicit `app.UseAntiforgery()` is generally optional and the Blazor Web App template omits it.

## HTTP response streaming and compression

### Blazor WebAssembly HTTP response streams (10.0)

Browser response streaming is enabled by default, so `ReadAsStreamAsync()` can return a `BrowserHttpReadStream` that supports only asynchronous I/O. For code that needs synchronous reads, use `request.SetBrowserResponseStreamingEnabled(false)` per request, or disable streaming globally with `<WasmEnableStreamingResponse>false</WasmEnableStreamingResponse>` or `DOTNET_WASM_ENABLE_STREAMING_RESPONSE=0`.

### Zstandard in HTTP compression middleware (2026-12-asp.net-core-documentation)

Zstandard (`zstd`) is enabled by default in both response compression and request decompression when the respective middleware is used. Configure the response provider's quality through `ZstandardCompressionProviderOptions`.

```csharp
builder.Services.Configure<ZstandardCompressionProviderOptions>(options =>
    options.CompressionOptions = new ZstandardCompressionOptions { Quality = 6 });
```

### Response compression cache variation (2026-12-asp.net-core-documentation)

Response-compression middleware now emits `Vary: Accept-Encoding` even when it sends an uncompressed response.

## Kestrel and HTTP.sys

### Kestrel TLS handshake diagnostics (2026-12-asp.net-core-documentation)

Read `ITlsHandshakeFeature.Exception` after the handshake fails to inspect the underlying failure. Replace obsolete `TlsClientHelloBytesCallback` configuration with `listenOptions.UseTlsClientHelloListener((connection, bytes) => Console.WriteLine(bytes.Length));` before `listenOptions.UseHttps()`.

### Kestrel trailer header timeouts (2026-12-asp.net-core-documentation)

`options.Limits.RequestHeadersTimeout` now also applies while Kestrel waits for fragmented HTTP/2 or HTTP/3 trailer headers to complete.

### HTTP.sys request queue permissions (10.0)

Set `HttpSysOptions.RequestQueueSecurityDescriptor` to a `GenericSecurityDescriptor` to control access when creating a request queue. Existing queues retain their security descriptors.

## Memory pools and caching

### Evicting memory pools through dependency injection (10.0)

Inject `IMemoryPoolFactory<byte>` and call `factory.Create()` to get an application memory pool with automatic eviction. A replacement registered as `IMemoryPoolFactory<byte>` must implement its own eviction if needed.

### Dynamic output-cache policies (2026-12-asp.net-core-documentation)

Implement `IOutputCachePolicyProvider` to select base and named policies dynamically. `GetBasePolicies()` returns `IReadOnlyList<IOutputCachePolicy>` and `GetPolicyAsync(string policyName)` returns `ValueTask<IOutputCachePolicy?>`.

### Cached Razor component subtrees (2026-12-asp.net-core-documentation)

`CacheView` caches rendered HTML during static SSR, so a cache hit skips construction and lifecycle execution of the children inside it.

```razor
<CacheView VaryByQuery="category" ExpiresAfter="TimeSpan.FromMinutes(5)">
    <ProductList Category="@Category" />
</CacheView>
```
