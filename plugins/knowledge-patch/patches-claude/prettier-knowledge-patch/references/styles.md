# CSS and SCSS formatting

## CSS declarations and selectors

### Tailwind CSS v4 functional utilities

Version boundary: Added in 3.6.0

Prettier preserves the wildcard in Tailwind CSS v4 `@utility` declarations and their `--value()` arguments.

```css
@utility tab-* {
  tab-size: --value(--tab-size-*);
}
```

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

### CSS attribute selector case flags

Version boundary: Changed in 3.7.0

Prettier keeps the case-sensitive `s` and `S` flags and the uppercase case-insensitive `I` flag outside the quoted value, as in `[type="a" s]`, `[type="a" S]`, and `[type="a" I]`.

Source: <https://prettier.io/blog/2025/11/27/3.7.0>

### CSS repetition markers in `type()`

Version boundary: Changed in 3.9.5

Prettier keeps the `+` repetition marker adjacent to the type, as in `border-radius: attr(br type(<length>+));`. A space before `+` would make that CSS invalid.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

## SCSS conditionals

### SCSS `if()` trailing commas

Version boundary: Changed in 3.8.3

Prettier prints SCSS conditionals such as `if(sass(false): 1; else: -1)` without adding a trailing comma before the closing parenthesis.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>
