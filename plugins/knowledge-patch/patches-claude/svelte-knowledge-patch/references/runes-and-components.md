# Runes and components

## Reactive state and derived values

### Custom proxies over `$state`

Apply custom `Proxy` handlers to the result of `$state(...)` so intercepted operations can still reach Svelte’s reactive proxy.

```svelte
<script>
  let state = $state({ count: 0 });
  const counter = new Proxy(state, {
    get(target, property) {
      if (property === 'count') console.log('Reading count');
      return Reflect.get(target, property);
    }
  });
</script>

<button onclick={() => counter.count++}>{counter.count}</button>
```

_Source batch: `5.0.0-runes`._

### Component identity in state

Svelte preserves a component instance's identity when it is stored in `$state`. [Release change](https://github.com/sveltejs/svelte/pull/18646)

_Source batch: `5.57.0`._

### Reactive own-property checks on state proxies

`Object.hasOwn(proxy, key)` tracks whether a `$state` proxy owns the property. Adding or deleting the property updates a derived check. [Release change](https://github.com/sveltejs/svelte/pull/18838)

```svelte
<script lang="ts">
  let profile = $state<{ name?: string }>({});
  const hasName = $derived(Object.hasOwn(profile, 'name'));
</script>

<button onclick={() => (profile.name = 'Ada')}>Set name</button>
<button onclick={() => delete profile.name}>Remove name</button>
<p>{hasName ? 'Name is set' : 'Name is missing'}</p>
```

_Source batch: `2026-09-svelte-release-notes`._

### Missing state properties in unowned deriveds

Svelte 5.57.3 tracks a missing `$state` property checked by an unowned `$derived`. A module-level derived using `'name' in profile` can update when `profile.name` is added. [Release change](https://github.com/sveltejs/svelte/pull/18944)

```ts
// profile.svelte.ts
export const profile = $state<{ name?: string }>({});
const hasName = $derived('name' in profile);

export const hasProfileName = () => hasName;
```

_Source batch: `2026-10-svelte-release-notes`._

### Rejected writes to reactive state

In Svelte 5.59.2, a write that throws `state_unsafe_mutation` leaves the reactive class or `$state` proxy unchanged. [Release change](https://github.com/sveltejs/svelte/pull/19405)

_Source batch: `2026-11-svelte-release-notes`._

### BigInt types in state snapshots

Svelte 5.56.3 preserves `bigint` in the TypeScript return type of `$state.snapshot()`. A snapshot of `{ count: 1n }` has a `count` property typed as `bigint`. [Release change](https://github.com/sveltejs/svelte/pull/18388)

_Source batch: `svelte-release-history`._

### State reads in effect cleanup

In Svelte 5.56.10, an effect’s cleanup reads the state value from before the first write in the current flush. If a number changes from `0` to `1` to `2` in the same flush, cleanup reads `0`. [Release change](https://github.com/sveltejs/svelte/pull/18620)

_Source batch: `svelte-release-history`._

### Pending updates before `flushSync` callbacks

Svelte 5.57.2 flushes queued updates before invoking the callback passed to `flushSync`. DOM reads inside that callback can see updates queued before the call. [Release change](https://github.com/sveltejs/svelte/pull/18878)

_Source batch: `2026-10-svelte-release-notes`._

### Abort signals when a derived disconnects

In Svelte 5.56.5, a `$derived` that uses `getAbortSignal()` aborts its signal when it disconnects. Svelte 5.56.6 reruns that derived when it reconnects so it can start work with a fresh signal. [Disconnection](https://github.com/sveltejs/svelte/pull/18400) [Reconnection](https://github.com/sveltejs/svelte/pull/18551)

_Source batch: `svelte-5.56.5-5.56.9-kit-2.70.0-2.70.3`._

## Awaiting data and speculative updates

### Experimental async server rendering

Svelte supports experimental asynchronous server rendering for components that await data during rendering. [October 2025 update](https://svelte.dev/blog/whats-new-in-svelte-october-2025)

_Source batch: `svelte-news`._

### Immediate feedback during awaited updates

Use `$state.eager(value)` to show immediate feedback after a user action when an `await` expression would otherwise delay the UI update.

```svelte
<script>
  let page = $state('Home');

  async function loadPage(name) {
    await new Promise((resolve) => setTimeout(resolve, 300));
    return `Contents of ${name}`;
  }
</script>

<button onclick={() => (page = 'About')}>Open About</button>
<p>Selected page: {$state.eager(page)}</p>

<svelte:boundary>
  <p>{await loadPage(page)}</p>
  {#snippet pending()}<p>Loading…</p>{/snippet}
</svelte:boundary>
```

_Source batch: `5.0.0-runes`._

### Eager state reads in variable initializers

A call to `$state.eager(value)` retains its eager behavior in a variable initializer such as `const current = $state.eager(value)`. [Release change](https://github.com/sveltejs/svelte/pull/18809)

_Source batch: `2026-09-svelte-release-notes`._

### Inspecting state during a fork

Svelte 5.58.1 keeps a fork’s speculative values out of `$inspect` and `$state.eager` until the fork commits. [Release change](https://github.com/sveltejs/svelte/pull/19030)

_Source batch: `2026-11-svelte-release-notes`._

### Committing a superseded fork

In Svelte 5.58.1, `fork().commit()` can complete even if other updates have superseded every change made in the fork. [Release change](https://github.com/sveltejs/svelte/pull/19030)

_Source batch: `2026-11-svelte-release-notes`._

### Pending promises within a boundary

`$effect.pending()` counts pending promises from component `await` expressions in the current `<svelte:boundary>`. Each nested boundary has its own count.

```svelte
<script>
  let count = $state(0);

  async function double(value) {
    await new Promise((resolve) => setTimeout(resolve, 300));
    return value * 2;
  }
</script>

<button onclick={() => count++}>Increment</button>

<svelte:boundary>
  <p>{await double(count)}</p>
  {#if $effect.pending() > 0}
    <p>Pending promises: {$effect.pending()}</p>
  {/if}
  {#snippet pending()}<p>Loading…</p>{/snippet}
</svelte:boundary>
```

_Source batch: `5.0.0-runes`._

### Abort signals before `await`

Starting in Svelte 5.58.1, experimental async mode requires `getAbortSignal()` to run before the first `await` in the active effect or derived calculation. Capture the signal before suspending and pass it to the asynchronous work. [Release change](https://github.com/sveltejs/svelte/pull/19030)

```svelte
<script>
  import { getAbortSignal } from 'svelte';

  let { id } = $props();

  async function loadItem(id, signal) {
    const response = await fetch(`/items/${id}.json`, { signal });
    return response.json();
  }

  const item = $derived(await loadItem(id, getAbortSignal()));
</script>

<p>{item.name}</p>
```

_Source batch: `2026-11-svelte-release-notes`._

### Template subscriptions to async-initialized stores

A template subscription to `$store` waits for the promise that initializes `store`. [Release change](https://github.com/sveltejs/svelte/pull/18582)

_Source batch: `5.57.0`._

### Async dependencies inside template closures

Template declaration tags and `{@const}` wait for async values they read through closures. [Release change](https://github.com/sveltejs/svelte/pull/18533)

_Source batch: `5.57.0`._

### Awaited template constants

In an async-enabled component, use `await` in a `{@const}` initializer to give the resolved value a name in the template. [September 2025 update](https://svelte.dev/blog/whats-new-in-svelte-september-2025)

```svelte
<script>
  const user = Promise.resolve({ name: 'Ada' });
</script>

<svelte:boundary>
  {@const name = (await user).name}
  <p>{name}</p>
  {#snippet pending()}<p>Loading…</p>{/snippet}
</svelte:boundary>
```

_Source batch: `svelte-news`._

### Event handlers assigned after a top-level `await`

Svelte 5.57.2 attaches event handlers assigned after a top-level `await` in production builds. This covers handlers initialized from asynchronously loaded data in the component script. [Release change](https://github.com/sveltejs/svelte/pull/18933)

_Source batch: `2026-10-svelte-release-notes`._

## Error boundaries and server rendering

### Hydration of failed boundaries

When hydrating a `<svelte:boundary>` that failed during server rendering, Svelte 5.56.8 calls `onerror` and supplies a working `reset` callback to retry rendering its contents. [Release change](https://github.com/sveltejs/svelte/pull/18556)

_Source batch: `svelte-5.56.5-5.56.9-kit-2.70.0-2.70.3`._

### Errors during derived teardown

Errors thrown during `$derived` teardown go through Svelte's error-boundary handling. [Release change](https://github.com/sveltejs/svelte/pull/18486)

_Source batch: `5.57.0`._

### Cleanup after a server rendering error

Svelte runs registered `onDestroy` callbacks even when server rendering throws, so cleanup registered there also runs on failed renders. [Release change](https://github.com/sveltejs/svelte/pull/18585)

_Source batch: `5.57.0`._

### Reset callbacks from error boundaries

Svelte 5.57.2 ignores stale `reset` callbacks from `<svelte:boundary>`. Use the callback supplied for the current failure to retry rendering. [Release change](https://github.com/sveltejs/svelte/pull/18886)

_Source batch: `2026-10-svelte-release-notes`._

### Hydration recovery inside error boundaries

In Svelte 5.57.2, a hydration mismatch inside an error boundary follows Svelte’s hydration recovery path. [Release change](https://github.com/sveltejs/svelte/pull/18841)

_Source batch: `2026-10-svelte-release-notes`._

### Error boundaries around deferred await branches

In Svelte 5.59.2, a surrounding `<svelte:boundary>` catches errors thrown while rendering a deferred branch of an `{#await}` block. [Release change](https://github.com/sveltejs/svelte/pull/19028)

_Source batch: `2026-11-svelte-release-notes`._

### Page titles from error boundaries

Svelte 5.58.0 uses the same `<title>` on the server and client and ignores titles inside failed boundaries. A title in the failed content leaves the page title selected by the remaining content intact. [Release change](https://github.com/sveltejs/svelte/pull/19176)

_Source batch: `2026-11-svelte-release-notes`._

### Server rendering and CSP types

Import `RenderOutput`, `SyncRenderOutput`, `Csp`, and `Sha256Source` directly from `svelte/server` when typing server rendering or its Content Security Policy. [Release change](https://github.com/sveltejs/svelte/pull/18648)

```ts
import type { RenderOutput, SyncRenderOutput, Csp, Sha256Source } from 'svelte/server';
```

_Source batch: `5.57.0`._

## Context and initialization

### Checking for typed context

`createContext<T>()` returns a third function that checks whether the context is available. Call it during component initialization before reading optional context. [Release change](https://github.com/sveltejs/svelte/pull/18472)

```ts
import { createContext } from 'svelte';

export const [getTheme, setTheme, hasTheme] = createContext<string>();
```

_Source batch: `5.57.0`._

### Reading context in the component that sets it

The context lookup includes the current component and its ancestors, as documented in Svelte 5.56.10. During component initialization, `getContext(key)` can read a value the component previously set with `setContext(key, value)`. [Documentation change](https://github.com/sveltejs/svelte/pull/18581)

_Source batch: `svelte-release-history`._

### Typed context in programmatic Svelte

Components instantiated programmatically can use typed context from `createContext`. [March 2026 update](https://svelte.dev/blog/whats-new-in-svelte-march-2026)

_Source batch: `svelte-news`._

### Setting context before awaiting during server rendering

During server rendering, calling `setContext()` after an `await` throws `set_context_after_init`. Set context before the component’s first `await`. [Release change](https://github.com/sveltejs/svelte/pull/18739)

_Source batch: `2026-09-svelte-release-notes`._

## Template scope, snippets, and declarations

### Snippet scope inside elements

An HTML element creates a lexical scope for its snippet declarations. A snippet declared inside an element is visible to its siblings and their descendants within that element. [Snippet scope](https://svelte.dev/docs/svelte/snippet#Snippet-scope)

```svelte
<div>
  {#snippet label()}Ready{/snippet}
  <p>{@render label()}</p>
</div>
```

_Source batch: `svelte-current-apis`._

### Duplicate template definitions

Svelte reports duplicate snippet or declaration tag names in the same scope at compile time. Give each definition in that scope a unique name. [Release change](https://github.com/sveltejs/svelte/pull/18351)

_Source batch: `5.56.1`._

### Dependent declarations in a template tag

A `$derived` in a `{let ...}` tag can read an earlier `$state` variable in the same comma-separated declaration without a `state_referenced_locally` warning. Declaration tags also allow whitespace before `let` or `const`. [Release change](https://github.com/sveltejs/svelte/pull/18348)

```svelte
{let count = $state(0), doubled = $derived(count * 2)}

<button onclick={() => count++}>{doubled}</button>
```

_Source batch: `5.56.1`._

### Scope of an each block’s fallback

The `{:else}` branch of an `{#each}` block resolves names in the enclosing scope. If the loop variable shadows an outer variable, the fallback reads the outer variable. [Release change](https://github.com/sveltejs/svelte/pull/18803)

```svelte
<script>
  const title = 'No entries';
  const titles = [];
</script>

{#each titles as title}
  <p>{title}</p>
{:else}
  <p>{title}</p>
{/each}
```

_Source batch: `2026-09-svelte-release-notes`._

### Function types in snippet generics

Svelte 5.58.0 accepts arrow function types in a snippet’s TypeScript type parameters. This lets a generic snippet constrain a parameter to a callable type directly. [Release change](https://github.com/sveltejs/svelte/pull/19141)

```svelte
<script lang="ts">
  const label = () => 'Ready';
</script>

{#snippet show<T extends () => string>(getLabel: T)}
  <p>{getLabel()}</p>
{/snippet}

{@render show(label)}
```

_Source batch: `2026-11-svelte-release-notes`._

### Declaration tags alongside animated elements

In Svelte 5.56.2, declaration tags are ignored when checking whether an element with `animate:` is the only child of a keyed `{#each}` block. [Release change](https://github.com/sveltejs/svelte/pull/18366)

```svelte
<script>
  import { flip } from 'svelte/animate';

  let items = $state(['A', 'B']);
</script>

<button onclick={() => items.reverse()}>Reverse</button>
{#each items as item (item)}
  {let label = $derived(item.toLowerCase())}
  <div animate:flip>{label}</div>
{/each}
```

_Source batch: `svelte-release-history`._

### Comments inside HTML tags

Svelte templates allow comments inside opening HTML tags, so an attribute can be annotated alongside its declaration. [March 2026 update](https://svelte.dev/blog/whats-new-in-svelte-march-2026)

_Source batch: `svelte-news`._

## Inputs, bindings, custom elements, and events

### Default selection in a select

Set `defaultValue` on an uncontrolled `<select>` to choose the initial selection and the selection restored by a form reset. [Release change](https://github.com/sveltejs/svelte/pull/18591)

```svelte
<select defaultValue="weekly">
  <option value="daily">Daily</option>
  <option value="weekly">Weekly</option>
</select>
```

_Source batch: `5.57.0`._

### Selection with spread attributes

In Svelte 5.56.8, a `<select>` keeps its current selection when its spread attributes omit `value`. [Release change](https://github.com/sveltejs/svelte/pull/18561)

_Source batch: `svelte-5.56.5-5.56.9-kit-2.70.0-2.70.3`._

### Newlines in spread input values

When attributes are spread onto an `<input>`, a `value` containing newlines is preserved even if `type` is applied after `value`, provided the input type allows newlines. [Release change](https://github.com/sveltejs/svelte/pull/18345)

_Source batch: `5.56.1`._

### Incomplete number input with spread attributes

When a numeric input’s spread `value` is unchanged, Svelte 5.57.2 leaves the input’s current text in place. This preserves an incomplete number while other spread attributes update. [Release change](https://github.com/sveltejs/svelte/pull/18864)

_Source batch: `2026-10-svelte-release-notes`._

### Input defaults in server-rendered HTML

Server rendering serializes input defaults into the HTML. For example, `<input defaultValue="Ada" />` emits `value="Ada"`, and `<input type="checkbox" defaultChecked />` emits `checked`. [Release change](https://github.com/sveltejs/svelte/pull/18733)

_Source batch: `2026-09-svelte-release-notes`._

### Empty-string boolean attributes in SSR

Server-rendered attribute spreads preserve boolean attributes assigned an empty string. For example, spreading `{ disabled: '' }` onto a button emits the `disabled` attribute. [Release change](https://github.com/sveltejs/svelte/pull/18721)

_Source batch: `5.57.0`._

### Removing an element tracked by `bind:activeElement`

Svelte 5.57.2 handles removal of the focused element while `<svelte:document bind:activeElement={activeElement} />` is active. Earlier versions could throw `state_unsafe_mutation` in that case. [Release change](https://github.com/sveltejs/svelte/pull/18921)

_Source batch: `2026-10-svelte-release-notes`._

### File bindings on form reset

In Svelte 5.58.1, resetting a form updates `bind:files` to reflect the cleared file input. Code that reads the binding after the reset sees the reset selection. [Release change](https://github.com/sveltejs/svelte/pull/19298)

_Source batch: `2026-11-svelte-release-notes`._

### Customizable selects

Svelte supports customizable native `<select>` elements in component templates. [February 2026 update](https://svelte.dev/blog/whats-new-in-svelte-february-2026)

_Source batch: `svelte-news`._

### Async values passed to custom elements

Svelte 5.56.10 supports passing async values as props to custom elements. In an async-enabled template, a prop can use an awaited expression such as `<my-widget items={await loadItems()} />`. [Release change](https://github.com/sveltejs/svelte/pull/18661)

_Source batch: `svelte-release-history`._

### Object-valued custom element properties

In Svelte 5.59.2, Svelte assigns object-valued props to a custom element as properties even if it previously spread props onto an unregistered element with the same tag name. [Release change](https://github.com/sveltejs/svelte/pull/19441)

_Source batch: `2026-11-svelte-release-notes`._

### `autocorrect` on elements

Svelte 5.58.0 accepts `autocorrect` on any element, including an editable container such as `<div contenteditable="true" autocorrect="off"></div>`. [Release change](https://github.com/sveltejs/svelte/pull/19105)

_Source batch: `2026-11-svelte-release-notes`._

### Optional chaining in action directives

Svelte 5.59.2 accepts optional chaining in a directive’s name expression, such as `use:actions?.highlight`. [Release change](https://github.com/sveltejs/svelte/pull/19404)

```svelte
<script>
  const actions = {
    highlight(node) {
      node.classList.add('highlight');
    }
  };
</script>

<p use:actions?.highlight>Ready</p>
```

_Source batch: `2026-11-svelte-release-notes`._

### `stopPropagation()` and listeners on the same target

In Svelte 5.58.1, later listeners registered with `on()` on the same target still run when an earlier one calls `event.stopPropagation()`. [Release change](https://github.com/sveltejs/svelte/pull/19317)

_Source batch: `2026-11-svelte-release-notes`._

### Ownership warnings on bindings

A `<!-- svelte-ignore ownership_invalid_mutation -->` comment on an element also covers the assignment generated by its `bind:` directive. [Release change](https://github.com/sveltejs/svelte/pull/18718)

_Source batch: `5.57.0`._

## Reactive collections and URLs

### Initializing missing SvelteMap entries

`SvelteMap` from `svelte/reactivity` supports `getOrInsert(key, value)` and `getOrInsertComputed(key, callback)`. Both return the entry's value, and the computed variant calls its callback with the key only when the entry is missing. [Release change](https://github.com/sveltejs/svelte/pull/18728)

```ts
import { SvelteMap } from 'svelte/reactivity';

const labels = new SvelteMap<string, string>();
labels.getOrInsert('home', 'Home');
labels.getOrInsertComputed('about', (key) => key.toUpperCase());
```

_Source batch: `5.57.0`._

### Reactive snapshots of SvelteDate

Taking a `$state.snapshot(date)` of a `SvelteDate` inside a reaction tracks the date, so changes to the date can rerun that reaction. [Release change](https://github.com/sveltejs/svelte/pull/18700)

_Source batch: `5.57.0`._

### Reactive ports on SvelteURL

If setting `SvelteURL.protocol` clears the port, reactive reads of `port` update too. For example, changing `http://example.test:443` to the `https:` protocol clears `port` because 443 is the default HTTPS port. [Release change](https://github.com/sveltejs/svelte/pull/18705)

_Source batch: `5.57.0`._

### Reactivity of `SvelteURL.searchParams`

In Svelte 5.56.4, changing another part of a `SvelteURL`, such as its pathname, leaves `searchParams` subscribers untouched when the search string stays the same. [Release change](https://github.com/sveltejs/svelte/pull/18425)

_Source batch: `svelte-release-history`._

### Reactive updates when setting repeated search parameters

Calling `SvelteURLSearchParams.set(name, value)` replaces repeated values for `name` with a single value and updates reactive reads even when `value` matches the joined previous values. [Release change](https://github.com/sveltejs/svelte/pull/18336)

_Source batch: `5.56.1`._

### Search parameter tracking during URL writes

Svelte 5.57.2 leaves the `SvelteURLSearchParams` reads made as part of a `SvelteURL` update untracked. Writing the URL alone leaves the reaction’s search-parameter subscriptions untouched. [Release change](https://github.com/sveltejs/svelte/pull/18791)

_Source batch: `2026-10-svelte-release-notes`._

## CSS and accessibility

### Styles for exported snippets

Svelte keeps CSS used by an exported snippet even if its defining component never renders that snippet. [Release change](https://github.com/sveltejs/svelte/pull/18540)

_Source batch: `5.57.0`._

### Scoped CSS classes in `<svelte:head>`

Svelte 5.57.0 omits the generated CSS scope class from elements inside `<svelte:head>`. Use an explicit attribute or class to target a head element in a DOM query. [Release change](https://github.com/sveltejs/svelte/pull/18160)

_Source batch: `svelte-release-history`._

### Falsy CSS custom property values on components

Svelte 5.56.10 applies falsy values passed as CSS custom properties to components. For example, `<Panel --offset={0} />` sets `--offset` to `0`. [Release change](https://github.com/sveltejs/svelte/pull/18634)

_Source batch: `svelte-release-history`._

### Global CSS without scoped elements

Svelte 5.57.1 preserves global CSS even when the component has no elements to scope. A component can emit a rule such as `:global(body) { margin: 0; }` from its `<style>` block even if it has no markup of its own. [Release change](https://github.com/sveltejs/svelte/pull/18793)

_Source batch: `2026-09-svelte-release-notes`._

### CSS comment syntax inside `<style>`

Svelte 5.59.2 parses `<!--` and `-->` inside `<style>` as CSS tokens. Use `/* … */` to comment out CSS rules. [Release change](https://github.com/sveltejs/svelte/pull/19370)

_Source batch: `2026-11-svelte-release-notes`._

### Focus handlers in mouse-event accessibility checks

The `a11y_mouse_events_have_key_events` compiler check accepts `onfocusin` alongside `onmouseover` and `onfocusout` alongside `onmouseout`. [Release change](https://github.com/sveltejs/svelte/pull/18689)

_Source batch: `5.57.0`._

### Braille ARIA attributes

Svelte recognizes `aria-braillelabel` and `aria-brailleroledescription` in templates. Both pass the compiler’s check for known ARIA attributes. [Release change](https://github.com/sveltejs/svelte/pull/18765)

_Source batch: `2026-09-svelte-release-notes`._

### Accessibility checks for fallback roles

Svelte 5.57.3 uses the first valid role in a space-separated `role` attribute for its accessibility checks. For example, `role="switch checkbox"` is checked as `switch`. [Release change](https://github.com/sveltejs/svelte/pull/19045)

_Source batch: `2026-10-svelte-release-notes`._

## Inspecting and tracing reactions

### Stack traces on `$inspect` updates

In development, the default `$inspect(value)` logger includes a stack trace on updates so you can find where the value changed. Stack traces are unavailable in the Svelte playground. [Inspect docs](https://svelte.dev/docs/svelte/$inspect#main)

_Source batch: `svelte-current-apis`._

### Tracing functions called by effects or derived values

Put `$inspect.trace()` first in a function body to log the reactive state that caused it to run again as part of an effect or derived value. This works in development, including in helper functions called by the reaction. [Trace docs](https://svelte.dev/docs/svelte/$inspect#$inspect.trace())

```svelte
<script>
  let count = $state(0);

  function reportCount() {
    $inspect.trace('reportCount');
    console.log(count);
  }

  $effect(() => reportCount());
</script>

<button onclick={() => count++}>Increment</button>
```

_Source batch: `svelte-current-apis`._
