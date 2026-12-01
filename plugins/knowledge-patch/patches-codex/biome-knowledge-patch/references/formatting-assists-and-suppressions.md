# Formatting, Assists, and Suppressions

- [Formatter layout controls](#formatter-layout-controls)
- [Assists and sorting](#assists-and-sorting)
- [Suppressions and byte order marks](#suppressions-and-byte-order-marks)

## Formatter layout controls

### Array and object expansion

(2.0-guides) Set `formatter.expand` globally or use `javascript.formatter.expand` or `json.formatter.expand`. With `"auto"`, a newline before the first object property keeps the object multiline, and an array stays on one line if it fits. `"always"` expands arrays and objects, and `"never"` keeps them on one line when they fit. `package.json` uses `"always"` by default.

```json
{ "json": { "formatter": { "expand": "never" } } }
```

### Delimiter spacing

(2.5-guide) Set `formatter.delimiterSpacing` to `true` to add spaces inside supported delimiters in JavaScript, CSS, JSON, and GraphQL. Which delimiters are affected depends on the language. In JavaScript, for example, `f(x)` becomes `f( x )` and `[1, 2]` becomes `[ 1, 2 ]`.

```json
{ "formatter": { "delimiterSpacing": true } }
```

### Trailing newline control

(2.4-guide) Set `formatter.trailingNewline` to `false` to remove the final newline from formatted files. The default is `true`. Language-specific settings such as `javascript.formatter.trailingNewline` can override it. The CLI accepts `--formatter-trailing-newline` and language-specific variants such as `--javascript-formatter-trailing-newline`.

```json
{
  "formatter": { "trailingNewline": false },
  "javascript": { "formatter": { "trailingNewline": true } }
}
```

### Line endings

(2.3.0) Set `formatter.lineEnding` to `"auto"` or pass `--line-ending auto` to emit CRLF on Windows and LF on macOS and Linux.

```json
{ "formatter": { "lineEnding": "auto" } }
```

Version 1.4.0 introduces line-ending control under `formatter.lineFeed` and the `biome format --line-feed` option.

### JSON trailing-comma output

Biome 1.5.3 adds `json.formatter.trailingCommas` with a default of `"none"`. This controls formatter output independently of the parser's trailing-comma setting and works in `overrides` starting in 1.6.1.

### Nullish coalescing in ternaries

(1.9-guide) The JavaScript formatter now adds parentheses around a nullish coalescing expression in a ternary branch.

```js
foo ? (bar ?? foo) : baz;
```

### Declared TypeScript class properties

(2026-09-biomejs-biome-release-notes) The formatter prints `declare` before accessibility modifiers, as in `declare private readonly name: string`. For a string-literal property name, it honors a suppression placed as in `declare /* biome-ignore format: preserve quotes */ 'a-b': 0`.

## Assists and sorting

### Assist presets

(2.0-guides) Assist is enabled by default. Use `assist.actions.recommended` to select recommended actions across groups, or `assist.actions.source.recommended` for the source group. A language switch such as `json.assist.enabled` controls Assist for that language.

### Import and export organization

(2.5-guide) `organizeImports` can now sort bare side-effect imports. Use `{ "kind": "bare" }` or `{ "kind": "!bare" }` as group matchers for bare or other imports, respectively, and `":STYLE:"` to group style imports.

```json
{
  "assist": { "actions": { "source": {
    "organizeImports": {
      "level": "on",
      "options": { "groups": [":STYLE:", { "kind": "bare" }, { "kind": "!bare" }] }
    }
  } } }
}
```

(2.0.0) The import organizer sorts across blank lines, merges named imports from the same module, and supports custom group ordering. Detached comments mark explicit sorting boundaries, and the organizer also sorts export statements and import attributes.

**Organizing local exports in 2.4.7** (2.4.0) `organizeImports` sorts and merges local named export lists such as `export { b, a }; export { c };` into `export { a, b, c };`.

**Side-effect import boundaries in 1.7.2** (1.7.0) Each bare import such as `import "./setup.js"` stays in place. The import organizer sorts the imports on either side independently.

Starting in 1.3.0, `biome check --apply ./src` applies import sorting in safe-fix mode. The sorter also handles `bun:` modules, absolute paths such as `/lib.js`, and Node subpath imports such as `#utils`.

### Object key and attribute sorting

(2.0.0) The `useSortedKeys` Assist action sorts keys in object literals. The `useSortedAttributes` action sorts JSX attributes.

(2.4-guide) Set `groupByNesting` on `useSortedKeys` to sort primitive values and single-line arrays and objects before multiline arrays and objects. Keys are sorted alphabetically within each group.

```json
{
  "assist": { "actions": { "source": {
    "useSortedKeys": { "level": "on", "options": { "groupByNesting": true } }
  } } }
}
```

### TypeScript interface sorting

(2.4-guide) The `useSortedInterfaceMembers` Assist action sorts named TypeScript interface members alphabetically and puts call signatures after them.

### Sorting additional syntax

(2.5-guide) New Assist actions sort `package.json` fields, HTML attributes, TypeScript and GraphQL enum members, GraphQL selection sets, and GraphQL type fields.

### Duplicate CSS class cleanup

(2.4-guide) The `noDuplicateClasses` Assist action removes repeated class names in HTML `class` attributes, JSX `class` and `className` attributes, and JSX class helpers such as `clsx`, `cn`, and `cva`.

### CSS property ordering and safe fixes

(2026-10-biomejs-biome-release-notes) `useSortedProperties` sorts CSS and SCSS declarations within `@keyframes` steps and follows `stylelint-config-recess-order` 7.9.0. It withholds fixes that would change the cascade, including overlaps between logical and physical border or corner properties and declarations reset by a later `all`.

(2.4-guide) CSS property sorting now follows `stylelint-config-recess-order` v7.4.0, which gives defined positions to additional properties including containment, font synthesis, view transitions, and motion paths.

## Suppressions and byte order marks

### File-wide and ranged suppressions

(2.0.0) Use `biome-ignore-all` to suppress a lint rule or the formatter for an entire file. Use `biome-ignore-start` and `biome-ignore-end` to bound a suppression, or omit the end comment to extend it to EOF.

```js
// biome-ignore-all lint/suspicious/noDebugger: This file is a debugger fixture.
debugger;

// biome-ignore-start lint/suspicious/noDoubleEquals: This fixture tests coercion.
export const matches = (id) => id == "1";
// biome-ignore-end lint/suspicious/noDoubleEquals: End of the coercion fixture.
```

### CSS and GraphQL suppression actions

(1.9.0) Biome offers lint suppression code actions for CSS in 1.9.0 and adds them for GraphQL in 1.9.4.

### Unicode byte order marks

(2026-10-biomejs-biome-release-notes) `nursery/useConsistentUnicodeBom` fixes leading byte order marks in JavaScript, TypeScript, JSON, CSS, GraphQL, HTML, and Markdown. It forbids a BOM by default, and ESLint migration carries over the `unicode-bom` option.

```json
{ "linter": { "rules": { "nursery": {
  "useConsistentUnicodeBom": { "level": "warn", "options": { "bom": "always" } }
} } } }
```
