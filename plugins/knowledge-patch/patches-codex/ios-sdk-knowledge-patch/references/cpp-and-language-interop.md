# C++, Swift Interop, and Language Runtime Changes

## Allocation and C API availability

### libxml2 custom allocators (18.4)

The SDK deprecates the libxml2 custom allocation API. Replace `xmlMalloc` and `xmlMallocAtomic` with `malloc`, `xmlRealloc` with `realloc`, `xmlFree` with `free`, and `xmlMemStrdup` with `strdup`. Remove assignments to those allocator globals and calls to `xmlMemSetup`, `xmlMemGet`, `xmlGcMemSetup`, and `xmlGcMemGet`. Both libxml2 and libxslt now use the system allocator internally.

### hvf C API availability checking

In SDK 18.4, availability checking for the hvf C APIs is disabled. Define this macro before including any headers to restore the checks.

```c
#define BUILD_FOR_APPLE_SDK 1
```

The 18.5 SDK restores default availability checking for hvf C APIs.

## C++ templates, layout, and headers

### Generic `std::char_traits` template restored (18.5)

Xcode 16.4 restores the base `std::char_traits` template removed in 16.3, so code such as `std::basic_string<long long>` compiles again. The base template remains deprecated and is slated for removal.

### libc++ container layout changes (26.0)

The size of `std::deque` and the unordered associative containers can change if an empty allocator shares a base class across rebound specializations. The size of an enclosing type can also change when it both passes an empty allocator, comparator, or hasher to a standard sequence or associative container member and stores that same type using `[[no_unique_address]]` or empty base optimization.

### C++ headers after an Xcode 26 beta upgrade (26.0)

If standard headers such as `<iostream>` cannot be found after updating from an earlier Xcode 26 beta, remove the stale Command Line Tools header directory.

```sh
sudo rm -rf /Library/Developer/CommandLineTools/usr/include/c++/v1
```

## Swift parameters and C++ interop

### MutableSpan inout parameters (26.0)

A Swift 6.2 function can take `inout MutableSpan<Element>` without an experimental feature flag.

### Inherited C++ shared-reference annotations (26.0)

Swift 6.2 infers `SWIFT_SHARED_REFERENCE` for a C++ type derived from a base carrying that annotation.

## Objective-C runtime and system calls

### Objective-C nonatomic property crashes (26.0)

A crash accessing `0x400000000000bad0` or, on 32-bit watchOS, `0xbad0` can indicate concurrent access to a synthesized nonatomic property while its setter is running.

### Public fileport system calls (18.4)

`fileport_makeport(2)` and `fileport_makefd(2)` are now public APIs with manual pages for converting between file descriptors and Mach fileports.
