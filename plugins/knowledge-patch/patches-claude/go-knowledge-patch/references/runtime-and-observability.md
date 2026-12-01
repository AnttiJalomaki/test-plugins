# Runtime and Observability

## Scheduling, timers, and panic behavior

### Container-aware `GOMAXPROCS`

(1.25.0) The default now accounts for Linux cgroup CPU bandwidth limits, such as Kubernetes CPU limits, and the runtime periodically refreshes it as available CPUs or limits change. A positive `runtime.GOMAXPROCS` setting or a `GOMAXPROCS` environment setting overrides these defaults, `runtime.SetDefaultGOMAXPROCS()` restores them, and `GODEBUG=containermaxprocs=0,updatemaxprocs=0` disables the two changes independently through their respective keys.

### Synchronous timer channels

(1.27.0) The runtime removed `asynctimerchan`. Timer channels from package `time` are always synchronous.

### Nil-pointer checks before error handling

(1.25.0) Code that uses a nil result before checking the error can now panic where Go 1.21 through 1.24 delayed the nil check. For example, check the error from `os.Open` before calling `f.Name()` on the returned file.

### Signal cancellation causes

(1.26.0) After a signal cancels a context from `signal.NotifyContext`, use `context.Cause(ctx)` to read the error identifying the signal.

## Garbage collection, cleanups, and memory

### Green Tea garbage collector build experiment

(1.25-guide) Go 1.25's Green Tea experiment uses scalar scanning even on CPUs with AVX-512. Vector acceleration is planned for Go 1.26 on supported x86 CPUs such as AMD Zen 4 and Intel Ice Lake.

```sh
GOEXPERIMENT=greenteagc go build .
```

### Cleanup scheduling and diagnostics

(1.25.0) `runtime.AddCleanup` callbacks can now run concurrently, so synchronize any shared state they update. Set `GODEBUG=checkfinalizers=1` to check finalizers and cleanups during GC and report their queue lengths on stderr.

### Heap address randomization

(1.26.0) The runtime randomizes the heap base address at startup on 64-bit platforms. The build-time opt-out is `GOEXPERIMENT=norandomizedheapbase64`.

### Linux memory mapping labels

(1.25.0) On Linux kernels with `CONFIG_ANON_VMA_NAME`, Go labels anonymous mappings by purpose, for example `[anon: Go: heap]`. Set `GODEBUG=decoratemappings=0` to disable the labels.

## Tracing and tracebacks

### Trace flight recorder

(1.25.0) Use `runtime/trace.FlightRecorder` to keep recent execution trace data in memory and call `recorder.WriteTo(w)` when an event warrants saving it. Tune the capture window and data size with `trace.FlightRecorderConfig`.

### Tracing programs that crash

(1.23.0) The runtime flushes active trace data on an uncaught panic. Open the resulting file with `go tool trace trace.out`, which now attempts to recover usable data from a damaged trace.

### Trace listener address

(1.27.0) `go tool trace -http=:6060 trace.out` now binds to localhost. To bind to all IPv4 interfaces, pass `-http=0.0.0.0:6060`.

### Multiline fatal error messages

(1.23.0) Runtime tracebacks indent the second and later lines of a panic or fatal error message with one tab. Traceback parsers can use that indentation to distinguish the rest of the message from the first goroutine's stack.

### Recovered and repanicked output

(1.25.0) When a program recovers a panic and repanics with the original value, the fatal traceback now uses a single header such as `panic: PANIC [recovered, repanicked]`.

### Goroutine labels in tracebacks

(1.27.0) Traceback headers include goroutine labels for modules declaring Go 1.27 or later. Set `GODEBUG=tracebacklabels=0` to suppress the labels.

## Profiles and goroutine leaks

### Goroutine leak profile availability and limits

(1.27) The `goroutineleak` profile in `runtime/pprof` is available without `GOEXPERIMENT=goroutineleakprofile`.

(1.27.0) Remove `GOEXPERIMENT=goroutineleakprofile` from build scripts. The experiment setting was deleted.

(1.26.0) Build with `GOEXPERIMENT=goroutineleakprofile go build .` to enable `pprof.Lookup("goroutineleak")` in `runtime/pprof` and the `/debug/pprof/goroutineleak` endpoint when using `net/http/pprof`. The profile can miss permanently blocked goroutines when their synchronization primitive remains reachable through a global or a runnable goroutine.

### Runtime mutex profiles

(1.25.0) For runtime-internal locks, mutex profiles now attribute contention to the end of the critical section that caused it. The `runtimecontentionstacks` GODEBUG setting has been removed.
