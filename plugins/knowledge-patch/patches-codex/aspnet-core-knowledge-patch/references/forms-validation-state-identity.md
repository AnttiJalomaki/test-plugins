# Forms, Validation, Persistent State, and Identity

> **Version scope:** Guidance attributed to `2026-12-asp.net-core-documentation` comes from Microsoft’s ASP.NET Core in .NET 11 development notes; preview behavior may change. Other explicitly versioned batches retain their own scope.

Items without an explicit batch attribution come from `2026-12-asp.net-core-documentation`.

## Identity redirects, time, and passkeys

### Blazor Identity redirects without navigation exceptions (10.0)

When enabling `BlazorDisableThrowNavigationException` in an existing app with Individual Accounts, remove the fallback `InvalidOperationException` and the `[DoesNotReturn]` annotations from `IdentityRedirectManager`. Execution continues after `NavigateTo` during static SSR with this setting, which the .NET 10 template enables by default.

### TimeProvider in ASP.NET Core Identity

Identity uses a DI-provided `TimeProvider` for time-sensitive operations including token expiration, lockout, and security stamp validation. In tests, register `services.AddSingleton<TimeProvider>(fakeTimeProvider);` before `AddIdentity` to control the clock.

### Passkey names from authenticators

Identity assigns friendly passkey names for known authenticator AAGUIDs and redirects users of unknown authenticators to a rename page. Extend the mappings in the project's `PasskeyAuthenticators` dictionary.

## Blazor form models and validation

### Recursive Blazor form validation (10.0)

Register `builder.Services.AddValidation()`, declare the models in `.cs` files, and mark the root model with `[ValidatableType]` to validate nested objects and collections through `DataAnnotationsValidator`. If models live in a referenced project, expose a method there that calls `AddValidation()` on the app's service collection, then call that method as well as the app's own `AddValidation()`.

### Blazor display names from model metadata

Render a property label with `<DisplayName For="@(() => Model.ProductionDate)" />`. The component prefers `[Display]` (which supports localized resources), then `[DisplayName]`, then the property name.

### Client-side validation in static Blazor forms

Static SSR forms with `DataAnnotationsValidator` get browser-side validation by default, with or without enhanced forms.

### Asynchronous Blazor form validation

`EditForm` awaits `AsyncValidationAttribute` and `IAsyncValidatableObject` rules through `DataAnnotationsValidator`. Custom validators register form work with `ValidationRequestedEventArgs.AddAsyncValidator` or field work with `EditContext.RegisterAsyncFieldValidator(field, token => CheckAsync(token))`, and can query `IsValidationPending` and `IsValidationFaulted` on the edit context.

## Minimal API validation

### Minimal API validation of positional records (10.0)

With `AddValidation()` enabled, Minimal APIs recognize validation attributes on positional record parameters, as in `public record Product([Required] string Name, [Range(1, 1000)] int Quantity);`. The validation resolver APIs are experimental, while `AddValidation()` and the built-in endpoint filter are stable.

### Minimal API validation across assemblies (10.0.0)

Call `AddValidation()` from the assembly that defines the endpoints so the source generator can discover its validatable types. Chain `.DisableValidation()` on an endpoint to opt it out, or register an `IProblemDetailsService` to customize the validation error response.

### Asynchronous Minimal API validation

With `AddValidation()`, Minimal APIs await `AsyncValidationAttribute.IsValidAsync(object?, ValidationContext, CancellationToken)` and `IAsyncValidatableObject.ValidateAsync`, which returns `IAsyncEnumerable<ValidationResult>`. Implement the synchronous `IsValid` or `Validate` too, and have it throw explicitly for async-only rules. Validators can run concurrently within a member or across collection items.

## Shared validation attributes and localization

### Stable validation attributes

`[ValidatableType]` and `[SkipValidation]` are no longer experimental. Remove `ASP0029` suppressions added for those attributes.

### Localized model validation

Call `AddLocalization()` and then `AddValidation()` to localize generated validation messages and display names for Minimal APIs and Blazor. The declaring type's resources supply `[Display(Name = "CustomerName")]` and explicit `ErrorMessage` keys. With no explicit message, the lookup goes from `{DeclaringType}_{MemberName}_{AttributeType}_Error` to `{DeclaringType}_{AttributeType}_Error` to `{AttributeType}_Error`. To use shared resources, configure `AddValidation(o => o.LocalizerProvider = (_, factory) => factory.Create(typeof(ValidationMessages)))`.

## Persistent component and service state

### Custom serializers for persistent component state (10.0)

Register a serializer for the persisted property type, for example `builder.Services.AddSingleton<PersistentComponentStateSerializer<User>, CustomUserSerializer>();`. Blazor uses it for persistence and restoration of that type, with JSON as the fallback when no custom serializer is registered.

### Persistent component state restoration (10.0)

An interactive component loads incoming persistent state on initial load by default, and `[PersistentState(AllowUpdates = true)]` allows subsequent enhanced navigations to update the value. Set `RestoreBehavior = RestoreBehavior.SkipInitialValue` on the attribute to skip restoring the prerendered value, or use `RestoreBehavior.SkipLastSnapshot` to skip restoring the last snapshot on reconnection.

### Declarative persistence for Blazor services (10.0.0)

Mark public service properties with `[PersistentState]` and register the service type and render mode on the builder returned by `AddRazorComponents()`, for example with `RegisterPersistentService<CartState>(RenderMode.InteractiveServer)`.

## Static rendering data and sessions

### TempData in static Blazor rendering

`AddRazorComponents()` makes one-time data available between static SSR requests, such as a flash message after a form redirect. Declare `[CascadingParameter] public ITempData? TempData { get; set; }` for the store or `[SupplyParameterFromTempData] public string? Message { get; set; }` for an individual value.

### Session parameters in static Blazor rendering

Register a distributed cache and `AddSession()`, then add `app.UseSession()` to the pipeline. Declare `[SupplyParameterFromSession(Name = "cart_id")] public string? CartId { get; set; }` to read and write a session value across requests. During streaming SSR, a session subscription or session-backed TempData causes the session cookie to be issued before streaming begins, even if the request writes no value.
