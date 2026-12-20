# Filesystem, Buffers, and Streams

## Paths, URLs, and globbing

### UNC paths in file URLs
Version boundary: Changed in 23.6.0

`pathToFileURL()` uses the resolved path when converting a Windows UNC path to a file URL.

Source: <https://nodejs.org/en/blog/release/v23.6.0#commits>

### Windows path normalization
Version boundary: Changed in 23.6.1

The Windows implementation of `path.normalize()` corrects the path traversal behavior tracked as CVE-2025-23084.

Source: nodejs-23.6.1-changelog-v23.md

### Glob exclusion patterns
Version boundary: Changed in 23.7.0

The experimental `node:fs` glob APIs accept an array of glob patterns in `exclude`.

```js
import { globSync } from 'node:fs';

const files = globSync('**/*.js', { exclude: ['**/*.test.js'] });
```

Source: <https://nodejs.org/en/blog/release/v23.7.0#notable-changes>

### Glob exclusion callbacks at the root
Version boundary: Changed in 23.11.0

The `node:fs` glob APIs now apply the `exclude` callback to the root path as well.

Source: <https://nodejs.org/en/blog/release/v23.11.0#commits>

### Glob warning removal
Version boundary: Changed in 24.1.0

Node.js removed the experimental warning from the stable `fs.glob()` API.

Source: <https://nodejs.org/en/blog/release/v24.1.0#commits>

### Byte paths from file URLs
Version boundary: Added in 24.3.0

`fileURLToPathBuffer()` from `node:url` decodes a file URL into a path `Buffer`, including percent-encoded byte sequences that are invalid UTF-8. On POSIX, `fileURLToPathBuffer(new URL('file:///tmp/%FF'))` produces a path ending in the byte `0xff`.

Source: <https://nodejs.org/en/blog/release/v24.3.0#notable-changes>

### Windows reserved device names
Version boundary: Changed in 24.6.0

Node.js now handles reserved Windows device names in UNC paths and recognizes superscript variants of device names.

Source: <https://nodejs.org/en/blog/release/v24.6.0#commits>

### Globbing restricted directories
Version boundary: Changed in 24.6.0

Filesystem globbing now handles restricted directories that previously triggered a spurious `TypeError`.

Source: <https://nodejs.org/en/blog/release/v24.6.0#commits>

### Stable glob matching in `node:path`
Version boundary: Changed in 24.8.0

`path.matchesGlob()` is now stable.

Source: <https://nodejs.org/en/blog/release/v24.8.0#commits>

### Input on invalid file URL path errors
Version boundary: Changed in 24.8.0

Errors with code `ERR_INVALID_FILE_URL_PATH` now expose the input in `error.input`.

Source: <https://nodejs.org/en/blog/release/v24.8.0#commits>

### Following symbolic links in filesystem globs
Version boundary: Added in 24.16.0

Pass `{ followSymlinks: true }` to follow symbolic links to directories during glob traversal, as in `fs.glob('**/*.js', { followSymlinks: true }, callback)`.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### File URLs as glob working directories
Version boundary: Added in 24.1.0

The `cwd` option in `fs.glob()` accepts a file URL. In an ES module, `new URL('.', import.meta.url)` makes globbing relative to the module's directory.

```js
import { glob } from 'node:fs'

glob('*.mjs', { cwd: new URL('.', import.meta.url) }, (err, files) => {
  if (err) throw err
  console.log(files)
})
```

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

## File and directory operations

### Writable `dirent.path`
Version boundary: Changed in 23.2.0

Code can assign to `dirent.path` on an `fs.Dirent` instance.

Source: nodejs-23.2.0-changelog-v23.md

### Deprecated argument types for `fs.existsSync()`
Version boundary: Deprecated in 23.4.0

The `fs.existsSync()` documentation deprecates passing an invalid argument type.

Source: nodejs-23.4.0-changelog-v23.md

