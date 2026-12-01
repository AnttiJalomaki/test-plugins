# Vue Core and Release Channels

## SFC compilation and component declarations

### Precompiled Vue 2.7 components in compat builds

*Source: `2026-10-vue-release-notes`.*

The compatibility build restores the `_setupProxy` expected by components whose `<script setup>` was compiled with Vue 2.7.

### Destructured props in `defineModel()` options

*Source: `2026-10-vue-release-notes`.*

Referencing a destructured `defineProps()` binding in the prop options of `defineModel()`, such as its `default`, now triggers a compile error. Apply a prop-dependent fallback when reading the model.

```vue
<script setup lang="ts">
const { initialTitle } = defineProps<{ initialTitle: string }>()
const title = defineModel<string>()
</script>

<template>{{ title ?? initialTitle }}</template>
```

### Catch and switch scopes in SFCs

*Source: `2026-11-vue-release-notes`.*

The SFC compiler respects the lexical scopes of `catch` and `switch`. A catch parameter or a block-scoped declaration in a switch can shadow an outer binding.

### Top-level `await` in switch cases

*Source: `2026-09-vue-release-notes`.*

In `<script setup>`, a standalone `await` in a `switch` case can follow a statement written without a trailing semicolon. The compiler inserts the separator needed by the generated code.

### Top-level `await` after nested blocks

*Source: `2026-09-vue-release-notes`.*

When a nested block ends in `<script setup>`, the compiler resumes the enclosing scope before transforming later top-level `await` expressions in that scope.

### Comment delimiters in SFC styles

*Source: `2026-09-vue-release-notes`.*

When scanning an SFC style block for CSS `v-bind()` expressions, Vue treats comment delimiters inside quoted strings and `url()` values as literal text.

### Expression keys in memoized loops

*Source: `2026-10-vue-release-notes`.*

The `v-memo` cache check evaluates a `v-for` key expression as a unit. Precedence-sensitive keys such as `:key="item.useSlug ? item.slug : item.id"` work in the same loop as `v-memo`.

### SFC compiler warnings and inline template tips

*Source: `2026-11-vue-release-notes`.*

The SFC compiler honors a caller-provided `onWarn` callback and reports tips from inline templates.

### TypeScript config paths in the SFC compiler

*Source: `2026-11-vue-release-notes`.*

The SFC compiler matches `include` and `exclude` relative to the `tsconfig.json` that declares them. In a referenced config, `${configDir}` resolves to that config's directory.

### Scope of generic type arguments in SFCs

*Source: `2026-11-vue-release-notes`.*

When the SFC compiler resolves a generic type, each type argument keeps the scope where it was supplied. A type argument passed to an imported generic can refer to a local type alias.

### Optional props with generic `PropType`

*Source: `2026-09-vue-release-notes`.*

TypeScript inference retains optional props in a runtime props declaration that uses a generic `PropType<T>`. Both `item` and `label` can be omitted in this component.

```ts
import { defineComponent, type PropType } from 'vue'

function createPreview<T extends object>() {
  return defineComponent({
    props: {
      item: Object as PropType<T>,
      label: String,
    },
    setup(props) {
      return () => props.label ?? ''
    },
  })
}
```

## Template and component types

### Public `TemplateRef` type

*Source: `3.5.14`.*

Import `TemplateRef<T>` from `vue` to type template refs passed to helpers or composables.

```vue
<script setup lang="ts">
import { useTemplateRef, type TemplateRef } from 'vue'

const search: TemplateRef<HTMLInputElement> = useTemplateRef<HTMLInputElement>('search')
</script>

<template>
  <input ref="search" />
</template>
```

### Options API lifecycle return types

*Source: `3.5.14`.*

TypeScript accepts value-returning Options API hooks such as `mounted`, including async hooks that resolve to a value.

### Optional directive modifiers

*Source: `3.5.14`.*

TypeScript treats individual custom directive modifier keys as optional. Use `binding.modifiers.foo ?? false` when you need a definite boolean.

### Component `$el` types

*Source: `3.5.40`.*

TypeScript accepts component `$el` types outside the DOM `Element` type, including text and comment nodes.

### Dialog closedby typing

*Source: `2026-11-vue-release-notes`.*

Vue's DOM typings accept `closedby` on `<dialog>`, as in `<dialog closedby="closerequest"></dialog>`.

## Reactivity, effects, and scheduled updates

### Readonly arrays in `v-for`

*Source: `3.5.14`.*

Object items from a deeply readonly reactive array remain readonly when accessed through a `v-for` loop variable.

### Readonly elements in array copies

*Source: `2026-09-vue-release-notes`.*

Copy methods such as `toReversed()` preserve readonly wrappers on copied elements. For example, an element read from `readonly(reactive([{ id: 1 }])).toReversed()` remains readonly.

### Watcher callbacks inside effects

*Source: `2026-10-vue-release-notes`.*

