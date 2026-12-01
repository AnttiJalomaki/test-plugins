# Migration, Removals, and Deprecations

## Launcher and VM configuration

### Removed launcher options

Remove `-t`, `-tm`, `-Xfuture`, `-checksource`, `-cs`, and `-noasyncgc` from launch
configurations when upgrading to JDK 24. (Batch `24-migration`.)

### Launcher aliases deprecated for removal

JDK 24 deprecates `-verbosegc`, `-noclassgc`, `-verify`, `-verifyremote`, `-ss`,
`-ms`, and `-mx` for removal. (Batch `24-migration`.)

### Legacy locking modes

JDK 24 deprecates the legacy locking modes represented by `LockingMode`,
`LM_LEGACY`, and `LM_MONITOR` for removal. (Batch `24-migration`.)

### Compressed class pointers

In JDK 25, the explicit `UseCompressedClassPointers` VM option is deprecated
for removal. Let the VM choose whether to use compressed class pointers.
(Batch `25-migration`.)

### VM options deprecated for removal

JDK 26 deprecates `Xmaxjitcodesize`, `AlwaysActAsServerClassMachine`,
`NeverActAsServerClassMachine`, `AggressiveHeap`, and `MaxRAM` for removal.
Review configurations that set these options. (Batch `26-migration`.)

## Desktop, networking, and process support

### Linux desktop GTK 2

JDK 24 removes GTK 2 support for desktop applications on Linux.
(Batch `24-migration`.)

### Linux Sockets Direct Protocol

JDK 26 removes built-in InfiniBand Sockets Direct Protocol support on Linux.
(Batch `26-migration`.)

### macOS Unicode normalization

JDK 26 removes the macOS compatibility property for Unicode Normalization Form D.
(Batch `26-migration`.)

### Linux process launch mechanism

In JDK 25, the Linux `VFORK` process launch mechanism is deprecated for removal.
Review configurations that explicitly select it for `ProcessBuilder` workloads.
(Batch `25-migration`.)

## Locales and time zones

### Legacy short time-zone IDs

JDK 24 removes the JDK 1.1-compatible interpretation of the short time-zone IDs
`EST`, `MST`, and `HST`. (Batch `24-migration`.)

### Legacy locale-code switch

In JDK 25, the `java.locale.useOldISOCodes` system property is deprecated for
removal. (Batch `25-migration`.)

## APIs, modules, and tools

### APIs, modules, and diagnostic tools deprecated for removal

JDK 24 deprecates `java.util.zip.ZipError`, the `jdk.jsobject` module, `jstatd`,
and `jhsdb debugd` for removal. (Batch `24-migration`.)

### Script runner removal

JDK 24 deprecates `jrunscript` for removal. (Batch `24-migration`.)
JDK 26 removes `jrunscript`. Replace invocations in build and deployment scripts
before upgrading. (Batch `26-migration`.)

## JMX compatibility

### Serialization

JDK 24 removes the legacy `serialVersionUID` compatibility logic in JMX.
(Batch `24-migration`.)

### Descriptor XML interchange

In JDK 25, XML interchange through JMX `DescriptorSupport` is deprecated for
removal. (Batch `25-migration`.)
JDK 26 removes XML interchange through JMX `DescriptorSupport`. Update code that
reads or writes descriptors as XML. (Batch `26-migration`.)
