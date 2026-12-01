# Blazor Components, Navigation, and Circuits

> **Version scope:** Guidance attributed to `2026-12-asp.net-core-documentation` comes from Microsoft’s ASP.NET Core in .NET 11 development notes; preview behavior may change. Other explicitly versioned batches retain their own scope.

Items without an explicit batch attribution come from `2026-12-asp.net-core-documentation`.

## Routing and navigation

### Not Found page selection in Blazor (10.0)

Replace the legacy `<NotFound>` fragment with a routable page such as `<Router AppAssembly="@typeof(Program).Assembly" NotFoundPage="typeof(Pages.NotFound)">`. For `NavigationManager.NotFound()`, a path set in `NavigationManager.OnNotFound` via `NotFoundEventArgs.Path` takes precedence over `Router.NotFoundPage`, followed by the path from `UseStatusCodePagesWithReExecute`, which can also provide the page for a custom router.

### Same-page Blazor navigation (10.0.0)

`NavigationManager.NavigateTo` no longer resets scrolling to the top when a same-page navigation changes the query string or fragment.

### NavLink matching and URL suffixes (10.0.0)

`NavLinkMatch.All` ignores the query string and fragment. To include them in matching again, set `AppContext.SetSwitch("Microsoft.AspNetCore.Components.Routing.NavLink.EnableMatchAllForQueryStringAndFragment", true)` at startup.

### Navigation relative to the current Blazor page

Opt in to resolving links against the current page path with `Navigation.NavigateTo("/configuration", new NavigationOptions { RelativeToCurrentUri = true });` or `<NavLink href="configuration" RelativeToCurrentUri="true">Configuration</NavLink>`.

## QuickGrid and virtualization

### QuickGrid navigation through the URL

Sorting and paging use links and work in static SSR. `page` is one-based, `sort` keys on the column's `Title`, and `direction` is `asc` or `desc`, so changing a title can break saved URLs. Give each grid its own `PaginationState` and distinct query keys, for example `QueryParameterNameOptions="@(new QueryParameterNameOptions("products_"))"` on a second grid. Update custom CSS to style `a.col-title`, `nav a`, and `nav a[aria-disabled="true"]`. Setting `Microsoft.AspNetCore.Components.QuickGrid.EnableUrlBasedQuickGridNavigationAndSorting` to `false` via `AppContext.SetSwitch` restores interactive buttons, with sort and page state still written to the URL.

### Closing QuickGrid column options (10.0.0)

Call `await grid.HideColumnOptionsAsync()` on the referenced grid to dismiss its column-options UI, for example after applying a filter.

### Variable-height Blazor virtualization

`Virtualize` adapts to changing item heights, and `OverscanCount` now defaults to `15` (previously `3`). Set `AnchorMode="End"` to keep the viewport at the end as items arrive, or `AnchorMode="None"` to disable edge pinning. The default is `Start`.

### Scrolling to a virtualized item

Set `InitialItemIndex` for the first interactive render, then call `await list.ScrollToItemAsync(0)` to align a zero-based item to the top. Out-of-range indexes are clamped, the last overlapping call wins, and calling before the first interactive render throws. `QuickGrid` forwards these APIs with `Virtualize="true"` and exposes experimental `AnchorMode` and `ItemComparer` under diagnostic `ASP0030`. Use `ItemComparer` to detect prepends and appends between `ItemsProvider` loads.

## Component rendering and lifecycle

### Constructing and inspecting JavaScript objects from Blazor (10.0)

Use `InvokeConstructorAsync`, `GetValueAsync<T>`, and `SetValueAsync` on the JS runtime or an object reference to call a constructor and access properties directly. The in-process counterparts are `InvokeConstructor`, `GetValue<T>`, and `SetValue`.
```csharp
await using var obj = await js.InvokeConstructorAsync("jsInterop.TestClass", "Blazor!");
await obj.SetValueAsync("text", "Updated");
var text = await obj.GetValueAsync<string>("text");
```

### Asynchronous disposal of component-owned services (10.0.0)

`OwningComponentBase` supports asynchronous disposal of its service scope. Override `DisposeAsyncCore()` for component-specific asynchronous cleanup.

### Environment-specific Razor content

Use `<EnvironmentView Include="Development,Staging">...</EnvironmentView>` from `Microsoft.AspNetCore.Components.Web` to render by hosting environment on the server or client. `Include` and `Exclude` match environment names case-insensitively.

### Interactive MathML rendering

Blazor creates dynamically rendered children of `<math>` in the MathML namespace, so the same Razor markup works when an interactive component adds MathML after initial rendering.

### Custom Blazor component property injection

Implement `IComponentPropertyActivator` to control how Blazor fills `[Inject]` properties. Its `GetActivator(Type componentType)` returns an `Action<IServiceProvider, IComponent>` for the component type.

### Cached Razor component subtrees

`CacheView` caches rendered HTML during static SSR, so a cache hit skips construction and lifecycle execution of the children inside it.

```razor
<CacheView VaryByQuery="category" ExpiresAfter="TimeSpan.FromMinutes(5)">
    <ProductList Category="@Category" />
</CacheView>
```

### Experimental Blazor AI content renderers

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

## Circuits, reconnection, and browser options

### Blazor reconnection events (10.0)

Custom reconnection UI can listen for `components-reconnect-state-changed` on the reconnection element. The new `retrying` state is reflected in both the event and the element's CSS class.

### Blazor circuit resumption (10.0.0)

Interactive Server can restore persisted circuit state after a prolonged disconnect or a deliberate pause, provided the user resumes without a full-page refresh.

### Server-requested circuit pause

Call `await circuit.RequestCircuitPauseAsync(cancellationToken)` during Interactive Server draining or maintenance to ask the client to pause. A `true` result means the request was accepted and the client was asked to begin pausing. The token can cancel the request before acceptance.

### Blazor circuit pause on hidden tabs

Add `Microsoft.AspNetCore.Components.Server.AutoPause` and enable it when mapping the root component. The default hidden delay is two minutes.

```csharp
app.MapRazorComponents<App>()
    .WithBrowserOptions(options => options.AddAutoPause(p =>
        p.HiddenDelay = TimeSpan.FromSeconds(30)));
```

### Blazor Interactive Server connection options

Configure `HttpConnectionDispatcherOptions` through `ServerComponentsEndpointOptions.ConfigureConnection` when mapping Interactive Server components.

```csharp
app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode(options =>
        options.ConfigureConnection = connection =>
            connection.CloseOnAuthenticationExpiration = true);
```

### Server-defined Blazor browser options

Use `WithBrowserOptions` on the Razor component endpoint builder to configure startup, reconnection, and WebAssembly runtime behavior in C#. Use the `ConfigureBrowser` component for request-specific settings.
