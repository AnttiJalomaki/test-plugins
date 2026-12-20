# Configuration and Theming

## Source paths and exclusions

### Binary filtering in explicit sources
Version boundary: Added in 4.0

An explicit `@source` can register a directory excluded from automatic class detection. Scanning that directory still skips binary file types such as images, videos, and ZIP archives.

```css
@import "tailwindcss";
@source "../node_modules/@my-company/ui-lib";
```

Source: <https://tailwindcss.com/blog/tailwindcss-v4>

### Relative paths in `source()`
Version boundary: Changed in 4.1.18

Tailwind validates a relative path in `source()` from the directory of the stylesheet that contains it.

```css
@import "tailwindcss" source("../src");
```

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.1.18>

### Jujutsu metadata
Version boundary: Changed in 4.2.0

Tailwind ignores `.jj` directories by default when scanning for classes.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.0>

### Environment files in automatic source detection
Version boundary: Changed in 4.2.3

Tailwind ignores `.env` and `.env.*` files by default when scanning for classes.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.3>

### Path matching in `@source` globs
Version boundary: Changed in 4.3.1

Tailwind preserves `@source` glob paths containing symlinks. Globs ending in `**/*` retain their earlier wildcard segments, as in `@source "./packages/*/views/**/*";`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.1>

### Re-including excluded sources
Version boundary: Changed in 4.3.1

A later `@source` directive can re-include files excluded by an earlier `@source not` directive. For example, `@source not "./templates/admin/**";` followed by `@source "./templates/admin/preview.html";` re-includes the preview file.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.1>

### Explicit sources ignored by Git
Version boundary: Changed in 4.3.1

An explicit directive such as `@source "./generated";` scans that directory even when Git ignores it.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.1>

### Sibling paths in source scanning
Version boundary: Changed in 4.3.2

Tailwind excludes unrelated sibling files and directories when scanning an `@source` pattern.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.2>

### Explicit sources in nested folders
Version boundary: Changed in 4.3.3

When an earlier `@source` rule points to a nested file and a later rule points to a file in a parent folder, Tailwind still scans the nested file.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.3>

### Git ignore negations in automatic source detection
Version boundary: Changed in 4.3.4

Automatic source detection respects `.gitignore` negations that re-include paths after a broad exclusion, such as `/*` followed by `!/src/`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.4>

### Watching symlinked sources
Version boundary: Changed in 4.3.4

Watch mode detects edits to symlinked files registered through `@source` even if their real paths are outside the other scanned sources.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.4>

## Inline sources

### Stepped ranges in inline sources
Version boundary: Added in 4.1.0

Tailwind brace-expands `@source inline()` patterns, including nested alternatives and stepped numeric ranges. In this example, `{hover:,}` generates both the hover variant and the base utility for each shade.

```css
@import "tailwindcss";
@source inline("{hover:,}bg-red-{50,{100..900..100},950}");
```

Source: <https://tailwindcss.com/blog/tailwindcss-v4-1#safelist-specific-utilities-with-source-inline>

### Whitespace in inline sources
Version boundary: Changed in 4.2.0

`@source inline()` accepts whitespace around its argument, as in `@source inline( "underline" );`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.0>

## Class detection in templates

### Uppercase letters followed by digits in utility names
Version boundary: Changed in 4.2.0

The scanner recognizes utility names containing an uppercase letter immediately followed by a digit, such as `labelX2`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.0>

### Class detection in Ruby comments
Version boundary: Changed in 4.1.18

Tailwind skips comments in Ruby files during class detection. A class that appears only in a Ruby comment no longer causes Tailwind to generate that utility.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.1.18>

### Ruby word-array delimiters
Version boundary: Changed in 4.3.4

Tailwind extracts class candidates from Ruby `%w` and `%W` literals with angle brackets or custom delimiters, including in Slim and Haml templates. For example, both `%w<flex>` and `%w|flex|` expose the `flex` candidate.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.4>

### Rails strict locals
Version boundary: Changed in 4.2.0

Tailwind can extract classes from Rails strict locals declarations, such as `<%# locals: (classes: "text-sm") %>` in an ERB partial.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.0>

### Dots in classes inside MDX braces
Version boundary: Changed in 4.2.1

Tailwind's scanner recognizes classes containing dots inside curly braces in MDX files, including fractional spacing classes in JSX expressions.

```mdx
<div className={"gap-2.5"}>Content</div>
```

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.1>

### Class detection in Twig attribute methods
Version boundary: Changed in 4.3.1

Tailwind extracts classes from Twig `addClass(…)` and `removeClass(…)` calls, including a literal such as `{{ attributes.addClass('font-bold') }}`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.1>

### Class detection in Template Toolkit files
Version boundary: Changed in 4.3.2

Tailwind detects class names next to Template Toolkit delimiters such as `%]…[%` in `.tt`, `.tt2`, and `.tx` files.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.2>

### Class detection in Maud conditionals
Version boundary: Changed in 4.3.2

Tailwind detects the `text-black` class in conditional Maud syntax such as `p.text-black[condition]`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.2>

## CSS directives and plugins

### Package subpath imports in CSS directives
Version boundary: unversioned, documented as of 2025-01-22

With the CLI, Vite, or PostCSS, `@import`, `@reference`, `@plugin`, and `@config` can resolve subpath imports defined in `package.json`.

```json
{
  "imports": {
    "#app.css": "./src/css/app.css"
  }
}
```

```css
@reference "#app.css";

.title {
  @apply text-2xl;
}
```

Source: <https://tailwindcss.com/docs/functions-and-directives#subpath-imports>

### Plugin configuration type
Version boundary: Added in 4.3.0

`tailwindcss/plugin` exports the `PluginWithConfig` type for plugins that supply configuration.

Source: <https://github.com/tailwindlabs/tailwindcss/releases>

## Custom utilities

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

### Required value expression for functional utilities
Version boundary: Changed in 4.3.0

A functional `@utility` definition must contain a `--value(...)` expression.

Source: <https://github.com/tailwindlabs/tailwindcss/releases>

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

## Theme values and lookups

### Default color palettes
Version boundary: Added in 4.2.0

The default theme includes mauve, olive, mist, and taupe, available in color utilities such as `bg-mist-100` and `text-mauve-900`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.0>

### Case-sensitive JavaScript theme keys
Version boundary: Changed in 4.1.18

Tailwind preserves the original case of theme keys supplied by JavaScript configs and plugins.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.1.18>

### Default ring color in JavaScript configs
Version boundary: Changed in 4.1.18

A JavaScript config can set the default ring color through `ringColor.DEFAULT`.

```js
export default {
  theme: {
    extend: {
      ringColor: { DEFAULT: "#0ea5e9" },
    },
  },
};
```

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

### JavaScript plugin lookups for overlapping theme colors
Version boundary: Changed in 4.3.3

In a JavaScript plugin, `theme('colors.foo')` resolves the color from `--color-foo` even when `--color-foo-bar` also exists.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.3>

### Root theme namespace lookups
Version boundary: Changed in 4.3.4

In JavaScript plugins and config files, a root lookup such as `theme('colors')` returns the full namespace object even when it has a `DEFAULT` key.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.4>

### Suggestions for named opacity modifiers
Version boundary: Changed in 4.3.2

Tailwind uses `--opacity` theme values to suggest named opacity modifiers in class completions.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.2>
