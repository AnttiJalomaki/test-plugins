# Observability, Identity, and SignalR

> **Version scope:** Guidance attributed to `2026-12-asp.net-core-documentation` comes from Microsoft’s ASP.NET Core in .NET 11 development notes; preview behavior may change. Other explicitly versioned batches retain their own scope.

## Exception diagnostics and telemetry

### Diagnostics for handled exceptions (10.0.0)

Exception handler middleware suppresses diagnostics by default when `IExceptionHandler.TryHandleAsync` returns `true`. Set `ExceptionHandlerOptions.SuppressDiagnosticsCallback` to `_ => false` to emit diagnostics for handled exceptions again.

### Native OpenTelemetry HTTP tracing (2026-12-asp.net-core-documentation)

Subscribe with `.WithTracing(tracing => tracing.AddSource("Microsoft.AspNetCore"))` to collect built-in server spans with OpenTelemetry HTTP semantic attributes. Set the `Microsoft.AspNetCore.Hosting.SuppressActivityOpenTelemetryData` AppContext switch to `true` to suppress the framework-added attributes.

### Identity instrumentation (10.0)

Subscribe to the `Microsoft.AspNetCore.Identity` meter to collect instruments such as `aspnetcore.identity.user.create.duration`, `aspnetcore.identity.sign_in.check_password_attempts`, and `aspnetcore.identity.sign_in.sign_ins`.

## Identity clocks, passkeys, and development tokens

### TimeProvider in ASP.NET Core Identity (2026-12-asp.net-core-documentation)

Identity uses a DI-provided `TimeProvider` for time-sensitive operations including token expiration, lockout, and security stamp validation. In tests, register `services.AddSingleton<TimeProvider>(fakeTimeProvider);` before `AddIdentity` to control the clock.

### Passkey names from authenticators (2026-12-asp.net-core-documentation)

Identity assigns friendly passkey names for known authenticator AAGUIDs and redirects users of unknown authenticators to a rename page. Extend the mappings in the project's `PasskeyAuthenticators` dictionary.

### Development JWTs for file-based apps (2026-12-asp.net-core-documentation)

Run `dotnet user-jwts create --file app.cs` to issue a development bearer token and store its signing key in the file-based app's user secrets.

## SignalR connection identity and invocation cancellation

### SignalR authentication refresh (2026-12-asp.net-core-documentation)

Use `app.MapHub<ChatHub>("/chat", options => options.EnableAuthenticationRefresh = true);` to enable refreshing the connection identity in place. Use `options.OnAuthenticationRefresh` to accept or reject a new principal, and override `Hub.OnAuthenticationRefreshedAsync()` to react after it is applied. The .NET client enables automatic refresh by default and supports `WithAuthenticationRefresh` and `RefreshAuthenticationAsync()`. In TypeScript, configure `withAuthenticationRefresh({ enableAutoRefresh: true, refreshBeforeExpirationInMilliseconds: 120_000 })` and call `refreshAuthentication()` for an immediate refresh. Interactive Server enables refresh on its component hub and client and raises `AuthenticationStateChanged` with the refreshed principal.

### Canceling SignalR hub calls from the client (2026-12-asp.net-core-documentation)

Cancellation now reaches regular hub methods. Use `connection.InvokeAsync("LongRunningWork", cts.Token)` on the client and accept a `CancellationToken` parameter in the hub method to observe it.

## Blazor circuits and connections

### Blazor reconnection events (10.0)

Custom reconnection UI can listen for `components-reconnect-state-changed` on the reconnection element. The new `retrying` state is reflected in both the event and the element's CSS class.

### Blazor circuit resumption (10.0.0)

Interactive Server can restore persisted circuit state after a prolonged disconnect or a deliberate pause, provided the user resumes without a full-page refresh.

### Server-requested circuit pause (2026-12-asp.net-core-documentation)

Call `await circuit.RequestCircuitPauseAsync(cancellationToken)` during Interactive Server draining or maintenance to ask the client to pause. A `true` result means the request was accepted and the client was asked to begin pausing. The token can cancel the request before acceptance.

### Blazor circuit pause on hidden tabs (2026-12-asp.net-core-documentation)

Add `Microsoft.AspNetCore.Components.Server.AutoPause` and enable it when mapping the root component. The default hidden delay is two minutes.

```csharp
app.MapRazorComponents<App>()
    .WithBrowserOptions(options => options.AddAutoPause(p =>
        p.HiddenDelay = TimeSpan.FromSeconds(30)));
```

### Blazor Interactive Server connection options (2026-12-asp.net-core-documentation)

Configure `HttpConnectionDispatcherOptions` through `ServerComponentsEndpointOptions.ConfigureConnection` when mapping Interactive Server components.

```csharp
app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode(options =>
        options.ConfigureConnection = connection =>
            connection.CloseOnAuthenticationExpiration = true);
```
