# Core Components

## Reactive properties and decorators

### Migrate selector-based slot queries

Lit 3 removes the positional arguments to `@queryAssignedNodes`. Replace `@queryAssignedNodes('list', true, '.item')` with `@queryAssignedElements({slot: 'list', flatten: true, selector: '.item'})` from `lit/decorators.js` to keep filtering the assigned elements.

### Let Lit schedule updates from custom setters

Lit 3 wraps custom accessors for reactive properties and calls `requestUpdate()` after assignment. If the property declares `noAccessor: true`, call `requestUpdate()` in the custom setter to schedule an update.

### Keep property defaults out of the first change set (3.3.0)

Set `useDefault: true` to omit the initial value from the first update's `changedProperties` and skip its initial attribute reflection. Removing the attribute restores the property's declared default.

```ts
import {LitElement} from 'lit';
import {property} from 'lit/decorators.js';

class StatusBadge extends LitElement {
  @property({reflect: true, useDefault: true})
  accessor status = 'idle';
}
```

### Return null or undefined from attribute converters

Lit 3.3.1 restores support for both `null` and `undefined` return values from a property's `converter.fromAttribute`.

### Track changes to decorated private accessors

`@lit/reactive-element` 2.1.2 fixes change detection for private auto-accessors using standard decorators, so assignments to a private `@state()` accessor can trigger an update.

```ts
import {html, LitElement} from 'lit';
import {state} from 'lit/decorators.js';

class CounterDisplay extends LitElement {
  @state() accessor #count = 0;

  render() {
    return html`<button @click=${() => this.#count++}>${this.#count}</button>`;
  }
}
```

### Read a cached query before the first update

Since Lit 3.1, an early `null` from a cached query such as `@query('.item', true)` is left uncached so the query can find the element after rendering. Development builds warn about the early read.

## Templates, directives, and types

### Render MathML fragments

Lit 3.2 adds the `mathml` template tag. Use it for fragments that need the MathML namespace inside an enclosing `<math>` element.

```js
import {html, mathml, render} from 'lit';

render(html`<math>${mathml`<mi>x</mi><mo>+</mo><mn>1</mn>`}</math>`, document.body);
```

### Render directly into an SVG element

In `lit-html` 3.3.2, `render()` accepts `SVGElement` as a container in TypeScript.

```ts
import {render, svg} from 'lit';

const root = document.createElementNS('http://www.w3.org/2000/svg', 'svg');
render(svg`<circle cx="10" cy="10" r="8" />`, root);
```

### Mutate a typed class map

In `lit-html` 3.3.2, `ClassInfo` has a writable index signature, so code can update a typed map before passing it to `classMap()`.

```ts
import {html} from 'lit';
import {classMap, type ClassInfo} from 'lit/directives/class-map.js';

const classes: ClassInfo = {active: false};
classes.active = true;
const view = html`<div class=${classMap(classes)}></div>`;
```

### Use the narrowed value in when callbacks

Since Lit 3.0.1, `when()` passes its input to the selected callback and narrows the callback parameter according to the input’s truthiness.

```ts
import {when} from 'lit/directives/when.js';

const greeting = (name: string | undefined) =>
  when(name, (value) => `Hello ${value.toUpperCase()}`, () => 'Hello');
```

### Match choose cases to the input type

Since Lit 3.0.1, `choose()` infers the allowed case keys from the input value’s type. A case outside that type requires removing the unreachable case or correcting the input’s union type.

### Pass optional typed refs and handle disconnection

Lit 2.7.6 accepts `undefined` in `ref()` and adds the element type parameter to `RefOrCallback`. Since 3.1.4 the directive clears its exposed value to `undefined` on disconnection, and 3.3.3 handles disconnection when the target itself is `undefined`.

```ts
import {html} from 'lit';
import {ref, type RefOrCallback} from 'lit/directives/ref.js';

const button = (target?: RefOrCallback<HTMLButtonElement>) =>
  html`<button ${ref(target)}>Save</button>`;
```

### Type compiled and uncompiled template results

Lit 3.1 exports `MaybeCompiledTemplateResult` for APIs that accept either form and `UncompiledTemplateResult` for APIs that accept only the form represented by `TemplateResult`. Since Lit 2.8, `isTemplateResult()` recognizes both forms, `isCompiledTemplateResult()` identifies compiled results, and `cache()` accepts compiled templates.

```ts
import type {MaybeCompiledTemplateResult} from 'lit';
import {isTemplateResult} from 'lit/directive-helpers.js';

const asTemplate = (value: unknown): MaybeCompiledTemplateResult | undefined =>
  isTemplateResult(value) ? value : undefined;
```

### Infer render types from directive results

In `lit-html` 3.3.2, some built-in directives retain their render type information in generic `DirectiveResult` types so template type checking can infer what they render.

## Development startup and DOM tests

### Suppress development warnings before the next microtask

Lit emits development warnings triggered by package import on the next microtask. Configure startup warning suppression before that microtask runs.

### Load browser exports in Node-based DOM tests

Lit 3.1.2 adds a `browser` export condition to packages that have a `node` condition. Configure the test runner’s resolver to select `browser` when the test environment emulates the browser DOM.