### Symlinks in recursive directory listings
Version boundary: Changed in 23.4.0

`fs.readdir()` includes symbolic link entries when both `recursive` and `withFileTypes` are `true`.

Source: nodejs-23.4.0-changelog-v23.md

### `fs.statSync()` on paths that hit `ENOTDIR`
Version boundary: Changed in 23.9.0

If path resolution hits `ENOTDIR`, `fs.statSync(path, { throwIfNoEntry: false })` now returns `undefined`.

Source: <https://nodejs.org/en/blog/release/v23.9.0#commits>

### Removal of `Dirent.path`
Version boundary: Removed in 24.0.0

Use `dirent.parentPath` for the containing directory.

Source: <https://nodejs.org/en/blog/release/v24.0.0#semver-major-commits>

### File descriptors in `fs.truncate()`
Version boundary: Removed in 24.0.0

Use `fs.ftruncate(fd, length, callback)` to truncate an open file by descriptor.

Source: <https://nodejs.org/en/blog/release/v24.0.0#semver-major-commits>

### Explicit resource management for open directories
Version boundary: Added in 24.1.0

An `fs.Dir` opened with `opendir()` can be closed automatically when it leaves an `await using` scope.

```js
import { opendir } from 'node:fs/promises'

{
  await using dir = await opendir('.')
  console.log((await dir.read())?.name)
}
```

Source: <https://nodejs.org/en/blog/release/v24.1.0#notable-changes>

### Callback errors from `Dir.read()`
Version boundary: Changed in 24.1.0

With a valid callback, `dir.read(callback)` reports read failures asynchronously through that callback.

Source: <https://nodejs.org/en/blog/release/v24.1.0#commits>

### Bursts of filesystem watch events
Version boundary: Changed in 24.3.0

The async iterator returned by `watch()` from `node:fs/promises` now handles bursts of filesystem events that arrive between iterations.

Source: <https://nodejs.org/en/blog/release/v24.3.0#notable-changes>

### Repeated directory disposal
Version boundary: Changed in 24.3.0

Disposing an `fs.Dir` more than once is safe. Subsequent disposer calls have no effect.

Source: <https://nodejs.org/en/blog/release/v24.3.0#commits>

### Leaving a file owner or group unchanged
Version boundary: Changed in 24.4.0

`chown()`, `lchown()`, and `fchown()` accept `-1` for a UID or GID to leave that ID unchanged. For example, `chown(path, -1, gid, callback)` changes only the group.

Source: <https://nodejs.org/en/blog/release/v24.4.0#commits>

### Closing directories during garbage collection
Version boundary: Deprecated in 24.9.0

Automatic closing of an `fs.Dir` during garbage collection is deprecated.

Source: <https://nodejs.org/en/blog/release/v24.9.0#commits>

### Recursive `rmdir`
Version boundary: Removed in 25.0.0

The `recursive` option for `fs.rmdir()` reached end of life.

Source: <https://nodejs.org/en/blog/release/v25.0.0#deprecations-and-removals>

### Closing file handles during garbage collection
Version boundary: Removed in 25.0.0

Automatic closing of an `fs.FileHandle` during garbage collection reached end of life.

Source: <https://nodejs.org/en/blog/release/v25.0.0#deprecations-and-removals>

### Ignore events in `fs.watch()`
Version boundary: Added in 25.5.0

Pass the `ignore` option to `fs.watch()` to filter out unwanted filesystem events.

Source: <https://nodejs.org/en/blog/release/v25.5.0#other-notable-changes>

### Enumerable timestamps on `fs.Stats`
Version boundary: Changed in 24.18.0

The `Date` properties on `fs.Stats`, such as `mtime`, are now enumerable.

Source: <https://nodejs.org/en/blog/release/v24.18.0>

### Caller-supplied `readFile()` buffers
Version boundary: Changed in 26.4.0

`readFile()` can now read into a buffer supplied by the caller.

Source: <https://nodejs.org/en/blog/release/v26.4.0>

