# Variants and States

## Negating capabilities and container queries

### Negated capability queries (4.0)

`not-hover:` applies outside `:hover` and also applies when `@media not (hover: hover)` matches. For a property-support fallback, `not-supports-hanging-punctuation:` generates `@supports not (hanging-punctuation: var(--tw))`.

```html
<div class="not-hover:opacity-75 not-supports-hanging-punctuation:px-4">Text</div>
```

### Selector expressions in supports variants (2026-11-tailwindcss-release-notes)

Use `supports-[selector(a:not(.foo))]:flex` to apply `flex` when the browser supports the selector. Tailwind preserves `and`, `or`, and `not` inside the selector expression.

### Negated container queries (4.3.1)

`not-*` can negate container queries, including `style()` queries. With this variant, `not-compact:p-4` applies when the container query for `--density: compact` is false.

```css
@custom-variant compact (@container style(--density: compact));
```

## Composing and scoping variants

### Variants inside custom variants (4.2.0)

Use `@variant` inside a block-form `@custom-variant` to reuse an existing variant. This definition makes `hocus:underline` apply on hover or focus.

```css
@custom-variant hocus {
  @variant hover {
    @slot;
  }
  @variant focus {
    @slot;
  }
}
```

### Stacked and comma-separated `@variant` rules (4.3.0)

In CSS, `@variant hover:focus` requires both variants to match. `@variant hover, focus` applies the declarations for each variant independently.

```css
.menu-link {
  @variant hover:focus { color: rebeccapurple; }
  @variant hover, focus { text-decoration: underline; }
}
```

### Scoped variants (2026-11-tailwindcss-release-notes)

A custom variant with `@scope` wraps its generated utility rules in the scope. Tailwind preserves nested scope boundaries and wraps declarations directly inside a scope in `:where(:scope)`.

```css
@custom-variant in-card {
  @scope (.card) {
    @slot;
  }
}
```

Use `in-card:flex` to apply `flex` within the card scope.

## Using variants in plugin base styles

### Variants in plugin base styles (4.3.1)

Use `@variant` in a plugin's `addBase()` styles to apply a Tailwind variant to a base selector.

```js
import plugin from "tailwindcss/plugin"

export default plugin(({ addBase }) => {
  addBase({
    h1: {
      "@variant print": { fontSize: "16pt" },
    },
  })
})
```

### Custom variants declared after plugin base styles (4.3.2)

An `@variant` in a plugin's `addBase()` styles can use a custom variant declared later in the stylesheet.

```css
@import "tailwindcss";
@plugin "./headings.js";
@custom-variant compact (&:where(.compact *));
```

```js
import plugin from "tailwindcss/plugin"

export default plugin(({ addBase }) => {
  addBase({
    h2: {
      "@variant compact": { fontWeight: "600" },
    },
  })
})
```
