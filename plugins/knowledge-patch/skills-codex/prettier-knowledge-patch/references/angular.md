# Angular templates and inline styles

## Template expressions and attributes

### Angular template expressions
Version boundary: Added in 3.6.0

Prettier formats Angular 19.2 template literals and Angular 20 expressions that use tagged template literals, `in`, or `void`.

```html
{{ `Hello, ${name}` }}
{{ tag`Hello, ${name}` }}
{{ key in value }}
{{ void (1 + 2) }}
```

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

### Angular template assignments and regular expressions
Version boundary: Added in 3.7.0

Prettier formats assignment operators introduced in Angular 20.1, such as `??=`, and regular expression literals introduced in Angular 21.

```html
<b (click)="a ??= b">{{ /\d+/g }}</b>
```

Source: <https://prettier.io/blog/2025/11/27/3.7.0>

### Angular spread elements
Version boundary: Added in 3.8.0

Prettier formats Angular 21.1 template expressions with spreads in array literals (`[...items]`), object literals (`{ ...base, ...extra }`), and function calls (`fn(...args)`).

Source: <https://prettier.io/blog/2026/01/14/3.8.0>

### Angular attributes with a single literal
Version boundary: Changed in 3.8.0

When an Angular attribute value consists of a single template or string literal, Prettier keeps the literal adjacent to the attribute’s quotes.

Source: <https://prettier.io/blog/2026/01/14/3.8.0>

### Comments in Angular opening tags
Version boundary: Added in 3.9.0

Prettier preserves `//` line comments and `/* ... */` block comments among attributes in Angular opening tags.

```html
<div
  // Heading
  id="title"
  /* Styling */
  class="heading"
></div>
```

Source: <https://prettier.io/blog/2026/06/27/3.9.0>

## Template blocks and control flow

### Angular consecutive switch cases
Version boundary: Added in 3.8.0

Prettier formats Angular 21.1 `@switch` blocks where consecutive `@case` labels share one body. Only the last label in the group takes the body.

```html
@switch (role) {
  @case ("admin")
  @case ("moderator") {
    <p>Staff access</p>
  }
}
```

Source: <https://prettier.io/blog/2026/01/14/3.8.0>

### Angular 21.2 template syntax
Version boundary: Added in 3.8.2

Prettier formats `@default never;` for exhaustive type checking in Angular 21.2 `@switch` blocks. It also formats arrow functions and `instanceof` expressions in templates.

```html
@switch (value) {
  @case (1) {}
  @default never;
}

@let fn = (a) => (a ? 1 : 2);
{{ fn(value instanceof Item) }}
```

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### Angular content blocks
Version boundary: Added in 3.9.0

Prettier parses and formats named `@content` blocks in Angular templates.

```html
<FancyButton>
  @content(icon) {
    <span>Icon</span>
  }
</FancyButton>
```

Source: <https://prettier.io/blog/2026/06/27/3.9.0>

### Angular exhaustive checks with an expression
Version boundary: Added in 3.9.5

Prettier preserves the expression in `@default never(state);` inside an Angular `@switch`, including when the switch expression is a property of that object.

```html
@switch (state.mode) {
  @default never(state);
}
```

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### Angular error boundaries
Version boundary: Added in 3.9.7

Prettier formats Angular `@boundary` blocks with an `@error` branch, including a local error binding.

```html
@boundary {
  <complex-chart [data]="data" />
} @error (let err) {
  <p>{{ err.message }}</p>
}
```

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

## Inline styles

### Angular inline styles in a single template literal
Version boundary: Added in 3.2.5

Prettier formats CSS in an Angular component's `styles` property when it uses a single template literal, a form Angular 17 supports.

```ts
import { Component } from "@angular/core";

@Component({
  selector: "app-example",
  template: `<h1>Hello</h1>`,
  styles: `h1 { color: blue; }`,
})
export class ExampleComponent {}
```

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>
