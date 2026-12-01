# Migrations, Assets, and Tooling

> **Version scope:** Guidance attributed to `2026-12-asp.net-core-documentation` comes from Microsoft’s ASP.NET Core in .NET 11 development notes; preview behavior may change. Other explicitly versioned batches retain their own scope.

## Boot assets and cache migration

### Blazor WebAssembly boot configuration in `dotnet.js` (10.0-migration)

Blazor WebAssembly now embeds its boot configuration in `dotnet.js`. Workflows that read `blazor.boot.json` directly are affected, including the PowerShell script for checking published asset integrity and DLL extension customization for builds that disable Webcil.

### Custom Blazor boot-resource cache removed (10.0-migration)

Blazor relies on browser caching for fingerprinted client-side assets and has removed its custom boot-resource cache. Remove `BlazorCacheBootResources` from the client project file when upgrading.

### Blazor boot scripts as static web assets (10.0)

`blazor.web.js` and `blazor.server.js` are now static web assets, and their automatic inclusion requires at least one `.razor` file. In a project without components that needs the script, set `<RequiresAspNetWebAssets>true</RequiresAspNetWebAssets>` in the project file.

### Standalone Blazor WebAssembly asset fingerprinting (10.0)

Set `<OverrideHtmlAssetPlaceholders>true</OverrideHtmlAssetPlaceholders>` in the project file, then use an import map in the head and a fingerprint placeholder in the boot script URL in `wwwroot/index.html`. For application modules, put the same placeholder before the extension and add a project item such as `<StaticWebAssetFingerprintPattern Include="JSModule" Pattern="*.js" Expression="#[.{fingerprint}]!" />` inside an `ItemGroup`.
```html
<script type="importmap"></script>
<script src="_framework/blazor.webassembly#[.{fingerprint}].js"></script>
```

### Blazor WebAssembly asset preloading (10.0)

In a Blazor Web App, put `<ResourcePreloader />` immediately after `<base>` in `App.razor` so preload URLs respect the base path, and remove it when a `loadBootResource` callback rewrites the URLs. In a standalone WebAssembly app, enable `OverrideHtmlAssetPlaceholders` and add `<link rel="preload" id="webassembly" />` to the head of `wwwroot/index.html`.

### Service worker updates in Blazor PWAs (10.0.0)

The PWA template bypasses the HTTP cache for service worker updates with the following registration. Apply it to existing PWAs whose workers can pick up stale scripts.
```javascript
navigator.serviceWorker.register('service-worker.js', { updateViaCache: 'none' });
```

## WebAssembly build and hosting setup

### Standalone Blazor WebAssembly environment selection (10.0)

Set the environment at build time with a project property such as `<WasmApplicationEnvironmentName>Staging</WasmApplicationEnvironmentName>`, replacing any configuration through the `Blazor-Environment` header or `ASPNETCORE_ENVIRONMENT` in the launch profile. The defaults are `Development` for builds and `Production` for publishes.

### Gateway for standalone Blazor WebAssembly (2026-12-asp.net-core-documentation)

Replace `Microsoft.AspNetCore.Components.WebAssembly.DevServer` with `Microsoft.AspNetCore.Components.Gateway` to serve the app in development and production. Set `<StaticWebAssetSpaFallbackEnabled>true</StaticWebAssetSpaFallbackEnabled>` in the project to generate SPA fallback endpoints and remove `inspectUri` from launch profiles.

### Blazor WebAssembly output for JavaScript bundlers (10.0)

Set `<WasmBundlerFriendlyBootConfig>true</WasmBundlerFriendlyBootConfig>` in the project file to generate bundler-compatible output on publish.

### WebAssembly Hot Reload by build configuration (10.0)

`WasmEnableHotReload` defaults to `true` for the `Debug` configuration. For a custom configuration, set `<WasmEnableHotReload>true</WasmEnableHotReload>` in the project file to enable it.

## Templates and testing

### Blazor Web Worker template (2026-12-asp.net-core-documentation)

The renamed template is available as `dotnet new blazorwebworker`. Its generated `WebWorkerClient` supports cancellation and timeouts for worker creation and calls, and exposes `InvokeVoidAsync` for calls without a result.

### Blazor WebAssembly service defaults template (2026-12-asp.net-core-documentation)

Run `dotnet new blazor-wasm-servicedefaults` to scaffold an Aspire service defaults library for Blazor WebAssembly apps.

### Bundled MCP server template (2026-12-asp.net-core-documentation)

Run `dotnet new mcpserver -o MyMcpServer` from the .NET SDK. The separate `Microsoft.McpServer.ProjectTemplates` install is no longer required.

### Testing apps with top-level statements (10.0)

A source generator supplies the public partial `Program` declaration for top-level-statement apps when it is missing, so a separate test project can use `WebApplicationFactory<Program>`. An analyzer flags the redundant manual declaration.

## Local development certificates and hostnames

### Local development hostnames (10.0)

Kestrel binds configured `*.localhost` names to loopback, including names set in `applicationUrl` or `ASPNETCORE_URLS`. For HTTPS, the development certificate covers `*.dev.localhost`, and `dotnet new web -n MyApp --localhost-tld` configures that suffix in the generated launch profiles.

### Development certificate trust in WSL (2026-12-asp.net-core-documentation)

`dotnet dev-certs https --trust` run inside WSL now trusts the certificate in both WSL and Windows.
