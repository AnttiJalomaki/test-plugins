# Angular formatting

## Template expressions

### Angular template expressions (Prettier 3.6.0)

Prettier formats template literals in Angular 19.2 expressions. It also formats Angular 20 tagged template literals and expressions using `in` or `void`.

```html
<div>{{ `Hello, ${getName("world")}` }}</div>
<div>{{ item.id in itemsById }}</div>
```

### Angular assignment operators and regular expressions (Prettier 3.7.0)

Prettier formats Angular 20.1 assignment operators in event bindings and Angular 21 regular expression literals in template expressions.

```html
<button (click)="value ??= fallback">{{ /\d+/g }}</button>
```

### Angular spread elements (Prettier 3.8.0)

Prettier formats Angular 21.1 template expressions with `...` in array literals, object literals, and function call arguments.

```html
<app-example
  [items]="[...items, ...extraItems]"
  [options]="{ ...defaults, ...overrides }"
  [result]="combine(...items)"
/>
```

### Angular 21.2 syntax in 3.8.2

Prettier accepts `@default never;` for exhaustive `@switch` checking. It also formats arrow functions and `instanceof` in template expressions.

```html
@switch (status) {
  @case ("ready") {}
  @default never;
}

@let label = (valid) => (valid ? "yes" : "no");
{{ label(item instanceof Item) }}
```

### Angular non-null assertions in optional chains (Prettier 3.7.0)

Prettier preserves the grouping in `{{ foo?.bar!.baz }}`, keeping the access to `baz` within the optional chain.

## Switch cases and loop tracking

### Angular consecutive switch cases (Prettier 3.8.0)

Prettier formats Angular 21.1 `@switch` blocks where consecutive `@case` labels share one body. Put the body after the last label in the group.

```html
@switch (role) {
  @case ("admin")
  @case ("moderator") {
    <p>Full access</p>
  }
}
```

### Angular exhaustive checks in 3.9.5

Prettier preserves the expression in `@default never(state);` inside an Angular switch such as `@switch (state.mode)`.

### Angular `@for` track clauses (Prettier 3.6.0)

Prettier keeps the `track item.id` clause valid in `@for (item of items; track item.id)`. Prettier 3.5 could insert a colon after `track`.

## Content blocks and opening-tag comments

### Angular content blocks (Prettier 3.9.0)

Prettier formats named `@content` blocks in Angular templates. Since 3.9.4 it prints a space before the opening parenthesis.

```html
<fancy-button>
  @content (icon) {
    <span>Save</span>
  }
</fancy-button>
```

### Comments in Angular opening tags (Prettier 3.9.0)

The Angular parser preserves `//` and `/* … */` comments inside an element's opening tag.

```html
<div
  // Label for assistive technology
  aria-label="Save"
  /* Test hook */
  data-test="save"
></div>
```

## Inline CSS and Markdown fences

### Angular inline CSS in single template literals

Prettier 3.2.5 formats CSS inside a single template literal assigned to `styles` in Angular component metadata.

```ts
import { Component } from "@angular/core";

@Component({
  template: `<h1>Home</h1>`,
  styles: `h1 { color: blue; }`,
})
export class HomeComponent {}
```

### Angular code fences in Markdown (Prettier 3.8.0)

Use the `angular-html` fence label for Angular templates and `angular-ts` for TypeScript with inline Angular templates. Prettier formats the Angular syntax in both.

````markdown
```angular-html
<div>{{ title }}</div>
```

```angular-ts
import { Component } from "@angular/core";

@Component({
  selector: "app-example",
  template: `<div>{{ title }}</div>`,
})
export class Example {
  title = "Hello";
}
```
````
