# Components, Navigation, and Interop

> **Version scope:** Guidance attributed to `2026-12-asp.net-core-documentation` comes from Microsoft’s ASP.NET Core in .NET 11 development notes; preview behavior may change. Other explicitly versioned batches retain their own scope.

## Navigation and routing

### Blazor Identity redirects without navigation exceptions (10.0)

When enabling `BlazorDisableThrowNavigationException` in an existing app with Individual Accounts, remove the fallback `InvalidOperationException` and the `[DoesNotReturn]` annotations from `IdentityRedirectManager`. Execution continues after `NavigateTo` during static SSR with this setting, which the .NET 10 template enables by default.

### Not Found page selection in Blazor (10.0)

Replace the legacy `<NotFound>` fragment with a routable page such as `<Router AppAssembly="@typeof(Program).Assembly" NotFoundPage="typeof(Pages.NotFound)">`. For `NavigationManager.NotFound()`, a path set in `NavigationManager.OnNotFound` via `NotFoundEventArgs.Path` takes precedence over `Router.NotFoundPage`, followed by the path from `UseStatusCodePagesWithReExecute`, which can also provide the page for a custom router.

### Same-page Blazor navigation (10.0.0)

`NavigationManager.NavigateTo` no longer resets scrolling to the top when a same-page navigation changes the query string or fragment.

### NavLink matching and URL suffixes (10.0.0)

`NavLinkMatch.All` ignores the query string and fragment. To include them in matching again, set `AppContext.SetSwitch("Microsoft.AspNetCore.Components.Routing.NavLink.EnableMatchAllForQueryStringAndFragment", true)` at startup.

### Navigation relative to the current Blazor page (2026-12-asp.net-core-documentation)

Opt in to resolving links against the current page path with `Navigation.NavigateTo("/configuration", new NavigationOptions { RelativeToCurrentUri = true });` or `<NavLink href="configuration" RelativeToCurrentUri="true">Configuration</NavLink>`.

## QuickGrid and virtualization

### QuickGrid navigation through the URL (2026-12-asp.net-core-documentation)

Sorting and paging use links and work in static SSR. `page` is one-based, `sort` keys on the column's `Title`, and `direction` is `asc` or `desc`, so changing a title can break saved URLs. Give each grid its own `PaginationState` and distinct query keys, for example `QueryParameterNameOptions="@(new QueryParameterNameOptions("products_"))"` on a second grid. Update custom CSS to style `a.col-title`, `nav a`, and `nav a[aria-disabled="true"]`. Setting `Microsoft.AspNetCore.Components.QuickGrid.EnableUrlBasedQuickGridNavigationAndSorting` to `false` via `AppContext.SetSwitch` restores interactive buttons, with sort and page state still written to the URL.

### Closing QuickGrid column options (10.0.0)

Call `await grid.HideColumnOptionsAsync()` on the referenced grid to dismiss its column-options UI, for example after applying a filter.

### Variable-height Blazor virtualization (2026-12-asp.net-core-documentation)

`Virtualize` adapts to changing item heights, and `OverscanCount` now defaults to `15` (previously `3`). Set `AnchorMode="End"` to keep the viewport at the end as items arrive, or `AnchorMode="None"` to disable edge pinning. The default is `Start`.

### Scrolling to a virtualized item (2026-12-asp.net-core-documentation)

Set `InitialItemIndex` for the first interactive render, then call `await list.ScrollToItemAsync(0)` to align a zero-based item to the top. Out-of-range indexes are clamped, the last overlapping call wins, and calling before the first interactive render throws. `QuickGrid` forwards these APIs with `Virtualize="true"` and exposes experimental `AnchorMode` and `ItemComparer` under diagnostic `ASP0030`. Use `ItemComparer` to detect prepends and appends between `ItemsProvider` loads.

## JavaScript interop and startup options

### Constructing and inspecting JavaScript objects from Blazor (10.0)

