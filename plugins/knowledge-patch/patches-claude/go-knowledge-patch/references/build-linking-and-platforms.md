# Build, Linking, and Platforms

## Toolchain installation and bootstrap

### Relocating the Go command

(1.23.0) `GOROOT_FINAL` has no effect in Go 1.23. To expose `go` outside `$GOROOT/bin`, install a symlink to `$GOROOT/bin/go`.

### Bootstrap toolchain requirements

(1.26.0) Go 1.26 requires Go 1.24.6 or later as the bootstrap toolchain.

(1.24.0) Building Go 1.24 from source requires Go 1.22.6 or later to bootstrap the toolchain.

## Linker behavior and executable metadata

### Linker checks for standard-library internals

(1.23.0) The linker keeps a compatibility exception for existing uses found in an open-source corpus and requires a `//go:linkname` directive on the definition for new `//go:linkname` or assembly references to standard-library internal symbols. For debugging, disable the check with `go build -ldflags=-checklinkname=0`.

### Immediate binding for ELF binaries

(1.23.0) Use `go build -ldflags=-bindnow` to resolve function symbols at load time in dynamically linked ELF binaries, including PIEs.

### Default executable build identifiers

(1.24.0) The linker emits a GNU build ID on ELF and a Mach-O UUID on macOS by default, both derived from the Go build ID. Pass `-ldflags='-B none'` to disable the identifier or `-ldflags='-B 0xNNNN'` with a hexadecimal value to override it.

### macOS linker version fields

(1.27.0) Set the OS and SDK versions recorded in `LC_BUILD_VERSION` with linker flags, for example `go build -ldflags='-macos 13.0 -macsdk 26.2.0' .`. The defaults are the oldest supported macOS version and SDK 26.2.0.

### Function entry alignment

(1.25.0) Use `go build -ldflags=-funcalign=32` to request 32-byte alignment for function entries.

### DWARF 5 debug information

(1.25.0) Go 1.25 emits DWARF 5 debug information by default. For tools that need the previous format, build with `GOEXPERIMENT=nodwarf5`.

### ELF dynamic symbol versions

(1.24.0) Use `(*elf.File).DynamicVersions` for versions defined in an ELF file and `DynamicVersionNeeds` for versions required from other ELF objects. `elf.Symbol.HasVersion` and `VersionIndex` identify versioned symbols and their version indexes.

## Cgo compilation and linking

### Cgo linker flags

(1.23.0) `cmd/cgo` accepts `-ldflags` for flags destined for the C linker. The `go` command uses it automatically to avoid argument-length failures with very large `CGO_LDFLAGS` values.

### Cgo type checks

(1.24.0) Cgo detects more cases of incompatible declarations of a single C function across files. The compiler also rejects method declarations whose receiver type aliases a cgo-generated type.

### Internal cgo linking on Windows ARM64

(1.26.0) On `windows/arm64`, build a cgo program with `go build -ldflags=-linkmode=internal .` to select internal linking.

### AddressSanitizer leak detection

(1.25.0) `go build -asan` now enables leak detection at program exit for unfreed C allocations that lack references from either C or Go memory. Run the binary with `ASAN_OPTIONS=detect_leaks=0` to disable leak detection.

## Target architectures and operating systems

### Operating-system requirements

(1.27.0) Go 1.27 requires macOS 13 Ventura or later.

(1.23.0) Go 1.23 requires macOS 11 Big Sur or later.

(1.24.0) Go 1.24 requires Linux kernel 3.2 or newer and is the last release that runs on macOS 11. The 32-bit `windows/arm` port is marked broken.

### OpenBSD on RISC-V

(1.23.0) Go 1.23 adds experimental OpenBSD support for 64-bit RISC-V. To target it, run `GOOS=openbsd GOARCH=riscv64 go build`.

### ARM64 target version

(1.23.0) `GOARM64` selects the minimum target version, from `v8.0` through `v8.9` or `v9.0` through `v9.5`, with `v8.0` as the default. Append `,lse` or `,crypto` to specify hardware extensions, as in `GOARM64=v8.0,lse`.

### RISC-V target profile

(1.23.0) `GORISCV64` defaults to `rva20u64`. Set `GORISCV64=rva22u64` to build for the newer user-mode profile.

### Port changes

(1.25.0) Go 1.25 is the final release with the 32-bit `windows/arm` port. Linux Loong64 adds race detection, `runtime.SetCgoTraceback`, and internal linking for cgo, while Linux RISC-V adds plugin builds and the `GORISCV64=rva23u64` target profile.

### Race detection on Linux RISC-V

(1.26.0) The `linux/riscv64` port now supports running `go test -race`.

### Linux PowerPC64 ELFv2

(1.27.0) Big-endian `linux/ppc64` binaries now use ELFv2, which requires Linux 3.13 or a kernel with the support backported, such as RHEL 7's 3.10 kernel. Cgo, PIE, and external linking are supported with an ELFv2-compatible libc and libraries. Use `CGO_ENABLED=0 go build` for a static pure-Go build when cgo would otherwise be available.

### Plan 9 syscall.Errno

(1.27.0) `syscall.Errno` exists and implements `error` on Plan 9, so portable references to the type compile there. Plan 9 system calls still return `syscall.ErrorString` values.

## WebAssembly and WASI

### WASI reactors and function signatures

(1.24.0) `go:wasmimport` and `go:wasmexport` support signatures with `bool`, `string`, `uintptr`, and certain typed pointers. Build a WASI Preview 1 reactor with `GOOS=wasip1 GOARCH=wasm go build -buildmode=c-shared -o reactor.wasm .`.

### WebAssembly instruction requirements

(1.26.0) Go now emits WebAssembly sign-extension and non-trapping float-to-integer conversion instructions unconditionally. The `GOWASM` options `signext` and `satconv` are ignored, so the target runtime must support those instructions.

### WebAssembly support files

(1.24.0) WebAssembly support files moved from `$GOROOT/misc/wasm` to `$GOROOT/lib/wasm`.

### Wasmtime minimum version

(1.23.0) The `$GOROOT/misc/wasm/go_wasip1_wasm_exec` runner requires Wasmtime 14.0.0 or later.
