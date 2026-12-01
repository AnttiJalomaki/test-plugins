# Types and Standard Libraries

## Inference and assignability

### Stricter buffer assignability (5.9.0)

TypeScript 5.9 tightens buffer assignability, so a plain `Uint8Array` with its default `ArrayBufferLike` backing type can fail a DOM `BufferSource` check. Specify `Uint8Array<ArrayBuffer>` for views backed by an `ArrayBuffer`, pass `.buffer` to APIs that take the backing buffer, and update `@types/node` first if errors involve Node.js `Buffer`.

```ts
declare function useSource(source: BufferSource): void;
declare function useBuffer(buffer: ArrayBuffer): void;

const bytes: Uint8Array<ArrayBuffer> = new Uint8Array([0, 1, 2]);
useSource(bytes);
useBuffer(bytes.buffer);
```

### Generic type argument inference changes (5.9)

Fixes for leaked type variables can change inferred types or cause new errors in existing generic calls. Pass the intended type arguments explicitly when inference changes after the upgrade.

### Function expressions in generic JSX calls (6.0.0)

TypeScript 6.0 can report new type errors in function expressions passed to generic calls, especially callbacks passed to generic JSX components. If checking a JSX callback fails because of inference, supply the component's type argument explicitly.

### Inference from methods with an unused `this` (6.0)

A producer method with explicitly typed parameters that leaves `this` unused can supply the inferred type for a consumer listed earlier in the object literal.

```ts
function connect<T>(callbacks: {
  consume(value: T): void;
  produce(input: number): T;
}): void {
  callbacks.consume(callbacks.produce(2));
}

connect({
  consume(value) { value.toFixed(); },
  produce(input: number) { return input * 2; },
});
```

### Unicode template-literal inference (7.0-native-port)

When inferring across an empty delimiter in a template literal type, the checker advances by one Unicode code point.

```ts
type First<S> = S extends `${infer H}${string}` ? H : never;
type Emoji = First<"😀abc">; // "😀"
```

## Comparing and checking declarations

### Stable type ordering for migration checks (6.0)

Run `tsc --stableTypeOrdering` to use TypeScript 7.0's type ordering when comparing declaration output or diagnostics. If the flag exposes an inference error, try an explicit type argument or an annotation on the value passed to the generic function.

### Mandatory stable type ordering (7.0.0)

TypeScript 7.0 always uses stable type ordering. Remove any `stableTypeOrdering: false` setting when upgrading.

### Declaration conflicts under `skipLibCheck` (7.0-native-port)

The compiler reports declaration conflicts at every contributing declaration. A conflict involving a source file can now report an error there even with `skipLibCheck` enabled.

### `skipDefaultLibCheck` and declaration directives (7.0.0)

A `/// <reference no-default-lib="true" />` directive in a declaration file no longer exempts that file from checking under `skipDefaultLibCheck`.

## Standard-library declarations

### ES2025 library declarations (6.0)

Use `es2025` as a `target` or `lib` value to pick up declarations for APIs such as `RegExp.escape`, `Promise.try`, iterator helpers, and the newer `Set` methods.

### Built-in Temporal declarations (6.0)

Enable `Temporal` types with `target: esnext` and the default libraries, or include `esnext.temporal` in your `lib` array. With runtime support, use expressions such as `Temporal.Now.instant().add({ hours: 24 })`.

### Map and WeakMap upsert declarations (6.0)

The `esnext` library declares `getOrInsert` and `getOrInsertComputed` on both `Map` and `WeakMap`. For example, `cache.getOrInsertComputed(key, compute)` calls `compute(key)` only when the key is absent.

### DOM iteration declarations move into `dom` (6.0)

The `dom` library now includes the synchronous and asynchronous iterable declarations for DOM APIs. Existing `dom.iterable` and `dom.asynciterable` entries can be dropped because those libraries are empty in 6.0.