### Virtual filesystems
Version boundary: Added in 26.4.0

The `node:vfs` module provides a virtual filesystem subsystem. `node:fs/promises` dispatches operations on mounted paths to their virtual filesystem instances.

Source: <https://nodejs.org/en/blog/release/v26.4.0>

### Synchronous writes to virtual file descriptors
Version boundary: Changed in 26.5.0

`fs.writeFileSync()` accepts virtual filesystem file descriptors.

Source: <https://nodejs.org/en/blog/release/v26.5.0>

### Symlinked directories in virtual filesystems
Version boundary: Changed in 26.6.0

Recursive `mkdir` follows symlinks to directories in virtual filesystems.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

### File open flags on Windows
Version boundary: Added in 26.8.0

Windows builds define the file open flags `O_SYNC`, `O_DSYNC`, and `O_DIRECT`.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### Cancellation for `fs.stat()`
Version boundary: Added in 24.16.0

Pass an `AbortSignal` in the options to cancel a pending file status request, for example `fs.stat(path, { signal: controller.signal }, callback)`.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Fundamental block size in filesystem statistics
Version boundary: Added in 24.16.0

The `statfs()` result exposes the filesystem's fundamental block size in bytes as `frsize`.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Optional missing entries in asynchronous stat calls
Version boundary: Added in 24.15.0

With `throwIfNoEntry: false`, `fs.stat()` and `fs.promises.stat()` return `undefined` through the callback or promise when the entry is missing.

```js
import { stat } from 'node:fs/promises';

const info = await stat('optional.json', { throwIfNoEntry: false });
```

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Disposable temporary directories
Version boundary: Added in 24.4.0

`fs.mkdtempDisposableSync()` creates a temporary directory and returns a disposable object with its path. A `using` declaration removes the directory when the scope exits.

```js
import { mkdtempDisposableSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';

{
  using directory = mkdtempDisposableSync(join(tmpdir(), 'node-'));
  console.log(directory.path);
}
```

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Direct filesystem access constants
Version boundary: Deprecated in 24.0.0

Using `fs.F_OK`, `fs.R_OK`, `fs.W_OK`, or `fs.X_OK` now triggers a runtime deprecation.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Temporal filesystem timestamps
Version boundary: Added in 26.2.0

Filesystem metadata from both `Stats` and `BigIntStats` can expose timestamps as `Temporal.Instant` values.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V26.md>

## Buffers

### Buffers backed by resizable ArrayBuffers
Version boundary: Changed in 23.1.0

A `Buffer` created with `Buffer.from(arrayBuffer)` tracks the underlying resizable `ArrayBuffer` as it grows or shrinks.

```js
const arrayBuffer = new ArrayBuffer(10, { maxByteLength: 20 });
const buffer = Buffer.from(arrayBuffer);
arrayBuffer.resize(15);
console.log(buffer.byteLength); // 15
arrayBuffer.resize(5);
console.log(buffer.byteLength); // 5
```

Source: nodejs-23.1.0-changelog-v23.md

### `SlowBuffer` removal and restoration
Version boundary: Removed in 24.0.0

`SlowBuffer` was moved to end-of-life in 24.0.0. Version 24.0.1 restored it with a runtime deprecation.

Source: <https://nodejs.org/en/blog/release/v24.0.0#semver-major-commits>, <https://nodejs.org/en/blog/release/v24.0.1#notable-changes>

### `SlowBuffer`
Version boundary: Removed in 25.0.0

The `SlowBuffer` export was removed from `node:buffer`.

Source: <https://nodejs.org/en/blog/release/v25.0.0#deprecations-and-removals>

### `Buffer.allocUnsafe()` returns uninitialized memory again
Version boundary: Changed in 24.11.1

Node.js 24.11.0 can unintentionally return zero-filled buffers from `Buffer.allocUnsafe()`. Node.js 24.11.1 restores the documented behavior of returning uninitialized memory.

