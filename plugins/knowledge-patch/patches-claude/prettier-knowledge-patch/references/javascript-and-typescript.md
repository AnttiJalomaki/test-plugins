# JavaScript and TypeScript formatting

## JavaScript syntax and parser inference

### Experimental JavaScript Records and Tuples
Version boundary: Removed in 3.6.0

Prettier dropped support for the experimental JavaScript Records and Tuples syntax after the proposal was withdrawn.

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

### JavaScript Discard Bindings
Version boundary: Added in 3.7.0

Prettier supports the Stage 2 Discard Bindings proposal via Babel. Prettier’s policy on non-standardized syntax applies.

```js
const [void] = [1];
const { x: void } = { x: 1 };
```

Source: <https://prettier.io/blog/2025/11/27/3.7.0>

### Legacy JavaScript import assertions
Version boundary: Removed in 3.9.0

Prettier can no longer reliably parse or format static imports using `assert { ... }` after Babel 8 removed support. Migrate to import attributes, as in `import data from "./data.json" with { type: "json" };`.

Source: <https://prettier.io/blog/2026/06/27/3.9.0>

### JavaScript inference for `.frag` files
Version boundary: Changed in 3.6.0

Prettier no longer infers JavaScript for `.frag` files except `*.start.frag`, `*.end.frag`, `start.frag`, and `end.frag`. Use an `overrides` entry with `parser: "babel"` for other `.frag` files that contain JavaScript.

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

## JSDoc

### Parentheses after JSDoc `@satisfies`
Version boundary: Added in 2.8.4

Prettier recognizes `@satisfies` in Closure-style type casts and keeps the parentheses around the annotated expression.

```js
const labels = /** @satisfies {Record<string, string>} */ ({ hello: "world" });
```

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### JSDoc type casts with Acorn and Meriyah
Version boundary: Added in 3.6.0

The `acorn` and `meriyah` parsers preserve the parentheses in `/** @type {MyType} */ (x).foo`, keeping the cast on `x`. Previously, only the Babel parser supported these comments.

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

## TypeScript import syntax

### TypeScript import type attributes
Version boundary: Added in 3.6.0

Prettier retains the attributes argument in a TypeScript import type, as in `type A = import("foo", { with: { type: "json" } });`. Prettier 3.5 dropped the argument when formatting.

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

### TypeScript import type option commas
Version boundary: Changed in 3.7.0

Prettier can print a trailing comma after the last property of a multiline `import()` type options object. TypeScript accepts this comma starting in 5.9.

Source: <https://prettier.io/blog/2025/11/27/3.7.0>

### TypeScript deferred imports
Version boundary: Added in 3.9.6

Prettier preserves `defer` when formatting a deferred namespace import such as `import defer * as foo from "foo";`.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

## TypeScript declarations and members

### TypeScript declarations without initializers
Version boundary: Changed in 3.6.1

The `babel-ts` and `oxc-ts` parsers accept declarations such as `export const version: string;` in a TypeScript declaration file. Both parsers rejected this form in 3.6.0.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### TypeScript and Flow declaration headers
Version boundary: Changed in 3.7.0

Multiline class type parameters lose their extra indentation, and interface heritage lists wrap like class heritage lists. A single interface `extends` or class `implements` entry now wraps like a class superclass.

Source: <https://prettier.io/blog/2025/11/27/3.7.0>

### TypeScript semicolons before generic call signatures
Version boundary: Changed in 3.7.0

With `--no-semi`, Prettier keeps the semicolon after a property immediately before a generic call signature in an interface or type literal. This keeps the property and call signature separate on subsequent formatting runs.

```ts
interface A {
  foo;
  <T>(): T
}
```

Source: <https://prettier.io/blog/2025/11/27/3.7.0>

### TypeScript property quoting
Version boundary: Changed in 3.9.0

`quoteProps` applies to enum member names and method signatures. For example, `"as-needed"` can remove the quotes from `"method2"()`, and `"consistent"` quotes the other member names when a name such as `"method-3"` requires quotes.

Source: <https://prettier.io/blog/2026/06/27/3.9.0>

### TypeScript decorated declare fields
Version boundary: Changed in 3.9.3

Prettier can format decorated `declare` class fields such as `@service declare server: ServerService;`, a pattern used in Ember, without surfacing Babel's parser error for the combination.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### TypeScript methods named `new`
Version boundary: Changed in 3.9.6

Prettier keeps quotes around a method named `"new"` in an interface so it remains a method signature. For example, `interface Container { "new"(id: string): number; }` retains the quotes.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

## JSX

### Blank lines between JSX attributes
Version boundary: Changed in 3.9.0

Prettier preserves one existing blank line between JSX attributes and collapses multiple consecutive blank lines to one.

Source: <https://prettier.io/blog/2026/06/27/3.9.0>

## Ignored exports and class fields

### Semicolons on ignored JavaScript class fields
Version boundary: Changed in 3.10.2

Prettier adds a missing semicolon to a bare class field even when the field is marked with `// prettier-ignore`. In the default formatting mode, `property` becomes `property;`.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### Semicolons after ignored JavaScript exports
Version boundary: Changed in 3.10.3

Prettier stops appending an extra semicolon to an exported function declaration marked with `// prettier-ignore`, such as `export function foo() {}`.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>
