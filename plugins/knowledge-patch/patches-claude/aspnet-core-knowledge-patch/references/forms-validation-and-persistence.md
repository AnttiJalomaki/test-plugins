# Forms, Validation, and Persistence

> **Version scope:** Guidance attributed to `2026-12-asp.net-core-documentation` comes from Microsoft’s ASP.NET Core in .NET 11 development notes; preview behavior may change. Other explicitly versioned batches retain their own scope.

## Validation registration and attributes

### Recursive Blazor form validation (10.0)

Register `builder.Services.AddValidation()`, declare the models in `.cs` files, and mark the root model with `[ValidatableType]` to validate nested objects and collections through `DataAnnotationsValidator`. If models live in a referenced project, expose a method there that calls `AddValidation()` on the app's service collection, then call that method as well as the app's own `AddValidation()`.

### Stable validation attributes (2026-12-asp.net-core-documentation)

`[ValidatableType]` and `[SkipValidation]` are no longer experimental. Remove `ASP0029` suppressions added for those attributes.

### Minimal API validation of positional records (10.0)

With `AddValidation()` enabled, Minimal APIs recognize validation attributes on positional record parameters, as in `public record Product([Required] string Name, [Range(1, 1000)] int Quantity);`. The validation resolver APIs are experimental, while `AddValidation()` and the built-in endpoint filter are stable.

### Minimal API validation across assemblies (10.0.0)

Call `AddValidation()` from the assembly that defines the endpoints so the source generator can discover its validatable types. Chain `.DisableValidation()` on an endpoint to opt it out, or register an `IProblemDetailsService` to customize the validation error response.

## Form binding and labels

### Empty nullable fields in Minimal API forms (10.0.0)

When a Minimal API binds a complex `[FromForm]` model, an empty form value binds to `null` for nullable value-type properties such as `DateOnly? DueDate`.

### Blazor display names from model metadata (2026-12-asp.net-core-documentation)

Render a property label with `<DisplayName For="@(() => Model.ProductionDate)" />`. The component prefers `[Display]` (which supports localized resources), then `[DisplayName]`, then the property name.

### Client-side validation in static Blazor forms (2026-12-asp.net-core-documentation)

Static SSR forms with `DataAnnotationsValidator` get browser-side validation by default, with or without enhanced forms.

## Asynchronous and localized validation

### Asynchronous Blazor form validation (2026-12-asp.net-core-documentation)

`EditForm` awaits `AsyncValidationAttribute` and `IAsyncValidatableObject` rules through `DataAnnotationsValidator`. Custom validators register form work with `ValidationRequestedEventArgs.AddAsyncValidator` or field work with `EditContext.RegisterAsyncFieldValidator(field, token => CheckAsync(token))`, and can query `IsValidationPending` and `IsValidationFaulted` on the edit context.

### Asynchronous Minimal API validation (2026-12-asp.net-core-documentation)

With `AddValidation()`, Minimal APIs await `AsyncValidationAttribute.IsValidAsync(object?, ValidationContext, CancellationToken)` and `IAsyncValidatableObject.ValidateAsync`, which returns `IAsyncEnumerable<ValidationResult>`. Implement the synchronous `IsValid` or `Validate` too, and have it throw explicitly for async-only rules. Validators can run concurrently within a member or across collection items.

### Localized model validation (2026-12-asp.net-core-documentation)

Call `AddLocalization()` and then `AddValidation()` to localize generated validation messages and display names for Minimal APIs and Blazor. The declaring type's resources supply `[Display(Name = "CustomerName")]` and explicit `ErrorMessage` keys. With no explicit message, the lookup goes from `{DeclaringType}_{MemberName}_{AttributeType}_Error` to `{DeclaringType}_{AttributeType}_Error` to `{AttributeType}_Error`. To use shared resources, configure `AddValidation(o => o.LocalizerProvider = (_, factory) => factory.Create(typeof(ValidationMessages)))`.

## Persistent component and service state

### Persistent component state restoration (10.0)

An interactive component loads incoming persistent state on initial load by default, and `[PersistentState(AllowUpdates = true)]` allows subsequent enhanced navigations to update the value. Set `RestoreBehavior = RestoreBehavior.SkipInitialValue` on the attribute to skip restoring the prerendered value, or use `RestoreBehavior.SkipLastSnapshot` to skip restoring the last snapshot on reconnection.

### Custom serializers for persistent component state (10.0)

Register a serializer for the persisted property type, for example `builder.Services.AddSingleton<PersistentComponentStateSerializer<User>, CustomUserSerializer>();`. Blazor uses it for persistence and restoration of that type, with JSON as the fallback when no custom serializer is registered.

### Declarative persistence for Blazor services (10.0.0)

Mark public service properties with `[PersistentState]` and register the service type and render mode on the builder returned by `AddRazorComponents()`, for example with `RegisterPersistentService<CartState>(RenderMode.InteractiveServer)`.

## State between static rendering requests

### TempData in static Blazor rendering (2026-12-asp.net-core-documentation)

`AddRazorComponents()` makes one-time data available between static SSR requests, such as a flash message after a form redirect. Declare `[CascadingParameter] public ITempData? TempData { get; set; }` for the store or `[SupplyParameterFromTempData] public string? Message { get; set; }` for an individual value.

### Session parameters in static Blazor rendering (2026-12-asp.net-core-documentation)

Register a distributed cache and `AddSession()`, then add `app.UseSession()` to the pipeline. Declare `[SupplyParameterFromSession(Name = "cart_id")] public string? CartId { get; set; }` to read and write a session value across requests. During streaming SSR, a session subscription or session-backed TempData causes the session cookie to be issued before streaming begins, even if the request writes no value.
