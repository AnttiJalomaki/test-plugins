# Vue Core and Release Channels

## SFC compilation and compatibility

### Destructured props in `defineModel()` options (2026-10-vue-release-notes)

Referencing a destructured `defineProps()` binding in the prop options of `defineModel()`, such as its `default`, now triggers a compile error. Apply a prop-dependent fallback when reading the model.

```vue
<script setup lang="ts">
const { initialTitle } = defineProps<{ initialTitle: string }>()
const title = defineModel<string>()
</script>

<template>{{ title ?? initialTitle }}</template>
```

### Precompiled Vue 2.7 components in compat builds (2026-10-vue-release-notes)

The compatibility build restores the `_setupProxy` expected by components whose `<script setup>` was compiled with Vue 2.7.

### Comment delimiters in SFC styles (2026-09-vue-release-notes)

When scanning an SFC style block for CSS `v-bind()` expressions, Vue treats comment delimiters inside quoted strings and `url()` values as literal text.

### Top-level `await` in switch cases (2026-09-vue-release-notes)

In `<script setup>`, a standalone `await` in a `switch` case can follow a statement written without a trailing semicolon. The compiler inserts the separator needed by the generated code.

### Top-level `await` after nested blocks (2026-09-vue-release-notes)

When a nested block ends in `<script setup>`, the compiler resumes the enclosing scope before transforming later top-level `await` expressions in that scope.

### Catch and switch scopes in SFCs (2026-11-vue-release-notes)

The SFC compiler respects the lexical scopes of `catch` and `switch`. A catch parameter or a block-scoped declaration in a switch can shadow an outer binding.

### SFC compiler warnings and inline template tips (2026-11-vue-release-notes)

The SFC compiler honors a caller-provided `onWarn` callback and reports tips from inline templates.

### TypeScript config paths in the SFC compiler (2026-11-vue-release-notes)

The SFC compiler matches `include` and `exclude` relative to the `tsconfig.json` that declares them. In a referenced config, `${configDir}` resolves to that config's directory.

### Scope of generic type arguments in SFCs (2026-11-vue-release-notes)

When the SFC compiler resolves a generic type, each type argument keeps the scope where it was supplied. A type argument passed to an imported generic can refer to a local type alias.

## TypeScript and directive bindings

### Public `TemplateRef` type (3.5.14)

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

### Options API lifecycle return types (3.5.14)

TypeScript accepts value-returning Options API hooks such as `mounted`, including async hooks that resolve to a value.

### Optional directive modifiers (3.5.14)

TypeScript treats individual custom directive modifier keys as optional. Use `binding.modifiers.foo ?? false` when you need a definite boolean.

### Component `$el` types (3.5.40)

TypeScript accepts component `$el` types outside the DOM `Element` type, including text and comment nodes.

### Optional props with generic `PropType` (2026-09-vue-release-notes)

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

### Bindings passed to directive mounted hooks (2026-11-vue-release-notes)

A custom directive's `mounted` hook receives the latest binding if the binding changes before the hook runs.

### Dialog closedby typing (2026-11-vue-release-notes)

Vue's DOM typings accept `closedby` on `<dialog>`, as in `<dialog closedby="closerequest"></dialog>`.

## Reactivity and scope cleanup

### Readonly arrays in `v-for` (3.5.14)

Object items from a deeply readonly reactive array remain readonly when accessed through a `v-for` loop variable.

### Readonly elements in array copies (2026-09-vue-release-notes)

Copy methods such as `toReversed()` preserve readonly wrappers on copied elements. For example, an element read from `readonly(reactive([{ id: 1 }])).toReversed()` remains readonly.

### Watcher callbacks inside effects (2026-10-vue-release-notes)

Reactive reads in a `watch()` callback are excluded from the enclosing effect's dependencies. For example, a callback that runs immediately inside `watchEffect()` can read other refs without subscribing the outer effect to them.

### Once watchers that throw (2026-10-vue-release-notes)

A watcher configured with `{ once: true }` stops after its callback runs, including when the callback throws.

### Effect removal during scope cleanup (3.5.40)

`scope.stop()` still stops the remaining effects if an effect is removed from the scope while it is stopping.

### Cleanup registered in a stopped scope (2026-11-vue-release-notes)

