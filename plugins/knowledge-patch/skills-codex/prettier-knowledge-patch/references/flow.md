# Flow declarations, types, and expressions

## Type parameters, bounds, and variance

### Flow `const` type parameters
Version boundary: Added in 3.5.0

Prettier can parse and format Flow declarations with `const` type parameters.

```js
function f<const T>(): void {}
```

Source: <https://prettier.io/blog/2025/02/09/3.5.0>

### Flow conditional types in unions and intersections
Version boundary: Changed in 3.5.3

Prettier keeps the parentheses around conditional types used as union or intersection members, preserving which type the condition applies to.

```js
type Union<U> = "a" | ("b" extends U ? "c" : empty);
type Intersection<U> = "a" & ("b" extends U ? "c" : empty);
```

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### Flow opaque type bounds
Version boundary: Added in 3.7.0

Prettier formats lower bounds introduced by `super` on opaque types, with or without an upper bound introduced by `extends`. This also works in declarations such as `declare opaque type Counter super empty extends Box<T>;`.

Source: <https://prettier.io/blog/2025/11/27/3.7.0>

### Flow `readonly` variance
Version boundary: Added in 3.8.5

Prettier formats Flow’s `readonly` property annotation, which is equivalent to covariant `+`.

```js
type T = { readonly foo: string };
```

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### Flow variance modifiers
Version boundary: Added in 3.9.0

Prettier formats `writeonly` on object type properties and indexers, and `in` and `out` on type parameters.

```flow
type T = { writeonly foo: string };
type Contravariant<in T> = T;
type Covariant<out T> = T;
```

Source: <https://prettier.io/blog/2026/06/27/3.9.0>

## Match expressions and records

### Flow match expressions
Version boundary: Added in 3.7.0

Prettier has basic support for Flow’s `match` syntax.

```js
const result = match (value) {
  1 => true,
  "foo" => false,
};
```

Source: <https://prettier.io/blog/2025/11/27/3.7.0>

### Flow records and match instance patterns
Version boundary: Added in 3.9.0

Prettier formats Flow record declarations, record construction, and instance patterns in `match` arms.

```flow
record R {
  num: number,
}
const x = R {num: 1};
const label = match (x) {
  R {num: 0} => "zero",
  R {const num} => `${num} items`,
};
```

Source: <https://prettier.io/blog/2026/06/27/3.9.0>

## Declarations, components, and annotations

### Implicit declarations in Flow ambient modules
Version boundary: Added in 3.9.0

Inside a `declare module` block, Prettier accepts bodyless function and component declarations without an explicit `declare` on each member.

```flow
declare module "foo" {
  function greet(name: string): string;
  component Button(label: string);
}
```

Source: <https://prettier.io/blog/2026/06/27/3.9.0>

### Flow ambient constants
Version boundary: Added in 3.9.0

Prettier formats multiple declarators in one ambient declaration, as in `declare const x: string, y: number;`, and literal initializers, as in `declare const s = "foo";`.

Source: <https://prettier.io/blog/2026/06/27/3.9.0>

### Flow async components
Version boundary: Changed in 3.9.0

Prettier retains `async` when formatting declarations such as `async component MyAsyncComponent() {}`.

Source: <https://prettier.io/blog/2026/06/27/3.9.0>

### Flow comment annotations
Version boundary: Changed in 3.9.0

Prettier keeps parameter and return types written as Flow comments, preserving JavaScript syntax in code such as `function f(x /*: number */) /*: number */ { return x; }`.

Source: <https://prettier.io/blog/2026/06/27/3.9.0>

### Flow definite assignment assertions
Version boundary: Added in 3.10.2

Prettier formats `!:` definite assignment assertions on Flow variable declarations and class fields.

```flow
let count!: number;
class Box {
  value!: number;
}
```

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>
