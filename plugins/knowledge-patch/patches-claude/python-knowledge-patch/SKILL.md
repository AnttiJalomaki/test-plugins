---
name: python-knowledge-patch
description: Version-specific Python behavior, migration guidance, and CPython build and extension changes.
---

# Python knowledge patch

Load this skill when checking Python compatibility or working with version-specific Python APIs, tooling, builds, or C extensions. Check the version boundary in the relevant entry before applying its guidance.

## Reference index

- [Build and distribution](references/build-and-distribution.md)
- [C API and extensions](references/c-api-and-extensions.md)
- [Concurrency and asyncio](references/concurrency-and-asyncio.md)
- [Data, I/O, and serialization](references/data-io-and-serialization.md)
- [Filesystems, operating systems, and platforms](references/filesystem-os-and-platforms.md)
- [Language and runtime](references/language-and-runtime.md)
- [Networking and security](references/networking-and-security.md)
- [Tooling, debugging, and testing](references/tooling-debugging-and-testing.md)
- [Typing and introspection](references/typing-and-introspection.md)

## Breaking changes

- [Copying and pickling itertools iterators](references/language-and-runtime.md#copying-and-pickling-itertools-iterators)
- [Nested argparse groups](references/tooling-debugging-and-testing.md#nested-argparse-groups)
- [`argparse` destinations for single-dash long options](references/tooling-debugging-and-testing.md#argparse-destinations-for-single-dash-long-options)
- [SQLite connection and callback arguments](references/data-io-and-serialization.md#sqlite-connection-and-callback-arguments)
- [Legacy code-object line tables](references/tooling-debugging-and-testing.md#legacy-code-object-line-tables)
- [Replacing removed C initialization getters](references/c-api-and-extensions.md#replacing-removed-c-initialization-getters)
- [End of import lines in .pth files](references/language-and-runtime.md#end-of-import-lines-in-pth-files)
- [Required encoding for .pth files](references/language-and-runtime.md#required-encoding-for-pth-files)

## Deprecations

- [Separate monitoring events for each branch arm](references/tooling-debugging-and-testing.md#separate-monitoring-events-for-each-branch-arm)
- [Forward declarations for ctypes pointers](references/typing-and-introspection.md#forward-declarations-for-ctypes-pointers)
- [Implicit MSVC layout for packed ctypes structures](references/typing-and-introspection.md#implicit-msvc-layout-for-packed-ctypes-structures)
- [Explicit regular expression prefix matching](references/data-io-and-serialization.md#explicit-regular-expression-prefix-matching)
- [Runtime checks on derived protocols](references/typing-and-introspection.md#runtime-checks-on-derived-protocols)
- [Legacy C type and module definition APIs](references/c-api-and-extensions.md#legacy-c-type-and-module-definition-apis)
- [Constructing and reinitializing Struct objects](references/data-io-and-serialization.md#constructing-and-reinitializing-struct-objects)
- [Initial data in hashlib constructors](references/networking-and-security.md#initial-data-in-hashlib-constructors)

## Common workflows

- [Virtual environments](references/build-and-distribution.md#virtual-environments)
- [Build metadata and installation paths](references/build-and-distribution.md#build-metadata-and-installation-paths)
- [Limited C API and Stable ABI](references/c-api-and-extensions.md#limited-c-api-and-stable-abi)
- [Asyncio tasks and executors](references/concurrency-and-asyncio.md#asyncio-tasks-and-executors)
- [Configuration and serialization](references/data-io-and-serialization.md#configuration-and-serialization)
- [Imports and lazy imports](references/language-and-runtime.md#imports-and-lazy-imports)
- [Monitoring and profiling](references/tooling-debugging-and-testing.md#monitoring-and-profiling)
- [Annotation evaluation](references/typing-and-introspection.md#annotation-evaluation)
