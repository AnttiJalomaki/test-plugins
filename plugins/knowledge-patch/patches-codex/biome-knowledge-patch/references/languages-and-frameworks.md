# Languages and Frameworks

- [JavaScript and TypeScript syntax](#javascript-and-typescript-syntax)
- [JSON parsing and linting](#json-parsing-and-linting)
- [CSS and SCSS parsing and linting](#css-and-scss-parsing-and-linting)
- [GraphQL, Markdown, MDX, and YAML](#graphql-markdown-mdx-and-yaml)
- [HTML and embedded language support](#html-and-embedded-language-support)
- [Astro syntax and binding analysis](#astro-syntax-and-binding-analysis)
- [Svelte syntax and binding analysis](#svelte-syntax-and-binding-analysis)
- [Vue parsing, directives, and bindings](#vue-parsing-directives-and-bindings)

## JavaScript and TypeScript syntax

### JavaScript parser and formatter switches

(2.0-guides) Set `javascript.parser.jsxEverywhere` to `false` to report JSX in `.js` files. Set `javascript.experimentalEmbeddedSnippetsEnabled` to `true` to opt into embedded-language parsing and formatting. `javascript.formatter.operatorLinebreak` defaults to `"after"` for multiline binary expressions, and `"before"` puts the operator at the start of the continuation line.

### JSX in JavaScript editor documents

(1.7-guide) The Biome extension now parses JSX in `.js` documents using the JavaScript language identifier.

### TypeScript resolution-mode attributes

(1.9.0) Biome 1.9.4 accepts a `resolution-mode` attribute in `import()` types and in static `import type` declarations in `.cts` files.

```ts
type T = import("pkg", { with: { "resolution-mode": "require" } }).T;
import type { Other } from "pkg" with { "resolution-mode": "require" };
```

### Mixed type and value imports with attributes

(2026-11-biomejs-biome-release-notes) JavaScript analysis accepts import attributes on statements that combine inline type imports and value imports.

### Empty TypeScript type parameter lists

Biome 1.5.0 parses empty type parameter lists in interfaces and type aliases, such as `interface Foo<> {}` and `type Bar<> = {}`. Enable `noEmptyTypeParameters` to flag them during linting.

## JSON parsing and linting

### Comments and trailing commas by filename

(1.7-guide) Biome recognizes more well-known JSON filenames. Some allow comments only, while others allow both comments and trailing commas.

(1.7.0) Trailing commas are enabled by default in `.jsonc` files. `tsconfig.json` and `.babelrc` permit both comments and trailing commas, while `.eslintrc.json` permits comments only.

(1.9.0) The parser permits comments in `turbo.json`, `jest.config.json`, and `.json` files in `.vscode` and `.zed`. Trailing commas in the editor directories still require explicit opt-in.

(2.4-guide) Biome accepts comments and trailing commas in JSON files under the project's `.cursor/` and the user settings directories `%APPDATA%\Cursor\User\` on Windows, `~/Library/Application Support/Cursor/User/` on macOS, and `~/.config/Cursor/User/` on Linux.

Biome 1.0.0 permits JSON comments in `typescript.json`, `jsconfig.json`, `tslint.json`, `babel.config.json`, `.babelrc.json`, `.ember-cli`, `typedoc.json`, `.eslintrc`, `.jsfmtrc`, `.jshintrc`, `.swcrc`, and `.hintrc` based on the filename.

### JSON lint rules in 2.4.7

(2.4.0) `nursery/noTopLevelLiterals` requires an object or array at the root of a JSON document. `nursery/noEmptyObjectKeys` flags empty property names.

## CSS and SCSS parsing and linting

### CSS tool defaults and language lint switches

(1.9-guide) CSS formatting and linting are enabled by default for standard CSS. Set either `enabled` switch to `false` to opt out of that tool for CSS files.

```json
{ "css": { "formatter": { "enabled": false }, "linter": { "enabled": false } } }
```

Use these stable rule paths when configuring CSS linting.

- `a11y/useGenericFontNames`
- `correctness` rules include `noInvalidDirectionInLinearGradient`, `noInvalidGridAreas`, `noInvalidPositionAtImportRule`, `noUnknownFunction`, `noUnknownMediaFeatureName`, `noUnknownProperty`, `noUnknownUnit`, and `noUnmatchableAnbSelector`.
- `suspicious` rules include `noDuplicateAtImportRules`, `noDuplicateFontNames`, `noDuplicateSelectorsKeyframeBlock`, `noEmptyBlock`, `noImportantInKeyframe`, and `noShorthandPropertyOverrides`.

(1.8.0) CSS formatting and linting are opt-in through `css.formatter.enabled` and `css.linter.enabled`. Use `javascript.linter.enabled` and `json.linter.enabled` to control linting for those file families independently.

```sh
biome check --css-formatter-enabled=true --css-linter-enabled=true .
```

### CSS Modules and Tailwind parsing

(2.0-guides) Enable `css.parser.cssModules` to parse CSS Modules and `css.parser.tailwindDirectives` to parse Tailwind syntax such as `@theme`, `@utility`, and `@apply`. Both default to `false` in the configuration reference.

```json
{ "css": { "parser": { "cssModules": true, "tailwindDirectives": true } } }
```

(2.4-guide) Biome recognizes `*.module.css` as CSS Modules automatically. If all of your CSS Modules use that suffix, you can drop the manual `css.parser.cssModules` setting.

### CSS custom functions

(2.4-guide) The CSS parser and formatter now support `@function` from CSS Mixins Level 1.

```css
@function --transparent(--color <color>, --alpha <number>: 0.5) returns <color> {
  result: oklch(from var(--color) l c h / var(--alpha));
}
```

### CSS scroll-state queries in 2.4.5

(2.4.0) Biome parses and formats `@container scroll-state(...)` queries with named containers and Boolean conditions such as `@container sidebar scroll-state((stuck) or (scrolled: bottom)) { .label { color: red; } }`.

### CSS filter syntax

(2026-09-biomejs-biome-release-notes) The CSS parser accepts legacy Internet Explorer `filter` and `-ms-filter` values such as `alpha(opacity=40)` and `progid:DXImageTransform...`.

### SCSS URL interpolation

(2026-09-biomejs-biome-release-notes) The SCSS parser accepts interpolation in URL values, as in `url(#{$asset})`.

### Known exceptions for CSS names

(2.4-guide) Set `options.ignore` to an array of names on `noUnknownProperty`, `noUnknownFunction`, `noUnknownPseudoClass`, or `noUnknownPseudoElement` to accept names specific to your project.

### CSS class resolution across files

(2.5-guide) `nursery/noUnusedClasses` uses the project graph to flag CSS classes unused in HTML-like or JSX files. `nursery/noUndeclaredClasses` checks `class` and `className` against stylesheets and `<style>` blocks, recognizes `:global()`, and shows the import tree it checked when reporting a missing class.

(2.5) `nursery/noUndeclaredClasses` can follow the files that import a component, including transitive importers. If `App.jsx` imports both `app.css` and `Page.jsx`, and `Page.jsx` imports `Button.jsx`, the rule can resolve a class used in `Button.jsx` to its definition in `app.css`.

(2026-11-biomejs-biome-release-notes) `noUnusedClasses` follows Sass `@use`, `@forward`, and `@import` through partials, index files, and import-only files. For example, a component importing `styles.scss` can use a class from `_card.scss` when `styles.scss` contains `@use "card"`.

### Compatibility and duplicate selectors

(2.4.0) In 2.4.7, `nursery/useBaseline` checks CSS properties, values, at-rules, media conditions, functions, and pseudo-selectors against the configured Web Platform Baseline tier. In 2.4.9, `nursery/noDuplicateSelectors` detects equivalent selector lists in the same at-rule context, including a flat selector and its nested equivalent.

(2026-11-biomejs-biome-release-notes) `noDuplicateSelectors` recognizes reordered compounds such as `.c:is(.a .b)` and `:is(.a .b).c` as equivalent. It also detects repeated attribute selectors with percentage strings such as `[data-progress="50%"]`.

### Declaration blocks and shorthand overrides

(2026-09-biomejs-biome-release-notes) `noDuplicateProperties` treats declarations inside a nested block at-rule separately from declarations in its parent. `noShorthandPropertyOverrides` compares declarations within each block, including `@keyframes` and `@page` blocks, and skips `@supports` feature queries.

(2026-10-biomejs-biome-release-notes) `noShorthandPropertyOverrides` recognizes logical borders, corner shapes, and the `position-try`, `text-box`, and `transition-behavior` override relationships.

### Selector specificity

(2026-09-biomejs-biome-release-notes) `style/noDescendingSpecificity` can flag a selector that follows a more specific selector with the same tail, even when a less specific selector with that tail appeared earlier.

(2026-10-biomejs-biome-release-notes) `noDescendingSpecificity` compares the resolved targets of nested selectors, so it can match a nested selector against its explicit equivalent. It emits one diagnostic when a parent selector list expands the same nested selector more than once.

### SCSS nested property names

(2026-10-biomejs-biome-release-notes) `noUnknownProperty` checks the emitted CSS name of a nested SCSS property. It accepts `border: { radius: 4px; }` as `border-radius` and flags `font: { color: red; }` as `font-color`.

### Minimum CSS timing

(2026-10-biomejs-biome-release-notes) `nursery/noShortTimeValues` flags animation and transition times below `options.minimum` in milliseconds. It starts reporting once you set `minimum`.

```json
{ "linter": { "rules": { "nursery": {
  "noShortTimeValues": { "level": "warn", "options": { "minimum": 100 } }
} } } }
```

### CSS layers nested under the same name

(2026-10-biomejs-biome-release-notes) `nursery/noSelfNestedLayer` flags `@layer components` inside another `@layer components` because the inner declaration creates `components.components`.

### CSS color lightness notation

(2026-10-biomejs-biome-release-notes) `nursery/useConsistentLightnessNotation` defaults to percentages for the lightness of `lab()`, `lch()`, `oklab()`, and `oklch()`, so it can fix `oklch(0.85 0.17 88)` to `oklch(85% 0.17 88)`. Use the rule's `notation` option to enforce numeric lightness.

## GraphQL, Markdown, MDX, and YAML

### GraphQL tooling defaults

(1.9-guide) GraphQL files are formatted and linted by default. The GraphQL linter offers `nursery/noDuplicateFields` and `nursery/useDeprecatedReason`. Opt out of each tool independently in the configuration.

```json
{ "graphql": { "formatter": { "enabled": false }, "linter": { "enabled": false } } }
```

### GraphQL executable descriptions and fragment variables

(2026-10-biomejs-biome-release-notes) The GraphQL parser and formatter handle executable descriptions such as `"Description" query { field }` and legacy fragment variables.

### MDX support

(2026-11-biomejs-biome-release-notes) MDX parsing, formatting, and linting are available with the `lang_mdx` feature, including parsing embedded JavaScript snippets.

### Markdown single top-level heading

(2026-09-biomejs-biome-release-notes) Biome ports Markdownlint's MD025 check for a single top-level heading.

### Markdown formatting and frontmatter

(2026-10-biomejs-biome-release-notes) With `markdown.parser.frontmatter` and `markdown.formatter.formatEmbeds` enabled, formatting a fenced Markdown block preserves its frontmatter verbatim, including YAML indentation.

(2026-10-biomejs-biome-release-notes) The formatter preserves a blank line before a list following a paragraph, blockquote, or table, including ordered lists that start above `1`. It preserves deep list nesting and keeps text after an empty quote line within its blockquote when `proseWrap` is `"always"` or `"never"`.

(2026-11-biomejs-biome-release-notes) The Markdown formatter uses `indentWidth` for continuation paragraphs and nested lists inside list items. Blockquotes, HTML blocks, and lists inside blockquotes keep their existing alignment.

### Boolean YAML keys

(2026-10-biomejs-biome-release-notes) `nursery/noYamlBooleanKeys` reports a boolean key such as `true: enabled`. Quote the key as `"true": enabled` to make it a string.

## HTML and embedded language support

### HTML and component support switches

(2.0-guides) `html.formatter.enabled` is opt-in. Set `html.experimentalFullSupportEnabled` for parsing, formatting, and linting Vue, Svelte, and Astro components, including embedded languages. With the switch off, analysis extracts only the JavaScript or TypeScript. `html.parser.interpolation` opts plain HTML into recognizing `{{ expression }}`.

`html.formatter.whitespaceSensitivity` defaults to `"css"`, which preserves significant spaces in elements that browsers display inline by default. Use `"strict"` to treat spaces as significant in every element or `"ignore"` to allow changes throughout. `html.formatter.selfCloseVoidElements` accepts `"always"` to add a slash to HTML void elements or `"never"` to remove it.

```json
{
  "html": {
    "experimentalFullSupportEnabled": true,
    "parser": { "interpolation": true },
    "formatter": { "enabled": true, "whitespaceSensitivity": "strict" }
  }
}
```

(2.0.0) The 2.0 launch formatter is limited to markup in `.html` files, leaving embedded JavaScript and CSS untouched. The HTML formatter supports `html.formatter.attributePosition` and `html.formatter.bracketSameLine`.

(2.3.0) Experimental component support still has gaps in framework-specific syntax, including Svelte control-flow syntax and Astro JSX-like syntax.

### Embedded formatting and indentation

(2.3.0) Scripts and styles in Vue, Svelte, and Astro components use their language-specific formatter settings. For example, setting `javascript.formatter.quoteStyle` to `"double"` and `css.formatter.quoteStyle` to `"single"` can produce both quote styles in one component.

(2.3.0) Set `html.formatter.indentScriptAndStyle` to `true` to indent embedded script and style contents, including Astro frontmatter. It defaults to `false`.

```json
{
  "html": {
    "experimentalFullSupportEnabled": true,
    "formatter": { "enabled": true, "indentScriptAndStyle": true }
  }
}
```

### Embedded JavaScript template languages

(2.4-guide) With `javascript.experimentalEmbeddedSnippetsEnabled` enabled, Biome now formats and lints CSS-in-JS templates such as `styled.div` from styled-components and Emotion, and GraphQL templates tagged with `gql` from `graphql-tag`.

**Relay GraphQL templates in 2.4.5** (2.4.0) With `javascript.experimentalEmbeddedSnippetsEnabled`, Biome recognizes embedded GraphQL in templates tagged with `graphql` from `react-relay`.

### Component style syntax

(2.4-guide) With `html.experimentalFullSupportEnabled` enabled, Biome parses `:global` and `:local` in `<style>` blocks in `.astro`, `.svelte`, and `.vue` files. Vue component style blocks also accept `:slotted()`, `:deep()`, and `v-bind()`.

### HTML accessibility rules

(2.4-guide) HTML linting now supports `noAutofocus`, `noPositiveTabindex`, `useAltText`, `useAnchorContent`, `useMediaCaption`, `useHtmlLang`, `useValidLang`, `useValidAriaRole`, `useAriaPropsForRole`, `useButtonType`, `noAccessKey`, `noDistractingElements`, `noSvgWithoutTitle`, `noRedundantAlt`, and `useIframeTitle`. These rules also apply to Vue, Svelte, and Astro templates with full component support enabled.

### Literal braces in HTML

(2026-09-biomejs-biome-release-notes) In plain HTML, Biome preserves double-curly text such as `<p>{{ placeholder }}</p>` as literal text without an unsupported-expression diagnostic.

### Attributes, whitespace, and preserved embedded content

(2026-11-biomejs-biome-release-notes) The HTML-family formatter collapses whitespace in static `class` attributes and formats parseable `style` attributes as inline CSS. Component props, dynamic Astro values, and invalid CSS keep their existing formatting behavior.

```html
<div class="card selected" style="color: red; font-size: 10px;"></div>
```

(2026-11-biomejs-biome-release-notes) The HTML and SVG parsers decode quote character references in inline CSS, so a value such as `style="font-family: &quot;Rotis Sans&quot;"` parses as a quoted font name.

(2026-11-biomejs-biome-release-notes) The formatter keeps touching whitespace-sensitive siblings adjacent, including elements next to text expressions and Svelte blocks or tags. For example, it preserves the lack of rendered spaces around the loop in `Total:{#each items as item}<b>{item}</b>{/each}.`.

(2026-11-biomejs-biome-release-notes) Biome preserves the contents of unsupported `<script>` and `<style>` blocks, including custom `lang` and `type` values such as `lang="less"` or `lang="coffee"`. Malformed Astro frontmatter, expressions, scripts, and styles also retain their source text while the surrounding markup is formatted.

### File input accept values

(2026-09-biomejs-biome-release-notes) `nursery/noInvalidFileInputAccept` checks literal `accept` values on file inputs in JSX and HTML and normalizes common mistakes such as `<input type="file" accept="image/jpg" />`.

### SVG formatting and parsing

(2.5-guide) The formatter and linter now process `.svg` files.

(2.5.1) The SVG parser now accepts processing instructions and XML declarations such as `<?xml version="1.0" encoding="UTF-8"?>`.

### Framework template binding analysis

(2.4-guide) With `html.experimentalFullSupportEnabled` enabled, `noUnusedVariables` recognizes references from Svelte templates to bindings declared in script blocks. Analysis improvements for Vue and Svelte also allow removing the overrides used to work around false positives from `noUnusedVariables`, `useConst`, `useImportType`, and `noUnusedImports`.

(1.8.0) Analysis treats `Astro` as a global in `.astro` files and recognizes compiler macros in `.vue` files, including `withDefaults` starting in 1.8.2. Vue single-file components accept `<script lang="tsx">`.

## Astro syntax and binding analysis

### Astro directives and expression syntax

**Astro directive parsing in 2.4.3** (2.4.0) The HTML parser recognizes Astro's `client:`, `set:`, `class:`, `is:`, and `server:` directives, so it can format tags such as `<Widget client:load />`.

(2026-09-biomejs-biome-release-notes) Astro attribute expressions accept JSX and TypeScript. Markup nested in expressions accepts colons and dots in attribute names, unquoted and template-literal attribute values, HTML comments, and text containing bare `>` or quotes. Children of `is:raw`, `<script>`, and `<style>` are read as text.

```astro
<Component icon={<Icon />} count={total as number} />
{show && <div><!-- note -->it's a > b</div>}
{show && <style>a { color: red }</style>}
```

(2.5.3) The parser now recognizes shorthand attributes on elements inside Astro expressions, such as `{show && <input {name} />}`.

### Astro binding scopes

(2026-11-biomejs-biome-release-notes) `noUndeclaredVariables` uses Astro server and client scopes, `define:vars`, and separate type and value namespaces. Template references count toward usage across frontmatter and markup, while write-only template references still count as unused. `useImportType` distinguishes template type and value uses, and `useConst` and `noVar` account for template writes.

### JSX rule domains in Astro

(2026-11-biomejs-biome-release-notes) React, React Native, and Next.js rules that depend on framework-specific JSX behavior skip Astro template expressions, so those domains can stay enabled in mixed-framework projects.

### Astro style variables

(2026-11-biomejs-biome-release-notes) `noUndeclaredCustomProperties` recognizes keys supplied through Astro's `<style define:vars>` as declarations and withholds diagnostics when dynamic keys could supply the custom property.

### Astro component frontmatter exports

(2026-11-biomejs-biome-release-notes) `nursery/noAstroComponentDefaultExport` flags runtime default exports in Astro component frontmatter and allows named and type-only exports.

## Svelte syntax and binding analysis

### Svelte reactive statements in 1.7.3

(1.7.0) `noUnusedLabels` and `noConfusingLabels` recognize `$:` reactive blocks inside Svelte components.

### Svelte comments inside tags

**Svelte comments inside tags in 2.4.5** (2.4.0) The Svelte parser accepts JavaScript line and block comments between attributes.

```svelte
<button
  // This button closes the dialog.
  type="button"
>Close</button>
```

(2026-09-biomejs-biome-release-notes) An HTML comment between attributes inside a Svelte tag is now a parse error. Place the comment outside the opening tag.

### Svelte binding usage

(2.5.1) `noUnusedVariables` counts references in `{@html expression}` blocks as uses of their bindings.

(2.5.3) `noUnusedVariables` counts a template reference to `$store` as a use of the underlying `store` binding. It also accepts `$bindable()` props that are only written to in the script block.

### Svelte event dispatcher types

(2026-10-biomejs-biome-release-notes) `nursery/useSvelteEventDispatcherTypes` requires an event type on `createEventDispatcher()` calls in TypeScript Svelte components, as in `createEventDispatcher<{ save: string }>()`.

### Svelte snippets with type parameters

(2026-11-biomejs-biome-release-notes) Biome parses and formats Svelte snippet signatures with type parameters, such as `{#snippet row<T extends string>(item: T)}`.

## Vue parsing, directives, and bindings

### Vue generic components

(1.7.0) Biome can analyze generic TypeScript script blocks in Vue single-file components. Vue and Svelte script blocks also work with CRLF line endings.

```vue
<script setup lang="ts" generic="T">
defineProps<{ items: T[] }>();
</script>
```

### Vue syntax in HTML files

(2.5-guide) Enable `html.parser.vue` to parse Vue template syntax in regular `.html` files.

```json
{ "html": { "parser": { "vue": true } } }
```

### Vue expression syntax and refs as operands

(2.4.0) From 2.4.4, `noAssignInExpressions` allows assignments in Vue event handlers such as `@click="counter += 1"`. From 2.4.9, bindings such as `:class="{ active: selected }"` parse as expressions.

In 2.4.5, `nursery/noVueRefAsOperand` flags operations such as `count++` or `if (ready)` on Vue refs where `count.value` or `ready.value` is needed. `nursery/useVueScopedStyles` requires Vue single-file component style blocks to use `scoped` or `module`.

(2.5.3) `useVueValidVOn` accepts `.stop` and `.prevent` without a handler expression. It also accepts the object form of `v-on` without an event argument.

```vue
<template>
  <div @click.stop></div>
  <div v-on="$listeners"></div>
</template>
```

(2026-10-biomejs-biome-release-notes) Biome parses, formats, and lints destructuring defaults such as `v-for="{ value = fallback() } in rows"` as JavaScript expressions.

### Vue prop-derived bindings

(2026-09-biomejs-biome-release-notes) `noVueDuplicateKeys` exempts a `<script setup>` variable whose initializer references `props`. For example, `const foo = toRef(props, "foo")` can share a name with the `foo` prop.

### Vue conditional branches on loop elements

(2026-10-biomejs-biome-release-notes) `noVueVIfWithVFor` now also reports `v-else-if` and `v-else` when they share an element with `v-for`.

### Unreachable Vue conditional branches

(2026-11-biomejs-biome-release-notes) `nursery/noVueDuplicateVElseIf` flags a `v-else-if` condition covered by an earlier branch in the same chain, for example `v-else-if="a"` after `v-if="a || b"`.

### Negated Vue conditions with an else branch

(2026-11-biomejs-biome-release-notes) `nursery/noVueNegationElse` reports a negated `v-if` or `v-else-if` followed by `v-else`. Its fix removes the negation and swaps the two branches.

### Template refs and ref types

(2026-10-biomejs-biome-release-notes) With `html.experimentalFullSupportEnabled: true`, `nursery/noVueUnusedRefs` reports unused template refs. It recognizes usages through `$refs`, `useTemplateRef()`, and same-named variables in `<script setup>`.

(2026-10-biomejs-biome-release-notes) `nursery/useVueTemplateRef` requires `useTemplateRef()` for template element refs in `<script setup>` where a component uses `ref()` or `shallowRef()`. For `<input ref="input" />`, declare `const input = useTemplateRef("input")`.

(2026-10-biomejs-biome-release-notes) `nursery/useVueTypedRef` requires a type argument on TypeScript `ref()` and `shallowRef()` calls whose initializer is missing, `null`, or `undefined`, as in `ref<number | null>(null)`.

### Props and setup macros

(2026-10-biomejs-biome-release-notes) `nursery/useVueTypedProps` flags untyped props in the `props` option, `defineProps()`, and `defineModel()`.

(2026-10-biomejs-biome-release-notes) `nursery/useVueDefinePropsDestructuring` requires destructuring the result of `defineProps()` and flags `withDefaults()` in `<script setup>`. Set defaults directly in the pattern, as in `const { title = "Untitled" } = defineProps<{ title?: string }>()`.

(2026-10-biomejs-biome-release-notes) `nursery/useVueDefineOptions` flags the default export of a plain `<script>` in a component that also has `<script setup>`. Set the options in setup with `defineOptions({ name: "MyComponent" })`.

(2026-10-biomejs-biome-release-notes) `nursery/useVueValidDefineProps` flags a second `defineProps()` call and arguments that use variables declared in `<script setup>`.

(2026-10-biomejs-biome-release-notes) `nursery/useVueValidDefineEmits` flags invalid macro calls in `<script setup>`, including `defineEmits<(e: "notify") => void>(["submit"])`, which combines a type declaration with a runtime argument.

### Two-way bindings

(2026-10-biomejs-biome-release-notes) `nursery/useVueVModel` flags a prop binding paired with an `update:` listener that only assigns back to the bound value. For example, use `<MyComponent v-model:title="title" />` for the `:title` and `@update:title` pair.

(2026-10-biomejs-biome-release-notes) `nursery/useVueValidVModel` flags file inputs, unsupported elements, arguments and unknown modifiers on native elements, and missing or nonassignable values such as `v-model="foo + bar"`.

### Directive validation

(2026-10-biomejs-biome-release-notes) `nursery/useVueValidVMemo` requires an array value and flags arguments, modifiers, and directives inside a `v-for` element.

(2026-10-biomejs-biome-release-notes) `nursery/useVueValidVIs` requires a value and a native HTML element, and flags directive arguments and modifiers.

(2026-10-biomejs-biome-release-notes) `nursery/useVueValidVShow` requires a value and flags arguments, modifiers, and use on `<template>`.

(2026-10-biomejs-biome-release-notes) `nursery/useVueValidVSlot` flags malformed or misplaced slots and multiple `<template #header>` declarations for the same component slot.

### Vue watchers after `await`

(2026-10-biomejs-biome-release-notes) `nursery/noVueWatchAfterAwait` flags watchers created after `await` in `setup()`. It allows a watcher whose stop function is stored so it can be stopped explicitly.

### Vue listeners with overlapping modifiers

(2026-10-biomejs-biome-release-notes) `nursery/useVueVOnExact` requires `.exact` on a listener when another listener for the same event on that element needs more modifier keys, as in `<button @click.exact="select" @click.ctrl="open"></button>`.

### Vue slot arguments in render functions

(2026-10-biomejs-biome-release-notes) `nursery/noVueMultipleSlotArgs` flags calls such as `this.$slots.default(item, index)` because a slot defined in a template receives only the first argument. Pass a single object with the slot props.

### Vue text and HTML directives on components

(2026-10-biomejs-biome-release-notes) `nursery/noVueVTextVHtmlOnComponent` flags `v-text` and `v-html` on components because they replace the contents of the component's root element. Use slot content to supply content to the component.

### Deprecated Vue APIs

(2026-09-biomejs-biome-release-notes) `nursery/noVueDeprecatedScopedSlots` flags `$scopedSlots` references in Vue templates and component objects. It offers an unsafe fix to use `$slots`.

(2026-10-biomejs-biome-release-notes) `nursery/noVueDeprecatedDeleteSet` flags calls to `$set`, `$delete`, `Vue.set`, `Vue.delete`, and `set` or `del` imported from `vue`.

(2026-10-biomejs-biome-release-notes) `nursery/noVueDeprecatedListeners` flags references to the removed `$listeners` API in templates and component objects.
