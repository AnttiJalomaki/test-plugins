# I/O, formatting, compression, and networking

## Buffered stream migration

### Adapting and using buffered I/O interfaces

Batch: `0.15.1`.

The caller supplies the buffer for `std.Io.Reader` and `std.Io.Writer`, and the implementation sets its minimum size. For example, `reader.takeDelimiterExclusive('\n')` can report `error.StreamTooLong` when the line exceeds the buffer or `error.ReadFailed` when the underlying implementation has the error details.

```zig
var adapter = old_writer.adaptToNewApi(&.{});
const writer: *std.Io.Writer = &adapter.new_interface;
try writer.print("{s}", .{"example"});
```

### Removed stream wrappers

Batch: `0.15.1`.

The new interfaces replace `std.io.GenericReader`, `GenericWriter`, `AnyReader`, and `AnyWriter`, and incorporate the buffering formerly provided by `BufferedReader` and `BufferedWriter`. For the removed `CountingWriter`, use `std.Io.Writer.Discarding` and its count, `std.Io.Writer.Allocating` and its accumulated length, or `std.Io.Writer.fixed` and its `end` position, depending on where the bytes go.

### File I/O interfaces

Batch: `0.15.1`.

Use `std.fs.File.Reader` and `Writer` for operations that previously sought on a raw handle or used `std.io.SeekableStream`, and use `File.Reader.sendFile` in place of `std.posix.sendfile`. `Dir.atomicFile` now takes a `write_buffer` option and gives you a `File.Writer`, which also replaces the removed `File.writeFileAll` and `File.writeFileAllUnseekable` methods.

### Removed FIFO and ring buffers

Batch: `0.15.1`.

`std.fifo.LinearFifo` and `std.RingBuffer` were removed. Use `std.Io.Reader` or `std.Io.Writer` for buffered byte-stream use cases.

## Formatting

### Custom formatting state

Batch: `0.15.1`.

Custom `format` methods receive `*std.Io.Writer` and return `std.Io.Writer.Error!void`. To pass per-call state, return `std.fmt.Alt(Context, Context.render)` with `.data` initialized to the context and print it with `{f}`.

### Built-in formatting specifiers

Batch: `0.15.1`.

Use `{t}` for tag or error names, `{b64}` for standard base64, `{x}` or `{X}` for slice hex, `{B}` or `{Bi}` for byte sizes, and `{D}` for durations. Integer specifiers such as `{d}` dispatch to a custom type's `formatNumber` method, and alignment widths count bytes.

## Compression

### Flate decompression

Batch: `0.15.1`.

`std.compress.flate.Decompress` takes an explicit container and a buffer. The standard library removed flate compression, and this decompressor leaves checksum calculation to the caller.

```zig
var window: [std.compress.flate.max_window_len]u8 = undefined;
var decompress: std.compress.flate.Decompress = .init(reader, .zlib, &window);
const decompressed: *std.Io.Reader = &decompress.reader;
```

## HTTP and TLS

### HTTP and TLS stream interfaces

Batch: `0.15.1`.

`std.http.Server.init` takes the input and output interfaces, for example `std.http.Server.init(conn_reader.interface(), &conn_writer.interface)` for a network stream. `std.crypto.tls.Client` also depends on those I/O interfaces instead of file or network types.

### HTTP client response lifetimes

Batch: `0.15.1`.

Use `request`, `sendBodiless`, and `receiveHead` for a GET. Read or copy any needed strings from `response.head` before calling `response.reader(buffer)`, which invalidates them.

```zig
var req = try client.request(.GET, uri, .{});
defer req.deinit();
try req.sendBodiless();
var response = try req.receiveHead(&.{});
var buffer: [1024]u8 = undefined;
const body = response.reader(&buffer);
```
