# Migration, Removals, and Deprecations

## Thread cancellation

JDK 26 removes `Thread.stop()` (batch `26-migration`). Calls fail to compile
against JDK 26, and older bytecode can throw `NoSuchMethodError`. Use interruption
or another cooperative cancellation mechanism.

## Launcher options

Remove `-t`, `-tm`, `-Xfuture`, `-checksource`, `-cs`, and `-noasyncgc` from launch
configurations when upgrading to JDK 24 (batch `24-migration`).

JDK 24 deprecates `-verbosegc`, `-noclassgc`, `-verify`, `-verifyremote`, `-ss`,
`-ms`, and `-mx` for removal (batch `24-migration`).

## APIs, modules, and tools

JDK 24 deprecates `java.util.zip.ZipError`, the `jdk.jsobject` module, `jstatd`,
and `jhsdb debugd` for removal (batch `24-migration`).

`jrunscript` is deprecated for removal in JDK 24 (batch `24-migration`) and
removed in JDK 26 (batch `26-migration`). Replace its invocations in build and
deployment scripts before upgrading.

## JMX serialization and descriptor XML

JDK 24 removes the legacy `serialVersionUID` compatibility logic in JMX
(batch `24-migration`).

XML interchange through JMX `DescriptorSupport` is deprecated for removal in
JDK 25 (batch `25-migration`) and removed in JDK 26 (batch `26-migration`).
Update code that reads or writes descriptors as XML.

## Desktop, time-zone, and locale compatibility

### Linux desktop GTK 2

JDK 24 removes GTK 2 support for desktop applications on Linux
(batch `24-migration`).

### Legacy short time-zone IDs

JDK 24 removes the JDK 1.1-compatible interpretation of the short time-zone IDs
`EST`, `MST`, and `HST` (batch `24-migration`).

### macOS Unicode normalization

JDK 26 removes the macOS compatibility property for Unicode Normalization Form D
(batch `26-migration`).

### Legacy locale-code switch

The `java.locale.useOldISOCodes` system property is deprecated for removal in
JDK 25 (batch `25-migration`).

## Process launch and VM options

### Linux VFORK

The Linux `VFORK` process launch mechanism is deprecated for removal in JDK 25
(batch `25-migration`). Review configurations that explicitly select it for
`ProcessBuilder` workloads.

### Legacy locking modes

JDK 24 deprecates the legacy locking modes represented by `LockingMode`,
`LM_LEGACY`, and `LM_MONITOR` for removal (batch `24-migration`).

### Compressed class pointers

The explicit `UseCompressedClassPointers` VM option is deprecated for removal
in JDK 25 (batch `25-migration`). Let the VM choose whether to use compressed
class pointers.

### Other VM options deprecated for removal

JDK 26 deprecates `Xmaxjitcodesize`, `AlwaysActAsServerClassMachine`,
`NeverActAsServerClassMachine`, `AggressiveHeap`, and `MaxRAM` for removal
(batch `26-migration`). Review configurations that set these options.
