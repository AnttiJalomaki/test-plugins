# JavaScript, JSX, and TypeScript

## Removed and proposed JavaScript syntax

### Legacy import assertions (3.9.0)

Prettier drops support for legacy import assertions using `assert`. Use import attributes with `with`.

```js
import data from "./data.json" with { type: "json" };
```

### JavaScript Records and Tuples removed (3.6.0)

Prettier drops support for syntax from the withdrawn JavaScript Records and Tuples proposal.

### Babel discard bindings (3.7.0)

The `babel` parser formats destructuring with `void` in a binding position, as proposed by JavaScript's Discard Bindings proposal.

```js
const [void, second] = [1, 2];
const { x: void, y } = { x: 1, y: 2 };
```

## Comments, computed methods, and JSX

### JSDoc type casts with Acorn and Meriyah (3.6.0)

The `acorn` and `meriyah` parsers preserve the parentheses that delimit a JSDoc cast operand, as in `/** @type {MyType} */ (x).foo`.

### JSDoc `@satisfies` expressions

Since 2.8.4, Prettier recognizes Closure-style `@satisfies` comments and preserves the parentheses around their operands, as in `const config = /** @satisfies {Record<string, string>} */ ({ mode: "dev" });`.

### Optional chaining in computed method names (3.6.0)

Prettier keeps computed method definitions such as `{ [obj?.key]() {} }` valid. Earlier versions could insert a stray `?` after the computed name in both objects and classes.

### JSX attribute spacing (3.9.0)

Prettier preserves one blank line between JSX attributes. Consecutive blank lines collapse to one.

## TypeScript imports

### TypeScript import type attributes (3.6.0)

Prettier preserves the `with` clause in import types such as `type Data = import("./data.json", { with: { type: "json" } });`. Prettier 3.5 could drop the second argument.

### TypeScript import type trailing commas (3.7.0)

Prettier can add a trailing comma after the `with` property in multiline import type options. TypeScript versions before 5.9 can reject that comma.

### TypeScript deferred imports in 3.9.6

Prettier preserves `defer` on namespace imports such as `import defer * as foo from "foo";`. Prettier 3.9.5 could silently turn it into an ordinary import.

## TypeScript declarations and signatures

### TypeScript declaration files in 3.6.1

Prettier 3.6.1 lets `babel-ts` and `oxc-ts` format declarations such as `export const version: string;` in a `.d.ts` file. Both parsers rejected the uninitialized declaration in 3.6.0.

### TypeScript decorated declare fields in 3.9.3

The Babel TypeScript parser accepts a decorator on a `declare` class field, such as `@service declare server: ServerService;`.

### TypeScript generic call signatures with `semi: false` (3.7.0)

Prettier keeps the semicolon before a generic call signature when removing it would turn the preceding member into a generic method.

```ts
interface Example {
  property;
  <T>(): T
}
```

### TypeScript methods named `new`

Prettier 3.9.6 preserves the quotes in `interface Factory { "new"(id: string): number; }`. The quotes distinguish a method named `new` from a construct signature.

### TypeScript `quoteProps` coverage (3.9.0)

`quoteProps` now applies to enum members and method signatures. `as-needed` removes optional quotes, while `consistent` quotes all keys in the group when a key such as `"needs-quotes"` requires them.

### TypeScript arrow function instantiation (3.7.0)

Prettier preserves the parentheses needed to apply type arguments to an arrow function, as in `const identity = (<T,>(value: T) => value)<string>;`.
