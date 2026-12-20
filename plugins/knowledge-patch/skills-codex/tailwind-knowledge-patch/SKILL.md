---
name: tailwind-knowledge-patch
description: "Tailwind CSS"
---

# Tailwind CSS knowledge patch

Load when upgrading from v3, configuring a v4 build, or checking which release changed a utility, variant, or integration.

## References

- [Migration and Compatibility](references/migration.md) covers v3 upgrades, browser and CSS compatibility, and canonicalization.
- [Configuration and Theming](references/configuration.md) covers source registration, class detection, CSS directives, themes, and plugins.
- [Integrations and Ecosystem](references/integrations.md) covers Vite, webpack, Rspack, Turbopack, PostCSS, the CLI, WASM scanning, Tailwind Plus, and Headless UI.
- [Utilities](references/utilities.md) covers layout, typography, visual styles, arbitrary values, and custom utilities.
- [Variants and States](references/variants.md) covers state and query variants, custom variants, and variants in CSS and plugin base styles.

## Breaking changes and deprecations

### Legacy logical inset names
Version boundary: Deprecated in 4.2.0

Use `inset-s-*` in place of `start-*` and `inset-e-*` in place of `end-*`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.0>

### Bare legacy logical inset utilities
Version boundary: Changed in 4.3.0

The bare legacy inset classes `start` and `end` generate no CSS.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.0>

### Top-level exclamation marks in arbitrary properties
Version boundary: Changed in 4.1.18

Tailwind skips arbitrary property utilities with a top-level `!` in the value, such as `[color:red!important]`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.1.18>

### Placeholder color theme namespace
Version boundary: Changed in 4.2.3

Tailwind now looks up placeholder-specific theme colors under `--placeholder-color-*` for `placeholder-*` utilities. It previously looked under `--background-color-*`.

```css
@import "tailwindcss";

@theme {
  --placeholder-color-muted: #64748b;
}
```

```html
<input class="placeholder-muted" placeholder="Search">
```

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.3>

### Required value expression for functional utilities
Version boundary: Changed in 4.3.0

A functional `@utility` definition must contain a `--value(...)` expression.

Source: <https://github.com/tailwindlabs/tailwindcss/releases>

### Unsupported and empty slash modifiers
Version boundary: Changed in 4.3.4

A modifier that a utility previously ignored now prevents CSS generation, as in `rounded-sm/[5]`, `shadow-sm/foo`, and `stroke-2/50`. Candidates with an empty additional modifier also generate no CSS, as in `bg-red-500/50/` and `group-hover/foo//bar:flex`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.4>

### Turbopack setup with CSS modules
Version boundary: Changed in 4.3.5

Omit `as: '*.css'` from the `@tailwindcss/turbopack` setup. That setting breaks CSS modules.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.5>

## Common workflows

- Upgrade from v3. Check [CSS precedence during configuration migration](references/migration.md#css-precedence-during-configuration-migration) and [file selection during v3 upgrades](references/migration.md#file-selection-during-v3-upgrades).
- Configure class detection. See [binary filtering in explicit sources](references/configuration.md#binary-filtering-in-explicit-sources) and [stepped ranges in inline sources](references/configuration.md#stepped-ranges-in-inline-sources).
- Set up a build. See the [webpack loader configuration](references/integrations.md#webpack-loader-configuration) and the [Vite](references/integrations.md#vite), [PostCSS](references/integrations.md#postcss), and [CLI](references/integrations.md#cli) sections.
- Write custom styles. See [defaults for functional utilities](references/utilities.md#defaults-for-functional-utilities) and [stacked and comma-separated variants in CSS](references/variants.md#stacked-and-comma-separated-variants-in-css).
- [Canonicalize classes](references/migration.md#canonicalize-classes).
