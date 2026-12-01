# Language, Runtime, and Interoperability

## C APIs and allocation

### libxml2 custom allocators (18.4)

The SDK deprecates the libxml2 custom allocation API. Replace `xmlMalloc` and `xmlMallocAtomic` with `malloc`, `xmlRealloc` with `realloc`, `xmlFree` with `free`, and `xmlMemStrdup` with `strdup`. Remove assignments to those allocator globals and calls to `xmlMemSetup`, `xmlMemGet`, `xmlGcMemSetup`, and `xmlGcMemGet`. Both libxml2 and libxslt now use the system allocator internally.

### hvf C API availability checking

In the 18.4 SDK, availability checking for the hvf C APIs is disabled. Define this macro before including any headers to restore the checks.

```c
#define BUILD_FOR_APPLE_SDK 1
```

The 18.5 SDK restores default availability checking for hvf C APIs.

### Public fileport system calls (18.4)

`fileport_makeport(2)` and `fileport_makefd(2)` are now public APIs with manual pages for converting between file descriptors and Mach fileports.

## C++ library and Swift interoperability

### Generic `std::char_traits` template restored (18.5)

Xcode 16.4 restores the base `std::char_traits` template removed in 16.3, so code such as `std::basic_string<long long>` compiles again. The base template remains deprecated and is slated for removal.

### libc++ container layout changes (26.0)

The size of `std::deque` and the unordered associative containers can change if an empty allocator shares a base class across rebound specializations. The size of an enclosing type can also change when it both passes an empty allocator, comparator, or hasher to a standard sequence or associative container member and stores that same type using `[[no_unique_address]]` or empty base optimization.

### MutableSpan inout parameters (26.0)

A Swift 6.2 function can take `inout MutableSpan<Element>` without an experimental feature flag.

### Inherited C++ shared-reference annotations (26.0)

Swift 6.2 infers `SWIFT_SHARED_REFERENCE` for a C++ type derived from a base carrying that annotation.

## Strings, dates, and Objective-C runtime behavior

### ISO 8601 fractional seconds (26.0)

`Date.ISO8601FormatStyle` parsing now accepts timestamps with or without fractional seconds regardless of the `includingFractionalSeconds` setting.

### UTF-16 byte counts (26.0)

`lengthOfBytes(using: .utf16)` can return an incorrect length for Swift strings on this release. The issue also affects `lengthOfBytesUsingEncoding:` with `NSUTF16StringEncoding` or `NSUnicodeStringEncoding` on bridged strings.

### Objective-C nonatomic property crashes (26.0)

A crash accessing `0x400000000000bad0` or, on 32-bit watchOS, `0xbad0` can indicate concurrent access to a synthesized nonatomic property while its setter is running.

## Metal rendering and diagnostics

### Metal 4 indirect-command-buffer residency (26.0)

With Metal 4 command encoders, add render and compute pipelines that support indirect command buffers to the residency sets.

### Metal 4 debugging tools (26.0)

Metal Debugger lacks shader debugging for Metal 4 and support for its sparse resources. If Metal Shader Validation fails for a Metal 4 ray tracing pipeline, disable validation selectively for that pipeline.
