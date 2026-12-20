# Types and Standard Libraries

## Assignability and inference

### Stricter buffer assignability
Version boundary: Changed in 5.9.0

TypeScript can now reject typed arrays and Node.js `Buffer` values where an `ArrayBuffer` is required. A plain `Uint8Array` defaults to `Uint8Array<ArrayBufferLike>`. When the backing buffer is an `ArrayBuffer`, specify `Uint8Array<ArrayBuffer>` and use `.buffer` when the API expects the backing buffer itself.

```ts
const bytes: Uint8Array<ArrayBuffer> = new Uint8Array([0, 1, 2]);
const buffer: ArrayBuffer = bytes.buffer;
```

If you encounter new errors involving Node.js `Buffer`, check that `@types/node` is up to date.

Source: typescript-5.9.md

### Generic type argument inference changes
Version boundary: Changed in 5.9

A fix for type variables leaking during inference may change inferred types or cause new errors. Adding explicit type arguments to affected generic function calls can often resolve those errors.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-5-9/>

### Inference from methods that do not use `this`
Version boundary: Changed in 6.0

An implicit `this` parameter no longer makes a function contextually sensitive by itself when the body never uses it. In this example, the annotated `produce` method can supply the type for `y` even though `consume` appears first.

```ts
declare function callIt<T>(obj: {
    produce: (x: number) => T;
    consume: (y: T) => void;
}): void;

callIt({
    consume(y) { return y.toFixed(); },
    produce(x: number) { return x * 2; },
});
```

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### Function expressions in generic calls
Version boundary: Changed in 6.0.0

TypeScript checks function expressions in generic calls differently, particularly in generic JSX expressions. Some calls may now need an explicit type argument.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### Unicode template-literal inference
Version boundary: Changed in 7.0

Template-literal inference with an empty delimiter consumes a full Unicode code point, keeping the surrogate pair of an emoji together.

```ts
type First<S> = S extends `${infer H}${string}` ? H : never;
type Result = First<"😀abc">; // "😀"
```

Source: <https://raw.githubusercontent.com/microsoft/typescript-go/main/CHANGES.md>

## Namespaces and declaration files

### Legacy namespace syntax
Version boundary: Deprecated in 6.0.0

Declaring a namespace with `module Foo { ... }` now produces a deprecation error. Use `namespace` for namespaces. Quoted ambient declarations such as `declare module "some-module" { ... }` remain supported.

```ts
namespace Foo {
    export const bar = 10;
}
```

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### Declaration conflicts under skipLibCheck
Version boundary: Changed in 7.0

Declaration conflicts now report diagnostics at every contributing declaration. A conflict can surface in a non-`.d.ts` file with `--skipLibCheck` even if that option previously hid it.

Source: <https://raw.githubusercontent.com/microsoft/typescript-go/main/CHANGES.md>

## Standard and DOM library declarations

### Default library directives
Version boundary: Removed in 6.0

The `/// <reference no-default-lib="true" />` directive is no longer supported. Consider `--noLib` or `--libReplacement` if you relied on it.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### ES2025 target and library
Version boundary: Added in 6.0

`target` and `lib` now accept `es2025`. The library declares `RegExp.escape` and brings declarations such as `Promise.try`, `Iterator` methods, and `Set` methods over from `esnext`.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### Built-in Temporal declarations
Version boundary: Added in 6.0

TypeScript now includes `Temporal` declarations when you use `--target esnext` or include `esnext` in `lib`. Add `esnext.temporal` to `lib` to select the narrower set of declarations.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### Map and WeakMap upsert declarations
Version boundary: Added in 6.0

The `esnext` library adds `getOrInsert(key, value)` and `getOrInsertComputed(key, callback)` to `Map` and `WeakMap`. The computed variant passes the key to its callback and only calls it when the key is absent.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### DOM iteration declarations move into `dom`
Version boundary: Changed in 6.0

The `dom` library now includes the synchronous and asynchronous DOM iteration declarations. Existing `lib` arrays can still list `dom.iterable` and `dom.asynciterable`, which now resolve to empty declaration files.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>
