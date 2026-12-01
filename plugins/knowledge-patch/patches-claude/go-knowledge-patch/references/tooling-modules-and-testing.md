# Tooling, Modules, and Testing

## Security updates and release support

### Go 1.27 security updates

(2026-11-go-release-notes) Upgrade Go 1.27 installations to Go 1.27.4 for security fixes in cgo, the `go` command, the compiler, the linker, and `net/http`. Go 1.27.4 also includes the earlier security fixes shipped in Go 1.27.3 for `crypto/x509` and in Go 1.27.2 for the `go` command, `crypto/tls`, `html/template`, `net/http`, `net/textproto`, and `os`.

### Supported Go release lines

(rolling-2026-08-19) Go 1.25 reached end of support with the release of Go 1.27.0 on August 19, 2026, the same day Go 1.25.14 shipped. The latest releases on the two supported lines were Go 1.26.7 and Go 1.27.0.

## Command migrations and modernization

### Removal of `go tool doc`

(1.26.0) Replace `go tool doc` in scripts with `go doc`, passing the same arguments and flags.

### Tools built on demand

(1.25.0) The Go distribution ships core tool binaries such as the compiler and linker. Invoke other tools through `go tool`, which can build and run them on demand.

### Tool response files

(1.27.0) The `compile`, `link`, `asm`, `cgo`, `cover`, and `pack` tools accept GCC-style response files. For example, run `go tool compile @compile.rsp` with `-o "build output.o" main.go` in the response file. Arguments can use single or double quotes, escapes, and backslash-newline continuations.

### Retired GODEBUG declarations

(1.27.0) A removed setting in a `go.mod` `godebug` entry or a `//go:debug` directive is accepted only at its final default value. The Go command rejects a declaration that selects an older behavior.

### Modernization analyzers and API migrations

(1.26.0) Run `go fix ./...` to apply the new modernization analyzers. Annotate a forwarding function with `//go:fix inline` to let the inliner rewrite its call sites as part of an API migration.

(1.27) `go fix` adds the `atomictypes`, `embedlit`, `slicesbackward`, and `unsafefuncs` analyzers.

(1.27.0) The `fmtappendf` analyzer was removed, and `waitgroup` was renamed to `waitgroupgo`.

## Module configuration, tools, and fetching

### Default version in new modules

(1.26.0) With a stable Go 1.N toolchain, `go mod init` writes `go 1.(N-1).0`, so Go 1.26 writes `go 1.25.0`. Prerelease toolchains go back two minor versions. To set a different minimum, run a command such as `go get go@1.26.0` after initialization.

### Toolchain directives during version updates

(1.25.0) When the Go command updates the `go` directive in `go.mod` or `go.work`, it stops adding a `toolchain` directive for the running command's version.

### Consolidating module requirements

(1.27) `go mod tidy` merges scattered `require` blocks in `go.mod` into separate blocks for direct and indirect dependencies.

(1.27.0) Require block consolidation applies to modules declaring `go 1.27` or later. `go mod tidy` preserves attached comments and moves comments for a block mixing direct and indirect requirements to the direct block.

### Bulk commands for module tools

(1.24.0) The `tool` package pattern matches all tools declared in the current module. Run `go get tool` to upgrade them together or `go install tool` to install their binaries in `GOBIN`.

### Excluding directories from package patterns

(1.25.0) Add `ignore ./generated` to `go.mod` to exclude that directory tree from package patterns such as `all` and `./...`. Module zip files still include the tree.

### Workspace package pattern

(1.25.0) Run `go list work` to list the packages in all workspace modules. In module mode, `work` matches the packages in the single work module.

### Module roots inside repositories

(1.25.0) A vanity module's `go-import` metadata can specify a fourth field for the repository subdirectory containing the module root.

```html
<meta name="go-import" content="example.com/widget git https://example.com/mono modules/widget">
```

### Bazaar module fetching

(1.27.0) The Go command dropped `bzr` support. Modules hosted in Bazaar repositories now need another distribution path, such as a module proxy.

### Module checksums in `go list`

(1.23.0) `go list -m -json` can now report the module checksum in `Sum` and its `go.mod` checksum in `GoModSum`.

## Documentation, build information, and caching

### Browser documentation

(1.25.0) Run `go doc -http net/http.Client` to start a local documentation server and open the requested object's documentation in a browser.

### Version-specific documentation

(1.27) Run `go doc example.com/pkg@v1.2.3` to look up documentation for a specific package version.

### Executable examples in go doc

(1.27.0) Run `go doc -ex bytes` to list executable examples. Run `go doc bytes.ExampleBuffer` to print the named example's source and comments.

### Main module versions in build info

(1.24.0) `go build` derives `debug.BuildInfo.Main.Version` in the binary from VCS tags or the commit and adds `+dirty` when uncommitted changes are present. Use `go build -buildvcs=false` to omit VCS information.

