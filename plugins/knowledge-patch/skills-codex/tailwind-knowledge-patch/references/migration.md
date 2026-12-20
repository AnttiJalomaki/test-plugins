# Migration and Compatibility

## Invalid utility syntax and deprecated insets

### Unsupported and empty slash modifiers (2026-11-tailwindcss-release-notes)

Utilities with unsupported or empty extra slash modifiers now emit no CSS. Use `stroke-2` in place of `stroke-2/50` to keep the stroke width, and `bg-red-500/50` in place of `bg-red-500/50/` to keep the background opacity.

### Important arbitrary properties (4.1.18)

Tailwind skips arbitrary property utilities whose values contain a top-level `!`. Put the important modifier outside the brackets, as in `[color:red]!`.

### Logical insets (4.2.0)

Use `inset-s-*` and `inset-e-*` for inline-start and inline-end offsets, and `inset-bs-*` and `inset-be-*` for block-start and block-end offsets. Replace the deprecated `start-*` and `end-*` with `inset-s-*` and `inset-e-*`, respectively.

```html
<div class="relative">
  <span class="absolute inset-be-2 inset-e-2">Status</span>
</div>
```

### Value suffixes for legacy inset utilities (4.3.0-update-2)

The legacy `start-*` and `end-*` utilities require a value suffix to generate CSS.

## Files and ignore rules during upgrades

### Content files in v3 upgrades (4.2.3)

When migrating from v3 to v4, the upgrade tool uses the v3 config’s `content` setting to find files to migrate and skips files ignored by Git.

### Inline styles during v3 upgrades (4.3.0)

The upgrade tool leaves HTML `style` attributes intact when migrating utility classes.

### Ignore rules when upgrading from a subdirectory (4.3.3-update-2)

`@tailwindcss/upgrade` honors ignore rules for files it would rewrite when you run it from a project subdirectory.

## Canonicalizing legacy utilities and variants

### Legacy utility canonicalization (4.2.3)

The canonicalizer rewrites `overflow-ellipsis` to `text-ellipsis` and migrates legacy `start-*` and `end-*` utilities with `full`, `auto`, `px`, or numeric values. It handles negative forms too, for example `-start-4` becomes `-inset-s-4`.

### Canonicalization of arbitrary `:has()` variants (4.3.0)

The canonicalizer rewrites an arbitrary `:has()` variant such as `[&:has(img)]:p-4` to `has-[img]:p-4`.

### Named breakpoints in canonicalization (2026-11-tailwindcss-release-notes)

The canonicalizer replaces arbitrary breakpoint and container query variants with matching theme names. With the default breakpoints, `max-[64rem]:flex` becomes `max-lg:flex`.

## Canonicalizing spacing, dimensions, and shorthands

### Spacing expression canonicalization (4.2.2)

Tailwind's utility canonicalizer rewrites spacing multiplications such as `calc(var(--spacing)*4)` to `--spacing(4)`.

### Large values in sizing utility canonicalization (4.2.2)

Tailwind's utility canonicalizer combines equal width and height utilities even when their bare values exceed the default spacing scale suggestions. For example, `w-1234 h-1234` becomes `size-1234`.

### Preserving an existing size utility during canonicalization (4.2.2-update-2)

Tailwind's utility canonicalizer reduces `w-5 h-5 size-5` to `size-5`, preserving the size utility when the class list also contains matching width and height utilities.

### Shorthand utility canonicalization (4.2.3)

The canonicalizer combines matching arbitrary values into shorthands, for example `px-[1.2rem] py-[1.2rem]` becomes `p-[1.2rem]`. It also merges matching physical sides into axis or all-side shorthands for borders, scroll margins, and scroll padding, and merges matching x/y values for `overflow-*` and `overscroll-*`.

### Theme variables in canonicalized shorthands (2026-11-tailwindcss-release-notes)

Canonicalized shorthands preserve the original theme variable even when another variable has the same default value. For example, `mt-card mb-card` becomes `my-card` when `--spacing-card` and the value for spacing step `4` match.

