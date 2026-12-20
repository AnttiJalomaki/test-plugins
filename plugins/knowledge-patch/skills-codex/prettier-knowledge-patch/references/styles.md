# CSS, SCSS, and Less

## CSS selectors, custom properties, and values

### CSS attribute selector flags (3.7.0)

Prettier treats `s`, `S`, and uppercase `I` as flags outside the value in attribute selectors. For example, `[type=a S]` becomes `[type="a" S]`.

### CSS custom properties with a leading comma (3.7.0)

Prettier can format a custom property such as `--l: , #000;` without crashing.

### CSS typed attributes in 3.9.5

Prettier keeps the `+` multiplier adjacent to the type name in declarations such as `border-radius: attr(br type(<length>+));`.

### Tailwind CSS v4 functional utilities (3.6.0)

Prettier preserves the wildcard in a theme lookup such as `--value(--tab-size-*)` when formatting a functional `@utility` rule.

```css
@utility tab-* {
  tab-size: --value(--tab-size-*);
}
```

### Interpolation within a CSS token (3.6.0)

When formatting CSS-in-JS, Prettier preserves adjacent text and interpolations such as `var(--font-size-h${level})`. Prettier 3.5 could insert a space and break the custom property reference.

## CSS Modules

### CSS Modules export names (3.7.0)

Prettier preserves case in nested entries inside `:export`, such as `myColor` in `:export { nest: { myColor: blue; } }`.

## SCSS and Less

### SCSS quoted mixin arguments (3.7.0)

Prettier preserves spaces around parentheses inside quoted arguments such as `@include bar("A (B)");`.

### SCSS lists in mixin arguments (3.7.0)

Prettier keeps the space before a parenthesized item in lists such as `@include transition(min-height ($spacer/2) ease-in-out);`. Joining `min-height` to the opening parenthesis would turn it into a function call.

### SCSS `if()` trailing commas in 3.8.3

Prettier keeps the CSS-style SCSS `if()` syntax valid by omitting the trailing comma after the last branch, as in `$value: if(sass(false): 1; else: -1);`.

### Less variable names (3.7.0)

Prettier preserves the case of variables declared with function values, such as `@fooBackground: linear-gradient(red, blue);`, so references using the original spelling still resolve.
