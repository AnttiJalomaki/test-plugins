---
name: zig-knowledge-patch
description: Zig
version: "0.17.0"
license: MIT
metadata:
  author: Nevaberry
---


# Zig knowledge patch

Load this skill when migrating Zig code, standard-library APIs, build scripts,
packages, or target configuration, or when using the tooling described below.
Use the topic references for complete guidance, examples, and batch attributions.

## Reference index

| Reference | Topics |
| --- | --- |
| [Language and builtins](references/language-and-builtins.md) | Mixins, removed keywords and builtins, atomics, calling conventions, assembly, switches, vectors, casts, comptime rules, type identity, reflection |
| [I/O, formatting, and networking](references/io-format-networking.md) | Buffered interfaces, file I/O, stream wrappers, custom formatting, specifiers, flate, HTTP, TLS |
| [Memory and containers](references/memory-and-containers.md) | Allocators, relocation, page sizes, fixed-capacity lists, hash maps, intrusive lists, removed buffers, string maps, priority queues |
| [Standard library and processes](references/stdlib-and-processes.md) | ZON, CRC, Unicode, platform C declarations, process progress, status, child output |
| [Build, packages, and tools](references/build-packages-and-tools.md) | Initialization, package fingerprints, dependencies, installation, build steps, watch mode, web interface, incremental builds, IDE protocol, tests, objcopy, color |
| [Targets, platform, and toolchain](references/targets-platform-toolchain.md) | OS minimums, target triples, libc, compiler backends, frame pointers, sanitizers, linker scripts |

## Breaking changes and deprecations

### Removed language constructs and changed declarations

- Delete field-level `align(...)` attributes from packed unions; the compiler
  rejects them. Removal of `async` and `await` also removes `@frameSize`.
- For a namespaced mixin, embed `counter: CounterMixin(Foo) = .{}` and call
  `foo.counter.increment()`. Recover the containing object with
  `const parent: *Foo = @alignCast(@fieldParentPtr("counter", self));`.
- For conditionally present declarations, use a `void` fallback such as
  `pub const foo = if (have_foo) 123 else {};` and check
  `@TypeOf(api.foo) != void` in place of `@hasDecl`.
- Replace `@setCold(true)` with `@branchHint(.cold)` as the first statement of
  the hinted function or conditional block. A comptime-dependent function hint
  passes its condition in the argument: `@branchHint(if (fallback) .cold else .none);`.
- `@fence` was removed. For a sequentially consistent store/load barrier, give
  all participating stores and loads `.seq_cst` order. For reference counting,
  use `refs.fetchSub(1, .acq_rel)` and destroy when the old count is 1, or use a
  `.release` decrement followed by a `.acquire` load on the last-reference path.
- `std.builtin.CallingConvention` is a tagged union; `.c` resolves to the target's
  default C convention. Replace `@setAlignStack` with a convention specifying
  caller-guaranteed stack alignment in bytes, such as `.withStackAlign(.c, 4)`.
- Inline assembly clobbers use a struct literal with boolean register fields.
  Run `zig fmt` to migrate legacy string clobber lists.

### Comptime and reflection constraints

An operator that can cause Illegal Behavior rejects an `undefined` operand at
comptime and causes Illegal Behavior at runtime, including checked integer
addition such as `0 + value` when `value: u32` is undefined.

A comptime integer coerced to a float must be exactly representable. A float
literal such as `const approx: f32 = 123_456_789.0;` allows rounding.
`@memcpy` requires in-memory-compatible element types even at comptime and
rejects aliasing comptime arguments; use an element-wise loop for conversion.

When constructing type metadata, use `sentinel_ptr` for arrays and pointers and
`default_value_ptr` for struct fields. Read typed optionals with `sentinel()`
and `defaultValue()`.

### Buffered I/O and removed wrappers

The caller supplies the buffer for `std.Io.Reader` and `std.Io.Writer`; the
implementation sets its minimum size. `reader.takeDelimiterExclusive('\n')`
can report `error.StreamTooLong` when a line exceeds the buffer or
`error.ReadFailed` when the implementation holds the underlying error details.