Use `InvokeConstructorAsync`, `GetValueAsync<T>`, and `SetValueAsync` on the JS runtime or an object reference to call a constructor and access properties directly. The in-process counterparts are `InvokeConstructor`, `GetValue<T>`, and `SetValue`.
```csharp
await using var obj = await js.InvokeConstructorAsync("jsInterop.TestClass", "Blazor!");
await obj.SetValueAsync("text", "Updated");
var text = await obj.GetValueAsync<string>("text");
```

### Unified Blazor startup options (2026-12-asp.net-core-documentation)

`blazor.server.js` and `blazor.webassembly.js` now accept the Blazor Web App `Blazor.start()` format with `ssr`, `circuit`, and `webAssembly` sections. For example, a standalone WebAssembly app can call `Blazor.start({ webAssembly: { loadBootResource } })`, and the flat options format is still supported.

### Server-defined Blazor browser options (2026-12-asp.net-core-documentation)

Use `WithBrowserOptions` on the Razor component endpoint builder to configure startup, reconnection, and WebAssembly runtime behavior in C#. Use the `ConfigureBrowser` component for request-specific settings.

## Component rendering and services

### Environment-specific Razor content (2026-12-asp.net-core-documentation)

Use `<EnvironmentView Include="Development,Staging">...</EnvironmentView>` from `Microsoft.AspNetCore.Components.Web` to render by hosting environment on the server or client. `Include` and `Exclude` match environment names case-insensitively.

### Interactive MathML rendering (2026-12-asp.net-core-documentation)

Blazor creates dynamically rendered children of `<math>` in the MathML namespace, so the same Razor markup works when an interactive component adds MathML after initial rendering.

### Custom Blazor component property injection (2026-12-asp.net-core-documentation)

Implement `IComponentPropertyActivator` to control how Blazor fills `[Inject]` properties. Its `GetActivator(Type componentType)` returns an `Action<IServiceProvider, IComponent>` for the component type.

### Asynchronous disposal of component-owned services (10.0.0)

`OwningComponentBase` supports asynchronous disposal of its service scope. Override `DisposeAsyncCore()` for component-specific asynchronous cleanup.

### Hosted services in Blazor WebAssembly (2026-12-asp.net-core-documentation)

Register browser-side background work with `builder.Services.AddHostedService<DataRefreshService>()`. The WebAssembly host starts and stops the `IHostedService` with the app lifecycle.

### Experimental Blazor AI content renderers (2026-12-asp.net-core-documentation)

`Microsoft.AspNetCore.Components.AI` maps streamed `IChatClient` updates to stateful UI blocks through `UIAgent`. Place a `BlockRenderer<TBlock>` in `ChatPage.MessageListContent` to handle a block type, optionally narrowing its match with `When`. The most recently registered matching renderer wins.

```razor
<ChatPage Agent="agent">
    <MessageListContent>
        <BlockRenderer TBlock="RichContentBlock" Context="block">
            <div>@block.RawText</div>
        </BlockRenderer>
    </MessageListContent>
</ChatPage>
```

## Culture and client configuration

### Blazor WebAssembly UI culture resources (10.0.0)

Standalone apps now load globalization resources for `CultureInfo.DefaultThreadCurrentUICulture` as well as `CultureInfo.DefaultThreadCurrentCulture`, so the UI and formatting cultures can use separate resource sets.

### Blazor WebAssembly hydration culture (2026-12-asp.net-core-documentation)

Blazor Web Apps apply the server's current culture and UI culture on the WebAssembly client before satellite assemblies load. Let the client choose independently with `AddInteractiveWebAssemblyComponents(options => options.UseCultureFromServer = false)` on the server.

### WebAssembly environment variables in configuration (2026-12-asp.net-core-documentation)

`WebAssemblyHostBuilder.CreateDefault(args)` includes the runtime's environment variables alongside app settings, so a runtime-provided value is available via `builder.Configuration["API_ENDPOINT"]`.
