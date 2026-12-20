# Utilities

## Set layout, spacing, and sizing

See also [Legacy logical inset names](../SKILL.md#legacy-logical-inset-names) and [bare legacy logical inset utilities](../SKILL.md#bare-legacy-logical-inset-utilities).

### Last-baseline alignment for individual items
Version boundary: Added in 4.1

Use `self-baseline-last` on a flex or grid item to align it by the baseline of its last line of text.

```html
<div class="grid grid-cols-3 gap-2">
  <p class="self-baseline-last">First line<br>Last line</p>
  <p class="self-baseline-last">Label</p>
  <p>Notes</p>
</div>
```

Source: <https://tailwindcss.com/blog/tailwindcss-v4-1>

### Safe alignment in flex and grid
Version boundary: Added in 4.1.0

The safe alignment utilities are available for all alignment properties and work in both flex and grid layouts. They fall back to `start` when the container overflows.

```html
<div class="flex w-32 justify-center-safe">
  <span class="w-24 flex-none">Sales</span>
  <span class="w-24 flex-none">Marketing</span>
</div>
```

Source: <https://tailwindcss.com/blog/tailwindcss-v4-1#keep-content-visible-with-safe-alignment>

### Logical block spacing and borders
Version boundary: Added in 4.2.0

Use `pbs-*`/`pbe-*` for block-start/end padding, `mbs-*`/`mbe-*` for margins, `scroll-pbs-*`/`scroll-pbe-*` for scroll padding, `scroll-mbs-*`/`scroll-mbe-*` for scroll margins, and `border-bs-*`/`border-be-*` for borders. For example, `class="pbs-4 mbe-2 border-bs-2"` sets block-start padding and border width and block-end margin.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.0>

### Logical sizing
Version boundary: Added in 4.2.0

Use `inline-*`, `min-inline-*`, and `max-inline-*` for inline size and its limits, and `block-*`, `min-block-*`, and `max-block-*` for block size and its limits. For example, `class="inline-48 min-block-24"` sets `inline-size` and `min-block-size`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.0>

### Logical insets
Version boundary: Added in 4.2.0

`inset-s-*` and `inset-e-*` set `inset-inline-start` and `inset-inline-end`. `inset-bs-*` and `inset-be-*` set `inset-block-start` and `inset-block-end`, as in `class="absolute inset-s-4 inset-be-2"`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.0>

### Quarter-unit aspect ratios
Version boundary: Changed in 4.2.0

`aspect-*` fractions accept values in increments of 0.25, as in `aspect-8.5/11`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.0>

### Size containers
Version boundary: Added in 4.3.0

Use `@container-size` to expose both axes to container queries and give units such as `cqb` and `cqh` a size container to resolve against. Use `@container-size/{name}` to name it.

```html
<div class="@container-size/preview h-40">
  <div class="h-[50cqb]">Half the container's block size</div>
</div>
```

Source: <https://tailwindcss.com/blog/tailwindcss-v4-3>

### Generated CSS for spacing utilities at zero and one
Version boundary: Changed in 4.3.1

Spacing utilities such as `m-0` and `left-0` emit a literal `0`, so they no longer depend on `--spacing`. Utilities such as `m-1` and `left-1` emit `var(--spacing)` directly.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.1>

### Spacing-scale sizes for implicit grid tracks
Version boundary: Changed in 4.3.2

The `auto-rows-*` and `auto-cols-*` utilities accept bare spacing-scale values to size implicit grid rows and columns.

```html
<div class="grid auto-rows-12 auto-cols-16">
  <div class="col-start-2">Item</div>
</div>
```

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.2>

## Style gradients, masks, shadows, and scrollbars

### Custom hue interpolation in conic gradients
Version boundary: Added in 4.0

A bracketed modifier on `bg-conic` can set both the color space and the hue interpolation method. `bg-conic/[in_hsl_longer_hue]` uses the longer path around the HSL hue circle.

```html
<div class="size-24 bg-conic/[in_hsl_longer_hue] from-red-600 to-red-600"></div>
```

Source: <https://tailwindcss.com/blog/tailwindcss-v4>

### Stacking inset and outer shadows
Version boundary: Added in 4.0.0

The new `inset-shadow-*` and `inset-ring-*` utilities can stack with `shadow-*` and `ring-*`, for up to four box-shadow layers on one element.

```html
<div class="shadow-md ring-1 inset-shadow-sm inset-ring-1">Preview</div>
```

Source: <https://tailwindcss.com/blog/tailwindcss-v4#even-more-new-utilities-and-variants>

### Opacity on text-shadow sizes
Version boundary: Added in 4.1

A slash modifier on a text-shadow size sets the shadow opacity. `text-shadow-lg/50` is equivalent to `text-shadow-lg text-shadow-black/50`.

```html
<p class="text-shadow-lg/50">Preview</p>
```

Source: <https://tailwindcss.com/blog/tailwindcss-v4-1>

### Composable gradient masks
Version boundary: Added in 4.1

Linear, radial, and conic gradient mask utilities can be combined on the same element. Radial stop colors and positions can be set independently, and `mask-radial-at-right` places the gradient center at the right edge.

```html
<div class="h-24 w-48 bg-sky-600 mask-b-from-80%
            mask-radial-from-transparent mask-radial-from-15%
            mask-radial-to-black mask-radial-to-55% mask-radial-at-right"></div>
```

Source: <https://tailwindcss.com/blog/tailwindcss-v4-1>

### Linear masks on multiple edges
Version boundary: Added in 4.1.0

The `mask-{t,r,b,l}-from-*` and `mask-{t,r,b,l}-to-*` utilities set the gradient stops for individual edges. You can apply masks to multiple edges of the same element.

```html
<div class="h-24 w-48 bg-sky-600 mask-r-from-60% mask-r-to-95% mask-b-from-80%"></div>
```

Source: <https://tailwindcss.com/blog/tailwindcss-v4-1#mask-elements-with-the-mask-utilities>

### Scrollbar width, colors, and gutters
Version boundary: Added in 4.3.0

Use `scrollbar-auto`, `scrollbar-thin`, or `scrollbar-none` to set the width, and `scrollbar-thumb-*` and `scrollbar-track-*` to set colors with optional opacity modifiers. The gutter utilities are `scrollbar-gutter-auto`, `scrollbar-gutter-stable`, and `scrollbar-gutter-both`.

```html
<div class="h-12 overflow-auto scrollbar-thin scrollbar-thumb-slate-900/60 scrollbar-track-slate-900/10 scrollbar-gutter-stable">
  <div class="h-24">Scrollable content</div>
</div>
```

Source: <https://tailwindcss.com/blog/tailwindcss-v4-3>

### Fractional opacity on named shadow sizes
Version boundary: Changed in 4.3.3

Named shadow sizes accept fractional opacity modifiers, as in `shadow-sm/12.5`, `text-shadow-sm/12.5`, `drop-shadow-sm/12.5`, and `inset-shadow-sm/12.5`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.3>

## Set typography and zoom

### OpenType font features
Version boundary: Added in 4.2.0

Use `font-features-*` to set `font-feature-settings`, for example `class="font-features-['ss01']"`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.0>

### CSS zoom
Version boundary: Added in 4.3.0

A bare number sets a percentage, as in `class="zoom-125"` for 125%. Use `zoom-[1.1]` for an arbitrary factor or `zoom-(--preview-zoom)` for a CSS variable.

Source: <https://tailwindcss.com/blog/tailwindcss-v4-3>

### Tab width
Version boundary: Added in 4.3.0

Use `<pre class="tab-2">&#9;indented text</pre>` to render a two-space tab. Use `tab-[12px]` for a fixed length or `tab-(--tab-size)` to read the value from a CSS variable.

Source: <https://tailwindcss.com/blog/tailwindcss-v4-3>

## Write arbitrary values

See also [Top-level exclamation marks in arbitrary properties](../SKILL.md#top-level-exclamation-marks-in-arbitrary-properties) and [unsupported and empty slash modifiers](../SKILL.md#unsupported-and-empty-slash-modifiers).

### Spacing calculations in arbitrary values
Version boundary: unversioned, documented as of 2025-01-22

Tailwind can expand `--spacing()` inside an arbitrary utility value, including within `calc()`. This example sets block padding to four units of the theme's spacing scale minus one pixel.

```html
<div class="py-[calc(--spacing(4)-1px)]">Content</div>
```

Source: <https://tailwindcss.com/docs/functions-and-directives#spacing-function>

### Font sizes from spacing expressions
Version boundary: Changed in 4.3.2

A class such as `text-[--spacing(4)]` generates a `font-size` declaration without a type hint.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.2>

### Zero spacing in `calc()`
Version boundary: Changed in 4.3.3

Tailwind optimizes `--spacing(0)` to `0px`, preserving its `<length>` type inside `calc()`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.3>

### Viewport and font-relative lengths in arbitrary values
Version boundary: Changed in 4.3.4

Arbitrary values recognize viewport units such as `dvmin` and `svi` and font-relative units such as `cap` and `rex` as lengths. For example, `text-[10dvmin]` sets `font-size` without a type hint.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.4>

## Define custom utilities

See also [Required value expression for functional utilities](../SKILL.md#required-value-expression-for-functional-utilities).

### Escaped custom utility names
Version boundary: Changed in 4.2.0

`@utility` name validation follows the scanner's rules and allows CSS escapes. For example, `@utility label\-detail { font-weight: 600; }` defines the `label-detail` class.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.0>

### Trailing dashes in functional utility names
Version boundary: Changed in 4.2.1

For backward compatibility, a functional `@utility` name can again end in a dash before the `-*` suffix. The definition below accepts `code-order--2`.

```css
@utility code-order--* {
  order: --value(integer);
}
```

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.1>

### Defaults for functional utilities
Version boundary: Added in 4.3.0

Pass `--default(...)` as an argument to `--value(...)` or `--modifier(...)` to handle an omitted value or modifier. This definition sets `code-tab` to 4 and `code-tab-2` to 2.

```css
@utility code-tab-* {
  tab-size: --value(integer, --default(4));
}
```

Source: <https://tailwindcss.com/blog/tailwindcss-v4-3>

### Multiple definitions for a functional utility
Version boundary: Changed in 4.3.0

You can register multiple functional `@utility` definitions with the same name when they accept different value types.

Source: <https://github.com/tailwindlabs/tailwindcss/releases>

### Whitespace in functional utility defaults
Version boundary: Changed in 4.3.4

Functional `@utility` definitions preserve spaces inside `--default(…)`. The bare `label` class below sets `--label` to `box alphabetic`.

```css
@utility label-* {
  --label: --value(--default(box alphabetic));
}
```

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.4>
