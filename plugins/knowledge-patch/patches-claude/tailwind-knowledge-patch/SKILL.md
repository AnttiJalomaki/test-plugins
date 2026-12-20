---
name: tailwind-knowledge-patch
description: Tailwind CSS v4 rules for upgrades, configuration, utilities, variants, and build integrations. Load when upgrading from v3 or working with these features in v4.
---

# Tailwind CSS

## Reference index

- [Configuration and Theming](references/configuration.md)
- [Integrations and Ecosystem](references/integrations.md)
- [Migration and Compatibility](references/migration.md)
- [Utilities](references/utilities.md)
- [Variants and States](references/variants.md)

## Breaking changes and deprecations

- Logical inset classes. [Legacy logical inset names](references/migration.md#legacy-logical-inset-names) and [bare legacy logical inset utilities](references/migration.md#bare-legacy-logical-inset-utilities).
- Custom utilities and modifiers. [Required value expression for functional utilities](references/configuration.md#required-value-expression-for-functional-utilities), [top-level exclamation marks in arbitrary properties](references/utilities.md#top-level-exclamation-marks-in-arbitrary-properties), and [unsupported and empty slash modifiers](references/utilities.md#unsupported-and-empty-slash-modifiers).
- Theme namespaces. [Placeholder color theme namespace](references/configuration.md#placeholder-color-theme-namespace).
- Build integrations. [Turbopack setup with CSS modules](references/integrations.md#turbopack-setup-with-css-modules).

## Common workflows

- Upgrade from v3. See [file selection during v3 upgrades](references/migration.md#file-selection-during-v3-upgrades), [CSS precedence during configuration migration](references/migration.md#css-precedence-during-configuration-migration), and [ignores when upgrading from a subdirectory](references/migration.md#ignored-files-when-upgrading-from-a-subdirectory).
- Register classes and source paths. See [stepped ranges in inline sources](references/configuration.md#stepped-ranges-in-inline-sources), [re-including excluded sources](references/configuration.md#re-including-excluded-sources), and [class detection in templates and source files](references/configuration.md#class-detection-in-templates-and-source-files).
- Configure a build or watch session. See [webpack loader configuration](references/integrations.md#webpack-loader-configuration), [Vite directive resolution](references/integrations.md#vite-directive-resolution), [PostCSS import resolution](references/integrations.md#postcss-import-resolution-without-from), and [polling in CLI watch mode](references/integrations.md#polling-in-cli-watch-mode).
- Define utilities and variants. See [defaults for functional utilities](references/configuration.md#defaults-for-functional-utilities), [stacked and comma-separated variants in CSS](references/variants.md#stacked-and-comma-separated-variants-in-css), and [scoped variants](references/variants.md#scoped-variants).
- Build layouts and visual effects. See [logical sizing](references/utilities.md#logical-sizing), [safe alignment in flex and grid](references/utilities.md#safe-alignment-in-flex-and-grid), [size containers](references/variants.md#size-containers), and [composable gradient masks](references/utilities.md#composable-gradient-masks).
- Canonicalize classes. See [canonicalizing utility classes](references/migration.md#canonicalizing-utility-classes), [canonicalizing arbitrary values and spacing expressions](references/migration.md#canonicalizing-arbitrary-values-and-spacing-expressions), and [canonicalizing variants and theme values](references/migration.md#canonicalizing-variants-and-theme-values).
