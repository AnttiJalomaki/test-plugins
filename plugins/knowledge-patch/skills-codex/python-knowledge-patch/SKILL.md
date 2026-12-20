---
name: python-knowledge-patch
description: "Python"
---

# Python knowledge patch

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

- [Asyncio task factories across patch releases](references/concurrency-and-asyncio.md#asyncio-task-factories-across-patch-releases), [Generation-1 garbage collection across patch releases](references/language-and-runtime.md#generation-1-garbage-collection-across-patch-releases)
- [Copying and pickling itertools iterators](references/language-and-runtime.md#copying-and-pickling-itertools-iterators), [Nested argparse groups](references/tooling-debugging-and-testing.md#nested-argparse-groups), [`argparse` destinations for single-dash long options](references/tooling-debugging-and-testing.md#argparse-destinations-for-single-dash-long-options), [SQLite connection and callback arguments](references/data-io-and-serialization.md#sqlite-connection-and-callback-arguments)
- [Day-of-month parsing without a year](references/data-io-and-serialization.md#day-of-month-parsing-without-a-year), [Complex number format codes](references/data-io-and-serialization.md#complex-number-format-codes), [Legacy code-object line tables](references/tooling-debugging-and-testing.md#legacy-code-object-line-tables)
- [Standard headers in the Limited C API](references/c-api-and-extensions.md#standard-headers-in-the-limited-c-api), [Replacing removed C initialization getters](references/c-api-and-extensions.md#replacing-removed-c-initialization-getters), [Emscripten builds for Node.js and browsers](references/build-and-distribution.md#emscripten-builds-for-nodejs-and-browsers)

## Deprecations

- [Exception type names in captured tracebacks](references/tooling-debugging-and-testing.md#exception-type-names-in-captured-tracebacks), [Path component prefixes](references/filesystem-os-and-platforms.md#path-component-prefixes), [Explicit regular expression prefix matching](references/data-io-and-serialization.md#explicit-regular-expression-prefix-matching), [Stream argument on custom logging handlers](references/tooling-debugging-and-testing.md#stream-argument-on-custom-logging-handlers)
- [Bytes comparison warnings](references/tooling-debugging-and-testing.md#bytes-comparison-warnings), [Runtime checks on derived protocols](references/typing-and-introspection.md#runtime-checks-on-derived-protocols), [Deterministic profiling imports](references/tooling-debugging-and-testing.md#deterministic-profiling-imports)
- [Forward declarations for ctypes pointers](references/c-api-and-extensions.md#forward-declarations-for-ctypes-pointers), [Implicit MSVC layout for packed ctypes structures](references/c-api-and-extensions.md#implicit-msvc-layout-for-packed-ctypes-structures), [Tuple arguments for borrowed C API values](references/c-api-and-extensions.md#tuple-arguments-for-borrowed-c-api-values)

## Common workflows

- [Declaring lazy imports](references/language-and-runtime.md#declaring-lazy-imports), [Package startup configuration](references/language-and-runtime.md#package-startup-configuration), [Variables available to legacy `.pth` code](references/language-and-runtime.md#variables-available-to-legacy-pth-code)
- [Building the experimental JIT for runtime opt-in](references/build-and-distribution.md#building-the-experimental-jit-for-runtime-opt-in), [LLVM dependency for JIT builds](references/build-and-distribution.md#llvm-dependency-for-jit-builds), [POSIX virtual environment library layout](references/build-and-distribution.md#posix-virtual-environment-library-layout)
- [Stable ABI for free-threaded extensions](references/c-api-and-extensions.md#stable-abi-for-free-threaded-extensions), [Targeting the free-threaded Stable ABI](references/c-api-and-extensions.md#targeting-the-free-threaded-stable-abi), [Multiarch filenames for Stable ABI extensions](references/c-api-and-extensions.md#multiarch-filenames-for-stable-abi-extensions)
- [Local monitoring event restrictions](references/tooling-debugging-and-testing.md#local-monitoring-event-restrictions), [Separate monitoring events for each branch arm](references/tooling-debugging-and-testing.md#separate-monitoring-events-for-each-branch-arm), [Per-code monitoring of global events](references/tooling-debugging-and-testing.md#per-code-monitoring-of-global-events)
- [Live asyncio task graphs](references/concurrency-and-asyncio.md#live-asyncio-task-graphs), [Sampling profiler commands](references/tooling-debugging-and-testing.md#sampling-profiler-commands), [Binary sampling profile compatibility](references/tooling-debugging-and-testing.md#binary-sampling-profile-compatibility)
