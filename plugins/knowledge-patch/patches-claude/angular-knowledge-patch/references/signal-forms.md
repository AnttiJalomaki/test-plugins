# Signal Forms and Forms Changes

## Field trees, models, and bindings

### Binding a field tree

*Source: `21-signal-forms`.*

For experimental Signal Forms, create a field tree with `form(writableSignal)` from `@angular/forms/signals` and add `FormField` to the component's imports. Bind the field tree node to `[formField]` for two-way synchronization, and call the node to get its state, whose writable `value` signal supports reads and updates such as `profile.name().value.set('Ada')`.

```ts
import {Component, signal} from '@angular/core';
import {form, FormField} from '@angular/forms/signals';

@Component({
  imports: [FormField],
  template: `<input [formField]="profile.name" />`,
})
export class Profile {
  readonly profile = form(signal({name: ''}));
}
```

*Source: `21.0.0`.*

For the experimental API shipped in 21.0.0, import `Field` from `@angular/forms/signals`, add it to the component's `imports`, and pass a field tree node with `<input [field]="loginForm.email">`. Custom Signal Forms controls can use signal bindings in place of `ControlValueAccessor`.

*Source: `22`.*

Signal Forms are stable in v22, and Angular Material controls now support them. [Forms guide](https://angular.dev/guide/forms)

### Model shape and empty values

*Source: `21-signal-forms`.*

An absent or `undefined` property has no field tree node, so initialize every bindable property and keep nested objects present with empty leaf values such as `''` for text inputs. Arrays can grow or shrink with consistently shaped items, and a whole-object control can take a nullable value when it binds the object as a single field.

### Array fields and item schemas

*Source: `21-signal-forms`.*

Use `applyEach()` to register rules on every item and `minLength(path.items, 1)` to reject an empty array, which passes `required()`. When rendering the array field tree, track each field node by identity so inputs follow their fields when items move.

```ts
// Inside the form's schema callback
minLength(path.items, 1);
applyEach(path.items, item => required(item.name));
```

```html
@for (item of orderForm.items; track item) {
  <input [formField]="item.name" />
}
```

### Field availability

*Source: `21-signal-forms`.*

Schema rules such as `hidden(path.shippingAddress, ({valueOf}) => !valueOf(path.requiresShipping))` let you keep a field's value while excluding it from ancestor validation, touched, and dirty state. This also applies to `disabled()` and `readonly()`, whose DOM attributes `[formField]` binds automatically, while hidden fields need a template guard such as `@if (!orderForm.shippingAddress().hidden())`.

*Source: `2026-09-angular-core-release-notes`.*

Signal Forms schemas can now mark a field as permanently hidden. [Forms change](https://github.com/angular/angular/commit/d5e8b1ef7a02c84d4fd70a6b4d748ead9ff815bf)

### Equality in Signal Forms control bindings

*Source: `2026-10-angular-core-release-notes`.*

In 22.2.2, Signal Forms compares control binding values with `Object.is`. Repeated `NaN` values compare equal, while `0` and `-0` compare distinct. [Control binding equality](https://github.com/angular/angular/commit/c91a8c429db610df790d5ad8168087b0f726a34d)

## Schema rules and validation

### Conditional rules and live bounds

*Source: `21-signal-forms`.*

The schema callback runs once and registers rules on a `SchemaPathTree`. Put conditions in a rule's `when` callback and pass a function for a numeric bound that changes over time.

```ts
required(path.promoCode, {when: ({valueOf}) => valueOf(path.applyDiscount)});
min(path.guests, () => minimumGuests());
```

### Custom validation

*Source: `21-signal-forms`.*

In `validate(path.field, callback)`, read the current value with `value()` and another field with `valueOf(path.other)`, then return `null` for success or an error object for failure. Use `validateTree()` for rules on a subtree and set the returned error's `fieldTree` to direct it to a specific field.

```ts
validateTree(path, ({valueOf, fieldTreeOf}) =>
  valueOf(path.password) === valueOf(path.confirmation)
    ? null
    : {kind: 'mismatch', message: 'Passwords must match', fieldTree: fieldTreeOf(path.confirmation)},
);
```

### Validation status and error objects

*Source: `21-signal-forms`.*

Group and root state aggregate interactive child fields, and pending async validation can leave both `valid()` and `invalid()` false. Synchronous rules can produce multiple errors, so read `errors()` as a list of objects with `kind`, an optional `message`, and a `fieldTree` identifying the field.

### HTTP validation

*Source: `21-signal-forms`.*

`validateHttp()` starts after synchronous validation passes, sets `pending()` while the request runs, and maps the response or failure to validation results.

```ts
validateHttp(path.username, {
  request: ({value}) => '/api/check-username?username=' + encodeURIComponent(value()),
  onSuccess: response => (response as {taken: boolean}).taken
    ? {kind: 'taken', message: 'Username already in use'}
    : null,
  onError: () => ({kind: 'lookupFailed', message: 'Could not check the username'}),
});
```

### Retrying and debouncing Signal Forms validation

*Source: `22.0.0`.*

Call `accountForm.username().reloadValidation()` to rerun async validation for the current field value. Both `validateAsync()` and `validateHttp()` accept a `debounce` option on the validator. [Signal Forms release notes](https://github.com/angular/angular/releases/tag/v22.0.0-next.5)

### Standard Schema integration

*Source: `21-signal-forms`.*

Use `validateStandardSchema(path, userSchema)` in a schema callback to validate with a Standard Schema object. For a computed schema, use `validateStandardSchema(path, () => userSchema())` so validation follows changes to the schema.

## Submission and interaction state

### Form submission

*Source: `21-signal-forms`.*

Where `FormRoot` is available, import it and bind `<form [formRoot]="contactForm">` to set `novalidate` and route native submit events through `submit()`, which marks fields touched and runs the configured action when the form is valid. For manual submission, `submit(contactForm, {action})` supplies or overrides the action.

```ts
readonly contactForm = form(this.contactModel, {
  submission: {
    action: async (f) => {
      await this.api.sendMessage(this.contactModel());
      f().reset({email: ''});
    },
  },
});
```

*Source: `22.0.0`.*

You can use `<form [formRoot]="contactForm">` when `contactForm` was created without `submission` options. [FormRoot change](https://github.com/angular/angular/pull/67727)

### Resetting interaction state

*Source: `21-signal-forms`.*

Call `contactForm().reset()` to clear touched and dirty flags. Pass a model value, as in the submission action above, to replace the data in the same call.

### Pending debounced form values on destruction

*Source: `2026-10-angular-core-release-notes`.*

In 22.2.2, destroying a Signal Forms control commits its pending debounced value. For example, removing an input with `@if` writes its last pending edit to the field's model. [Debounced value handling](https://github.com/angular/angular/commit/6cd3a8a9292ba48ac5b63472e3d2d47e2c3779b6)

### Flushing debounced descendant values

*Source: `2026-11-angular-core-release-notes`.*

In 22.2.6, touching a Signal Forms field flushes pending debounced edits in its descendant fields. [Debounced input handling](https://github.com/angular/angular/commit/5b66fb401044b43c729ac2eac469dda4353b2aac)

## Classic forms and custom control interoperability

### Signal-based controls in classic forms

*Source: `22.0.0`.*

A custom control implementing `FormValueControl` can be used with template-driven forms or Reactive Forms. Add `ngNoCva` on the control element to opt out of its `ControlValueAccessor`, for example `<app-rating ngNoCva [formControl]="rating" />`. [Forms release notes](https://github.com/angular/angular/releases/tag/v22.0.0-next.4)

### Dirty state when classic forms receive signal control values

*Source: `2026-09-angular-core-release-notes`.*

When a `FormValueControl` supplies a new value to a classic form, Angular marks the control dirty before setting the value, so synchronous value-change handlers can observe the updated dirty state. [Forms change](https://github.com/angular/angular/commit/6555c4ee1ec2aea7eb541d558981b55eb751497c)

### Update timing for signal-based controls in classic forms

*Source: `2026-11-angular-core-release-notes`.*

Angular 22.2.5 supports `updateOn: 'blur'` and `updateOn: 'submit'` when a classic form binds a custom `FormValueControl`. For example, bind `new FormControl('', {updateOn: 'blur'})` to the custom control's `[formControl]`. [Update timing](https://github.com/angular/angular/commit/a7b0e8ef9d676135f8ba66d554766c8e9472f00b)

### Update timing in SignalFormControl

*Source: `2026-10-angular-core-release-notes`.*

In 22.2.4, `SignalFormControl` rejects unsupported Reactive Forms `updateOn` settings. Leave `updateOn` unset to use the default change-based updates. [Update timing validation](https://github.com/angular/angular/commit/122663145b865a9f825ad8a01fd589e2ef743b88)

### SignalFormControl options

*Source: `2026-11-angular-core-release-notes`.*

Angular 22.2.6 preserves the options passed to `SignalFormControl`. [Control options](https://github.com/angular/angular/commit/61245295281e1b492a7f013e9ab4d6670e8ee477)

### Required state on compatibility fields

*Source: `2026-11-angular-core-release-notes`.*

In 22.2.5, a Signal Forms compatibility field reflects required validators on its wrapped classic control, such as `Validators.required`. [Required state](https://github.com/angular/angular/commit/545eb3d07baee57d6a8c15729b36b9ceba84d766)

### Date bounds on custom form controls

*Source: `2026-11-angular-core-release-notes`.*

In 22.2.7, Angular formats `Date` values used as `min` or `max` for controls backed by a `ControlValueAccessor`. [Date bound formatting](https://github.com/angular/angular/commit/818bf54607d551004fe1424245a89d68c1280786)

### Validator directives on custom controls

*Source: `2026-11-angular-core-release-notes`.*

In 22.3.0, Angular applies validator directives to custom form controls. [Validator directives](https://github.com/angular/angular/commit/f9cf82642ca205d4d761c952ddfa08a37a0627bb)

### Reactive Forms updates in zoneless views

*Source: `21-platform-guides`.*

`setValue()`, `patchValue()`, and `FormArray.push()` update the form model without scheduling component change detection. If the template reads form state, connect the relevant form observable to `ChangeDetectorRef.markForCheck()` or expose it as a signal the template reads.

### Radio inputs with changing values

*Source: `22.1.2`.*

A radio input's checked state now stays in sync with the form control when the input's bound `value` changes. [Forms fix](https://github.com/angular/angular/commit/3b5c798072a3cf43b5e0ec0b3f4abc18bc6196a5)
