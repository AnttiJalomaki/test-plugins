# Migration and Compatibility

## Deprecated logical inset names

### Legacy logical inset names
Version boundary: Deprecated in 4.2.0

Use `inset-s-*` in place of `start-*` and `inset-e-*` in place of `end-*`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.0>

### Bare legacy logical inset utilities
Version boundary: Changed in 4.3.0

The bare legacy inset classes `start` and `end` generate no CSS.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.0>

## Upgrading from v3

### CSS precedence during configuration migration
Version boundary: unversioned, documented as of 2025-01-22

You can use `@config` and `@plugin` alongside CSS-driven directives such as `@theme` and `@utility` during migration. Tailwind merges CSS definitions with those from legacy configs, presets, and plugins where possible and gives CSS precedence otherwise.

Source: <https://tailwindcss.com/docs/functions-and-directives#compatibility>

### Legacy config keys in the upgrade tool
Version boundary: Changed in 4.1.18

The upgrade tool can process JavaScript configs that contain the `future` or `experimental` keys.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.1.18>

### File selection during v3 upgrades
Version boundary: Changed in 4.2.3

The v3-to-v4 upgrade tool uses the v3 configuration’s `content` field to select files for migration. It never migrates files ignored by Git, even when they match `content`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.3>

### Inline styles during v3 upgrades
Version boundary: Changed in 4.3.0

The v3 upgrade tool leaves inline `style` attributes intact, including declarations such as `style="flex-grow: 1"`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases>

### Ignored files when upgrading from a subdirectory
Version boundary: Changed in 4.3.3

When you run `@tailwindcss/upgrade` from a subdirectory, the upgrader now leaves Git-ignored files untouched.

Source: <https://github.com/tailwindlabs/tailwindcss/releases>

## Canonicalizing utility classes

### Canonicalize output streams
Version boundary: Changed in 4.3.4

`tailwindcss canonicalize` sends plugin logs to stderr and writes its results to stdout.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.4>

### Font size and line-height canonicalization
Version boundary: Changed in 4.1.18

Tailwind can canonicalize a font-size class and a line-height class into one class with a slash modifier, such as `text-lg leading-8` into `text-lg/8`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.1.18>

### Size canonicalization beyond the default spacing scale
Version boundary: Changed in 4.2.2

Tailwind can combine matching width and height utilities into a single size utility even for bare values beyond the default spacing scale suggestions. For example, it canonicalizes `w-1234 h-1234` to `size-1234`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.2>

### Size canonicalization with overlapping utilities
Version boundary: Changed in 4.2.2

Tailwind canonicalizes `w-5 h-5 size-5` to `size-5`, preserving the size when the width and height utilities are redundant.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.2>

### Shorthand utility canonicalization
Version boundary: Changed in 4.2.3

Tailwind can combine matching arbitrary values into a shorthand, as in `px-[1.2rem] py-[1.2rem]` → `p-[1.2rem]`. Matching side utilities can also collapse into `border-x-*`, `border-y-*`, or `border-*`, into the equivalent `scroll-m*` and `scroll-p*` shorthands, or from `overflow-x-*` and `overflow-y-*` into `overflow-*` and from `overscroll-x-*` and `overscroll-y-*` into `overscroll-*`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.3>

### Letter-spacing canonicalization
Version boundary: Changed in 4.2.3

Tailwind prefers a non-negative `tracking-*` utility when an equivalent exists, so `-tracking-tighter` canonicalizes to `tracking-wider`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.3>

### Legacy utility canonicalization
Version boundary: Changed in 4.2.3

The canonicalizer rewrites `overflow-ellipsis` to `text-ellipsis`. Its logical inset rewrites now cover `full`, `auto`, `px`, and numeric suffixes, including negative forms such as `-end-2` → `-inset-e-2`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.3>

## Canonicalizing arbitrary values and spacing expressions

### Spacing expression canonicalization
Version boundary: Changed in 4.2.2

Tailwind canonicalizes expressions such as `calc(var(--spacing)*4)` to `--spacing(4)`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.2>

### Negative arbitrary value canonicalization
Version boundary: Changed in 4.2.3

Tailwind canonicalizes `-left-[9rem]` to `left-[-9rem]`. It can also pull the sign outside a variable-based arbitrary value, as in `ml-[calc(-1*var(--width))]` → `-ml-(--width)`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.3>

### Canonicalization of arbitrary values
Version boundary: Changed in 4.3.0