Reactive reads in a `watch()` callback are excluded from the enclosing effect's dependencies. For example, a callback that runs immediately inside `watchEffect()` can read other refs without subscribing the outer effect to them.

### Once watchers that throw

*Source: `2026-10-vue-release-notes`.*

A watcher configured with `{ once: true }` stops after its callback runs, including when the callback throws.

### Effect removal during scope cleanup

*Source: `3.5.40`.*

`scope.stop()` still stops the remaining effects if an effect is removed from the scope while it is stopping.

### Cleanup registered in a stopped scope

*Source: `2026-11-vue-release-notes`.*

If the current effect scope has already stopped, `onScopeDispose()` runs the supplied cleanup immediately.

### Updates queued before a root render

*Source: `2026-10-vue-release-notes`.*

A root `render()` flushes the jobs it queued itself. Use `await nextTick()` when subsequent code needs updates that were already queued elsewhere.

### Prop updates with new keys

*Source: `2026-10-vue-release-notes`.*

When Vue compares the full props object, a newly present key can trigger a component update even if its value is `undefined` and the total key count stays the same.

## DOM bindings, forms, and component removal

### `autocorrect` bindings

*Source: `3.5.14`.*

On native elements, `:autocorrect` sets the HTML attribute even when the element exposes a corresponding DOM property.

### Boolean `playsinline`

*Source: `2026-10-vue-release-notes`.*

Vue treats `playsinline` as a boolean attribute. A binding such as `<video :playsinline="inline" />` adds the attribute for `true` and removes it for `false`.

### Boolean media attributes

*Source: `2026-11-vue-release-notes`.*

Vue treats `disablepictureinpicture` and `disableremoteplayback` as boolean attributes. For example, `<video :disablepictureinpicture="blocked" />` removes the attribute when `blocked` is `false`.

### Zero and false in `v-html`

*Source: `2026-10-vue-release-notes`.*

`v-html` renders the values `0` and `false` as the strings `"0"` and `"false"`.

### Comment-like text in style values

*Source: `2026-09-vue-release-notes`.*

Vue preserves comment-like text within CSS values when parsing style strings, such as `content: "/* literal */"`.

### Model type for multiple selects

*Source: `3.5.40`.*

When a `<select multiple>` updates its `v-model`, Vue uses the current model type. If the model changes from an array to a `Set` after mount, the next selection emits a `Set`, and the reverse switch yields an array.

### Numeric Set values from multiple selects

*Source: `2026-11-vue-release-notes`.*

With `<select multiple v-model.number="selected">`, numeric option strings such as `"42"` become numbers in the emitted `Set` when `selected` is a `Set`.

### Circular values in loose equality checks

*Source: `2026-09-vue-release-notes`.*

Vue's loose equality checks can handle circular references, including when comparing object values in a native radio input's `v-model`.

### Comparing null-prototype values in v-model

*Source: `2026-11-vue-release-notes`.*

Vue's loose equality checks support objects created with `Object.create(null)`, including when comparing native radio `v-model` values.

### Invalid numeric `v-for` ranges

*Source: `2026-10-vue-release-notes`.*

Production builds render zero iterations for invalid numeric ranges such as `v-for="n in 2.5"`.

### Bindings passed to directive mounted hooks

*Source: `2026-11-vue-release-notes`.*

A custom directive's `mounted` hook receives the latest binding if the binding changes before the hook runs.

### Unmounting `v-once` children

*Source: `2026-09-vue-release-notes`.*

A child marked with `v-once` unmounts normally when it is removed after its parent rerenders.

### Removing custom elements while their components load

*Source: `2026-10-vue-release-notes`.*

If a Vue custom element is removed while its async component is loading, Vue skips mounting that element when the component resolves.

## Server rendering and hydration

### Errors from async setup during SSR

*Source: `2026-10-vue-release-notes`.*

Unhandled errors from async `setup()` propagate to the server-rendering caller. A caller awaiting `renderToString()` can handle the rejection.

### Error handling in optimized server renders

*Source: `3.5.40`.*

Vue applies its server-rendering error handling to errors thrown while rendering components through the optimized SSR path.

### Server-rendered comment escaping

*Source: `3.5.40`.*

Escaping comment content during SSR preserves the comment boundary by avoiding the creation of a closing delimiter within the content.

### Falsy vnode content overrides during SSR

*Source: `2026-10-vue-release-notes`.*

A falsy content override on a vnode still takes precedence over its children during SSR. For example, `h('div', { textContent: '' }, 'fallback')` renders an empty `<div>`.

### Static DOM aliases in server-rendered templates

*Source: `2026-11-vue-release-notes`.*

The SSR compiler emits HTML attribute names for static DOM prop aliases, such as `for` for `htmlFor`.

### SFC CSS variables in server-rendered content

*Source: `2026-11-vue-release-notes`.*

Server rendering carries CSS variables from SFC style `v-bind()` into `<KeepAlive>` and `<Teleport>` content and through root loops and fragments.

