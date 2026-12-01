# GritQL Search and Plugins

- [Structural search and syntax patterns](#structural-search-and-syntax-patterns)
- [GritQL lint plugins and fixes](#gritql-lint-plugins-and-fixes)
- [JavaScript plugins](#javascript-plugins)

## Structural search and syntax patterns

### Experimental structural search

(1.9-guide) `biome search` matches GritQL code patterns across whitespace and quote styles. Enclose the query in shell single quotes to preserve its backticks and metavariables.

```sh
biome search '`console.$method($args)` where { $method <: or { `log`, `info` } }' ./
```

### GritQL definitions and async matches

(1.9.0) Search queries can define their own patterns, predicates, and functions starting in 1.9.2. In 1.9.3, statement patterns can omit the trailing semicolon, and function and method patterns also match async declarations. Capture `async` and test for an empty match to limit the query to synchronous declarations.

```sh
biome search '`$async function foo() {}` where $async <: .' .
```

### GritQL syntax node queries

(2.0-guides) With `language js(typescript,jsx)`, a query can match a Biome syntax node by its PascalCase name, such as `JsIfStatement()`. For JSON searches, use `language json` with a snippet or node pattern. JSON patterns recognize `pair`, `object`, and `array` as aliases for `JsonMember`, `JsonObjectValue`, and `JsonArrayValue`.

```grit
language json

JsonMember(name = JsonMemberName(value = `"version"`))
```

### GritQL named re-exports in 2.4.9

(2.4.0) GritQL can match named re-exports in JavaScript and TypeScript using `export { $foo } from $source`.

```sh
biome search '`export { $foo } from $source`' ./src
```

### GritQL function node arguments

(2026-09-biomejs-biome-release-notes) GritQL plugin node patterns can use a named argument such as `function = $value` to match a node's function field.

## GritQL lint plugins and fixes

### Plugin registration and languages

(2.0-guides) List a `.grit` file in the top-level `plugins` array to run its pattern in `biome lint` and `biome check`. In the pattern's `where` clause, `register_diagnostic` takes a matched node as `span` and diagnostic text as `message`. The optional `severity` accepts `hint`, `info`, `warn`, or `error` and defaults to `error`. Plugins target JavaScript and its variants by default. Use `language css;` for a CSS plugin. Opt in to formatting `.grit` files with `grit.formatter.enabled`.

```json
{ "plugins": ["./no-object-assign.grit"] }
```

```grit
`$fn($args)` where {
    $fn <: `Object.assign`,
    register_diagnostic(span = $fn, message = "Prefer object spread", severity = "warn")
}
```

(2.4-guide) A `.grit` file that declares `language json` can now run as a linter plugin against JSON files such as `package.json`. Add it to the top-level `plugins` array and use `register_diagnostic` to report a match.

### Path-scoped GritQL plugins

(2.5-guide) Use an object with `path` and `includes` in the top-level `plugins` array. The list supports positive and negative globs.

```json
{
  "plugins": [
    { "path": "./ts-only.grit", "includes": ["src/**/*.ts", "!src/**/*.test.ts"] }
  ]
}
```

### Plugin fixes and earlier limits

(2.5-guide) Use `=>` to rewrite a matched node. Plugin fixes default to `fix_kind = "unsafe"` and require `--write --unsafe` with `lint` or `check`. Mark a fix `"safe"` to apply it with `--write` alone.

```grit
`console.log($msg)` as $call where {
    register_diagnostic(
        span = $call,
        message = "Use console.info instead of console.log.",
        fix_kind = "safe"
    ),
    $call => `console.info($msg)`
}
```

(2.0.0) In 2.0, linter plugins are limited to matching code and reporting diagnostics. Plugin authors distribute the `.grit` files themselves.

## JavaScript plugins

### JavaScript plugin trivia and diagnostic spans

(2026-11-biomejs-biome-release-notes) Nodes and tokens expose `leadingTrivia()` and `trailingTrivia()` for whitespace, line breaks, and comments. Each trivia piece has `isComment()`, tokens also expose `leadingComments()` and `trailingComments()`, and `registerDiagnostic()` can highlight an individual token or trivia piece.

```js
const keyword = statement.declaration.token("kindToken");
for (const comment of keyword.leadingComments()) {
  if (comment.text.includes("TODO")) {
    registerDiagnostic(comment, "warning", "Resolve this TODO.");
  }
}
```

### JavaScript plugin lint domain

(2026-11-biomejs-biome-release-notes) The `biomePlugin` lint domain requires explicit activation in a plugin project. Use `"all"` to include its nursery rules.

```json
{ "linter": { "domains": { "biomePlugin": "all" } } }
```

### Syntax kind checks in JavaScript plugins

(2026-11-biomejs-biome-release-notes) `nursery/useBiomeKindSets` flags tests that compare a node or token's `kind` against multiple strings. For nodes, create a matcher such as `nodeKinds("JS_CALL_EXPRESSION", "JS_NEW_EXPRESSION")` from `@biomejs/runtime/plugin` and use its `.has(node)` method. For tokens, use `tokenKinds()`.

### Top-level type matchers in JavaScript plugins

(2026-11-biomejs-biome-release-notes) `nursery/useBiomeTopLevelTypes` flags calls to `nodeKinds()`, `tokenKinds()`, and `union()` inside functions, including a rule's `run()` method. Create those matchers at module scope.
