---
name: tailwind-knowledge-patch
description: "Tailwind CSS"
---

# Tailwind CSS v4

## Reference index

- [Configuration and Theming](references/configuration.md)
- [Integrations and Ecosystem](references/integrations.md)
- [Migration and Compatibility](references/migration.md)
- [Utilities](references/utilities.md)
- [Variants and States](references/variants.md)

## Breaking changes and deprecations

### Unsupported and empty slash modifiers
Version boundary: Changed in 4.3.4

A modifier that a utility previously ignored now prevents CSS generation, as in `rounded-sm/[5]`, `shadow-sm/foo`, and `stroke-2/50`. Candidates with an empty additional modifier also generate no CSS, as in `bg-red-500/50/` and `group-hover/foo//bar:flex`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.4>

### Top-level exclamation marks in arbitrary properties
Version boundary: Changed in 4.1.18

Tailwind skips arbitrary property utilities with a top-level `!` in the value, such as `[color:red!important]`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.1.18>

### Legacy logical inset names
Version boundary: Deprecated in 4.2.0

Use `inset-s-*` in place of `start-*` and `inset-e-*` in place of `end-*`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.0>

### Bare legacy logical inset utilities
Version boundary: Changed in 4.3.0

The bare legacy inset classes `start` and `end` generate no CSS.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.0>

### Turbopack setup with CSS modules
Version boundary: Changed in 4.3.5

Omit `as: '*.css'` from the `@tailwindcss/turbopack` setup. That setting breaks CSS modules.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.5>

## Common workflows

- [Upgrade a v3 project](references/migration.md#upgrading-from-v3) or [look up class canonicalization](references/migration.md#canonicalizing-classes).
- [Register or exclude sources](references/configuration.md#source-paths-and-exclusions), [safelist classes](references/configuration.md#inline-sources), or [check template scanning](references/configuration.md#class-detection-in-templates).
- [Define a custom utility](references/configuration.md#custom-utilities) or [look up theme configuration](references/configuration.md#theme-values-and-lookups).
- Configure [Vite](references/integrations.md#vite), [webpack, Rspack, or Turbopack](references/integrations.md#webpack-rspack-and-turbopack), [PostCSS](references/integrations.md#postcss), or [the CLI](references/integrations.md#cli).
- [Look up utility syntax](references/utilities.md), [write custom variants](references/variants.md#variants-in-css), or [work with container queries](references/variants.md#container-queries).
