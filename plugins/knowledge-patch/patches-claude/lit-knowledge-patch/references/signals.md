# Signals

## Host subscriptions and lifecycle

### Name the SignalWatcher interface

Starting in `@lit-labs/signals` 0.3.0, import the `SignalWatcherApi` type to name the API exposed in the `SignalWatcher` mixin's return type.

### Track signal reads across the update lifecycle

`SignalWatcher` tracks reads in `shouldUpdate()`, `willUpdate()`, `update()`, `render()`, `firstUpdated()`, and `updated()`, as well as reactive controllers' `hostUpdate()` and `hostUpdated()`. Keep signal writes outside these callbacks to avoid update loops.

## Watched bindings and effects

### Batch watched bindings independently of the host update

Since 0.2.0, `watch(signal)` updates its binding without scheduling a reactive update for the element. Watched bindings render with a pending host update or in their own batch. A read of the same signal elsewhere in a tracked lifecycle callback still subscribes the host to its changes.

### Watch a derived value

`watch()` takes a signal. Wrap a derived expression in `computed()` and pass the resulting signal to `watch()` so changes to the inputs update the binding.

```js
import {html} from 'lit';
import {computed, signal, watch} from '@lit-labs/signals';

const price = signal(10);
const quantity = signal(2);
const total = computed(() => price.get() * quantity.get());
const view = html`<p>Total: ${watch(total)}</p>`;
```

### Schedule effects around DOM updates

Version 0.2.0 adds `this.effect(callback, options)` to `SignalWatcher` hosts and tracks signals read by the callback, including signals used only in watched bindings elsewhere. Effects run after DOM updates by default, including any pending host update. Set `beforeUpdate: true` to run the effect before DOM updates.

```js
import {html, LitElement} from 'lit';
import {SignalWatcher, signal, watch} from '@lit-labs/signals';

const count = signal(0);

class SignalCounter extends SignalWatcher(LitElement) {
  firstUpdated() {
    this.effect(() => console.log(count.get()), {beforeUpdate: true});
  }

  render() {
    return html`<button @click=${() => count.set(count.get() + 1)}>
      ${watch(count)}
    </button>`;
  }
}

customElements.define('signal-counter', SignalCounter);
```

### Auto-watch signals in template tags

The `html` export from `@lit-labs/signals` wraps signal objects passed directly into interpolations in `watch()`. Use `withWatch()` to add the same behavior to a composed tag, such as a tag that also processes static values.

```js
import {html as coreHtml} from 'lit';
import {withStatic} from 'lit/static-html.js';
import {withWatch} from '@lit-labs/signals';

const html = withWatch(withStatic(coreHtml));
```

## Shared signal interoperability

### Keep polyfill versions aligned

`@lit-labs/signals` depends directly on `signal-polyfill`. Use a single version on a page that shares signals across libraries, since loading multiple versions can break interoperability.
