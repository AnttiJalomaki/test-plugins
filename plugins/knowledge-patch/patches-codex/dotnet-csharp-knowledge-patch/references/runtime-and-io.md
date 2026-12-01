# Runtime, Core Libraries, Diagnostics, and I/O

## Layout, time, and text

### Inline array layout

*Source: `10.0-guides`.*

Remove the explicit `Size` from `StructLayout` on types marked with `InlineArray`. The runtime requires inline array size to follow from the element type and array length.

### Integral millisecond overloads

*Source: `10.0`.*

`TimeSpan.FromMilliseconds(1000L)` now binds to a dedicated `long` overload, including in expression trees. The `FromMilliseconds(long, long)` overload now requires its microseconds argument.

### Span-based Unicode normalization

*Source: `10.0`.*

`StringNormalizationExtensions` can check whether a `ReadOnlySpan<char>` is normalized and compute the required destination length with `input.GetNormalizedLength(form)`. Use `input.TryNormalize(destination, out int charsWritten, form)` to write the result into a `Span<char>`.

## Intrinsics, numerics, and tensors

### Arm64 SVE nonfaulting loads

*Source: `10.0-guides`.*

Pass an explicit mask to the Arm64 SVE nonfaulting-load intrinsics when rebuilding callers.

### AVX10.2 intrinsics

*Source: `10.0`.*

`System.Runtime.Intrinsics.X86.Avx10v2` exposes the x64 intrinsics, but the JIT disables AVX10.2 support by default in .NET 10.

### SIMD lane operations

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-dotnet-whats-new-current`.*

`CreateGeometricSequence`, `Zip`, `Unzip`, and the `Concat` family are available across `Vector64<T>`, `Vector128<T>`, `Vector256<T>`, `Vector512<T>`, and `Vector<T>`.

### Decimal floating-point and complex numbers

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-dotnet-whats-new-current`.*

`System.Numerics` adds the IEEE 754 decimal floating-point types `Decimal32`, `Decimal64`, and `Decimal128`, plus `Complex<T>` for generic complex arithmetic.

### Generic numeric parsing and random values

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-dotnet-whats-new-current`.*

Use `INumberBase<TSelf>.TryParsePartial` for delimiter-aware numeric parsing. `Random.NextInteger<T>` and `Random.NextBinaryFloat<T>` generate values for generic integer and binary floating-point types, respectively.

### Stable tensor APIs and shared slices

*Source: `10.0`.*

The stable APIs still come from the `System.Numerics.Tensors` package, and slices share their source storage. Use nongeneric `IReadOnlyTensor` for shape and stride metadata. Arithmetic such as `tensor + tensor` depends on the element type implementing the corresponding generic math interface.

### Overlapping tensor storage

*Source: `2026-12-net-and-c-documentation`.*

`System.Numerics.Tensors` rejects unsupported overlapping storage layouts. Custom strides that yield such layouts can now fail.

## Collections and queries

### BitArray construction from spans

*Source: `2026-12-net-and-c-documentation`.*

`BitArray` constructors accept `ReadOnlySpan<bool>`, `ReadOnlySpan<byte>`, and `ReadOnlySpan<int>`, so callers can pass an existing span directly.

### LINQ join results

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-dotnet-whats-new-current`.*

`Enumerable`, `Queryable`, and `AsyncEnumerable` support `FullJoin` and offer tuple-returning `Join` and `GroupJoin` overloads that omit a result selector.

