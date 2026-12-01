# Terraform Plugin Framework

## Function APIs, schemas, and models

### Provider function API migration

*Terraform Plugin Framework — `provider-plugin-framework`.*

Framework 1.6 changed variadic arguments from `types.List` to a `types.Tuple` with homogeneous elements and switched `function.RunResponse` from diagnostics to `function.FuncError`. Framework 1.7 requires an explicit `Name` for every parameter, including the variadic parameter, and 1.8 removes `Definition.Parameter()` and adds typed parameter validators and `function.ValidateableParameter` for custom value types.

### Dynamic and 32-bit schema values

*Terraform Plugin Framework — `provider-plugin-framework`.*

Framework 1.7 adds `DynamicAttribute` to resource, data source, and provider schemas, backed by `basetypes.DynamicValue` and available as `function.DynamicParameter` and `function.DynamicReturn` for functions. Framework 1.10 adds `Int32Attribute` and `Float32Attribute` to the same schemas, with matching function parameter and return types.

### Embedded model fields

*Terraform Plugin Framework — `provider-plugin-framework`.*

Framework 1.11 reflects exported fields promoted by embedded structs when reading and writing `tfsdk` models, including fields promoted by an unexported embedded type. Put `tfsdk:"-"` on the embedding to keep those fields out of schema conversion.

```go
type thingModel struct {
	ID            types.String `tfsdk:"id"`
	embeddedModel `tfsdk:"-"`
}

type embeddedModel struct {
	CachedID string
}
```

## Planning and experimental deferral

### Plan modifiers on unknown nested objects

*Terraform Plugin Framework — `provider-plugin-framework`.*

Since Framework 1.9, the Framework skips child plan modifiers when a parent object's planned value is null or unknown. If child modifiers need to run, first make the parent a known object with an object-level plan modifier.

### Preserving unknown child values

*Terraform Plugin Framework — `provider-plugin-framework`.*

Framework 1.15.1 made `UseStateForUnknown()` copy known nulls from prior state for unconfigured attributes, which can cause an inconsistent plan for children of newly added nested objects. In Framework 1.17 or later, use the type-specific `UseNonNullStateForUnknown()` modifier, such as `stringplanmodifier.UseNonNullStateForUnknown()`, when the child should stay unknown if prior state is null.

### Experimental provider deferral

*Terraform Plugin Framework — `provider-plugin-framework`.*

Framework 1.9 exposes `ClientCapabilities` on provider configuration, resource read, plan modification and import, and data source read requests. Check those capabilities before setting the corresponding response's `Deferred` field, since this feature requires a prerelease Terraform client that supports deferral.

## Ephemeral resources and write-only attributes

### Ephemeral resource implementation

*Terraform Plugin Framework — `provider-plugin-framework`.*

Implement `ephemeral.EphemeralResource` for Terraform 1.10 or later using `ephemeral/schema` for configuration and results, with `Open` supplying `tfsdk.EphemeralResultData` and optional renewal and close hooks for leases. Starting in Framework 1.13, register constructors through `provider.ProviderWithEphemeralResources` and pass clients through `ConfigureResponse.EphemeralResourceData`.

### Write-only attribute schema

*Terraform Plugin Framework — `provider-plugin-framework`.*

Starting in Framework 1.14, set `WriteOnly: true` together with `Required: true` or `Optional: true` and leave `Computed` false. Every child of a write-only list, map, or single nested attribute must also be write-only, and write-only arguments are unavailable for set attributes, set nested attributes, and children of set nested blocks.

```go
"password_wo": schema.StringAttribute{
	Required:  true,
	WriteOnly: true,
},
```

### Write-only values during planning and apply

*Terraform Plugin Framework — `provider-plugin-framework`.*

Read the value from request configuration, which can differ between plan and apply, while prior, planned, and final state carry null for that attribute. A keepers attribute or a secure hash in private state can drive change detection, while adding the write-only path to `RequiresReplace` during plan modification forces recreation on every plan.

### Prefer a write-only alternative

*Terraform Plugin Framework — `provider-plugin-framework`.*

Use `PreferWriteOnlyAttribute` from the Framework validators module to warn Terraform 1.11 or later users when they supply a non-null value for a legacy attribute. For example, attach `stringvalidator.PreferWriteOnlyAttribute(path.MatchRoot("password_wo"))` to the legacy string attribute, or call the resource-level validator with the legacy path followed by the replacement path.

## State moves and managed resource identity

