# JavaScript and JSDoc Migration

## Checked calls and generated declarations

### Required arguments in checked JavaScript (7.0-native-port)

Required parameters typed `any`, `unknown`, or `undefined` must be supplied even with `strict: false`. Calls may still omit a parameter typed `void`.

### JavaScript declaration output (7.0-native-port)

Generated `.d.ts` files from JavaScript can change shape, especially when source errors are present or suppressed by `@ts-ignore` or `@ts-expect-error`. Review the generated declarations before publishing.

## JSDoc types, signatures, and scope

### JSDoc references to values (7.0-native-port)

Write `typeof value` when you need the type of a value in JSDoc, for example `/** @typedef {typeof FORWARD | typeof BACKWARD} Direction */`. Use `any` and `string` explicitly where you relied on the old treatment of `Object` and `String`.

### Closure-style JSDoc (7.0-native-port)

Use `any` for standalone `?`, `(s: string) => void` for `function(string): void`, and `import("file").Type` for a module namepath. Name typedefs inside the comment, as in `/** @typedef {number} Count */`, and replace `@enum {number}` with `@type {Record<string, number>}` for an object mapping keys to numbers.

### Postfix non-null syntax in JSDoc (7.0.0)

Replace postfix `T!` in JSDoc types with `T`, for example `@param {string!} message` becomes `@param {string} message`.

### JSDoc rest and optional parameters (7.0-native-port)

The JSDoc type `{...number}` means `{number[]}`, and variadic calls need a declared rest parameter even when the function reads `arguments`. The postfix `=` in `@param {number=} x` still marks the parameter optional and leaves its declared type as `number` with `strictNullChecks: false`.

```js
/** @param {number[]} values */
function total(...values) {
  return values.reduce((sum, value) => sum + value, 0);
}
```

### JSDoc assertions (7.0-native-port)

Put an arrow function's assertion signature on the variable using `@type`. A condition that checks a JSDoc-cast expression leaves the original variable's type unchanged.

```js
/** @type {(value: unknown) => asserts value is string} */
const assertString = (value) => {
  if (typeof value !== "string") throw new TypeError("Expected a string");
};
```

### JSDoc scope and attachment (7.0-native-port)

Class-body `@typedef` and `@callback` declarations move into the enclosing scope and can collide with names there. A shared `@param` comment applies only to the first function initializer, so annotate each function separately.

### Overloads on function expressions (7.0-native-port)

TypeScript 7 ignores `@overload` on arrows and other function expressions. Declare multiple call signatures in a variable-level `@type`, with an implementation return annotation that satisfies all signatures.

```js
/**
 * @type {{ (x: string): string; (x: number): number }}
 * @param {string | number} x
 * @returns {any}
 */
const identity = (x) => x;
```

## Classes and property initialization

### Constructor functions and class properties (7.0-native-port)

Migrate constructor functions and their prototype assignments to `class` syntax, including functions tagged with `@class` or `@constructor`. Replace a bare annotated `this.id` in a constructor with an initialized assignment or a class field such as `/** @type {number} */ id;`.

### Expando property initialization (7.0-native-port)

Initialize intermediate objects before assigning nested properties and write fallbacks as `if (!f.x) f.x = init`. Assign properties directly on `this` in constructors and on `globalThis` for script globals. An assignment such as `obj.x = void 0` now declares `x` as `undefined`, or `any` with `strictNullChecks: false`.

## CommonJS exports and inference

### CommonJS exports (7.0-native-port)

Choose a whole `module.exports = value` assignment or individual property assignments, and remove redundant `module.exports = {}` initializers when assigning properties. Initialize intermediate objects for nested exports and write directly to `exports` or `module.exports` where code used top-level `this` or a local alias.

### CommonJS import and branch inference (7.0-native-port)

Use destructuring such as `const { readFile } = require("fs")` to infer the type of a single required member. Conditional assignments to the same exported property now infer a union of the assigned types.