```zig
var adapter = old_writer.adaptToNewApi(&.{});
const writer: *std.Io.Writer = &adapter.new_interface;
try writer.print("{s}", .{"example"});
```

The interfaces replace `std.io.GenericReader`, `GenericWriter`, `AnyReader`,
and `AnyWriter`, incorporating `BufferedReader` and `BufferedWriter` buffering.
For removed `CountingWriter`, use `std.Io.Writer.Discarding` and its count,
`std.Io.Writer.Allocating` and its accumulated length, or `std.Io.Writer.fixed`
and its `end` position, depending on where the bytes go.

Use `std.fs.File.Reader` and `Writer` for operations that previously sought on
a raw handle or used `std.io.SeekableStream`; replace `std.posix.sendfile` with
`File.Reader.sendFile`. `Dir.atomicFile` takes `write_buffer` and gives a
`File.Writer`, which also replaces `File.writeFileAll` and `File.writeFileAllUnseekable`.

### Containers, allocation, and page sizes

- Replace `std.BoundedArray` with `std.ArrayList(T).initBuffer` and `Bounded`
  methods. Capacity exhaustion is reported without allocating; backing storage
  must outlive the list's use.
- Replace deprecated managed `std.ArrayHashMap` with `std.ArrayHashMapUnmanaged`
  and pass the allocator to methods that need it. Replace `popOrNull` with `pop`
  on containers that used the old name for optional removal.
- Initialize empty unmanaged lists and hash maps with `.empty` instead of their
  deprecated field defaults.
- Replace `std.DoublyLinkedList(T).Node` with an embedded `std.DoublyLinkedList.Node`;
  recover its container with `const item: *Item = @fieldParentPtr("node", node);`.
- `std.fifo.LinearFifo` and `std.RingBuffer` were removed. Use `std.Io.Reader`
  or `std.Io.Writer` for buffered byte-stream use cases.

Initialize the renamed allocator with `var gpa: std.heap.DebugAllocator(.{}) = .init;`,
use `gpa.allocator()`, and call `gpa.deinit()` when finished.
`std.heap.smp_allocator` is a process-wide multithreaded release allocator.
Custom allocator vtables take `std.mem.Alignment` instead of `u8` and must
provide `remap`. Success returns the resized allocation's possibly relocated
pointer; `null` leaves allocation, copying, and freeing to the caller.
Keep `resize` for in-place changes.

Replace `std.mem.page_size` with `std.heap.pageSize()` for actual page-size
calculations. Use `std.heap.page_size_min` for comptime pointer alignment,
such as an `mmap` result, and `std.heap.page_size_max` for a comptime upper bound.

### HTTP response ownership and flate

For an HTTP GET, use `request`, `sendBodiless`, and `receiveHead`. Read or copy
needed `response.head` strings before `response.reader(buffer)` invalidates them.
`std.http.Server.init` takes input and output interfaces, and
`std.crypto.tls.Client` depends on those interfaces instead of file or network types.

`std.compress.flate.Decompress` takes an explicit container and buffer and
leaves checksum calculation to the caller. Standard-library flate compression
was removed.

### Target and compiler compatibility

The standard library and compiler require at least DragonFly BSD 6.0,
FreeBSD 14.0, Linux 5.10, NetBSD 10.1, OpenBSD 7.6, macOS 13.0, Solaris 11,
or Windows 10 on the respective platforms.
See the target reference for Windows and musl target-triple migrations.

Debug builds for x86-64 default to the self-hosted backend except on NetBSD,
OpenBSD, and Windows. Select LLVM with `-fllvm` or compile-step `.use_llvm = true`.
Some previously supported `zig objcopy` operations return an `unimplemented` error.

## Frequently used features and workflows

### Formatting

Custom `format` methods receive `*std.Io.Writer` and return `std.Io.Writer.Error!void`.
For per-call state, return `std.fmt.Alt(Context, Context.render)` with `.data`
initialized to the context and print it with `{f}`.

