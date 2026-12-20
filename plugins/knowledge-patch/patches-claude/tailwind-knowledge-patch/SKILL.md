---
name: tailwind-knowledge-patch
description: Tailwind CSS guidance for upgrades, configuration, class detection, utilities, variants, and build integrations. Load when working with Tailwind CSS 4.x, Tailwind Plus HTML blocks, or Headless UI for React dialogs.
---

# Tailwind knowledge patch

## Reference index

- [Configuration and Theming](references/configuration.md)
- [Integrations and Ecosystem](references/integrations.md)
- [Migration and Compatibility](references/migration.md)
- [Utilities](references/utilities.md)
- [Variants and States](references/variants.md)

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

### Required value expression for functional utilities
Version boundary: Changed in 4.3.0

A functional `@utility` definition must contain a `--value(...)` expression.

Source: <https://github.com/tailwindlabs/tailwindcss/releases>

### Unsupported and empty slash modifiers
Version boundary: Changed in 4.3.4

A modifier that a utility previously ignored now prevents CSS generation, as in `rounded-sm/[5]`, `shadow-sm/foo`, and `stroke-2/50`. Candidates with an empty additional modifier also generate no CSS, as in `bg-red-500/50/` and `group-hover/foo//bar:flex`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.4>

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

### Turbopack setup with CSS modules
Version boundary: Changed in 4.3.5

Omit `as: '*.css'` from the `@tailwindcss/turbopack` setup. That setting breaks CSS modules.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.5>

## Common workflows

- Upgrading from v3. [CSS precedence during configuration migration](references/migration.md#css-precedence-during-configuration-migration) and [File selection during v3 upgrades](references/migration.md#file-selection-during-v3-upgrades).
- Registering sources. [Binary filtering in explicit sources](references/configuration.md#binary-filtering-in-explicit-sources), [Stepped ranges in inline sources](references/configuration.md#stepped-ranges-in-inline-sources), and [Re-including excluded sources](references/configuration.md#re-including-excluded-sources).
- Resolving CSS directive paths. [Package subpath imports in CSS directives](references/configuration.md#package-subpath-imports-in-css-directives) and [Vite aliases in CSS directives](references/integrations.md#vite-aliases-in-css-directives).
- Configuring builds and watch mode. [webpack loader configuration](references/integrations.md#webpack-loader-configuration), [Turbopack loader for Next.js](references/integrations.md#turbopack-loader-for-nextjs), and [Polling in CLI watch mode](references/integrations.md#polling-in-cli-watch-mode).
- Writing utilities and variants. [Defaults for functional utilities](references/utilities.md#defaults-for-functional-utilities), [Stacked and comma-separated variants in CSS](references/variants.md#stacked-and-comma-separated-variants-in-css), and [Scoped variants](references/variants.md#scoped-variants).
- Working with layout. [Safe alignment in flex and grid](references/utilities.md#safe-alignment-in-flex-and-grid), [Logical sizing](references/utilities.md#logical-sizing), and [Size containers](references/utilities.md#size-containers).