### Build information as JSON

(1.25.0) Run `go version -m -json ./app` to read the embedded `runtime/debug.BuildInfo` as JSON.

### External build and test cache

(1.24.0) Set `GOCACHEPROG` to a program that implements the Go command's JSON cache protocol to provide the build and test caches through a child process. The setting is available without a `GOEXPERIMENT` flag.

## Vet diagnostics

### Standard-library version checks during tests

(1.27.0) `go test` runs the `stdversion` vet check by default. It reports references to standard-library symbols newer than the Go version in force for the file, based on the module's `go` directive and the file's build constraints.

### New vet diagnostics

(1.24.0) For code with a language version of Go 1.24 or later, `go vet` flags `fmt.Printf(s)` with a nonconstant format string and zero formatting arguments. It also reports point-release build constraints such as `go1.23.1` and variables declared in three-clause `for` loops that contain a lock.

### New vet diagnostics

(1.25.0) `go vet` reports misplaced `sync.WaitGroup.Add` calls, such as a call inside the goroutine it counts. It also flags address construction for `net.Dial` that uses `fmt.Sprintf("%s:%d", host, port)`, so use `net.JoinHostPort(host, strconv.Itoa(port))` to handle IPv6 hosts.

## Structured output, test metadata, and artifacts

### Structured build output

(1.24.0) `go build -json` and `go install -json` report build output and failures as JSON on stdout. `go test -json` interleaves build events with test events using new `Action` values. Set `GODEBUG=gotestjsonbuildtext=1` to restore text build output for existing test consumers.

### Typed JSON test output

(1.27.0) An event with `"Action":"output"` from `go test -json` can include an `OutputType` field. Values include `error`, `error-continue`, and `frame`.

### Test attributes and output writers

(1.25.0) `T.Attr`, `B.Attr`, and `F.Attr` attach string metadata such as `t.Attr("component", "storage")`, which appears as an `attr` action in `go test -json`. Their `Output()` methods return an `io.Writer` for indented test log output without source locations.

### Keeping test artifacts

(1.26.0) Write output files under `t.ArtifactDir()`, `b.ArtifactDir()`, or `f.ArtifactDir()`. Run `go test -artifacts -outputdir="$PWD" ./...` to keep those directories and have their paths logged on first use. Without `-artifacts` the directories are temporary.

### Allocation measurements during parallel tests

(1.25.0) `testing.AllocsPerRun` now panics while parallel tests are running. Measure allocations from a test that runs serially.

## Deterministic concurrency tests

### Stable `testing/synctest` entry point

(1.25.0) Use `synctest.Test(t, func(t *testing.T) { /* test body */ })` with the callback's `t`. The old `synctest.Run` API requires `GOEXPERIMENT=synctest` in Go 1.25 and is scheduled for removal in Go 1.26.

### `synctest.Wait` and fake time

(1.24-guide) Run Go 1.24 tests with `GOEXPERIMENT=synctest go test` to enable `testing/synctest`. In a `synctest.Run` bubble, once every goroutine is durably blocked, a pending `synctest.Wait` returns before fake time advances. Call `Wait` after sleeping to let any work triggered by the timer settle before asserting on it. The race detector recognizes `Wait` as synchronization.

```go
package timeout_test

import (
    "context"
    "testing"
    "testing/synctest"
    "time"
)

func TestTimeout(t *testing.T) {
    synctest.Run(func() {
        ctx, cancel := context.WithTimeout(context.Background(), time.Second)
        defer cancel()

        synctest.Wait()
        if err := ctx.Err(); err != nil {
            t.Fatalf("before timeout, ctx.Err() = %v; want nil", err)
        }

        time.Sleep(time.Second)
        synctest.Wait()
        if err := ctx.Err(); err != context.DeadlineExceeded {
            t.Fatalf("after timeout, ctx.Err() = %v; want DeadlineExceeded", err)
        }
    })
}
```

### Operations that durably block a goroutine

(1.24-guide) A blocked send or receive counts on nil channels and channels created inside the bubble. A blocked `select` counts only when every case is durably blocking. `time.Sleep`, `sync.Cond.Wait`, and `sync.WaitGroup.Wait` also count. Sending or receiving on a bubble-created channel from outside its bubble panics.

A blocked mutex acquisition, an operation blocked on a channel created outside the bubble, or external I/O can keep the bubble from becoming durably blocked. For network tests, create in-memory connections with `net.Pipe` inside the bubble so blocked reads and writes can count.

### Bubble shutdown

(1.24-guide) `synctest.Run` waits for every goroutine in the bubble to exit, so tests must arrange for background goroutines to stop. If all remaining goroutines are durably blocked and advancing the fake clock cannot unblock them, `Run` panics.
