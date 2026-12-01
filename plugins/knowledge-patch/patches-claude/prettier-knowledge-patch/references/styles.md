# CSS, SCSS, and Less formatting

## Utilities, custom properties, and CSS values

### Tailwind CSS v4 functional utilities (Prettier 3.6.0)

Prettier preserves the wildcard in a theme lookup such as `--value(--tab-size-*)` when formatting a functional `@utility` rule.

```css
@utility tab-* {
  tab-size: --value(--tab-size-*);
}
```

### CSS custom properties with a leading comma (Prettier 3.7.0)

Prettier can format a custom property such as `--l: , #000;` without crashing.

### Interpolation within a CSS token (Prettier 3.6.0)

When formatting CSS-in-JS, Prettier preserves adjacent text and interpolations such as `var(--font-size-h${level})`. Prettier 3.5 could insert a space and break the custom property reference.

### CSS typed attributes in 3.9.5

Prettier keeps the `+` multiplier adjacent to the type name in declarations such as `border-radius: attr(br type(<length>+));`.

## Selectors and CSS Modules

### CSS attribute selector flags (Prettier 3.7.0)

Prettier treats `s`, `S`, and uppercase `I` as flags outside the value in attribute selectors. For example, `[type=a S]` becomes `[type="a" S]`.

### CSS Modules export names (Prettier 3.7.0)

Prettier preserves case in nested entries inside `:export`, such as `myColor` in `:export { nest: { myColor: blue; } }`.

## SCSS mixins and conditionals

### SCSS quoted mixin arguments (Prettier 3.7.0)

Prettier preserves spaces around parentheses inside quoted arguments such as `@include bar("A (B)");`.

### SCSS lists in mixin arguments (Prettier 3.7.0)

Prettier keeps the space before a parenthesized item in lists such as `@include transition(min-height ($spacer/2) ease-in-out);`. Joining `min-height` to the opening parenthesis would turn it into a function call.

### SCSS `if()` trailing commas in 3.8.3

Prettier keeps the CSS-style SCSS `if()` syntax valid by omitting the trailing comma after the last branch, as in `$value: if(sass(false): 1; else: -1);`.

## Less variables

### Less variable names (Prettier 3.7.0)

Prettier preserves the case of variables declared with function values, such as `@fooBackground: linear-gradient(red, blue);`, so references using the original spelling still resolve.
