# Build and tooling

## Build systems and dependencies

### Autotools removal

(protobuf-migration-guide)

v22 removes Autotools support for building `protoc` and the C++ runtime. Build them with CMake or Bazel. [Build change](https://github.com/protocolbuffers/protobuf/pull/10132)

### Abseil build dependency

(protobuf-migration-guide)

The v22 C++ build requires Abseil LTS 20230125 or later. In Bazel `WORKSPACE` builds, `protobuf_deps()` supplies a pinned Abseil. For v22 CMake builds, the default `module` provider uses the Git submodule when the parent project has not supplied Abseil, and `-Dprotobuf_ABSL_PROVIDER=package` selects a system installation. [Dependency change](https://github.com/protocolbuffers/protobuf/pull/10416)

### CMake dependency resolution

(30.0)

Protobuf’s CMake build fetches dependencies in place of Git submodules.

(30.0-migration)

The per-dependency provider options, such as `protobuf_ABSL_PROVIDER`, were removed. The default checks installed packages first and fetches pinned versions for missing dependencies.

```sh
cmake -S . -B build-local -Dprotobuf_LOCAL_DEPENDENCIES_ONLY=ON
cmake -S . -B build-fetched -Dprotobuf_FORCE_FETCH_DEPENDENCIES=ON
```

The first command requires local packages. The second always fetches the pinned versions.

### CMake test builds

(34.0)

CMake builds now omit Protobuf’s tests by default. Configure with `-Dprotobuf_BUILD_TESTS=ON` to build them.

### CMake generator headers

(34.0-announcement)

CMake installs are slated to omit the private `protoc` generator headers in v34. Check any downstream build that includes those headers from the installed package.

## Bazel configuration and source sets

### Bazel 5.3 minimum in the April 2023 announcement

(protobuf-news)

The April 2023 change drops support for Bazel versions earlier than 5.3. [April 2023 announcement](https://protobuf.dev/news/2023-04-11)

### Bazel 9 support

(35.0)

Protobuf now supports builds with Bazel 9.x.

### Bazel defaults to Bzlmod

(34.0-migration)

Bazel 8 defaults to Bzlmod. When upgrading to v34 from a `WORKSPACE` build, migrate dependency declarations to `MODULE.bazel`.

### Bazel prefers prebuilt protoc

(34.0)

Bazel now prefers a prebuilt `protoc` by default. To build the compiler from source, set `--@protobuf//bazel/flags:prefer_prebuilt_protoc=false`.

### Bazel dependency on `aspect_bazel_lib`

(34.2)

Protobuf no longer pulls in `aspect_bazel_lib` as a Bazel dependency. If your build uses it and relied on Protobuf to bring it in, declare it directly. [Dependency removal](https://github.com/protocolbuffers/protobuf/commit/784a77f6e7705df26380980927623c38d67990be)

### Removed upb Bazel rules directory

(34.0)

Update any direct loads from the old `third_party/upb/upb/bazel` directory. The directory was removed from the Protobuf build.

### Bazel C++ target for MessageSet

(35.0-update-2)

The `//src/google/protobuf/bridge` Bazel package now provides a `cc_proto_library` for `MessageSet`. [Bazel target](https://github.com/protocolbuffers/protobuf/commit/6d23e8ec14908edda3fdb44027eb87b90499f789)

### C sources in the upb Bazel source list

(2026-09-protocolbuffers-protobuf-release-notes)

The `source_files` glob in `upb/port/BUILD` now includes `.c` files. Build rules that consume this source set can receive C sources as well as headers. [Bazel source list](https://github.com/protocolbuffers/protobuf/commit/7ff0f8817b7a35185c94260ae7553b1df50ebbd1)

### Proto toolchain selection

(34.0-announcement)

Proto rules stop reading native `--proto_toolchain_for*` and `--proto_compiler` flags. Enable `--incompatible_enable_proto_toolchain_resolution`, on by default in Bazel 9, then use `register_toolchain()` in `MODULE.bazel` or `WORKSPACE`, or pass `--extra_toolchains`. The transitional Starlark flags are

- `--@protobuf//bazel/flags/cc:proto_toolchain_for_cc`
- `--@protobuf//bazel/flags/java:proto_toolchain_for_java`
- `--@protobuf//bazel/flags/java:proto_toolchain_for_javalite`
- `--@protobuf//bazel/flags:proto_compiler`

(35.1)

Protobuf 35.1 restores the 34.x behavior of reading only the Starlark versions of `--proto_toolchain_for*`. If your build relied on the native flags in 35.0, switch to their Starlark equivalents. [Bazel toolchain change](https://github.com/protocolbuffers/protobuf/commit/1f99c52d771b86ca11274019c9b1a10280dd6050)

### Bazel proto rule flags

(34.0-announcement)

Migrate the other native proto flags to these Starlark labels before their deprecation.

- `--@protobuf//bazel/flags:strict_proto_deps`
- `--@protobuf//bazel/flags:strict_public_imports`
- `--@protobuf//bazel/flags:experimental_proto_descriptor_sets_include_source_info`
- `--@protobuf//bazel/flags/cc:cc_proto_library_header_suffixes`
- `--@protobuf//bazel/flags/cc:cc_proto_library_source_suffixes`

For `protocopt`, use `--@protobuf//bazel/flags/cc:protocopt` on v34.0 and `--@protobuf//bazel/flags:protocopt` from v34.1 onward. The `cc` path becomes a deprecated alias in v34.1 and is scheduled for removal at the next breaking release.

### Bazel ProtoInfo field removal

(34.0-announcement)

Use `ProtoInfo.transitive_sources` in place of `ProtoInfo.transitive_imports`.

## Windows compiler selection

### MSVC support and the opt-out flag

(30.0)

Bazel builds with MSVC error by default in v30. Pass `--define=protobuf_allow_msvc=true` to opt out or use `clang-cl` with Bazel.

(34.0-announcement)

The v34 announcement restores support for Bazel builds with MSVC and removes the need for the `--define=protobuf_allow_msvc` opt-out. Drop that flag from build configurations when upgrading.

### Windows clang-cl toolchain for Bazel

(30.0-migration)

For x64 Windows builds, register the local clang-cl toolchain and a matching execution platform.

**.bazelrc**

```text
common --enable_platform_specific_config
build:windows --extra_toolchains=@local_config_cc//:cc-toolchain-x64_windows-clang-cl
build:windows --extra_execution_platforms=//:x64_windows-clang-cl
```

**MODULE.bazel**

```starlark
bazel_dep(name = "platforms", version = "0.0.10")
bazel_dep(name = "rules_cc", version = "0.0.17")

cc_configure = use_extension("@rules_cc//cc:extensions.bzl", "cc_configure_extension")
use_repo(cc_configure, "local_config_cc")
```

**BUILD**

```starlark
platform(
    name = "x64_windows-clang-cl",
    constraint_values = [
        "@platforms//cpu:x86_64",
        "@platforms//os:windows",
        "@bazel_tools//tools/cpp:clang-cl",
    ],
)
```

For compatibility with both Bazel 7 and 8, use `@rules_cc//cc/private/toolchain:clang-cl` as the compiler constraint. In a WORKSPACE build, load `rules_cc_dependencies` and `rules_cc_toolchains` from `@rules_cc//cc:repositories.bzl` and call them in that order after `protobuf_deps()`. CMake builds can continue to use MSVC.

## Python build rules

### Python Bazel system dependency setup

(30.0)

The `bazel/system_python.bzl` alias was removed. Use `protobuf_deps.bzl` for dependency setup or reference `python/dist/system_python.bzl` directly.

### Python Bazel proto macro

(30.0)

The internal `py_proto_library` macro in `protobuf.bzl` was removed. Load the official `py_proto_library` from `bazel/py_proto_library.bzl` in Protobuf, where it moved from `rules_python` in v29.

### Bazel Python macro deprecation

(36.0)

`internal_py_proto_library` now emits a deprecation warning ahead of planned Q1 2027 breaking changes. Migrate BUILD files that still call it to the public `py_proto_library` rule. [Macro deprecation](https://github.com/protocolbuffers/protobuf/commit/a8d0be3d42e166b642358c7009ee649946b69f63)

## Compiler invocation and output files

### Relative protoc output file paths

(35.0)

`protoc` now fails at file-writing time if an output file path is relative.

### `protoc` ZIP output path validation

(protobuf-releases)

Protobuf v36.0 applies the same path traversal checks to generated ZIP entries as to files written directly to disk. Plugin-generated filenames must stay within the output root. [ZIP output validation](https://github.com/protocolbuffers/protobuf/pull/27171)

### Language-specific compiler prefixes

(36.0)

`protoc` accepts a language-specific prefix flag of the form `--<lang>_prefix`. [Compiler option](https://github.com/protocolbuffers/protobuf/pull/24824)

### Standalone compiler plugins in Bazel

(36.0)

Protobuf now exposes Bazel targets for building standalone code generator plugins. Use these binaries when a build needs to run a generator as a separate `protoc` plugin. [Plugin targets](https://github.com/protocolbuffers/protobuf/pull/23919)

## Distribution and source builds

### C++ CocoaPods distribution

(30.0)

The C++ CocoaPods release was discontinued. Use the upstream release archives. [Protobuf releases](https://github.com/protocolbuffers/protobuf/releases)

### Well-known types in the protoc NuGet package

(35.0)

The `Google.Protobuf.Tools` NuGet package now ships well-known `.proto` files in its `include` directory. Add that directory to the compiler's import path with `-I "$protobuf_tools_package/include"` when compiling schemas that import well-known types.

### C# NuGet author signing

(protobuf-news)

Protobuf announced that it will stop author-signing its C# NuGet packages. CI restores that require a Protobuf author signature can reject packages released after the change. [June 2026 announcement](https://protobuf.dev/news/2026-06-16)

### Java source builds with Maven

(protobuf-news)

Protobuf announced the end of Maven support for building Protobuf Java itself from source. [June 2024 announcement](https://protobuf.dev/news/2024-06-26)
