# String writes, conditions, and transactions

Batch attributions: `8.1.0`, `7.2.9`, `9.0.0`, `9.1.0`, `2026-10-valkey-io-valkey-release-notes`, `2026-11-valkey-io-valkey-release-notes`.

## Command recommendations

### Restored command recommendations

Version 9.0 restores the usage recommendation for 25 previously deprecated commands as part of its API compatibility policy.

## Conditional string changes

### Conditional SET with IFEQ (8.1.0)

`SET` with `IFEQ` writes the new value only if the current value equals the comparison value. With `GET`, it returns the previous value whether or not the comparison succeeds.

```text
SET mode off
SET mode on IFEQ off GET
```

### Conditional string writes and deletes in 9.2

`SET mode standby IFNE maintenance` writes only when the current value differs from `maintenance`. `DELEX mode IFEQ standby` deletes a string key only when its value matches, and `DELEX` also accepts `IFNE` to delete on a mismatch.

### Conditional deletion with DELIFEQ (9.0.0)

`DELIFEQ key value` atomically deletes a key when its string value exactly matches the argument. It returns `1` on deletion, `0` for a missing key or a different string, and `WRONGTYPE` for a non-string key. Pass the token from the original acquisition when releasing a lock.

```text
DELIFEQ lock:report token-8342
```

## Transactions and write pauses

### Conditional transaction execution in 9.2

`EXEC` accepts `IFEQ`, `IFNE`, `NX`, and `XX` conditions, allowing multi-key transactions to check values or key existence at execution time without a preceding `WATCH`.

### Paused clients in 7.2.10

Commands covered by a server pause stay paused, including when another client issues `CLIENT UNBLOCK`.

## Atomic writes and expiration

### MSETEX atomic writes with expiration (9.1.0)

`MSETEX numkeys key value [key value ...]` writes all pairs atomically. Append one of `EX` or `PX` for a shared relative TTL, `EXAT` or `PXAT` for a shared Unix deadline, or `KEEPTTL` to preserve each key’s TTL. `EX` and `EXAT` use seconds, and `PX` and `PXAT` use milliseconds. `NX` requires every key to be absent and `XX` requires every key to exist. The integer reply is `1` when all writes succeed or `0` when the condition fails and no keys are written.

```text
MSETEX 2 {session}:a user:1 {session}:b user:2 NX EX 3600
```

### Atomic increments with expiration in 9.2

`INCREX` increments a string key by an integer or float and controls its expiration in the same command, with `NX` and `XX` existence conditions. Use `LBOUND` and `UBOUND` to set bounds and `SATURATE` to clamp the result to those bounds, or use `ENX` and `PERSIST` to control expiration.

### Relative expiration overflow

Versions 8.0.12, 8.1.11, 9.0.7, and 9.1.3 reject relative expiration times in `SET`, `GETEX`, `RESTORE`, and `ValkeyModule_SetExpire` when adding the TTL to the current time would overflow.
