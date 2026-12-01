# Runtime, Performance, and Diagnostics

## Memory-access and reflection warnings

### First use of Unsafe memory-access methods

By default, JDK 24 emits a runtime warning on the first use of the terminally
deprecated memory-access methods in `sun.misc.Unsafe` (batch `24`).

### Reflective final-field mutation

JDK 26 warns when deep reflection mutates a `final` field (batch `26`).
Use `--enable-final-field-mutation` to grant mutation permission and
`--illegal-final-field-mutation` to control how the runtime handles mutations
made without that permission.

## Runtime images and AOT caches

### Linking without JMODs

JDK 24 adds support for using `jlink` to create a custom runtime image without
the JDK's JMOD files (batch `24`).

### Rebuilding an AOT cache

Rebuild the AOT cache when the application, class path, module path, or JDK
changes. The cache is tied to the inputs used to create it (batch `25-migration`).

### AOT object caches and garbage collectors

JDK 26 lets applications use ahead-of-time object caches with any garbage
collector, including ZGC (batch `26`).

## Garbage collection and JIT configuration

### Generational Shenandoah

Generational Shenandoah is a product feature in JDK 25 (batch `25-migration`).
Launch configurations that used `-XX:+UnlockExperimentalVMOptions` solely to
enable it can drop that flag.

### Experimental Graal JIT removal

JDK 25 removes the optional experimental Graal JIT that shipped in some earlier
JDK builds (batch `25`).

## Monitoring and Flight Recorder

### Removed performance monitoring data

JDK 25 removes PerfData sampling and the `sun.rt._sync*` performance counters
(batch `25-migration`). Move monitoring that relies on them to supported JFR,
JMX, or serviceability APIs.

### CPU-time profiling

Flight Recorder adds experimental CPU-time profiling on Linux in JDK 25
(batch `25`).

### Method timing and tracing

In JDK 25, Flight Recorder can instrument selected methods to measure execution
times or trace individual invocations (batch `25`).
