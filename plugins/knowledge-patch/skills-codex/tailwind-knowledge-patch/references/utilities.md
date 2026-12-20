# Utilities

## 3D transforms and perspective

### Z-axis rotation (4.0)

Combine `rotate-z-*` with `rotate-x-*` on the same element. Use `perspective-distant` on the parent to give the X-axis tilt visible depth.

```html
<div class="perspective-distant">
  <div class="rotate-x-51 rotate-z-43">Tilted card</div>
</div>
```

### Z-axis translation and scaling (4.0.0)

Use `translate-z-*` to offset an element in depth and `scale-z-*` to scale depth. Set `transform-3d` on the parent whose children should retain their depth.

```html
<div class="perspective-distant">
  <div class="transform-3d scale-z-150">
    <div class="translate-z-32">Foreground</div>
  </div>
</div>
```

### Custom perspective values (4.0.0-configuration)

Define a `--perspective-*` theme variable to generate a matching `perspective-*` utility. This definition makes `perspective-gallery` available for setting the viewing distance of 3D-transformed children.

```css
@import "tailwindcss";

@theme {
  --perspective-gallery: 1200px;
}
```

## Gradients and masks

### Custom gradient interpolation (4.0)

A bracketed gradient modifier accepts the full interpolation clause, including `in`. With `in hsl longer hue`, a conic gradient can sweep the color wheel and return to the same hue.

```html
<div class="size-24 rounded-full bg-conic/[in_hsl_longer_hue] from-red-600 to-red-600"></div>
```

### Composable gradient masks (4.1)

Use `mask-t-*`, `mask-r-*`, `mask-b-*`, and `mask-l-*` to set gradient stops on individual edges. Edge masks can stack with radial and conic masks on the same element.

```html
<div class="size-32 bg-indigo-600 mask-r-from-80% mask-b-from-80% mask-radial-from-70% mask-radial-to-85%"></div>
```

### Radial mask stops and center (4.1.0)

Set a radial mask stop's color and position with separate classes. Use `mask-radial-at-right` to move the gradient center to the right edge.

```html
<div class="size-32 bg-indigo-600 mask-radial-at-right
            mask-radial-from-transparent mask-radial-from-15%
            mask-radial-to-black mask-radial-to-55%"></div>
```

## Shadows and opacity

### Stacking inset and outer shadows (4.0.0)

The `inset-shadow-*` and `inset-ring-*` utilities can stack with `shadow-*` and `ring-*` on the same element, giving you four box-shadow layers.

```html
<div class="shadow-md ring-1 inset-shadow-sm inset-ring-1">Card</div>
```

### Opacity on text-shadow sizes (4.1)

Put the slash opacity modifier directly on a text-shadow size. With the default theme, `text-shadow-lg/50` has the same effect as `text-shadow-lg text-shadow-black/50`.

```html
<h1 class="text-shadow-lg/50">Heading</h1>
```

### Fractional opacity on named shadows (4.3.3-update-2)

Named box, text, drop, and inset shadow sizes accept fractional percentages as slash modifiers.

```html
<div class="shadow-sm/12.5 inset-shadow-sm/12.5">Card</div>
<p class="text-shadow-sm/12.5">Heading</p>
<img class="drop-shadow-sm/12.5" src="logo.svg" alt="Logo">
```

### Drop-shadow colors with calculated offsets (4.3.1)

A `drop-shadow-*` color utility can recolor a custom drop shadow whose value contains `calc()`. For example, use `drop-shadow-lifted drop-shadow-indigo-500` with this theme value.

```css
@theme {
  --drop-shadow-lifted: 0 calc(0.25rem + 1px) 0.5rem;
}
```

## Logical layout, alignment, and containers

### Logical block spacing and borders (4.2.0)

Use `pbs-*` and `pbe-*` for block-start and block-end padding, `mbs-*` and `mbe-*` for margins, and `border-bs-*` and `border-be-*` for borders. The corresponding scroll spacing utilities are `scroll-pbs-*` and `scroll-pbe-*` for scroll padding and `scroll-mbs-*` and `scroll-mbe-*` for scroll margins.

```html
<section class="mbs-4 pbe-6 border-bs-2">Details</section>
```

### Logical sizing (4.2.0)

Use `inline-*`, `min-inline-*`, and `max-inline-*` for inline size and its limits, and `block-*`, `min-block-*`, and `max-block-*` for block size and its limits. Both dimensions follow the writing mode.

