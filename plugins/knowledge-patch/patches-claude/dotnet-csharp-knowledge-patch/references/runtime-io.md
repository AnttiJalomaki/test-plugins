# Runtime, I/O, and Core Libraries

## Streams, filesystems, and in-memory data

### Buffered single-byte writes (`10.0-guides`)

`BufferedStream.WriteByte` leaves flushing to the caller. Call `Flush()` where subsequent code needs the buffered bytes to reach the underlying stream.

### Linux filesystem names (`10.0-guides`)

On Linux, `DriveInfo.DriveFormat` now returns Linux filesystem type names. Update comparisons that rely on the previous values.

### Streams over in-memory data

`ReadOnlyMemoryStream`, `WritableMemoryStream`, `ReadOnlySequenceStream`, and `StringStream` expose existing in-memory data as a `Stream` without copying it.

### BitArray construction from spans

`BitArray` constructors accept `ReadOnlySpan<bool>`, `ReadOnlySpan<byte>`, and `ReadOnlySpan<int>`, so callers can pass an existing span directly.

## Compression and archives

### TAR access and change timestamps (`10.0-guides`)

Supply `atime` and `ctime` explicitly when `GnuTarEntry` or `PaxTarEntry` needs to carry them. Both entry types now omit them by default.

### Compression and archive support

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

`System.IO.Compression` supports Zstandard, and ZIP entry reads now validate CRC32 checksums. TAR support includes GNU sparse format 1.0.

### Reusable compression encoders and decoders

Call `Reset()` to reuse a streamless Deflate, ZLib, or GZip encoder or decoder for another payload.

### Zstandard dictionary creation

Zstandard dictionary training returns raw bytes. Pass those bytes to `ZstandardDictionary.Create` to construct the dictionary.

## Time and text

### Integral millisecond overloads (`10.0`)

`TimeSpan.FromMilliseconds(1000L)` now binds to a dedicated `long` overload, including in expression trees. The `FromMilliseconds(long, long)` overload now requires its microseconds argument.

### Span-based Unicode normalization (`10.0`)

`StringNormalizationExtensions` can check whether a `ReadOnlySpan<char>` is normalized and compute the required destination length with `input.GetNormalizedLength(form)`. Use `input.TryNormalize(destination, out int charsWritten, form)` to write the result into a `Span<char>`.

## Layout and hardware intrinsics

### Inline array layout (`10.0-guides`)

Remove the explicit `Size` from `StructLayout` on types marked with `InlineArray`. The runtime requires inline array size to follow from the element type and array length.

### Arm64 SVE nonfaulting loads (`10.0-guides`)

Pass an explicit mask to the Arm64 SVE nonfaulting-load intrinsics when rebuilding callers.

### AVX10.2 intrinsics (`10.0`)

`System.Runtime.Intrinsics.X86.Avx10v2` exposes the x64 intrinsics, but the JIT disables AVX10.2 support by default in .NET 10.

### SIMD lane operations

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

`CreateGeometricSequence`, `Zip`, `Unzip`, and the `Concat` family are available across `Vector64<T>`, `Vector128<T>`, `Vector256<T>`, `Vector512<T>`, and `Vector<T>`.

## Tensors and numeric operations

### Stable tensor APIs and shared slices (`10.0`)

The stable APIs still come from the `System.Numerics.Tensors` package, and slices share their source storage. Use nongeneric `IReadOnlyTensor` for shape and stride metadata. Arithmetic such as `tensor + tensor` depends on the element type implementing the corresponding generic math interface.

### Overlapping tensor storage

`System.Numerics.Tensors` rejects unsupported overlapping storage layouts. Custom strides that yield such layouts can now fail.

### Decimal floating-point and complex numbers

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

`System.Numerics` adds the IEEE 754 decimal floating-point types `Decimal32`, `Decimal64`, and `Decimal128`, plus `Complex<T>` for generic complex arithmetic.

### Generic numeric parsing and random values

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

Use `INumberBase<TSelf>.TryParsePartial` for delimiter-aware numeric parsing. `Random.NextInteger<T>` and `Random.NextBinaryFloat<T>` generate values for generic integer and binary floating-point types, respectively.

## Joins and equality

### LINQ join results

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

`Enumerable`, `Queryable`, and `AsyncEnumerable` support `FullJoin` and offer tuple-returning `Join` and `GroupJoin` overloads that omit a result selector.

### Key-based equality comparers

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

`EqualityComparer<T>.Create` can build a comparer from a key selector, deriving equality and hash codes from the selected key.