## Canonicalizing arbitrary values and calculations

### Negative arbitrary value canonicalization (4.2.3)

The canonicalizer moves the minus sign inside the brackets for values such as `-left-[9rem]`, yielding `left-[-9rem]`. It can rewrite a negated CSS variable as a negative utility with the variable shorthand, as in `ml-[calc(-1*var(--width))]` becoming `-ml-(--width)`.

### Canonicalization of arbitrary values (4.3.0)

The canonicalizer preserves significant underscore-encoded whitespace and required spacing around operators in negated arbitrary values. It keeps the original unit when moving a minus sign into the brackets, so `-mt-[20in]` becomes `mt-[-20in]`.

### Parentheses in canonicalized arbitrary values (4.3.0-update-2)

The utility canonicalizer can wrap a subtracted function in parentheses when compacting an arbitrary value. For example, it rewrites `w-[calc(100%---spacing(60))]` to `w-[calc(100%-(--spacing(60)))]`.

### Dimensional zeros in canonicalized calculations (4.3.1)

The canonicalizer preserves units required for valid `calc()` arithmetic, such as the length unit on the zero term in `px-[calc(1rem+0px)]`.

### Large arbitrary lengths in canonicalization (4.3.1)

The canonicalizer keeps large arbitrary lengths such as `left-[99999px]` in bracket notation.

### High-precision division in canonicalization (4.3.1)

The canonicalizer preserves a `calc()` division when folding it would require a high-precision value. For example, `w-[calc(100%/3.5)]` stays as written.

## Canonicalizing typography and colors

### Font size and line-height canonicalization (4.1.18)

Tailwind’s utility canonicalizer can combine a font size and a line-height utility into slash syntax, for example `text-sm leading-6` into `text-sm/6`.

### Letter-spacing canonicalization (4.2.3)

The canonicalizer prefers an equivalent `tracking-*` utility without a leading minus sign, for example `-tracking-tighter` becomes `tracking-wider`.

### Case-insensitive hex color canonicalization (4.3.3-update-2)

The utility canonicalizer matches arbitrary hex colors to theme colors regardless of hex digit case. With the default theme, both `bg-[#fff]` and `bg-[#FFF]` canonicalize to `bg-white`.

### Exact opacity in canonicalized theme colors (2026-11-tailwindcss-release-notes)

When migrating inline `theme()` alpha values, the canonicalizer uses an arbitrary percentage to preserve precision, such as `text-red-500/[12.345%]` for `text-[theme(colors.red.500/.12345)]`. It also uses an arbitrary percentage when a theme token would override the requested alpha, such as `text-red-500/[50%]` when `--opacity-50` is set to `10%`.

## Canonicalization output

### Canonicalize output streams (2026-11-tailwindcss-release-notes)

`tailwindcss canonicalize` sends plugin logs to stderr, so stdout can be piped or redirected as the canonicalization results.

## Browser and generated CSS compatibility

### Older-browser fallbacks (4.1)

Tailwind supplies fallbacks for `oklab` colors in older Safari and for `@property`-dependent utilities such as shadows, transforms, and gradients in older Safari and Firefox. Slash opacity modifiers get inlined color fallbacks, and gradients use the browser's default interpolation when the requested method is unsupported.

### Color fallback rules in keyframes (4.1.18)

Tailwind omits generated `color-mix()` fallback rules inside `@keyframes`.

### Firefox iframe focus outline (4.3.3-update-2)

Preflight preserves Firefox’s native `iframe:focus-visible` outline.

### Achromatic theme colors in polar color mixes (4.3.3-update-2)

Achromatic theme colors such as grays no longer introduce unintended hue shifts when mixed in a polar color space such as `oklch`.

### Windows CJK sans-serif fonts (4.3.3-update-2)

The default sans-serif stack uses explicit platform fonts so Chinese, Japanese, and Korean text on Windows can follow the page’s `lang` attribute.
