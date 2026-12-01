# Remote forms

## Schemas and field values

### Deep partial values for remote forms

Source batch: `sveltekit-2.53.0`.

In SvelteKit 2.53.2, `form.fields.set(...)` accepts incomplete nested objects, and `form.fields.value()` is typed to reflect that nested fields can be missing. [Release change](https://github.com/sveltejs/kit/pull/14837)

```ts
// Set one field without supplying the rest of the profile.
profileForm.fields.set({ profile: { displayName: 'Ada' } });
const displayName = profileForm.fields.value().profile?.displayName;
```

### Server-rendered nested form values

Source batch: `sveltekit-2.53.0`.

SvelteKit 2.53.2 includes nested values set with `form.fields.set(...)` in the server-rendered form. Prefilled inputs display those values before hydration. [Release change](https://github.com/sveltejs/kit/pull/15378)

### Optional booleans in remote form schemas

Source batch: `sveltekit-2.66.0`.

SvelteKit warns when a remote form schema requires a boolean input. An unchecked checkbox is omitted from the submission, so make its schema field optional and supply a default if the handler needs a boolean. [Release change](https://github.com/sveltejs/kit/pull/15804)

```ts
import * as v from 'valibot';

const schema = v.object({
  subscribe: v.optional(v.boolean(), false)
});
```

### Empty file fields in remote forms

Source batch: `sveltekit-2.66.0`.

Remote form data omits file inputs with no selected file. If an upload is optional, let the schema accept a missing field. [Release change](https://github.com/sveltejs/kit/pull/15898)

### Optional form fields with exact optional property types

Source batch: `sveltekit-2.67.0`.

Remote form schemas support optional fields in TypeScript projects with `exactOptionalPropertyTypes` enabled. [Release change](https://github.com/sveltejs/kit/pull/15866)

## Validation and keyed instances

### Preflight validation on keyed remote forms

Source batch: `sveltekit-2.66.0`.

A preflight schema remains active on a keyed form instance when `.preflight(schema)` is chained before `.for(id)`. For a remote form named `updateRow` and its client-side schema `rowSchema`, use the following chain. [Release change](https://github.com/sveltejs/kit/pull/15863)

```ts
const rowForm = updateRow.preflight(rowSchema).for('row-42');
```

### Validation issues on nested form fields

Source batch: `sveltekit-2.69.0`.

`fields.branch.issues()` returns `undefined` when the only issues are on `fields.branch.leaf`. Read the leaf field’s `issues()` to display those messages. [Release change](https://github.com/sveltejs/kit/pull/16187)

### Remote validation when a form unmounts

Source batch: `sveltekit-releases`.

In SvelteKit `3.0.0-next.24`, a remote form can unmount while its `validate()` call is waiting for a tick without that unmount causing an exception. [Release change](https://github.com/sveltejs/kit/pull/16720)

## Submission, resets, redirects, and uploads

### Remote form submission state

Source batch: `sveltekit-2.69.0`.

Remote forms expose `submitted`, which you can use to conditionally display submission feedback. [Release change](https://github.com/sveltejs/kit/pull/14811)

```svelte
{#if profileForm.submitted}
  <p>Form submitted.</p>
{/if}
```

### Validation state on form reset

Source batch: `sveltekit-2.69.0`.

Resetting a remote form clears its validation issues and touched state. [Release change](https://github.com/sveltejs/kit/pull/16163)

### Form reset timing

Source batch: `sveltekit-2.66.0`.

SvelteKit waits a tick before resetting a submitted form. Code that observes the automatic reset can still see the submitted values until that tick. [Release change](https://github.com/sveltejs/kit/pull/15805)

### Remote form redirect targets

Source batch: `sveltekit-2.54.0`.

When a remote form submission redirects, SvelteKit follows the form's `target` attribute when navigating to the destination. [Release change](https://github.com/sveltejs/kit/pull/15457)

### Redirect completion for remote calls

> **Prerelease (`sveltekit-3.0.0-next.24`):** This guidance may change before stable release.

Source batch: `sveltekit-3.0.0-next.24`.

A remote form submission or prerendered remote function that redirects resolves after the redirect navigation finishes. [Release change](https://github.com/sveltejs/kit/pull/16765)

### Streaming form uploads

Source batch: `svelte-news`.

SvelteKit forms support streaming file uploads, so the server can process upload data as it arrives. [December 2025 update](https://svelte.dev/blog/whats-new-in-svelte-december-2025)
