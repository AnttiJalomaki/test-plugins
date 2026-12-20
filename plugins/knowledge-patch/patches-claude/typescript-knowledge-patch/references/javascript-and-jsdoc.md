# JavaScript and JSDoc Migration

## JavaScript checking and declaration emit

### JavaScript strict mode
Version boundary: Deprecated in 6.0

`alwaysStrict: false` is deprecated, and TypeScript assumes JavaScript strict-mode semantics. Sloppy-mode code that uses reserved words as identifiers must rename them, and code that relies on sloppy-mode `this` may need changes.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### JavaScript declaration emit
Version boundary: Changed in 7.0

Declaration emit from `.js` can change the shape of the generated `.d.ts`, even when the supported JSDoc tags produce equivalent types. Output can differ substantially when the input has errors, including errors suppressed with `@ts-ignore` or `@ts-expect-error`.

Source: <https://raw.githubusercontent.com/microsoft/typescript-go/main/CHANGES.md>

### Required arguments in checked JavaScript
Version boundary: Changed in 7.0

With `"strict": false`, a parameter typed as `undefined`, `unknown`, or `any` no longer allows the caller to omit its argument solely because of that type. An argument for a `void` parameter can still be omitted regardless of strict mode.

Source: <https://raw.githubusercontent.com/microsoft/typescript-go/main/CHANGES.md>

### Rest parameters in checked JavaScript
Version boundary: Changed in 7.0

Reading `arguments` in a JavaScript function no longer gives its signature an implicit rest parameter. In JSDoc, `{...number}` means the same as `{number[]}`, so the function must declare its rest parameter in JavaScript syntax.

```js
/** @param {...number} values */
function first(...values) {
  return values[0];
}
first(1, 2);
```

Source: <https://raw.githubusercontent.com/microsoft/typescript-go/main/CHANGES.md>

## JSDoc syntax and signatures

### Legacy JSDoc syntax
Version boundary: Removed in 7.0

Replace standalone `?` with `any`, Closure function types with arrow types such as `(s: string) => void`, and Closure module namepaths with types such as `import("file").id`. Put typedef names inside the tag, as in `/** @typedef {number} E */`, and replace `@enum` with a typedef plus an annotation such as `/** @type {Record<string, E>} */` on the enum object.

Source: <https://raw.githubusercontent.com/microsoft/typescript-go/main/CHANGES.md>

### Postfix non-null syntax in JSDoc
Version boundary: Removed in 7.0.0

Replace postfix `T!` in JSDoc with plain `T`, for example `/** @type {string} */ const label = "ready";`.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/>

### JSDoc optional parameter types
Version boundary: Changed in 7.0

With `strictNullChecks` off, `@param {number=} value` gives the parameter the type `value?: number` without explicitly adding `undefined`. The postfix `=` in `@param` still marks the parameter optional under either setting.

Source: <https://raw.githubusercontent.com/microsoft/typescript-go/main/CHANGES.md>

### JSDoc type references
Version boundary: Changed in 7.0

Use `typeof` when referring to a value's type, for example `/** @typedef {typeof FORWARD} Direction */` for a declared constant `FORWARD`. JSDoc no longer interprets `Object` as `any` or `String` as `string`.

Source: typescript-7-progress.md

### JSDoc tag scope and attachment
Version boundary: Changed in 7.0

`@typedef` and `@callback` inside a class body are hoisted to the enclosing scope and can collide with names there. A `@param` tag that could attach to multiple functions only applies to the first, so later untyped parameters can produce implicit-`any` errors under `strict`.

Source: <https://raw.githubusercontent.com/microsoft/typescript-go/main/CHANGES.md>

### Assertions in checked JavaScript
Version boundary: Changed in 7.0

For an arrow function with an assertion signature, put the `asserts` signature on the declaring variable with `@type`. A JSDoc cast in a conditional expression also no longer narrows the original variable through the cast.

```js
/** @type {(value: unknown) => asserts value is string} */
const assertString = (value) => {
  if (typeof value !== "string") throw new TypeError();
};
```

Source: <https://raw.githubusercontent.com/microsoft/typescript-go/main/CHANGES.md>

### Overloads on function expressions
Version boundary: Changed in 7.0

The checker ignores `@overload` on arrow functions and function expressions. Give the variable a `@type` with multiple call signatures, using a return annotation of `any` here to satisfy the assignment check in both 6.0 and 7.0.

```js
/**
 * @type {{ (x: string): string; (x: number): number }}
 * @param {string | number} x
 * @returns {any}
 */
const identity = x => x;
```

Source: <https://raw.githubusercontent.com/microsoft/typescript-go/main/CHANGES.md>

## Classes and properties

### Constructor functions and class fields
Version boundary: Removed in 7.0

Rewrite constructor functions as classes, including functions tagged with `@class` or `@constructor` and those with methods assigned to their prototype. Replace a bare annotated `this.id;` in a constructor with an initialized assignment or an annotated field declaration in the class body.

Source: <https://raw.githubusercontent.com/microsoft/typescript-go/main/CHANGES.md>

### Properties declared by assignment
Version boundary: Changed in 7.0

Initialize intermediate objects explicitly (including for nested CommonJS exports), rewrite `f.x = f.x || init;` as `if (!f.x) f.x = init;`, and assign directly to `this.x` in constructors or `globalThis.x` at script scope. Assignments such as `o.y = void 0;` now declare a property with type `undefined` (`any` when `strictNullChecks` is off).

Source: <https://raw.githubusercontent.com/microsoft/typescript-go/main/CHANGES.md>

## CommonJS in checked JavaScript

### CommonJS export assignments
Version boundary: Changed in 7.0

Assign to `module.exports` as a whole or to individual export properties, with assignments to the same property in different branches now inferring a union. Remove redundant `module.exports = {};` initializers, replace top-level `this.p` with `exports.p`, and write directly to `module.exports` properties in code that used an alias.

Source: <https://raw.githubusercontent.com/microsoft/typescript-go/main/CHANGES.md>

### Single-property CommonJS imports
Version boundary: Changed in 7.0

For CommonJS import recognition, use destructuring to select a property from `require`, as in `const { readFile } = require("fs");`. The checker no longer gives `require("fs").readFile` the same special handling.

Source: <https://raw.githubusercontent.com/microsoft/typescript-go/main/CHANGES.md>
