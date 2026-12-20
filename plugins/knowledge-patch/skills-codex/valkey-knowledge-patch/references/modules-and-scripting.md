# Modules and scripting

## Scripting engines, configuration, and termination

### Module-provided scripting engines

Source: `8.1.0`.

Modules can supply scripting engines for `EVAL` scripts and functions invoked with `FCALL`, allowing applications to use runtimes beyond the built-in Lua engine.

### Lua scripting module

Source: `9.1.0`.

The Lua engine ships as a module and can be disabled when scripting is unused. Check the `Scripting Engines` section of `INFO` to see which engines are loaded.

### Null characters in scripts in 8.1.1

Source: `8.1.0`.

Version 8.1.1 restores support for embedded null characters in scripts.

### Lua API startup setting in 8.1.9

Source: `8.1.0`.

Version 8.1.9 honors `lua-enable-insecure-api` when set in the configuration file or on the command line at startup.

### Scripting configuration in 9.0.5

Source: `9.0.0`.

`CONFIG SET lua-enable-insecure-api` takes effect even when the option was set at startup. Unregistering a scripting engine also evicts its cached `EVAL` scripts, so clients need to load them again before calling them by SHA.

### Script cache memory limits in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

Set `maxmemory-scripts` to limit memory used by cached `EVAL` scripts. `SCRIPT LOAD` is subject to the server's global `maxmemory` limit.

### Lua termination across coroutines

Source: `2026-11-valkey-io-valkey-release-notes`.

The November maintenance releases and 9.2.0 detect script timeouts across coroutines. `SCRIPT KILL` and `FUNCTION KILL` can stop execution looping in nested coroutines.

### Lua modules on Alpine and musl

Source: `2026-10-valkey-io-valkey-release-notes`.

Version 9.1.3 fixes a crash on Alpine and other musl systems when Lua is built as a module.

### Sentinel startup scripting

Source: `2026-09-valkey-io-valkey-release-notes`.

Starting with 9.1.2, Sentinel skips loading the built-in Lua scripting engine at startup.

## Loading, callbacks, and timers

### Preserving module load order in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

`CONFIG REWRITE` preserves the order of module load directives, so dependency modules still load before modules that depend on them after a restart.

### Loading modules during data movement in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

`MODULE LOAD` is rejected while async replication loading or atomic slot migration is in progress.

### Module callbacks in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

`ValkeyModule_CallArgv` is public and allows modules to invoke commands through reply callbacks. Global defragmentation callbacks registered with `ValkeyModule_RegisterDefragFunc` receive a time limit and a resumable cursor for work that spans cycles.

### CLUSTER SLOTS from a module timer

Source: `8.0.3`.

Starting in 8.0.10, modules can call `CLUSTER SLOTS` from a timer callback without a client connection.

### Timer callbacks stopping their own timers

Source: `2026-10-valkey-io-valkey-release-notes`.

In 7.2.15, a module timer callback can safely stop its own timer with `ValkeyModule_StopTimer`.

### Module writes during a write pause

Source: `2026-10-valkey-io-valkey-release-notes`.

Versions 8.0.12, 8.1.11, 9.0.7, and 9.1.3 reject module writes from timer callbacks during a write pause such as `CLIENT PAUSE WRITE` or `CLUSTER FAILOVER`. The 8.1.11 notes also cover writes from thread-safe contexts.

## Module bindings, clients, and cluster messages

### Module ACL API return types

Source: `2026-10-valkey-io-valkey-release-notes`.

In 7.2.15, 8.0.12, 8.1.11, 9.0.7, and 9.1.3, the declarations of `ValkeyModule_FreeModuleUser`, `ValkeyModule_ACLAddLogEntry`, and `ValkeyModule_ACLAddLogEntryByUserName` return `int`. Use that return type in module bindings.

### Blocking RESP3 subscribers in modules

Source: `2026-11-valkey-io-valkey-release-notes`.

`ValkeyModule_BlockClient` can block a RESP3 client subscribed to Pub/Sub starting in 8.1.12, 9.0.8, 9.1.4, and 9.2.0.

### Cluster module message type 255

Source: `2026-09-valkey-io-valkey-release-notes`.

In 9.0.6 and 9.1.2, modules can register and receive cluster messages with type `255`.

### Module access to undeclared keys in cluster mode

Source: `2026-10-valkey-io-valkey-release-notes`.

In 9.1.3, when a module command accesses an undeclared key in a different cluster slot, reads and writes resolve to the key's own slot.

## Scans, memory accounting, and builds

### Borrowed module scans in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

`ValkeyModule_ScanKeyRawBorrowed` scans hash, set, and sorted-set elements without allocating a string per element. Both it and `ValkeyModule_ScanKey` skip expired fields still awaiting cleanup in listpack-encoded hashes.

### Checking missing or expired fields in modules

Source: `2026-10-valkey-io-valkey-release-notes`.

Version 9.1.3 makes `ValkeyModule_HashHasStringRef` safe to call for a missing or expired hash field.

### Module external memory accounting in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

Call `ValkeyModule_IncrExternalMemory` and `ValkeyModule_DecrExternalMemory` as a module allocates and frees memory outside the server allocator. The reported memory counts toward `used_memory` and `maxmemory`.

### Active defragmentation build requirement in 8.1.1

Source: `8.1.0`.

Active defragmentation requires a build with vendored jemalloc starting with 8.1.1.

### CMake minimum in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

Building with CMake requires version 3.24 or later.

