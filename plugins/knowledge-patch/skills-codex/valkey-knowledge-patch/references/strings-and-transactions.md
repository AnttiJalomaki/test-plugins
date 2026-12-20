# String writes, conditions, and transactions

## Conditional writes and deletes

### Conditional SET with IFEQ
Version boundary: Added in 8.1.0

Use `SET key value IFEQ comparison-value` to update a key only if its current value matches the comparison value. With `GET`, the command returns the existing value regardless of whether the comparison matches.

```text
SET job:status pending
SET job:status done IFEQ pending GET
```

Source: <https://valkey.io/blog/valkey-8-1-0-ga>

### Conditional deletion with DELIFEQ
Version boundary: Added in 9.0.0

`DELIFEQ key value` atomically compares the key’s string value and deletes the key on an exact match, which lets a lock holder release its own lock. The command returns `1` for deletion, `0` for a missing key or a mismatch, and `WRONGTYPE` for a non-string key.

```text
SET job:owner worker-17
DELIFEQ job:owner worker-17
```

Source: <https://valkey.io/commands/delifeq/>

### Conditional string writes and deletes
Version boundary: Added in 9.2.0

`SET` accepts `IFNE` to write only when the current value differs from the comparison value. `DELEX` accepts `IFEQ` and `IFNE` to delete a string key on a match or a mismatch, respectively.

```text
SET job:status pending
SET job:status running IFNE done
DELEX job:status IFEQ running
```

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

## Atomic writes, increments, and expiration

### MSETEX atomic writes with expiration
Version boundary: Added in 9.1.0

`MSETEX numkeys key value [key value ...] [NX | XX] [EX seconds | PX milliseconds | EXAT unix-time-seconds | PXAT unix-time-milliseconds | KEEPTTL]` atomically sets all listed keys with a shared expiration or retains their existing TTLs with `KEEPTTL`. Choose at most one expiration option and at most one existence condition. `NX` requires every key to be absent, and `XX` requires every key to exist. Both RESP2 and RESP3 return integer `1` when all writes succeed or `0` when the condition fails and zero keys are written.

```text
MSETEX 2 {session}:user alice {session}:status active NX EX 3600
```

Source: <https://valkey.io/commands/msetex/>

### Atomic increments with expiration
Version boundary: Added in 9.2.0

`INCREX` atomically applies an integer or floating-point increment and can set expiration in the same call. It supports `NX` and `XX` conditions, `LBOUND`, `UBOUND`, and `SATURATE` for bounded increments, and `ENX` and `PERSIST` for expiration control.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Relative expiration overflow
Version boundary: Changed in 8.0.12, 8.1.11, 9.0.7, and 9.1.3

`SET`, `GETEX`, `RESTORE`, and `ValkeyModule_SetExpire` reject relative TTLs that would overflow when added to the current time.

Source: <https://github.com/valkey-io/valkey/releases/tag/8.0.12>, <https://github.com/valkey-io/valkey/releases/tag/8.1.11>, <https://github.com/valkey-io/valkey/releases/tag/9.0.7>, <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

## Transaction conditions

### Conditional transaction execution
Version boundary: Added in 9.2.0

`EXEC` accepts `IFEQ`, `IFNE`, `NX`, and `XX` conditions for optimistic locking in multi-key transactions without `WATCH`.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>