### Key-based equality comparers

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-dotnet-whats-new-current`.*

`EqualityComparer<T>.Create` can build a comparer from a key selector, deriving equality and hash codes from the selected key.

## Streams and filesystems

### Buffered single-byte writes

*Source: `10.0-guides`.*

`BufferedStream.WriteByte` leaves flushing to the caller. Call `Flush()` where subsequent code needs the buffered bytes to reach the underlying stream.

### Linux filesystem names

*Source: `10.0-guides`.*

On Linux, `DriveInfo.DriveFormat` now returns Linux filesystem type names. Update comparisons that rely on the previous values.

### Streams over in-memory data

*Source: `2026-12-net-and-c-documentation`.*

`ReadOnlyMemoryStream`, `WritableMemoryStream`, `ReadOnlySequenceStream`, and `StringStream` expose existing in-memory data as a `Stream` without copying it.

### Advisory file locking on iOS and tvOS

*Source: `2026-12-net-and-c-documentation`.*

.NET 11 disables advisory file locking by default on iOS and tvOS to avoid operating system termination when an app holding a lock goes into the background.

## Compression and archives

### TAR access and change timestamps

*Source: `10.0-guides`.*

Supply `atime` and `ctime` explicitly when `GnuTarEntry` or `PaxTarEntry` needs to carry them. Both entry types now omit them by default.

### Compression and archive support

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-dotnet-whats-new-current`.*

`System.IO.Compression` supports Zstandard, and ZIP entry reads now validate CRC32 checksums. TAR support includes GNU sparse format 1.0.

### Reusable compression encoders and decoders

*Source: `2026-12-net-and-c-documentation`.*

Call `Reset()` to reuse a streamless Deflate, ZLib, or GZip encoder or decoder for another payload.

### Zstandard dictionary creation

*Source: `2026-12-net-and-c-documentation`.*

Zstandard dictionary training returns raw bytes. Pass those bytes to `ZstandardDictionary.Create` to construct the dictionary.

## Processes and runtime execution

### Runtime termination signals

*Source: `10.0-guides`.*

The .NET runtime leaves termination signal handling to the application or its host. Register a handler if shutdown code depended on the runtime's default handlers.

### Windows child process groups

*Source: `10.0`.*

Set `ProcessStartInfo.CreateNewProcessGroup = true` before starting a child process on Windows. The separate group lets you target signals at the child group independently of the parent.

### Suspended process launch

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-dotnet-whats-new-current`.*

Set `ProcessStartInfo.StartSuspended = true` to create a child process in a suspended state.

### Process lookup, signaling, and exit status

*Source: `2026-12-net-and-c-documentation`.*

Use `Process.TryGetProcessById(pid, out var process)` to check for a process by ID. On a returned process, call `process.Signal(PosixSignal.SIGTERM)` to send a signal and use `ProcessExitStatus` to inspect how a process exited.

### In-process crash reporting

*Source: `2026-12-net-and-c-documentation`.*

In-process crash reports can capture the managed stack trace and runtime state before exit on mobile platforms, Linux, and macOS.

### Runtime Async opt-in

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-dotnet-whats-new-current`.*

Projects targeting `net11.0` can drop `<EnablePreviewFeatures>true</EnablePreviewFeatures>` if Runtime Async was their only reason to enable it.

## Tracing, metrics, and console output

### Default trace propagation

*Source: `10.0-guides`.*

The default trace context propagator now follows the W3C Trace Context standard. Use W3C headers when relying on that default to propagate traces across services.

### Telemetry schema URLs

*Source: `10.0`.*

Set `ActivitySourceOptions.TelemetrySchemaUrl` when constructing an `ActivitySource` to associate an OpenTelemetry schema with its data. `ActivitySource.TelemetrySchemaUrl` and `Meter.TelemetrySchemaUrl` expose the URLs configured at construction.

### Out-of-process activity traces

*Source: `10.0`.*

The `Microsoft-Diagnostics-DiagnosticSource` provider now serializes activity events and links. Set its `FilterAndPayloadSpecs` to `[AS]*/-ParentRateLimitingSampler(100)` to limit serialization to 100 root activities per second across all activity sources.

### Declarative activity tracing

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-dotnet-whats-new-current`.*

`Microsoft.Extensions.Diagnostics` supports rules that configure which activities to trace without registering `ActivityListener` instances yourself.

### MemoryCache telemetry

*Source: `2026-12-net-and-c-documentation`.*

`MemoryCache` exposes built-in OpenTelemetry metrics. The release also renames metric attributes, which affects queries and dashboards that filter on the old names.

### Console color override

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-dotnet-whats-new-current`.*

Set `FORCE_COLOR` to request colored console output.