If the current effect scope has already stopped, `onScopeDispose()` runs the supplied cleanup immediately.

## Native bindings, model values, and rendering

### `autocorrect` bindings (3.5.14)

On native elements, `:autocorrect` sets the HTML attribute even when the element exposes a corresponding DOM property.

### Boolean `playsinline` (2026-10-vue-release-notes)

Vue treats `playsinline` as a boolean attribute. A binding such as `<video :playsinline="inline" />` adds the attribute for `true` and removes it for `false`.

### Boolean media attributes (2026-11-vue-release-notes)

Vue treats `disablepictureinpicture` and `disableremoteplayback` as boolean attributes. For example, `<video :disablepictureinpicture="blocked" />` removes the attribute when `blocked` is `false`.

### Model type for multiple selects (3.5.40)

When a `<select multiple>` updates its `v-model`, Vue uses the current model type. If the model changes from an array to a `Set` after mount, the next selection emits a `Set`, and the reverse switch yields an array.

### Numeric Set values from multiple selects (2026-11-vue-release-notes)

With `<select multiple v-model.number="selected">`, numeric option strings such as `"42"` become numbers in the emitted `Set` when `selected` is a `Set`.

### Circular values in loose equality checks (2026-09-vue-release-notes)

Vue's loose equality checks can handle circular references, including when comparing object values in a native radio input's `v-model`.

### Comparing null-prototype values in v-model (2026-11-vue-release-notes)

Vue's loose equality checks support objects created with `Object.create(null)`, including when comparing native radio `v-model` values.

### Unmounting `v-once` children (2026-09-vue-release-notes)

A child marked with `v-once` unmounts normally when it is removed after its parent rerenders.

### Comment-like text in style values (2026-09-vue-release-notes)

Vue preserves comment-like text within CSS values when parsing style strings, such as `content: "/* literal */"`.

### Expression keys in memoized loops (2026-10-vue-release-notes)

The `v-memo` cache check evaluates a `v-for` key expression as a unit. Precedence-sensitive keys such as `:key="item.useSlug ? item.slug : item.id"` work in the same loop as `v-memo`.

### Zero and false in `v-html` (2026-10-vue-release-notes)

`v-html` renders the values `0` and `false` as the strings `"0"` and `"false"`.

### Removing custom elements while their components load (2026-10-vue-release-notes)

If a Vue custom element is removed while its async component is loading, Vue skips mounting that element when the component resolves.

### Prop updates with new keys (2026-10-vue-release-notes)

When Vue compares the full props object, a newly present key can trigger a component update even if its value is `undefined` and the total key count stays the same.

### Updates queued before a root render (2026-10-vue-release-notes)

A root `render()` flushes the jobs it queued itself. Use `await nextTick()` when subsequent code needs updates that were already queued elsewhere.

### Invalid numeric `v-for` ranges (2026-10-vue-release-notes)

Production builds render zero iterations for invalid numeric ranges such as `v-for="n in 2.5"`.

## Server rendering, hydration, and Teleport

### Dynamic SVG bindings during hydration (3.5.40)

Vue uses the element's namespace when patching dynamic bindings during hydration. Bindings on SVG elements follow SVG rules during hydration as they do during client updates.

### Lazy hydration of detached roots (3.5.40)

Vue skips deferred hydration if the component's root has been detached by the time hydration would run.

### Visible hydration for `display: contents` (2026-10-vue-release-notes)

When an async component using `hydrateOnVisible()` has a `display: contents` root, Vue observes its children for visibility so their intersection can trigger hydration.

### Error handling in optimized server renders (3.5.40)

Vue applies its server-rendering error handling to errors thrown while rendering components through the optimized SSR path.

### Server-rendered comment escaping (3.5.40)

Escaping comment content during SSR preserves the comment boundary by avoiding the creation of a closing delimiter within the content.

### Errors from async setup during SSR (2026-10-vue-release-notes)

Unhandled errors from async `setup()` propagate to the server-rendering caller. A caller awaiting `renderToString()` can handle the rejection.

### Falsy vnode content overrides during SSR (2026-10-vue-release-notes)

A falsy content override on a vnode still takes precedence over its children during SSR. For example, `h('div', { textContent: '' }, 'fallback')` renders an empty `<div>`.

### SFC CSS variables in server-rendered content (2026-11-vue-release-notes)

