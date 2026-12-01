# Standard library and processes

## Progress and child processes

### Progress across processes

Batch: `0.13.0-update-2`.

Call `std.Progress.start` once in `main`, pass `std.Progress.Node` by value, and remove calls to `activate()`. Assign `child.progress_node` before spawning to attach the child's progress subtree, and use `std.debug.lockStdErr()` and `std.debug.unlockStdErr()` around direct writes to stderr.

```zig
const root = std.Progress.start(.{ .root_name = "Build" });
defer root.end();
const worker = root.start("Worker", 0);
defer worker.end();
child.progress_node = worker;
try child.spawn();
_ = try child.wait();
```

### Terminal progress status

Batch: `0.15.1`.

`std.Progress.setStatus` accepts `.working`, `.failure_working`, and the idle states `.success` and `.failure`. Watched builds use these states to report failures and clear progress while waiting.

### Child output buffers

Batch: `0.14.0-update-2`.

`std.process.Child.collectOutput` takes the allocator first and writes to two unmanaged byte lists.

```zig
var stdout: std.ArrayListUnmanaged(u8) = .empty;
defer stdout.deinit(allocator);
var stderr: std.ArrayListUnmanaged(u8) = .empty;
defer stderr.deinit(allocator);
try child.collectOutput(allocator, &stdout, &stderr, max_output_bytes);
```

## Data formats and decoding

### Typed ZON imports and runtime ownership

Batch: `0.14.0-update-2`.

A compile-time ZON import requires a known result type. For runtime input, parse with `std.zon.parse.fromSlice` and release any parser-owned allocations with `std.zon.parse.free`. Use `std.zon.stringify.serialize` for whole values or `std.zon.stringify.serializer` to emit a value piece by piece.

```zig
const Config = struct { port: u16 };
const config: Config = @import("config.zon"); // .{ .port = 8080 }
```

### CRC catalog and custom polynomials

Batch: `0.13.0-update-2`.

Replace `Crc32WithPoly(.Castagnoli)` with the CRC-32/iSCSI catalog type. When migrating custom polynomials from the old API, pass the polynomial in its normal form and set the reflection flags separately, for example `0x741b8cd7` with both flags set for the previously reflected `0xeb31d82e`.

```zig
const Crc32c = @import("std").hash.crc.Crc32Iscsi;
```

### Fixed-width UTF-8 decoders

Batch: `0.14.0-update-2`.

`std.unicode.utf8Decode` and its WTF-8 counterpart are deprecated. The fixed-width decoders take arrays of the matching width, for example `std.unicode.utf8Decode2(.{ 0xc2, 0xa2 })`.

## Target-dependent declarations

### Platform-specific C declarations

Batch: `0.14.0-update-2`.

`std.c` represents unavailable types with `void` and unavailable functions with the value `{}`. Test a type with `T != void` or a function with `@TypeOf(f) != void` when its availability varies by target.