Source: <https://nodejs.org/en/blog/release/v24.11.1#notable-changes>

### Buffer methods on plain `Uint8Array` instances
Version boundary: Changed in 25.5.0

Buffer methods can now be borrowed from `Buffer.prototype` and called with a plain `Uint8Array` as the receiver.

Source: <https://nodejs.org/en/blog/release/v25.5.0#commits>

### Buffer pool size default
Version boundary: Changed in 24.18.0

`Buffer.poolSize` now defaults to 64 KiB.

Source: <https://nodejs.org/en/blog/release/v24.18.0>

### Bounded `Buffer` searches
Version boundary: Added in 24.20.0

`Buffer.indexOf()` and `Buffer.lastIndexOf()` accept an `end` parameter to limit how much of the buffer they search.

Source: <https://nodejs.org/en/blog/release/v24.20.0>

### Transfer of pooled Buffer backing memory
Version boundary: Changed in 24.15.0

The backing `ArrayBuffer` of a pooled `Buffer` can no longer be transferred.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### String writes with the buffer encoding
Version boundary: Changed in 26.3.0

Writable streams reject string chunks written with the `'buffer'` encoding.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V26.md>

## Classic and Web streams

### Abort signals for file handle read streams
Version boundary: Changed in 23.0.0

`fileHandle.createReadStream({ signal: controller.signal })` now honors the supplied `AbortSignal`, so `controller.abort()` cancels the stream.

Source: <https://nodejs.org/en/blog/release/v23.0.0#semver-patch-commits>

### Closed streams in pipelines
Version boundary: Changed in 23.0.0

`stream.pipeline()` now reports an error when asked to pipe to a closed or destroyed stream.

Source: <https://nodejs.org/en/blog/release/v23.0.0#semver-major-commits>

### File-handle Web streams are byte streams
Version boundary: Changed in 23.8.0

`fileHandle.readableWebStream()` always returns a byte stream, including when called without options. A caller can use `getReader({ mode: 'byob' })` to read into its own buffer.

Source: <https://nodejs.org/en/blog/release/v23.8.0#commits>

### Auto-closing file-handle Web streams
Version boundary: Added in 24.2.0

Pass `autoClose: true` to `FileHandle.readableWebStream()` to have the stream close the underlying file handle.

```js
import { open } from 'node:fs/promises'
import { text } from 'node:stream/consumers'

const file = await open('input.txt')
console.log(await text(file.readableWebStream({ autoClose: true })))
```

Source: <https://nodejs.org/en/blog/release/v24.2.0#other-notable-changes>

### UTF-8 output streams
Version boundary: Added in 24.6.0

`node:fs` exports `Utf8Stream`, a UTF-8 output stream ported from SonicBoom.

Source: <https://nodejs.org/en/blog/release/v24.6.0#notable-changes>

### Byte streams from `Readable.toWeb()`
Version boundary: Added in 25.4.0

`Readable.toWeb()` can now produce a readable byte stream, which supports bring-your-own-buffer readers.

Source: <https://nodejs.org/en/blog/release/v25.4.0#commits>

### Pipeline error precedence
Version boundary: Changed in 25.9.0

A stream pipeline preserves the underlying error when an `AbortError` also occurs.

Source: <https://nodejs.org/en/blog/release/v25.9.0#commits>

### Legacy stream modules
Version boundary: Removed in 26.0.0

The legacy modules `_stream_wrap`, `_stream_readable`, `_stream_writable`, `_stream_duplex`, `_stream_transform`, and `_stream_passthrough` are fully removed.

Source: <https://nodejs.org/en/blog/release/v26.0.0#deprecations-and-removals>

### Readable stream chunk boundaries
Version boundary: Changed in 26.0.0

Calling `Readable.read()` without a size now reads one buffered chunk at a time.

Source: <https://nodejs.org/en/blog/release/v26.0.0#semver-major-commits>

