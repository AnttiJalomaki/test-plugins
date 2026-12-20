# Variants and States

## Hover and CSS support queries

### Hover negation on non-hover devices
Version boundary: Added in 4.0

`not-hover:` applies when the element is unhovered or when `(hover: hover)` is false. Tailwind generates a separate `@media not (hover: hover)` rule for the second case.

```html
<button class="not-hover:opacity-75">Save</button>
```

Source: <https://tailwindcss.com/blog/tailwindcss-v4>

### Negating a CSS property support query
Version boundary: Added in 4.0.0

Use `not-supports-<property>:` to apply a utility when the browser fails the CSS support query for that property. `not-supports-hanging-punctuation:px-4` adds inline padding under `@supports not (hanging-punctuation: var(--tw))`.

```html
<p class="not-supports-hanging-punctuation:px-4">“Hello.”</p>
```

Source: <https://tailwindcss.com/blog/tailwindcss-v4#not-variant>

### Selector expressions in supports variants
Version boundary: Changed in 4.3.4

A `supports-[…]` variant preserves `and`, `or`, and `not` inside a selector. Use `supports-[selector(a:not(.foo))]:flex` to condition `flex` on support for that selector.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.4>

## Container queries and scoped variants

### Size containers
Version boundary: Added in 4.3.0

Use `@container-size` to expose both axes to container queries and give units such as `cqb` and `cqh` a size container to resolve against. Use `@container-size/{name}` to name it.

```html
<div class="@container-size/preview h-40">
  <div class="h-[50cqb]">Half the container's block size</div>
</div>
```

Source: <https://tailwindcss.com/blog/tailwindcss-v4-3>

### Negating container queries
Version boundary: Changed in 4.3.1

The `not-*` variant can negate `@container` queries, including container style queries written with `style(…)`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.1>

### Scoped variants
Version boundary: Changed in 4.3.4

A variant’s `@scope` wraps its generated utility rules, as with `in-card:flex` below. Tailwind preserves scope semantics when flattening nested scopes and wraps declarations directly inside a scope in `:where(:scope)`.

```css
@custom-variant in-card {
  @scope (.card) {
    @slot;
  }
}
```

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.4>

## Composing variants in stylesheets and plugins

### Variants inside custom variants
Version boundary: Changed in 4.2.0

A `@custom-variant` body can apply another variant with `@variant`.

```css
@custom-variant pointer-over {
  @variant hover {
    @slot;
  }
}
```

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.0>

### Stacked and comma-separated variants in CSS
Version boundary: Added in 4.3.0

Use a colon-separated stack to require all variants to match, as in `.button { @variant hover:focus { opacity: 0.8; } }`. Use a comma-separated list to apply the same declarations for each variant independently, as in `.link { @variant hover, focus { text-decoration: underline; } }`.

Source: <https://tailwindcss.com/blog/tailwindcss-v4-3>

### Variants in plugin base styles
Version boundary: Changed in 4.3.1

A plugin can use `@variant` inside `addBase` to apply base styles conditionally, as in `addBase({ a: { "@variant hover": { textDecoration: "underline" } } })`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.1>

### Later custom variants in plugin base styles
Version boundary: Changed in 4.3.2

An `@variant` rule inside `addBase(…)` can reference a custom variant defined later.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.2>
