# Templates, Control Flow, and Animations

## Expressions and control flow

### Template operators

*Source: `20.0.0`.*

Angular 20 templates accept exponentiation and property membership expressions, for example `{{ n ** 2 }}` and `{{ 'name' in person }}`.

### Regular expression literals in templates

*Source: `21.0.0`.*

Angular template expressions can use JavaScript regex literals directly, including inside `@let`.

```html
@let isNumeric = /^[0-9]+$/.test(code);
```

### Template spread syntax

*Source: `22`.*

Use spread in object literals, array literals, and call arguments, for example `[class]="{...baseClasses, active: selected()}"`, `[items]="[...baseItems, extraItem]"`, or `{{ total(...prices) }}`.

### Inline arrow functions in templates

*Source: `22`.*

Pass inline arrow callbacks in bindings, for example `<button (click)="count.update(n => n + 1)">Add</button>`.

### Increment and decrement in template expressions

*Source: `2026-11-angular-core-release-notes`.*

Angular 22.3.0 supports `++` and `--` in template expressions, for example `<button (click)="count++">{{ count }}</button>` with a numeric component property. [Expression operators](https://github.com/angular/angular/commit/6ea13efc20c9509237062b1aaa77dad8942b9b25)

### Aliases in else-if blocks

*Source: `20.0.0`.*

The v20 minor updates allow `; as name` in an `@else if` condition so the branch can reuse the condition's value.

```html
@if (loading()) {
  <p>Loading</p>
} @else if (user(); as profile) {
  <p>{{ profile.name }}</p>
}
```

### Grouped and exhaustive switch cases

*Source: `22`.*

Stack consecutive `@case` labels to share one body. Use `@default never;` to make the template compiler report unhandled union members.

```html
@switch (status) {
  @case ('pending')
  @case ('processing') { <p>In progress</p> }
  @case ('shipped') { <p>Shipped</p> }
  @default never;
}
```

### View reuse when an `@for` tracking key changes

*Source: `signals-and-control-flow`.*

With `@for (item of items; track item.id)`, changing `item.id` in place can leave the row view and its child component instances alive. When the same item object remains in place, the next check updates the existing view's bindings and any changed component inputs.

### Chained optional navigation in templates

*Source: `22.1.2`.*

The template compiler now generates correct code and resolves property symbols for chained safe reads such as `{{ account?.profile?.name }}`. [Compiler fix](https://github.com/angular/angular/commit/76dff307b4c34bc4ceefcb1c7aa86c39daa5ea45) · [Symbol resolution fix](https://github.com/angular/angular/commit/e9660b1801a0280fa5ba41e7c330cb6d597199ec)

### Private component members in templates

*Source: `2026-09-angular-core-release-notes`.*

In 22.2.0 a template can read TypeScript `private` properties on its component. For example, `{{ greeting }}` can read `private readonly greeting = 'Hello'` without making the property public. [Compiler change](https://github.com/angular/angular/commit/48a0fd6e8a8d14bdc1d901ee5615f4b0ab698fe8)

### Comments inside template start tags

*Source: `22`.*

Use `//` or `/* ... */` between attributes and bindings in an Angular template's opening tag.

```html
<div
  // Keep the label visible to assistive technology.
  [attr.aria-label]="label"
  /* Shared styles for every variant. */
  [class]="theme"
></div>
```

## Deferred views, projection, and error boundaries

### Viewport observer options for deferred content

*Source: `21.0.0`.*

Pass an options object to `on viewport(...)` to configure the observer. Use `trigger` for a template reference and `rootMargin` to start loading before that element is visible.

```html
<div #trigger></div>
@defer (on viewport({trigger, rootMargin: '100px'})) {
  <app-results />
}
```

### Scroll margins for deferred viewport triggers

*Source: `2026-11-angular-core-release-notes`.*

Angular 22.3.0 accepts `scrollMargin` in the `@defer` viewport options to adjust the intersection area of scroll containers. For example, use `@defer (on viewport({trigger, scrollMargin: '100px'}))` with a template reference named `trigger`. [Viewport option](https://github.com/angular/angular/commit/61fd731e6a524a0568e99a5b5ea49f8786825895)

### Diagnostics for redundant defer triggers

*Source: `21.0.0`.*

The template checker can flag unreachable or redundant `@defer` triggers, such as a deferred load that also has an immediate trigger.

### Content projection from control-flow blocks

*Source: `2026-10-angular-core-release-notes`.*

In 22.2.2, the content projection diagnostic ignores `@let` declarations when counting a block's root nodes, and tag selectors on `ng-content` match namespaced roots of control-flow blocks. In 22.2.3, the diagnostic also checks `@boundary` blocks. [Declaration handling](https://github.com/angular/angular/commit/0474258a5a0a01fd866b242863d8ef57e2d4c9b5) · [Namespaced selectors](https://github.com/angular/angular/commit/725ffcf4fa6e1105d7e7f092ef4bb4865d568011) · [Boundary diagnostic](https://github.com/angular/angular/commit/54f3de517c2e4cda264eca5f2d143a1f6967c7a9)

### Directives on namespaced templates

*Source: `2026-10-angular-core-release-notes`.*

In 22.2.2, Angular matches directive selectors on `<ng-template>` nested inside namespaced markup, such as an SVG subtree. [Directive matching](https://github.com/angular/angular/commit/97e57157e46d8bd0edb9ef5b1d92985b1276c4e6)

### Template error boundaries

*Source: `22`.*

The announcement schedules `@boundary` for developer preview in Q3 2026. Its proposed syntax renders fallback content when an error bubbles out of the wrapped subtree.

```html
@boundary { <app-promotion /> }
@error (let err) { <p>Promotion unavailable</p> }
```

*Source: `2026-09-angular-core-release-notes`.*

Angular 22.2.0 adds programmatic `ErrorBoundary` APIs. The Angular Language Service also recognizes `@boundary` blocks. [Core APIs](https://github.com/angular/angular/commit/f6afb807c1e62d26b8b665f2b4a9a52c2433a673) · [Language Service support](https://github.com/angular/angular/commit/f4a5650ed9c71a8ee1dbd3003e13900464827757)

## Template diagnostics and host checking

### Extended template diagnostics

*Source: `20.0.0`.*

Angular 20 adds checks for invalid nullish coalescing, missing structural-directive imports, and bare tracking function references in `@for`. To invoke a tracking function, write `@for (user of users; track trackFn(user)) { … }`.

### Duplicate component selector diagnostic

*Source: `22.0.0`.*

The template compiler reports `NG8023` if an element matches multiple component selectors. Adjust the element or the set of imported components so only one component matches. [Compiler release notes](https://github.com/angular/angular/releases/tag/v22.0.0-next.5)

### Property bindings on explicit templates

*Source: `2026-11-angular-core-release-notes`.*

Angular 22.3.0 reports unknown properties bound on an explicit `<ng-template>`. Import the directive that provides the input, or put a DOM property binding on the rendered element inside the template. [Template checking](https://github.com/angular/angular/commit/e4f67442bbfc0a7d29793c4ff937a517887bc588)

### Template names that start with a colon

*Source: `2026-11-angular-core-release-notes`.*

Angular 22.3.0 rejects attribute and property names that start with `:`. [Name validation](https://github.com/angular/angular/commit/225d60031485306c20dc88a6a6783ed75b70b0a2)

### Checking collections in @for

*Source: `2026-11-angular-core-release-notes`.*

The 22.3.0 compiler surfaces errors for non-iterable `@for` collection expressions. Pass an array or another iterable. [Collection checking](https://github.com/angular/angular/commit/0ee0a16c4ae92458757f79afbbfc1e3aa000eae6)

### CSS units in style bindings

*Source: `2026-11-angular-core-release-notes`.*

Angular 22.3.0 adds a diagnostic for numeric CSS values on properties that require units. Supply a unit in the style binding, for example `<div [style.width.px]="240"></div>`. [CSS diagnostic](https://github.com/angular/angular/commit/1f1d4d1b8b5b6a3d2ef87106d9e3821ea5b24f4f)

### Type checking for host metadata

*Source: `20.0.0`.*

Set `"angularCompilerOptions": {"typeCheckHostBindings": true}` in `tsconfig.json` to check binding and listener expressions in the `host` object.

### Checking unclaimed event bindings

*Source: `2026-09-angular-core-release-notes`.*

Set `"angularCompilerOptions": {"strictUnclaimedEventNames": true}` in `tsconfig.json` to catch misspelled output event bindings. [Compiler option](https://github.com/angular/angular/commit/312e1d808902116fb8cd4e02d936260113453999)

## Styles, native properties, and pipes

### Scoped CSS custom property registrations

*Source: `2026-09-angular-core-release-notes`.*

Angular 22.1.6 namespaces `@property` declarations in scoped component styles. Put a registration in global styles when it needs to be shared across components. [Compiler change](https://github.com/angular/angular/commit/cbb8702143bd04b68253758dbc2c4a8fb49c0237)

### Dots in class binding names

*Source: `2026-10-angular-core-release-notes`.*

In 22.2.3, a class binding can toggle a single class whose name contains a literal dot. [Class binding change](https://github.com/angular/angular/commit/08075e8aa03800bc1b8ae793fb3d52761cdd28b6)

```html
<div [class.status.ready]="true">Ready</div>
```

### Native popover property bindings

*Source: `2026-10-angular-core-release-notes`.*

In 22.2.3, Angular templates support property binding for native popovers. [Popover property support](https://github.com/angular/angular/commit/c7a72c2bf2213d881496e70933fc61bdaaa00621)

```html
<button type="button" popovertarget="details">Show details</button>
<div id="details" [popover]="'auto'">Order details</div>
```

### Nullish values in URL bindings

*Source: `2026-11-angular-core-release-notes`.*

In 22.2.5, `[attr.src]` on `<img>` and `<video>` removes the attribute when the bound value is `null` or `undefined`. In 22.2.6, resource URL property bindings also accept `null` and `undefined`. [Source attributes](https://github.com/angular/angular/commit/ca3afffbdc3378e8b5597aa04b6502d1b875db20) · [Resource URL properties](https://github.com/angular/angular/commit/7c883e02bdde46041b729906fec537ea4e57636b)

### KeyValue pipe accepts optional keys

*Source: `21.0.0`.*

An object typed with optional properties, such as `{label?: string}`, can now be passed directly to the `keyvalue` pipe.

### Restoring natural order in the KeyValue pipe

*Source: `2026-11-angular-core-release-notes`.*

In 22.2.6, changing a custom comparator to `null` in a binding such as `entries | keyvalue: compareEntries` restores the input's natural order. [Pipe ordering](https://github.com/angular/angular/commit/fb705aad90aadfd6c8dcc9bd7b6c3acf990d9e4d)

## Animation bindings and gestures

### Function and signal bindings for enter and leave animations

*Source: `2026-09-angular-core-release-notes`.*

`[animate.enter]` and `[animate.leave]` accept functions and signals directly. For example, bind `<div [animate.enter]="enterClass"></div>` to a component property declared as `readonly enterClass = signal('fade-in')`. [Animation change](https://github.com/angular/angular/commit/de5889ec4fab2b337e394eb994c8d428272d5ec9)

### Nested leave animations

*Source: `22.0.0`.*

A descendant with `animate.leave` can run its exit animation when an ancestor is removed within the same component boundary. [Animation release notes](https://github.com/angular/angular/releases/tag/v22.0.0-next.4)

### Hammer.js integration removal

*Source: `22.0.0`.*

Angular removed its Hammer.js integration. Applications that depended on Angular's Hammer-backed gesture events need to handle those gestures themselves. [Platform browser breaking change](https://github.com/angular/angular/releases/tag/v22.0.0-next.5)