### Dynamic SVG bindings during hydration

*Source: `3.5.40`.*

Vue uses the element's namespace when patching dynamic bindings during hydration. Bindings on SVG elements follow SVG rules during hydration as they do during client updates.

### Lazy hydration of detached roots

*Source: `3.5.40`.*

Vue skips deferred hydration if the component's root has been detached by the time hydration would run.

### Visible hydration for `display: contents`

*Source: `2026-10-vue-release-notes`.*

When an async component using `hydrateOnVisible()` has a `display: contents` root, Vue observes its children for visibility so their intersection can trigger hydration.

### Hydrating nested Teleports in a disabled Teleport

*Source: `2026-11-vue-release-notes`.*

A disabled `<Teleport>` claims its target anchors before its nested teleports hydrate, so a nested teleport can hydrate into the same target.

### CSS variables on replaced Teleport content

*Source: `2026-11-vue-release-notes`.*

When content inside a `<Teleport>` is replaced, the new elements receive the SFC CSS variables even if the `<Teleport>` itself was not updated.

## Suspense, KeepAlive, and async component resolution

### Caching Suspense children in KeepAlive

*Source: `2026-11-vue-release-notes`.*

`<KeepAlive>` caches a `<Suspense>` child as soon as it resolves. A child deactivated before it was cached is unmounted.

### Rejected async setup in Suspense

*Source: `2026-11-vue-release-notes`.*

A rejected async `setup()` under `<Suspense>` renders no content for the failed component, and in development the boundary can still resolve after an unhandled rejection. Vue ignores async setup rejections that arrive after the component has unmounted.

### Async errors and stopped component scopes

*Source: `2026-11-vue-release-notes`.*

Async errors skip error capture hooks in component scopes that have already stopped.

### Pending state during Suspense updates

*Source: `2026-09-vue-release-notes`.*

A `<Suspense>` boundary stays pending throughout the patch to its pending branch.

### Nested Suspense updates during hydration

*Source: `2026-09-vue-release-notes`.*

Updates to a nested `<Suspense>` boundary are applied during hydration.

### In-place Suspense hydration updates

*Source: `2026-09-vue-release-notes`.*

When a pending branch changes during hydration, `<Suspense>` patches the branch in place against the existing DOM.

### DOM cleanup for interrupted async components

*Source: `2026-09-vue-release-notes`.*

When an async component is unmounted before it finishes hydrating, `<Suspense>` removes the DOM the component already claimed.

### Unmount hooks for pending Suspense branches

*Source: `2026-11-vue-release-notes`.*

Unmounting a `<Suspense>` boundary discards queued `unmounted` hooks for its pending branch.

### Suspense timeout across pending root changes

*Source: `2026-11-vue-release-notes`.*

When the root changes again while `<Suspense>` is pending, the fallback timeout continues counting from the start of the pending period.

### Nested Suspense updates in retained content

*Source: `2026-11-vue-release-notes`.*

When a parent `<Suspense>` keeps its previous content visible, nested boundaries in that content still receive updates that keep their root. Vue skips root replacements for a retained nested boundary that is showing its fallback.

### Removing a suspensible nested boundary

*Source: `2026-11-vue-release-notes`.*

Unmounting a nested `<Suspense suspensible>` releases the parent's wait on that boundary, so the parent can resolve when its other dependencies are ready.

### Namespaces for resolved Suspense components

*Source: `2026-10-vue-release-notes`.*

When an async component resolves under `<Suspense>`, Vue mounts it in the namespace of its own insertion point, including inside an SVG subtree.

## Transitions and movement

### Leave hooks for hydration placeholders

*Source: `2026-09-vue-release-notes`.*

Removing a hydration placeholder now runs its transition leave hooks.

### Enter transitions on Suspense reveal

*Source: `2026-11-vue-release-notes`.*

Transitions nested inside a pending `<Suspense>` branch run their enter transitions when Vue reveals that branch.

### Synchronous leave in out-in transitions

*Source: `2026-11-vue-release-notes`.*

The incoming branch still enters with `mode="out-in"` when a JavaScript leave hook calls `done()` synchronously.

### Changing transition mode around keyed Suspense

*Source: `2026-11-vue-release-notes`.*

A `<Transition>` wrapping a keyed `<Suspense>` supports changing its `mode` at runtime.

### Nested transition-group movement

*Source: `2026-10-vue-release-notes`.*

A nested `<TransitionGroup>` measures movement relative to its moving outer item, so its move transitions reflect changes within that item.

### Transitions on comment-wrapped roots

*Source: `2026-10-vue-release-notes`.*

A component with an element root surrounded by template comments can be used inside `<Transition>`. Vue applies the transition to the element root.

### Transition callbacks on reused elements

*Source: `2026-11-vue-release-notes`.*

Vue ignores stale enter and leave callbacks when an element is reused. A leave in progress suppresses enter only for the element that is leaving.
