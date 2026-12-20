# Modules and scripting

## Scripting engines and Lua configuration

### Scripting engines in modules
Version boundary: Added in 8.1.0

Modules can implement scripting engines to support other languages and runtimes for `EVAL` and `FCALL`.

Source: <https://valkey.io/blog/valkey-8-1-0-ga>

### Lua scripting module
Version boundary: Changed in 9.1.0

The Lua scripting engine moves into a module, so operators can disable it. The `Scripting Engines` section of `INFO` shows which engines are loaded.

Source: <https://valkey.io/blog/valkey-9-1-delivers-improvements-in-security-performance-and-more/>

### Null characters in scripts
Version boundary: Changed in 8.1.1

Scripts can contain null characters again.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

### Lua API startup configuration
Version boundary: Changed in 8.1.9

Enabling `lua-enable-insecure-api` now takes effect at startup when set in the configuration file or on the command line.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

### Lua API runtime configuration
Version boundary: Changed in 9.0.5

Changes to `lua-enable-insecure-api` via `CONFIG SET` take effect even if the option was set at startup.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.0.5/00-RELEASENOTES>

## Script and function memory and execution

### FUNCTION FLUSH memory reclamation
Version boundary: Changed in 8.0.10

`FUNCTION FLUSH` releases the Lua VM memory used by functions.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.0.10/00-RELEASENOTES>

### EVAL cache when removing a scripting engine
Version boundary: Changed in 9.0.5

Unregistering a scripting engine also removes that engine’s cached `EVAL` scripts.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.0.5/00-RELEASENOTES>

### Script cache memory limits
Version boundary: Added in 9.2.0

`maxmemory-scripts` limits memory used by cached `EVAL` scripts. `SCRIPT LOAD` is flagged `DENYOOM` and respects the global `maxmemory` limit.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Lua termination across coroutines
Version boundary: Changed in 7.2.16, 8.0.13, 8.1.12, 9.0.8, 9.1.4, and 9.2.0

`SCRIPT KILL` and `FUNCTION KILL` can stop Lua code running in nested coroutines. Timeout detection also accounts for work spread across coroutines.

Source: <https://github.com/valkey-io/valkey/releases/tag/7.2.16>, <https://github.com/valkey-io/valkey/releases/tag/8.0.13>, <https://github.com/valkey-io/valkey/releases/tag/8.1.12>, <https://github.com/valkey-io/valkey/releases/tag/9.0.8>, <https://github.com/valkey-io/valkey/releases/tag/9.1.4>, <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

## Module loading

### Lua modules on Alpine and musl
Version boundary: Changed in 9.1.3

Alpine/musl builds with Lua as a module include a fix for a crash caused by a clock symbol conflict.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

### Preserving module load order
Version boundary: Changed in 9.2.0

`CONFIG REWRITE` preserves module load order so dependencies can load in the same order after a restart.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Loading modules during data movement
Version boundary: Changed in 9.2.0

`MODULE LOAD` is rejected during asynchronous replication loading and atomic slot migration.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

## Module callbacks and command invocation

### CLUSTER SLOTS in module timer callbacks
Version boundary: Changed in 8.0.10

Modules can call `CLUSTER SLOTS` from timer callbacks without a client connection.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.0.10/00-RELEASENOTES>

### Stopping a module timer from its callback
Version boundary: Changed in 9.0.6 and 9.1.2

A module timer callback can call `ValkeyModule_StopTimer` to stop its own timer.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.6>, <https://github.com/valkey-io/valkey/releases/tag/9.1.2>

### Public module command callback API
Version boundary: Changed in 9.2.0

`ValkeyModule_CallArgv` is public and supports command invocation through reply callbacks.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Resumable module defragmentation callbacks
Version boundary: Changed in 9.2.0

Global callbacks registered through `ValkeyModule_RegisterDefragFunc` receive a time limit and a resumable cursor.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Module writes during a write pause
Version boundary: Changed in 8.0.12, 8.1.11, 9.0.7, and 9.1.3

Valkey rejects write commands from modules while writes are paused, including timer callback writes during `CLIENT PAUSE WRITE` or `CLUSTER FAILOVER`. The 8.1.11 notes explicitly include writes from thread-safe contexts.

Source: <https://github.com/valkey-io/valkey/releases/tag/8.0.12>, <https://github.com/valkey-io/valkey/releases/tag/8.1.11>, <https://github.com/valkey-io/valkey/releases/tag/9.0.7>, <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

### Blocking RESP3 subscribers in modules
Version boundary: Changed in 8.1.12, 9.0.8, 9.1.4, and 9.2.0

`ValkeyModule_BlockClient` can block RESP3 clients while they are subscribed to Pub/Sub channels. Earlier releases returned `ENOTSUP` for these clients.

Source: <https://github.com/valkey-io/valkey/releases/tag/8.1.12>, <https://github.com/valkey-io/valkey/releases/tag/9.0.8>, <https://github.com/valkey-io/valkey/releases/tag/9.1.4>, <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

## Module data access and cluster messages

### Cluster module message type 255
Version boundary: Changed in 9.0.6 and 9.1.2

Cluster modules can register and receive messages of type `255`.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.6>, <https://github.com/valkey-io/valkey/releases/tag/9.1.2>

### Module access to undeclared keys in cluster mode
Version boundary: Changed in 9.1.3

When a module command accesses an undeclared key in a different cluster slot, the read or write uses that key's slot.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

### Checking missing or expired hash fields in modules
Version boundary: Changed in 9.1.3

Modules can call `ValkeyModule_HashHasStringRef` on a missing or expired field safely.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

### Borrowed module scans
Version boundary: Added in 9.2.0

`ValkeyModule_ScanKeyRawBorrowed` scans hashes, sets, and sorted sets without allocating a string per element. Both `ValkeyModule_ScanKey` and the borrowed scan skip expired fields still awaiting cleanup in listpack-encoded hashes.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

## Module ACLs, latency, and memory accounting

### Module ACL API return types
Version boundary: Changed in 7.2.15, 8.0.12, 8.1.11, 9.0.7, and 9.1.3

The module API declares `ValkeyModule_FreeModuleUser`, `ValkeyModule_ACLAddLogEntry`, and `ValkeyModule_ACLAddLogEntryByUserName` as returning `int`, matching their implementations.

Source: <https://github.com/valkey-io/valkey/releases/tag/7.2.15>, <https://github.com/valkey-io/valkey/releases/tag/8.0.12>, <https://github.com/valkey-io/valkey/releases/tag/8.1.11>, <https://github.com/valkey-io/valkey/releases/tag/9.0.7>, <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

### Module latency samples with monitoring disabled
Version boundary: Changed in 7.2.9

The module API's `LatencyAddSample` skips recording samples when `latency-monitor-threshold` is set to `0`.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/7.2.14/00-RELEASENOTES>

### Module external memory accounting
Version boundary: Added in 9.2.0

`ValkeyModule_IncrExternalMemory` and `ValkeyModule_DecrExternalMemory` let modules account for allocations outside the server allocator in `used_memory` and toward `maxmemory`.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>