| Specifier | Use |
| --- | --- |
| `{t}` | Tag or error names |
| `{b64}` | Standard base64 |
| `{x}`, `{X}` | Slice hex |
| `{B}`, `{Bi}` | Byte sizes |
| `{D}` | Durations |

Integer specifiers such as `{d}` dispatch to a custom type's `formatNumber`;
alignment widths count bytes.

### Casts, switches, and declaration literals

`@ptrCast` can infer a slice length from the pointed-to value's byte size or
change an existing slice's length to account for a different element size.
A non-exhaustive enum switch may group `_` with explicit tags. With both `_`
and `else`, `_` covers unnamed values and `else` the remaining named tags.
Boolean vectors support element-wise `~`, `&`, `|`, `^`, and `!`.
With a known result type, `try .initCapacity(...)` can resolve a fallible
constructor declared on that type.

### ZON and package ownership

A compile-time ZON import requires a known result type. For runtime input,
parse with `std.zon.parse.fromSlice` and release parser-owned allocations with
`std.zon.parse.free`. Use `std.zon.stringify.serialize` for whole values or
`std.zon.stringify.serializer` for piece-by-piece emission.

In `build.zig.zon`, names must be bare Zig identifiers; name and version are
each limited to 32 bytes. Keep the toolchain-generated `fingerprint` across
package releases. For a fork of a maintained upstream, remove that field and
run `zig build` for a new fingerprint. Dependency URLs can point to ZIP archives.

### Build authoring and watch tools

- `zig init --minimal` (or `-m`) creates `build.zig.zon` and adds a stub
  `build.zig` if one is absent.
- Expose a source or generated `LazyPath` with `b.addNamedLazyPath`; retrieve
  it with `Dependency.namedLazyPath`.
- Use `b.addUpdateSourceFiles()` for steps that write back to the source tree.
  Directory removal takes a `LazyPath`, for example
  `b.addRemoveDirTree(.{ .cwd_relative = tmp_path })`.
- With `run_step.stdio = .inherit`, a global lock gives one subprocess at a time
  ownership of stdout and stderr. The step always runs when in the graph and
  fails on a crash or nonzero exit status.
- `zig build --watch` works with typical macOS editors via File System Events.
  Watch mode waits 50 ms by default after a file change; set `--debounce <ms>`
  for a different delay.
- `zig build --webui` keeps the process alive with build steps and a manual
  rebuild control. Add `--time-report` for per-step timing and compile-step
  breakdowns by phase, file, and declaration.

### Incremental builds and IDE integration

Incremental compilation remains experimental in Zig 0.15.1. For diagnostics-only
builds, use `-fincremental -fno-emit-bin`, or
`zig build --watch -fincremental -Dno-bin` if the build script exposes `-Dno-bin`.
With ELF linker incremental support in Zig 0.17.0, most projects targeting
`x86_64-linux` can use `zig build -fincremental --watch` to rebuild binaries
incrementally as source files change.

`zig build --listen=-` serves the configured build graph to IDEs and tools.
Clients can inspect steps, options, and dependencies, request specific steps,
and receive step start/completion events with errors and generated files.
The list of exposed module names is still pending. The split of build
configuration and execution into separate processes breaks ZLS compatibility
with Zig 0.17.0.

### C sanitizers and test objects

`-fsanitize-c=full` links the UBSan runtime; `-fsanitize-c=trap` emits traps and
is also available as `zig cc -fsanitize-trap=undefined`. The build field
`sanitize_c` takes `?std.zig.SanitizeC`; migrate booleans to `.full` and `.off`.
Debug C builds include the UBSan runtime by default. Override linkage with
`-fubsan-rt` to include it or `-fno-ubsan-rt` to omit it.

Use `zig test-obj src/root.zig` or `.emit_object = true` in `b.addTest` for a
linkable object. In this mode the build runner does not communicate with the
test runner, and the default runner reports failures over stderr.