### Pausing and resuming destroyed streams
Version boundary: Changed in 24.18.0

Node.js restores the previous behavior of `pause()` and `resume()` on destroyed streams by reverting the change that made these calls no-ops.

Source: <https://nodejs.org/en/blog/release/v24.18.0>

### Readable stream tee
Version boundary: Added in 26.5.0

Node.js exposes `ReadableStreamTee` for splitting a readable stream into two branches.

Source: <https://nodejs.org/en/blog/release/v26.5.0>

### Stable stream composition
Version boundary: Changed in 24.19.0

`stream.compose()` in `node:stream` is now stable.

Source: <https://raw.githubusercontent.com/nodejs/node/v24.19.0/doc/changelogs/CHANGELOG_V24.md>

### Half-open duplex streams in async iteration
Version boundary: Changed in 24.19.0

Async iteration preserves a duplex stream’s half-open state, allowing its writable side to stay open when the readable side ends.

Source: <https://raw.githubusercontent.com/nodejs/node/v24.19.0/doc/changelogs/CHANGELOG_V24.md>

### Windows handles for file streams
Version boundary: Added in 26.8.0

File streams accept a `windowsHandle` option for supplying a Windows handle.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### BYOB request view type
Version boundary: Changed in 24.18.0

When a BYOB request exposes a view, `ReadableStreamBYOBRequest.view` now returns a `Uint8Array`.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Destruction of paired duplex streams
Version boundary: Changed in 24.16.0

Destroying either stream returned by `duplexPair()` also destroys the other stream.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Duplex Web stream conversion option
Version boundary: Changed in 24.15.0

The `Duplex.toWeb()` option `type` was renamed to `readableType`. Use `Duplex.toWeb(duplex, { readableType: 'bytes' })` for a Web readable byte stream.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

## Iterator streams

### Experimental iterator streams
Version boundary: Added in 25.9.0

Node.js includes the experimental `stream/iter` API for iterator-based streams.

Source: <https://nodejs.org/en/blog/release/v25.9.0#commits>

### Nested asynchronous inputs to iterator streams
Version boundary: Changed in 26.6.0

The experimental iterator stream API’s `from()` rejects nested async streamables.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

### Null results from stateful iterator transforms
Version boundary: Changed in 26.6.0

Stateful transforms in experimental iterator streams skip `null` results.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

### Iterator stream broadcast overflow
Version boundary: Changed in 26.6.0

Broadcast overflow in experimental iterator streams is reported as a `RangeError`.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

### Abort handling in iterator streams
Version boundary: Changed in 26.7.0

In experimental iterator streams, `Writer.end()` now honors its `AbortSignal`. An aborted `push()` preserves the signal’s `reason`.

Source: <https://nodejs.org/en/blog/release/v26.7.0>

### Empty broadcast writes in iterator streams
Version boundary: Changed in 26.7.0

The experimental iterator stream broadcast skips zero-byte writes.

Source: <https://nodejs.org/en/blog/release/v26.7.0>

### Pending writes at iterator broadcast completion
Version boundary: Changed in 26.8.0

Iterator stream broadcasts drain pending writes before ending.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### Adapters between iterator streams and classic streams
Version boundary: Added in 24.20.0

The experimental `node:stream/iter` API includes adapters for converting between iterator streams and classic Node.js streams.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Abort reasons in shared and broadcast iterator streams
Version boundary: Changed in 24.20.0

In experimental iterator streams, sharing and broadcasting now propagate the abort signal’s reason.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Iterator selection in `fromSync()`
Version boundary: Changed in 26.6.0

When an input implements both `Symbol.iterator` and `Symbol.asyncIterator`, the experimental iterator stream API’s `fromSync()` uses `Symbol.iterator`.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V26.md>

### Shared buffer chunks in iterator streams
Version boundary: Changed in 26.6.0

Consumers of experimental iterator streams copy chunks backed by a `SharedArrayBuffer`.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V26.md>
