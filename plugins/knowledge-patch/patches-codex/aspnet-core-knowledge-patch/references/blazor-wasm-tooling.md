# Blazor WebAssembly, Static Assets, and Tooling

> **Version scope:** Guidance attributed to `2026-12-asp.net-core-documentation` comes from Microsoft’s ASP.NET Core in .NET 11 development notes; preview behavior may change. Other explicitly versioned batches retain their own scope.

Items without an explicit batch attribution come from `2026-12-asp.net-core-documentation`.

## Boot assets and migration

### Blazor WebAssembly boot configuration in `dotnet.js` (10.0-migration)

Blazor WebAssembly now embeds its boot configuration in `dotnet.js`. Workflows that read `blazor.boot.json` directly are affected, including the PowerShell script for checking published asset integrity and DLL extension customization for builds that disable Webcil.

### Custom Blazor boot-resource cache removed (10.0-migration)

Blazor relies on browser caching for fingerprinted client-side assets and has removed its custom boot-resource cache. Remove `BlazorCacheBootResources` from the client project file when upgrading.

### Blazor boot scripts as static web assets (10.0)

`blazor.web.js` and `blazor.server.js` are now static web assets, and their automatic inclusion requires at least one `.razor` file. In a project without components that needs the script, set `<RequiresAspNetWebAssets>true</RequiresAspNetWebAssets>` in the project file.

## Fingerprinting, preloading, publishing, and service workers

### Standalone Blazor WebAssembly asset fingerprinting (10.0)

Set `<OverrideHtmlAssetPlaceholders>true</OverrideHtmlAssetPlaceholders>` in the project file, then use an import map in the head and a fingerprint placeholder in the boot script URL in `wwwroot/index.html`. For application modules, put the same placeholder before the extension and add a project item such as `<StaticWebAssetFingerprintPattern Include="JSModule" Pattern="*.js" Expression="#[.{fingerprint}]!" />` inside an `ItemGroup`.
```html
<script type="importmap"></script>
<script src="_framework/blazor.webassembly#[.{fingerprint}].js"></script>
```

### Blazor WebAssembly asset preloading (10.0)

In a Blazor Web App, put `<ResourcePreloader />` immediately after `<base>` in `App.razor` so preload URLs respect the base path, and remove it when a `loadBootResource` callback rewrites the URLs. In a standalone WebAssembly app, enable `OverrideHtmlAssetPlaceholders` and add `<link rel="preload" id="webassembly" />` to the head of `wwwroot/index.html`.

### Blazor WebAssembly output for JavaScript bundlers (10.0)

Set `<WasmBundlerFriendlyBootConfig>true</WasmBundlerFriendlyBootConfig>` in the project file to generate bundler-compatible output on publish.

### Service worker updates in Blazor PWAs (10.0.0)

The PWA template bypasses the HTTP cache for service worker updates with the following registration. Apply it to existing PWAs whose workers can pick up stale scripts.
```javascript
navigator.serviceWorker.register('service-worker.js', { updateViaCache: 'none' });
```

## Startup, environments, and configuration

### Unified Blazor startup options

`blazor.server.js` and `blazor.webassembly.js` now accept the Blazor Web App `Blazor.start()` format with `ssr`, `circuit`, and `webAssembly` sections. For example, a standalone WebAssembly app can call `Blazor.start({ webAssembly: { loadBootResource } })`, and the flat options format is still supported.

### Standalone Blazor WebAssembly environment selection (10.0)

Set the environment at build time with a project property such as `<WasmApplicationEnvironmentName>Staging</WasmApplicationEnvironmentName>`, replacing any configuration through the `Blazor-Environment` header or `ASPNETCORE_ENVIRONMENT` in the launch profile. The defaults are `Development` for builds and `Production` for publishes.

### WebAssembly environment variables in configuration

`WebAssemblyHostBuilder.CreateDefault(args)` includes the runtime's environment variables alongside app settings, so a runtime-provided value is available via `builder.Configuration["API_ENDPOINT"]`.

## HTTP streaming and globalization

### Blazor WebAssembly HTTP response streams (10.0)

Browser response streaming is enabled by default, so `ReadAsStreamAsync()` can return a `BrowserHttpReadStream` that supports only asynchronous I/O. For code that needs synchronous reads, use `request.SetBrowserResponseStreamingEnabled(false)` per request, or disable streaming globally with `<WasmEnableStreamingResponse>false</WasmEnableStreamingResponse>` or `DOTNET_WASM_ENABLE_STREAMING_RESPONSE=0`.

### Blazor WebAssembly UI culture resources (10.0.0)

Standalone apps now load globalization resources for `CultureInfo.DefaultThreadCurrentUICulture` as well as `CultureInfo.DefaultThreadCurrentCulture`, so the UI and formatting cultures can use separate resource sets.

### Blazor WebAssembly hydration culture

Blazor Web Apps apply the server's current culture and UI culture on the WebAssembly client before satellite assemblies load. Let the client choose independently with `AddInteractiveWebAssemblyComponents(options => options.UseCultureFromServer = false)` on the server.

## Hosting, templates, and development

### Gateway for standalone Blazor WebAssembly

Replace `Microsoft.AspNetCore.Components.WebAssembly.DevServer` with `Microsoft.AspNetCore.Components.Gateway` to serve the app in development and production. Set `<StaticWebAssetSpaFallbackEnabled>true</StaticWebAssetSpaFallbackEnabled>` in the project to generate SPA fallback endpoints and remove `inspectUri` from launch profiles.

### WebAssembly Hot Reload by build configuration (10.0)

`WasmEnableHotReload` defaults to `true` for the `Debug` configuration. For a custom configuration, set `<WasmEnableHotReload>true</WasmEnableHotReload>` in the project file to enable it.

### Blazor Web Worker template

The renamed template is available as `dotnet new blazorwebworker`. Its generated `WebWorkerClient` supports cancellation and timeouts for worker creation and calls, and exposes `InvokeVoidAsync` for calls without a result.

### Blazor WebAssembly service defaults template

Run `dotnet new blazor-wasm-servicedefaults` to scaffold an Aspire service defaults library for Blazor WebAssembly apps.

### Hosted services in Blazor WebAssembly

Register browser-side background work with `builder.Services.AddHostedService<DataRefreshService>()`. The WebAssembly host starts and stops the `IHostedService` with the app lifecycle.
