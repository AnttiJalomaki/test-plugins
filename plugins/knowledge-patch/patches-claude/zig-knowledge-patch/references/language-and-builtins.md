# Language and builtins

## Removed syntax and migration patterns

### Packed union field alignment

Batch: `0.15.1`.

Delete field-level `align(...)` attributes from packed unions. The compiler now rejects those attributes.

### Migrating mixins and feature detection from `usingnamespace`

Batch: `0.15.1`.

For a namespaced mixin, embed a zero-bit field such as `counter: CounterMixin(Foo) = .{}`, call `foo.counter.increment()`, and recover the containing object in the mixin with `const parent: *Foo = @alignCast(@fieldParentPtr("counter", self));`. For declarations that used to be conditionally present, use a `void` fallback such as `pub const foo = if (have_foo) 123 else {};` and check `@TypeOf(api.foo) != void` in place of `@hasDecl`.

### Async language removal

Batch: `0.15.1`.

The removal of the `async` and `await` keywords also removes the `@frameSize` builtin.

### Conditional branch hints

Batch: `0.14.0-update-2`.

Replace `@setCold(true)` with `@branchHint(.cold)` as the first statement of the function or conditional block being hinted. For a comptime-dependent function hint, pass the condition as part of the argument.

```zig
fn dispatch(comptime fallback: bool) void {
    @branchHint(if (fallback) .cold else .none);
}
```

### Calling convention stack alignment

Batch: `0.14.0-update-2`.

`std.builtin.CallingConvention` is a tagged union, and `.c` resolves to the current target's default C calling convention. Replace `@setAlignStack` with a calling convention that specifies the stack alignment guaranteed by the caller, in bytes.

```zig
export fn callback() callconv(.withStackAlign(.c, 4)) void {}
```

### Typed inline assembly clobbers

Batch: `0.15.1`.

Use a struct literal with a boolean field for each clobbered register. Run `zig fmt` to migrate legacy string clobber lists.

```zig
asm volatile ("nop" : : : .{ .rcx = true, .r11 = true });
```

## Atomics

### Replacing atomic fences

Batch: `0.14.0-update-2`.

`@fence` was removed. For a sequentially consistent store/load barrier, give all participating stores and loads `.seq_cst` order. For reference counting, use `refs.fetchSub(1, .acq_rel)` and destroy the value when the old count is 1, or use a `.release` decrement followed by a `.acquire` load on the last-reference path.

### Packed struct atomic exchange

Batch: `0.14.0-update-2`.

Use a packed struct directly as the operand type to `@atomicRmw` for an exchange.

```zig
const Flags = packed struct(u8) { bits: u8 };
var flags: Flags = .{ .bits = 0 };
const previous = @atomicRmw(Flags, &flags, .Xchg, .{ .bits = 1 }, .seq_cst);
```

## Pointer casts

### Slice length in pointer casts

Batch: `0.14.0-update-2`.

`@ptrCast` can change the length of an existing slice to account for a different element size.

```zig
fn asBytes(words: []const u32) []const u8 {
    return @ptrCast(words);
}
```

### Single-item pointers can cast to slices

Batch: `0.15.1`.

`@ptrCast` can infer a slice length from the size in bytes of the pointed-to value.

```zig
const value: u32 = 1;
const bytes: []const u8 = @ptrCast(&value);
```

## Comptime checks and numeric coercion

### Arithmetic on `undefined`

Batch: `0.15.1`.

An operator that can cause Illegal Behavior rejects an `undefined` operand at comptime and causes Illegal Behavior at runtime. This includes checked integer addition such as `0 + value` when `value: u32` is undefined.

### Lossy comptime integer-to-float coercion

Batch: `0.15.1`.

A comptime integer coerced to a float must be exactly representable. Write a float literal such as `const approx: f32 = 123_456_789.0;` to allow rounding.

### Comptime memcpy checks

Batch: `0.14.0-update-2`.

`@memcpy` requires in-memory-compatible element types even at comptime and now rejects aliasing comptime arguments. Use an element-wise loop when the copy needs to convert values.

## Type construction and reflection

### Fallible declaration literals

Batch: `0.14.0-update-2`.

With a known result type, `try .initCapacity(...)` can resolve a fallible constructor declared on that type. Initialize empty unmanaged lists and hash maps with `.empty` to migrate away from their deprecated field defaults.

```zig
var list: std.ArrayListUnmanaged(u32) = try .initCapacity(allocator, 8);
defer list.deinit(allocator);
```

### Tuple and anonymous struct type identity

Batch: `0.14.0-update-2`.

An untyped literal with named fields, such as `.{ .a = 123 }`, now gets an ordinary struct type tied to the literal's source node and structure. Tuples, including those declared with `struct { ... }`, use structural equivalence and require auto layout, natural field alignment, and comptime fields for any defaults.

### Typed reflection accessors

Batch: `0.14.0-update-2`.

When constructing type metadata, use `sentinel_ptr` on array and pointer descriptors and `default_value_ptr` on struct fields. When reading metadata, use `sentinel()` and `defaultValue()` to retrieve typed optionals.

```zig
const sentinel = @typeInfo([:0]const u8).pointer.sentinel().?;
```

## Switches and vectors

### Non-exhaustive enum switches

Batch: `0.15.1`.

A switch can group `_` in a prong with explicit tags. When `_` and `else` both appear, `_` covers unnamed values and `else` covers the remaining named tags.

```zig
const Code = enum(u8) { ok, retry, failed, _ };
fn classify(code: Code) u8 {
    return switch (code) {
        .ok => 0,
        _, .retry => 1,
        else => 2,
    };
}
```

### Boolean vector operators

Batch: `0.15.1`.

Vectors of `bool` support element-wise `~`, `&`, `|`, `^`, and `!`.
