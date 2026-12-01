# Configuration and Theming

## Theme values and JavaScript lookups

### Default color palettes (4.2.0)

The default theme adds mauve, olive, mist, and taupe. Use them with color utilities such as `bg-mist-100` and `text-mauve-900`.

### Placeholder color theme namespace (4.2.3)

Define custom colors for `placeholder-*` utilities with `--placeholder-color-*` theme variables. This definition supplies `placeholder-muted`.

```css
@import "tailwindcss";

@theme {
  --placeholder-color-muted: #64748b;
}
```

### Custom perspective values (4.0.0-configuration)

Define a `--perspective-*` theme variable to generate a matching `perspective-*` utility. This definition makes `perspective-gallery` available for setting the viewing distance of 3D-transformed children.

```css
@import "tailwindcss";

@theme {
  --perspective-gallery: 1200px;
}
```

### Case-sensitive JavaScript theme keys (4.1.18)

Tailwind preserves the case of theme keys supplied by JavaScript configs and plugins. A color key named `brandBlue` can be used as `bg-brandBlue`.

### Default ring color in JavaScript configs (4.1.18)

Set `ringColor.DEFAULT` in a legacy JavaScript config to supply the color used by `ring` without a color utility.

```js
export default {
  theme: {
    extend: {
      ringColor: { DEFAULT: "#0f766e" },
    },
  },
}
```

### Exact color keys in JavaScript plugins (4.3.3-update-2)

When both `--color-foo` and `--color-foo-bar` exist, `theme('colors.foo')` in a JavaScript plugin returns the value of `--color-foo`.

### Root theme namespace lookups (2026-11-tailwindcss-release-notes)

In a JavaScript plugin or config, a root lookup such as `theme('colors')` returns the full namespace object, including its `DEFAULT` entry when present.

### Suggestions for named opacity modifiers (4.3.2)

Tailwind includes `--opacity-*` theme values in suggestions for slash opacity modifiers. This definition makes `text-black/muted` available as a suggestion.

```css
@import "tailwindcss";

@theme {
  --opacity-muted: 60%;
}
```

## Registering and excluding sources

### Relative paths in `source()` (4.1.18)

Tailwind validates a `source()` path relative to the stylesheet that contains it, including when that stylesheet is imported by another file. In `styles/tailwind.css`, this resolves to a `templates` directory alongside `styles`.

```css
@import "tailwindcss" source("../templates");
```

### Explicit sources still filter binary files (4.0.0)

Use `@source` to scan an otherwise ignored dependency for classes. Tailwind still skips binary file types under the registered path.

```css
@import "tailwindcss";
@source "../node_modules/@my-company/ui-lib";
```

### Utility exclusions override source detection (4.1)

Use `@source not inline()` to suppress specific utilities even when they are detected in source files.

```css
@import "tailwindcss";
@source not inline("container");
```

### Whitespace in inline sources (4.2.0)

`@source inline()` accepts whitespace around the quoted argument, as in `@source inline( "underline" );`.

### Explicit sources ignored by Git (4.3.1)

An explicitly registered directory such as `@source "./generated-templates";` is scanned even when Git ignores it.

### Re-including excluded sources (4.3.1)

A later `@source` rule can re-include a file excluded by an earlier `@source not` rule.

```css
@source not "./templates/legacy/**";
@source "./templates/legacy/active.html";
```

### Sibling paths in explicit source scans (4.3.2)

An explicit glob such as `@source "./templates/site/**/*.html";` scopes that registration to matching files under `./templates/site/`. A sibling file or directory needs to be included by another source to contribute classes.

### Recursive source globs with wildcard directories (4.3.1)

A trailing `**/*` keeps earlier wildcard segments in effect. For example, `@source "./packages/*/src/**/*";` limits scanning to files under each matched package's `src` directory.

### Explicit sources in nested and parent directories (4.3.3-update-2)

An earlier `@source` registration for a nested file is still scanned when a later registration points to a file in its parent directory. Both files contribute utility candidates in this example.

```css
@import "tailwindcss";
@source "./templates/admin/panel.html";
@source "./templates/index.html";
```

