---
name: python-knowledge-patch
description: "Python"
---

# Python knowledge patch

Load this skill when checking Python version compatibility, updating code for a deprecation or removal, or configuring Python builds and installations.

## References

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

- [AST constructor defaults and validation](references/typing-and-introspection.md#ast-constructor-defaults-and-validation)
- [Asyncio task factories across patch releases](references/concurrency-and-asyncio.md#asyncio-task-factories-across-patch-releases)
- [Copying and pickling itertools iterators](references/language-and-runtime.md#copying-and-pickling-itertools-iterators)
- [Nested argparse groups](references/tooling-debugging-and-testing.md#nested-argparse-groups)
- [SQLite connection and callback arguments](references/data-io-and-serialization.md#sqlite-connection-and-callback-arguments)
- [Replacing removed C initialization getters](references/c-api-and-extensions.md#replacing-removed-c-initialization-getters)
- [Legacy code-object line tables](references/typing-and-introspection.md#legacy-code-object-line-tables)
- [Detecting support for resizing memory maps](references/filesystem-os-and-platforms.md#detecting-support-for-resizing-memory-maps)

## Deprecations

- [Exception type names in captured tracebacks](references/tooling-debugging-and-testing.md#exception-type-names-in-captured-tracebacks)
- [Separate monitoring events for each branch arm](references/tooling-debugging-and-testing.md#separate-monitoring-events-for-each-branch-arm)
- [Forward declarations for ctypes pointers](references/c-api-and-extensions.md#forward-declarations-for-ctypes-pointers)
- [Implicit MSVC layout for packed ctypes structures](references/c-api-and-extensions.md#implicit-msvc-layout-for-packed-ctypes-structures)
- [Explicit regular expression prefix matching](references/language-and-runtime.md#explicit-regular-expression-prefix-matching)
- [Path component prefixes](references/filesystem-os-and-platforms.md#path-component-prefixes)
- [Runtime checks on derived protocols](references/typing-and-introspection.md#runtime-checks-on-derived-protocols)
- [Legacy C type and module definition APIs](references/c-api-and-extensions.md#legacy-c-type-and-module-definition-apis)

## Common workflows

- [Declaring lazy imports](references/language-and-runtime.md#declaring-lazy-imports)
- [Live asyncio task graphs](references/concurrency-and-asyncio.md#live-asyncio-task-graphs)
- [Sampling profiler commands](references/tooling-debugging-and-testing.md#sampling-profiler-commands)
- [Building the experimental JIT for runtime opt-in](references/build-and-distribution.md#building-the-experimental-jit-for-runtime-opt-in)
- [Targeting the free-threaded Stable ABI](references/c-api-and-extensions.md#targeting-the-free-threaded-stable-abi)
- [Package startup configuration](references/language-and-runtime.md#package-startup-configuration)
- [POSIX virtual environment library layout](references/filesystem-os-and-platforms.md#posix-virtual-environment-library-layout)