The canonicalizer preserves original units, as in `-mt-[20in]` → `mt-[-20in]`. It preserves significant `_` whitespace and keeps required whitespace around operators in negated arbitrary values such as `-left-[(var(--a)+var(--b))]`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases>

### Parentheses in canonicalized arbitrary values
Version boundary: Changed in 4.3.0

The canonicalizer adds parentheses when removing whitespace from an arbitrary value would hurt readability. For example, `w-[calc(100%---spacing(60))]` becomes `w-[calc(100%-(--spacing(60)))]`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.0>

### Canonicalization of `calc()` expressions
Version boundary: Changed in 4.3.1

The canonicalizer avoids invalid rewrites such as dropping the unit from `0px` in `px-[calc(1rem+0px)]`. It keeps a division such as `w-[calc(100%/3.5)]` intact when folding it would require high precision.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.1>

### Canonicalization of large arbitrary lengths
Version boundary: Changed in 4.3.1

The canonicalizer avoids suggesting large spacing-scale values for arbitrary lengths, for example preserving `left-[99999px]` without suggesting `left-24999.75`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.1>

### Case-insensitive hex color canonicalization
Version boundary: Changed in 4.3.3

The canonicalizer matches arbitrary hex colors to theme colors regardless of letter case. For example, both `bg-[#fff]` and `bg-[#FFF]` become `bg-white`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.3>

## Canonicalizing variants and theme values

### Canonicalization of arbitrary `:has()` variants
Version boundary: Changed in 4.3.0

The canonicalizer rewrites `[&:has(...)]` to `has-[...]`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases>

### Named breakpoints in canonicalization
Version boundary: Changed in 4.3.4

The canonicalizer rewrites arbitrary breakpoint and container query variants when a named equivalent exists. With the default breakpoints, `max-[64rem]:flex` becomes `max-lg:flex`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.4>

### Exact opacity in canonicalized theme colors
Version boundary: Changed in 4.3.4

When migrating inline `theme(…)` color values, the canonicalizer uses an arbitrary percentage modifier to preserve alphas with more than two decimal places. For example, `theme(colors.red.500/.12345)` becomes `text-red-500/[12.345%]`, and `theme(colors.red.500/50%)` becomes `text-red-500/[50%]` when `--opacity-50: 10%` would change the opacity.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.4>

### Theme variables in canonicalized shorthands
Version boundary: Changed in 4.3.4

Collapsing utilities preserves their theme variable references even when distinct variables have the same default value, including CSS-wide keywords such as `unset`. For example, `mt-card mb-card` becomes `my-card` even if `my-4` has the same default value.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.4>

## Browser and CSS processing compatibility

### Older-browser fallbacks
Version boundary: Changed in 4.1

Older Safari versions can render `oklab` colors, and older Safari and Firefox versions can render effects that rely on `@property`, such as shadows, transforms, and gradients. Tailwind still targets modern browsers such as Safari 16.4 and newer, with inlined fallbacks for colors with opacity modifiers and browser-default interpolation when the requested gradient interpolation is unsupported.

Source: <https://tailwindcss.com/blog/tailwindcss-v4-1>

### Color-mix fallbacks in keyframes
Version boundary: Changed in 4.1.18

Tailwind no longer emits `color-mix()` fallback rules inside `@keyframes`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.1.18>

### CSS mixin compatibility
Version boundary: Changed in 4.3.1

Tailwind supports using `@apply` in stylesheets that use CSS mixins.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.1>

### CSS optimization with `@position-try`
Version boundary: Changed in 4.3.2

Tailwind no longer emits an unknown at-rule warning for `@position-try` when optimizing CSS.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.2>

### Firefox focus outlines for iframes
Version boundary: Changed in 4.3.3

With Preflight enabled, Firefox retains its native focus outline for iframes matching `:focus-visible`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.3>

### CSS nesting without Lightning CSS
Version boundary: Changed in 4.3.3

Tailwind handles CSS nesting even without Lightning CSS, including in `@tailwindcss/browser` and Tailwind Play.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.3>

### Mixing achromatic theme colors
Version boundary: Changed in 4.3.3

Achromatic theme colors no longer cause hue shifts when mixed in polar color spaces such as `oklch`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.3>

### Language-aware CJK font selection on Windows
Version boundary: Changed in 4.3.3

Tailwind uses explicit platform fonts in place of `system-ui` and `ui-sans-serif` so CJK text respects the page's `lang` attribute on Windows.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.3>