Server rendering carries CSS variables from SFC style `v-bind()` into `<KeepAlive>` and `<Teleport>` content and through root loops and fragments.

### Static DOM aliases in server-rendered templates (2026-11-vue-release-notes)

The SSR compiler emits HTML attribute names for static DOM prop aliases, such as `for` for `htmlFor`.

### Hydrating nested Teleports in a disabled Teleport (2026-11-vue-release-notes)

A disabled `<Teleport>` claims its target anchors before its nested teleports hydrate, so a nested teleport can hydrate into the same target.

### CSS variables on replaced Teleport content (2026-11-vue-release-notes)

When content inside a `<Teleport>` is replaced, the new elements receive the SFC CSS variables even if the `<Teleport>` itself was not updated.

## Suspense and cached components

### Nested Suspense updates during hydration (2026-09-vue-release-notes)

Updates to a nested `<Suspense>` boundary are applied during hydration.

### Pending state during Suspense updates (2026-09-vue-release-notes)

A `<Suspense>` boundary stays pending throughout the patch to its pending branch.

### In-place Suspense hydration updates (2026-09-vue-release-notes)

When a pending branch changes during hydration, `<Suspense>` patches the branch in place against the existing DOM.

### DOM cleanup for interrupted async components (2026-09-vue-release-notes)

When an async component is unmounted before it finishes hydrating, `<Suspense>` removes the DOM the component already claimed.

### Namespaces for resolved Suspense components (2026-10-vue-release-notes)

When an async component resolves under `<Suspense>`, Vue mounts it in the namespace of its own insertion point, including inside an SVG subtree.

### Caching Suspense children in KeepAlive (2026-11-vue-release-notes)

`<KeepAlive>` caches a `<Suspense>` child as soon as it resolves. A child deactivated before it was cached is unmounted.

### Rejected async setup in Suspense (2026-11-vue-release-notes)

A rejected async `setup()` under `<Suspense>` renders no content for the failed component, and in development the boundary can still resolve after an unhandled rejection. Vue ignores async setup rejections that arrive after the component has unmounted.

### Async errors and stopped component scopes (2026-11-vue-release-notes)

Async errors skip error capture hooks in component scopes that have already stopped.

### Unmount hooks for pending Suspense branches (2026-11-vue-release-notes)

Unmounting a `<Suspense>` boundary discards queued `unmounted` hooks for its pending branch.

### Suspense timeout across pending root changes (2026-11-vue-release-notes)

When the root changes again while `<Suspense>` is pending, the fallback timeout continues counting from the start of the pending period.

### Nested Suspense updates in retained content (2026-11-vue-release-notes)

When a parent `<Suspense>` keeps its previous content visible, nested boundaries in that content still receive updates that keep their root. Vue skips root replacements for a retained nested boundary that is showing its fallback.

### Removing a suspensible nested boundary (2026-11-vue-release-notes)

Unmounting a nested `<Suspense suspensible>` releases the parent's wait on that boundary, so the parent can resolve when its other dependencies are ready.

## Transitions

### Leave hooks for hydration placeholders (2026-09-vue-release-notes)

Removing a hydration placeholder now runs its transition leave hooks.

### Nested transition-group movement (2026-10-vue-release-notes)

A nested `<TransitionGroup>` measures movement relative to its moving outer item, so its move transitions reflect changes within that item.

### Transitions on comment-wrapped roots (2026-10-vue-release-notes)

A component with an element root surrounded by template comments can be used inside `<Transition>`. Vue applies the transition to the element root.

### Enter transitions on Suspense reveal (2026-11-vue-release-notes)

Transitions nested inside a pending `<Suspense>` branch run their enter transitions when Vue reveals that branch.

### Synchronous leave in out-in transitions (2026-11-vue-release-notes)

The incoming branch still enters with `mode="out-in"` when a JavaScript leave hook calls `done()` synchronously.

### Changing transition mode around keyed Suspense (2026-11-vue-release-notes)

A `<Transition>` wrapping a keyed `<Suspense>` supports changing its `mode` at runtime.

### Transition callbacks on reused elements (2026-11-vue-release-notes)

Vue ignores stale enter and leave callbacks when an element is reused. A leave in progress suppresses enter only for the element that is leaving.