### State moves in Framework providers

*Terraform Plugin Framework — `provider-plugin-framework`.*

Implement `resource.ResourceWithMoveState` on the destination resource to enable cross-type state moves with Terraform 1.8 or later. The interface arrived in Framework 1.6, and Framework 1.12 fixed cross-type moves for providers implemented entirely with the Framework.

### Managed resource identity schema

*Terraform Plugin Framework — `provider-plugin-framework`.*

With Framework 1.15, implement `resource.ResourceWithIdentity` and use `IdentitySchema` to define provider-computed data that identifies at most one remote object across all configurations of the provider. The schema accepts primitives and lists of primitives, and each attribute uses exactly one of `RequiredForImport` for a known, non-null import value or `OptionalForImport` to also allow null.

```go
func (r ThingResource) IdentitySchema(_ context.Context, _ resource.IdentitySchemaRequest, resp *resource.IdentitySchemaResponse) {
	resp.IdentitySchema = identityschema.Schema{
		Attributes: map[string]identityschema.Attribute{
			"id":     identityschema.StringAttribute{RequiredForImport: true},
			"region": identityschema.StringAttribute{OptionalForImport: true},
		},
	}
}
```

### Reading and writing resource identity

*Terraform Plugin Framework — `provider-plugin-framework`.*

Use `req.Identity.Get` and `resp.Identity.Set` with a separate `tfsdk`-tagged identity model, and populate identity during `Create`, `Read`, and `Update` so that refresh and import return complete data. The Framework rejects unexpected identity changes by default, so set `resp.ResourceBehavior.MutableIdentity = true` in `Metadata` for remote objects whose identity can legitimately change in place.

### Provider handling of identity imports

*Terraform Plugin Framework — `provider-plugin-framework`.*

An identity import supplies `req.Identity` and an empty `req.ID`, and the CLI import command and ID-based import blocks still use the string ID path. When a single identity attribute and the legacy string ID both map to one state attribute, use the passthrough helper.

```go
func (r ThingResource) ImportState(ctx context.Context, req resource.ImportStateRequest, resp *resource.ImportStateResponse) {
	resource.ImportStatePassthroughWithIdentity(ctx, path.Root("id"), path.Root("id"), req, resp)
}
```

### Resource identity dependency floors

*Terraform Plugin Framework — `provider-plugin-framework`.*

When upgrading to Framework 1.15 for Terraform 1.12 or later, upgrade the companion libraries you use to at least `terraform-plugin-go` 0.28.0, `terraform-plugin-mux` 0.20.0, `terraform-plugin-sdk/v2` 2.37.0, and `terraform-plugin-testing` 1.13.1 to avoid runtime errors.

## List resources, actions, and experimental state stores

### List resource implementation

*Terraform Plugin Framework — `provider-plugin-framework`.*

In Framework 1.16, implement `list.ListResource` with the managed resource's `Metadata` type name and a separate `ListResourceConfigSchema` for query filters. Register constructors through `provider.ProviderWithListResources`, pass clients through `ConfigureResponse.ListResourceData`, and use the managed resource's identity and state schemas for results, supplying raw schemas via `ListResourceWithRawV5Schemas` or `ListResourceWithRawV6Schemas` when the managed resource is implemented outside the Framework.

```go
func (p *ExampleProvider) ListResources(_ context.Context) []func() list.ListResource {
	return []func() list.ListResource{NewThingListResource}
}
```

### Action implementation

*Terraform Plugin Framework — `provider-plugin-framework`.*

For Terraform 1.14 actions, use Framework 1.16's `action.Action` and `action/schema`, register implementations through `provider.ProviderWithActions`, and pass provider clients through `ConfigureResponse.ActionData`. Framework 1.17 adds `WriteOnly` to action schemas.

### Experimental state stores

*Terraform Plugin Framework — `provider-plugin-framework`.*

Framework 1.18 introduces `statestore` and `statestore/schema` and registers state stores through `provider.ProviderWithStateStores`. Pass provider data to a store's `Initialize` method through `ConfigureResponse.StateStoreData`, with compatibility still experimental until Terraform's `state_store` support is generally available.

## Build toolchain requirements

### Go toolchain requirements

*Terraform Plugin Framework — `provider-plugin-framework`.*

Framework 1.6 requires Go 1.21, 1.12 raises the build toolchain to Go 1.22, 1.15 to Go 1.23, 1.16 to Go 1.24, and 1.19 to Go 1.25.
