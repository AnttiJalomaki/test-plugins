# Flow formatting

## Type parameters, variance, and type bounds

### Flow `const` type parameters (Prettier 3.5.0)

Prettier can now parse and format Flow functions with `const` type parameters.

```flow
function f<const T>(): void {}
```

### Flow readonly variance in 3.8.5

Prettier formats Flow object properties annotated with `readonly`, which is equivalent to covariant `+`.

```flow
type T = {
  readonly foo: string,
};
```

### Flow variance modifiers (Prettier 3.9.0)

Prettier formats `writeonly` on object type properties and indexers, and `in` and `out` on type parameters.

```flow
type Options = { writeonly label: string };
type Consumer<in T> = (value: T) => void;
type Producer<out T> = () => T;
```

### Flow conditional types in unions and intersections in 3.5.3

Prettier 3.5.3 preserves the parentheses around conditional types used as union or intersection members. Earlier 3.5 releases could drop them and change the type's meaning.

```flow
type T<U> = "a" | ("b" extends U ? "c" : empty);
```

### Flow opaque type bounds (Prettier 3.7.0)

Prettier accepts `super` for a lower bound and `extends` for an upper bound on Flow opaque types. Both bounds also work in ambient declarations.

```flow
opaque type Port super 80 extends number = number;
declare opaque type StatusCode super 200 extends number;
```

## Declarations and annotations

### Implicit Flow declarations in ambient modules (Prettier 3.9.0)

Inside `declare module`, Prettier accepts bodyless function and component declarations with an implicit inner `declare`.

```flow
declare module "ui" {
  function greet(name: string): string;
  component Button(label: string);
}
```

### Flow ambient constants (Prettier 3.9.0)

Prettier accepts several bindings in one declaration, as in `declare const x: string, y: number;`, and literal initializers, as in `declare const label = "ready";`.

### Flow async components (Prettier 3.9.0)

Prettier preserves the `async` keyword in declarations such as `async component Example() {}`.

### Flow comment annotations (Prettier 3.9.0)

Prettier keeps Flow annotations in their original comment form, as in `function id(value /*: number */) /*: number */ { return value; }`.

## Match expressions and records

### Flow match expressions (Prettier 3.7.0)

Prettier can format Flow's `match` expressions, including literal patterns and object literals as arm results.

```flow
function isOne(value: 1 | "foo"): boolean {
  return match (value) {
    1 => true,
    "foo" => false,
  };
}
```

### Flow records and match instance patterns (Prettier 3.9.0)

Prettier formats `record` declarations, record literals, and instance patterns in `match` arms.

```flow
record Count {
  value: number,
}
const count = Count { value: 1 };
const label = match (count) {
  Count { value: 0 } => "zero",
  Count { const value } => String(value),
};
```
