# Remote forms

## Schemas and nested values

### Deep partial values for remote forms

In SvelteKit 2.53.2, `form.fields.set(...)` accepts incomplete nested objects, and `form.fields.value()` is typed to reflect that nested fields can be missing. [Release change](https://github.com/sveltejs/kit/pull/14837)

```ts
// Set one field without supplying the rest of the profile.
profileForm.fields.set({ profile: { displayName: 'Ada' } });
const displayName = profileForm.fields.value().profile?.displayName;
```

_Source batch: `sveltekit-2.53.0`._

### Server-rendered nested form values

SvelteKit 2.53.2 includes nested values set with `form.fields.set(...)` in the server-rendered form. Prefilled inputs display those values before hydration. [Release change](https://github.com/sveltejs/kit/pull/15378)

_Source batch: `sveltekit-2.53.0`._

### Optional booleans in remote form schemas

SvelteKit warns when a remote form schema requires a boolean input. An unchecked checkbox is omitted from the submission, so make its schema field optional and supply a default if the handler needs a boolean. [Release change](https://github.com/sveltejs/kit/pull/15804)

```ts
import * as v from 'valibot';

const schema = v.object({
  subscribe: v.optional(v.boolean(), false)
});
```

_Source batch: `sveltekit-2.66.0`._

### Empty file fields in remote forms

Remote form data omits file inputs with no selected file. If an upload is optional, let the schema accept a missing field. [Release change](https://github.com/sveltejs/kit/pull/15898)

_Source batch: `sveltekit-2.66.0`._

### Optional form fields with exact optional property types

Remote form schemas support optional fields in TypeScript projects with `exactOptionalPropertyTypes` enabled. [Release change](https://github.com/sveltejs/kit/pull/15866)

_Source batch: `sveltekit-2.67.0`._

## Submission, validation, and reset state

### Remote form submission state

Remote forms expose `submitted`, which you can use to conditionally display submission feedback. [Release change](https://github.com/sveltejs/kit/pull/14811)

```svelte
{#if profileForm.submitted}
  <p>Form submitted.</p>
{/if}
```

_Source batch: `sveltekit-2.69.0`._

### Validation issues on nested form fields

`fields.branch.issues()` returns `undefined` when the only issues are on `fields.branch.leaf`. Read the leaf field’s `issues()` to display those messages. [Release change](https://github.com/sveltejs/kit/pull/16187)

_Source batch: `sveltekit-2.69.0`._

### Preflight validation on keyed remote forms

A preflight schema remains active on a keyed form instance when `.preflight(schema)` is chained before `.for(id)`. For a remote form named `updateRow` and its client-side schema `rowSchema`, use the following chain. [Release change](https://github.com/sveltejs/kit/pull/15863)

```ts
const rowForm = updateRow.preflight(rowSchema).for('row-42');
```

_Source batch: `sveltekit-2.66.0`._

### Validation state on form reset

Resetting a remote form clears its validation issues and touched state. [Release change](https://github.com/sveltejs/kit/pull/16163)

_Source batch: `sveltekit-2.69.0`._

### Form reset timing

SvelteKit waits a tick before resetting a submitted form. Code that observes the automatic reset can still see the submitted values until that tick. [Release change](https://github.com/sveltejs/kit/pull/15805)

_Source batch: `sveltekit-2.66.0`._

### Remote validation when a form unmounts

In SvelteKit `3.0.0-next.24`, a remote form can unmount while its `validate()` call is waiting for a tick without that unmount causing an exception. [Release change](https://github.com/sveltejs/kit/pull/16720)

_Source batch: `sveltekit-releases`._

## Uploads, redirects, and submission errors

### Streaming form uploads

SvelteKit forms support streaming file uploads, so the server can process upload data as it arrives. [December 2025 update](https://svelte.dev/blog/whats-new-in-svelte-december-2025)

_Source batch: `svelte-news`._

### Remote form redirect targets

When a remote form submission redirects, SvelteKit follows the form's `target` attribute when navigating to the destination. [Release change](https://github.com/sveltejs/kit/pull/15457)

_Source batch: `sveltekit-2.54.0`._

### Redirect completion for remote calls

> **Prerelease (`sveltekit-3.0.0-next.24`):** This guidance may change before stable release.

A remote form submission or prerendered remote function that redirects resolves after the redirect navigation finishes. [Release change](https://github.com/sveltejs/kit/pull/16765)

_Source batch: `sveltekit-3.0.0-next.24`._

### Enhanced form error pages

> **Prerelease (`sveltekit-3.0.0-next.24`):** This guidance may change before stable release.

If an enhanced form submission receives an HTTP error response without an `ActionResult`, SvelteKit renders the nearest error page. [Release change](https://github.com/sveltejs/kit/pull/16308)

_Source batch: `sveltekit-3.0.0-next.24`._