### Symlinks in source globs (4.3.1)

An explicit `@source` glob can scan through a symlink in its path, as in `@source "./linked-ui/**/*.twig";` when `linked-ui` is a symlink.

## Automatic detection and ignored paths

### Negated Git ignore patterns (2026-11-tailwindcss-release-notes)

Automatic class detection follows allowlists in `.gitignore`. For example, `/*` followed by `!/src/` lets Tailwind scan files under `src/` while ignoring the other root entries.

### Jujutsu metadata (4.2.0)

Automatic class detection skips `.jj` directories by default.

### Environment files in automatic source detection (4.2.3)

Automatic class detection skips `.env` and `.env.*` files by default.

### Class detection in Ruby comments (4.1.18)

Tailwind skips comments when scanning Ruby files. A class name that appears only in a Ruby comment no longer causes its utility to be generated.

### Ruby word-array delimiters (2026-11-tailwindcss-release-notes)

Class detection recognizes Ruby `%w` and `%W` word arrays with angle brackets or custom delimiters, including in Slim and Haml. For example, both `%w<flex>` and `%W|flex|` supply the `flex` candidate.

### Class names with uppercase letters followed by digits (4.2.0)

Automatic detection recognizes classes with an uppercase letter immediately followed by a digit, such as `bg-brandA2` for a configured color named `brandA2`.

### Dots in classes inside MDX braces (4.2.1)

Automatic class detection in MDX now recognizes class names containing dots inside curly braces, including fractional spacing utilities in JSX expressions.

```mdx
<div className={"p-1.5"}>Content</div>
```

### Twig class methods (4.3.1)

Class detection recognizes literal candidates passed to Twig `addClass()` and `removeClass()` calls. For example, `{{ attributes.addClass('font-semibold') }}` registers `font-semibold` as a candidate.

### Template Toolkit class detection (4.3.2)

Tailwind scans `.tt`, `.tt2`, and `.tx` files for classes adjacent to Template Toolkit delimiters.

```html
<h1 class="[% IF featured %]font-bold[% END %]">Headline</h1>
```

### Conditional classes in Maud (4.3.2)

Tailwind detects class shorthand followed by a Maud condition, such as `text-black` in this element.

```rust
p.text-black[condition] { "Text" }
```

## Defining custom utilities

### Escaped custom utility names (4.2.0)

Tailwind accepts CSS escapes in `@utility` names. Use the resulting utility as `tab-wide` in markup.

```css
@utility tab\-wide {
  tab-size: 8;
}
```

### Trailing dashes in functional utility names (4.2.1)

Tailwind again accepts a trailing dash in the name before the `-*` suffix. For example, this definition matches `tab--4`.

```css
@utility tab--* {
  tab-size: --value(integer);
}
```

### Defaults for functional utilities (4.3.0)

Put `--default(...)` inside `--value(...)` or `--modifier(...)` to supply a value when the class suffix or slash modifier is omitted. This definition generates `code-tab` with a tab size of 4 and still accepts classes such as `code-tab-2`.

```css
@utility code-tab-* {
  tab-size: --value(integer, --default(4));
}
```

### Whitespace in functional utility defaults (2026-11-tailwindcss-release-notes)

Multi-token `--default(...)` values in functional `@utility` definitions retain their spaces. For example, `--default(box alphabetic)` supplies the two tokens `box alphabetic`.

### Multiple definitions for a functional utility (4.3.0)

Use separate `@utility` definitions with the same name to handle different value types. Each functional definition needs a `--value(...)` call. Here `tab-stop-2` accepts an integer and `tab-stop-[12px]` accepts a length.

```css
@utility tab-stop-* {
  tab-size: --value(integer);
}
@utility tab-stop-* {
  tab-size: --value([length]);
}
```

## Package subpath aliases

### Package subpath aliases (4.0.0-configuration)

With the CLI, Vite, or PostCSS, `@import`, `@reference`, `@plugin`, and `@config` can resolve `#` aliases from the `imports` field in `package.json`. This lets a CSS module reference the main stylesheet by the same name at any directory depth.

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
  @apply font-bold;
}
```