```html
<div class="inline-48 min-block-24">Content</div>
```

### Last-baseline alignment for individual items (4.1)

Use `self-baseline-last` to opt an individual flex or grid item into last-baseline alignment.

```html
<div class="grid grid-cols-3 items-start">
  <span class="self-baseline-last">Price</span>
  <span class="self-baseline-last">$10<br>per month</span>
  <span>Monthly plan</span>
</div>
```

### Safe alignment in flex and grid (4.1)

Safe alignment works in both flex and grid. For example, `justify-center-safe` centers the grid tracks when they fit and falls back to start alignment when they overflow, keeping the leading edge accessible.

```html
<div class="grid w-32 grid-cols-[12rem] justify-center-safe overflow-x-auto">
  <div>Wide grid content</div>
</div>
```

### Quarter-unit aspect ratios (4.2.0)

`aspect-*` fractions accept values in quarter-unit increments. For example, `aspect-8.5/11` sets the aspect ratio for US Letter paper.

### Size containers (4.3.0)

`@container-size` sets `container-type: size`, so descendants can use container units such as `cqb` against the container’s block size. Use `@container-size/{name}` to name the container.

```html
<div class="@container-size/preview h-48">
  <div class="h-[50cqb]">Half the container’s block size</div>
</div>
```

### Spacing for implicit grid tracks (4.3.2)

`auto-rows-*` and `auto-cols-*` accept bare spacing values. `auto-rows-12` and `auto-cols-16` set the height and width of implicit tracks to 12 and 16 times the theme spacing unit, respectively.

```html
<div class="grid auto-rows-12 auto-cols-16">
  <div>Implicit grid cell</div>
</div>
```

## Typography and colors

### Default color palettes (4.2.0)

The default theme adds mauve, olive, mist, and taupe. Use them with color utilities such as `bg-mist-100` and `text-mauve-900`.

### OpenType font features (4.2.0)

Set `font-feature-settings` with `font-features-*` to enable features supported by the current font.

```html
<p class="font-features-['ss01']">Alternate letterforms</p>
```

### Tab width (4.3.0)

`tab-2` sets `tab-size: 2` for literal tabs in preformatted text. Use `tab-[12px]` for a fixed tab width or `tab-(--tab-size)` to read it from a CSS variable.

```html
<pre class="tab-2">&#9;Indented line</pre>
```

### Spacing-based font sizes (4.3.2)

Use `text-[--spacing(5)]` to set `font-size` to five times the theme spacing unit.

```html
<p class="text-[--spacing(5)]">Spacing-based text size</p>
```

### Viewport and font-relative lengths in arbitrary values (2026-11-tailwindcss-release-notes)

Tailwind recognizes units such as `dvmin`, `svi`, `cap`, and `rex` as lengths. For example, `text-[10dvmin]` sets `font-size` without a `length:` type hint.

## Spacing calculations and emitted values

### Spacing calculations in arbitrary values (4.0.0-configuration)

`--spacing()` works inside arbitrary utility values. Use it in `calc()` to adjust a multiple of the theme's spacing unit by a fixed length.

```html
<div class="py-[calc(--spacing(4)-1px)]">Content</div>
```

### Generated CSS for zero and one spacing units (4.3.1)

Spacing utilities such as `m-0` and `left-0` emit the literal `0`. Utilities such as `m-1` and `left-1` emit `var(--spacing)` directly.

### Zero spacing remains a length (4.3.3-update-2)

`--spacing(0)` compiles to `0px` so it can be used as a length in expressions such as `calc(100% - --spacing(0))`.

## Scrollbars and zoom

### Scrollbar width, colors, and gutters (4.3.0)

`scrollbar-auto`, `scrollbar-thin`, and `scrollbar-none` set the scrollbar width. Use `scrollbar-thumb-*` and `scrollbar-track-*` together to set colors, including slash opacity modifiers, and choose `scrollbar-gutter-auto`, `scrollbar-gutter-stable`, or `scrollbar-gutter-both` to control gutter reservation.

```html
<div class="h-20 overflow-y-auto scrollbar-thin scrollbar-thumb-slate-900/60 scrollbar-track-slate-100 scrollbar-gutter-stable">
  <div class="h-40">Scrollable content</div>
</div>
```

### CSS zoom (4.3.0)

A bare number in `zoom-*` is a percentage, so `zoom-125` sets `zoom: 125%`. Use `zoom-[1.1]` for an arbitrary value or `zoom-(--preview-zoom)` for a CSS variable.
