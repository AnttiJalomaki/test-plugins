# Runtime, GC, AOT, and Diagnostics

## Linking runtime images without JMODs

JDK 24 adds support for using `jlink` to create a custom runtime image without
the JDK's JMOD files. (Batch `24`.)

## Memory-access and mutation warnings

### First use of Unsafe memory-access methods

By default, JDK 24 emits a runtime warning on the first use of the terminally
deprecated memory-access methods in `sun.misc.Unsafe`. (Batch `24`.)

### Reflective final-field mutation

JDK 26 warns when deep reflection mutates a `final` field.
Use `--enable-final-field-mutation` to grant mutation permission and
`--illegal-final-field-mutation` to control how the runtime handles mutations
made without that permission. (Batch `26`.)

## Garbage collection and AOT caches

### Generational Shenandoah launch configurations

Generational Shenandoah is a product feature in JDK 25. Launch configurations
that used `-XX:+UnlockExperimentalVMOptions` solely to enable it can drop that
flag. (Batch `25-migration`.)

### AOT cache rebuilds

Rebuild the AOT cache when the application, class path, module path, or JDK
changes. The cache is tied to the inputs used to create it.
(Batch `25-migration`.)

### AOT object caches and garbage collectors

JDK 26 lets applications use ahead-of-time object caches with any garbage
collector, including ZGC. (Batch `26`.)

## Flight Recorder and performance monitoring

### Experimental CPU-time profiling

In JDK 25, Flight Recorder adds experimental CPU-time profiling on Linux.
(Batch `25`.)

### Method timing and tracing

In JDK 25, Flight Recorder can instrument selected methods to measure execution
times or trace individual invocations. (Batch `25`.)

### Removed performance monitoring data

JDK 25 removes PerfData sampling and the `sun.rt._sync*` performance counters.
Move monitoring that relies on them to supported JFR, JMX, or serviceability
APIs. (Batch `25-migration`.)

## Experimental Graal JIT removal

JDK 25 removes the optional experimental Graal JIT that shipped in some earlier
JDK builds. (Batch `25`.)
