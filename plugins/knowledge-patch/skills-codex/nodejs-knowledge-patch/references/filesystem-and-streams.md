# Filesystem, Buffers, and Streams

Use the version-specific guidance below. Source batch labels identify attribution; titles and prose retain any more specific release scope.

## Contents

- [Filesystem migrations, directories, and explicit cleanup](#filesystem-migrations-directories-and-explicit-cleanup)
- [Paths, copies, status, and file operations](#paths-copies-status-and-file-operations)
- [Filesystem globbing and watches](#filesystem-globbing-and-watches)
- [Mounted virtual filesystems](#mounted-virtual-filesystems)
- [Buffer allocation, backing storage, and search](#buffer-allocation-backing-storage-and-search)
- [Classic stream lifecycle, composition, and consumption](#classic-stream-lifecycle-composition-and-consumption)
- [Web streams and adapters](#web-streams-and-adapters)
- [Experimental iterable streams](#experimental-iterable-streams)

## Filesystem migrations, directories, and explicit cleanup

### Filesystem migrations

**Source batch: 24.0.0.**

`fs.truncate()` and `fs.truncateSync()` now require a path. Use `fs.ftruncate(fd, length, callback)` or `fs.ftruncateSync(fd, length)` for a file descriptor, and read `dirent.parentPath` because `dirent.path` was removed.

### Filesystem API migrations

**Source batch: 25.0.0.**

Use `fs.rm(path, { recursive: true })` for recursive removal and read the access masks `F_OK`, `R_OK`, `W_OK`, and `X_OK` from `fs.constants`. Close an open `FileHandle` explicitly with `await handle.close()` because closing it on garbage collection reached end of life. [Recursive removal](https://github.com/nodejs/node/pull/58616) · [Access constants](https://github.com/nodejs/node/pull/55862) · [FileHandle cleanup](https://github.com/nodejs/node/pull/58536)

### Deprecated argument types for existsSync

**Source batch: 23.4.0.**

Pass a path string, `Buffer`, or file `URL` to `fs.existsSync()`. Other argument types still return `false` but are deprecated.

### Writable directory-entry paths

**Source batch: 23.2.0.**

Code using the legacy `fs.Dirent` property `path` can assign to it again.

### Directory lifetime and cleanup

**Source batch: 24.1.0.** Async disposal for open directories.

An `fs.Dir` returned by `opendir()` implements `Symbol.asyncDispose`. Use `await using` to close it automatically when the scope exits, including when a read fails.

```js
import { opendir } from 'node:fs/promises';

{
  await using dir = await opendir('.');
  console.log((await dir.read())?.name);
}
```

**Source batch: 24.3.0.** Repeat disposal of filesystem directories.

`fs.Dir` disposal is idempotent. Scope cleanup can dispose a directory that was explicitly closed earlier.

**Source batch: 24.9.0.** Directory cleanup deprecation.

Closing an open `fs.Dir` during garbage collection is deprecated. Call `dir.close()` or `dir.closeSync()` to release the directory handle explicitly.

### Asynchronous directory read errors

**Source batch: 24.1.0.**

Read failures from `dir.read()` are delivered to its error-first callback or through a rejected promise. Handle them in the callback or with `try`/`catch` around `await dir.read()`.

### Options for asynchronous directory reads

**Source batch: 23.5.0.**

Both the callback and promise versions of `readdir()` now use the options as they were when the call started, even if the caller mutates the options object while the read is pending.

### Symlinks in recursive directory listings

**Source batch: 23.4.0.**

`fs.readdir()` with `{ recursive: true, withFileTypes: true }` now includes symbolic links as `Dirent` entries. Use `entry.isSymbolicLink()` to identify them.

### Disposable temporary directories

**Source batch: 24.4.0.**

`fs.mkdtempDisposableSync()` returns an object whose `path` is the new directory. Declare it with `using` to remove the directory and its contents when the scope exits, or call `remove()` explicitly.

```js
import { mkdtempDisposableSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';

{
  using scratch = mkdtempDisposableSync(join(tmpdir(), 'app-'));
  writeFileSync(join(scratch.path, 'result.txt'), 'ready');
}
```

### Updating only one file ownership field

**Source batch: 24.4.0.**

The `chown`, `lchown`, and `fchown` APIs accept `-1` for a UID or GID to leave that field unchanged. For example, `chown(path, -1, gid, callback)` changes only the group.

## Paths, copies, status, and file operations

### Destination collisions when copying directories

**Source batch: 25.5.0.**

Directory copies with `fs.cp()` now honor `errorOnExist: true` when `force` is set to `false`. [Directory copy behavior](https://github.com/nodejs/node/pull/60946)

### Preserving symlinks in synchronous copies in 24.8.0

**Source batch: nodejs-24.20.0-changelog-part-003.**

24.8.0 fixes `fs.cpSync()` with `dereference: false`, which copies a symbolic link itself. This also applies when that option is left at its default. [Synchronous copy fix](https://github.com/nodejs/node/pull/59681)

### Windows device names in path normalization in 24.6.0

**Source batch: nodejs-24.20.0-changelog-part-003.**

Windows path normalization now handles reserved device names in UNC paths and recognizes superscript variants of reserved device names. [UNC handling](https://github.com/nodejs/node/pull/59286) · [Superscript variants](https://github.com/nodejs/node/pull/59261)

### File URL paths as bytes

**Source batch: 24.3.0.**

`fileURLToPathBuffer()` from `node:url` returns a `Buffer` with the decoded path bytes. Use it when a percent-encoded filename contains bytes that cannot be represented as UTF-8 text.

```js
import { fileURLToPathBuffer } from 'node:url';

// On POSIX, the last path byte is 0xff.
const path = fileURLToPathBuffer('file:///tmp/%FF');
```

### Invalid file URL path errors

**Source batch: 24.8.0.**

When `fileURLToPath()` throws `ERR_INVALID_FILE_URL_PATH`, read the rejected input from `error.input`.

### Missing stat paths

**Source batch: 23.9.0.** Missing stat paths below regular files.

With `throwIfNoEntry: false`, `fs.statSync()` now returns `undefined` when a parent component of the path is a regular file. For example, `statSync('file.txt/child', { throwIfNoEntry: false })` returns `undefined` if `file.txt` is a regular file.

**Source batch: nodejs-24.20.0-changelog-part-002.** Missing paths in asynchronous stat calls in 24.15.0.

With `throwIfNoEntry: false`, `fs.stat()` and `fs.promises.stat()` report `undefined` through the callback or promise for a missing entry. For example, use `await fs.promises.stat(path, { throwIfNoEntry: false })` for an optional file. [Asynchronous stat option](https://github.com/nodejs/node/pull/61178)

### Cancelling file status requests in 24.16.0

**Source batch: nodejs-24.20.0-changelog-part-002.**

Pass an `AbortSignal` in the options to cancel a pending file status request, as in `fs.stat(path, { signal }, callback)`. [Stat cancellation](https://github.com/nodejs/node/pull/57775)

### Filesystem fragment size in 24.16.0

**Source batch: nodejs-24.20.0-changelog-part-002.**

Read `frsize` from the `statfs()` result to get the filesystem's fundamental block size in bytes. [Filesystem statistics](https://github.com/nodejs/node/pull/62277)

### Enumerable filesystem timestamps

**Source batch: 24.18.0.**

The `atime`, `mtime`, `ctime`, and `birthtime` Date properties on `fs.Stats` are now enumerable. They appear in `Object.keys(stats)` and are copied by object spread. [Stats properties](https://github.com/nodejs/node/pull/63328)

### Temporal filesystem timestamps

**Source batch: nodejs-26.6.0-changelog-part-002.**

In 26.2.0, `fs.Stats` and `fs.BigIntStats` can expose file timestamps as `Temporal.Instant` values for use with Temporal APIs. [Filesystem timestamp support](https://github.com/nodejs/node/pull/60789)

### Caller-supplied file read buffers

**Source batch: 26.4.0.**

`readFile()` can read into a buffer supplied by the caller, allowing applications to reuse their own storage for file contents. [Read buffers](https://github.com/nodejs/node/pull/63634)

### Windows handles for file streams

**Source batch: 26.8.0.**

Pass the `windowsHandle` option to a file stream to use a native Windows file handle. [File stream option](https://github.com/nodejs/node/pull/63851)

### File open flags on Windows

**Source batch: 26.8.0.**

`node:fs` now exposes `O_SYNC`, `O_DSYNC`, and `O_DIRECT` in `fs.constants` on Windows. [Windows file flags](https://github.com/nodejs/node/pull/64707)

## Filesystem globbing and watches

### Filesystem glob matching and exclusions

**Source batch: 23.7.0.** Glob-pattern exclusions.

The `exclude` option on `fs` glob APIs now accepts an array of glob patterns.

```js
import { globSync } from 'node:fs';
console.log(globSync('src/**/*.js', { exclude: ['**/*.test.js'] }));
```

**Source batch: 23.11.0.** Filesystem glob exclusions at the root.

The `exclude` callback for filesystem globs now applies to the search root. A filter intended to prune only descendants must allow the root.

**Source batch: 25.4.0.** Dotfiles in recursive globs.

`fs.glob()` and `fs.globSync()` can find dotfiles with recursive patterns that explicitly match them, such as `**/.env`. [Globstar matching](https://github.com/nodejs/node/pull/61012)

**Source batch: 25.5.0.** Glob paths below regular files.

`fs.globSync()` now treats a branch that would require traversing a regular file as a directory as a non-match. [Glob traversal fix](https://github.com/nodejs/node/pull/61259)

**Source batch: nodejs-24.20.0-changelog-part-002.** Following symlinks in filesystem globs in 24.16.0.

Use `fs.glob('**/*.js', { followSymlinks: true }, callback)` to include paths reached through symlinked directories. [Glob option](https://github.com/nodejs/node/pull/62695)

### File URLs as glob working directories

**Source batch: 24.1.0.**

The filesystem glob APIs accept a file `URL` as `cwd`. Use it to resolve the search root relative to an ES module.

```js
import { globSync } from 'node:fs';

const files = globSync('*.js', { cwd: new URL('.', import.meta.url) });
```

### Filesystem glob warnings

**Source batch: 24.1.0.**

The stable filesystem glob APIs no longer emit an experimental warning when called.

### Stable `path.matchesGlob()`

**Source batch: 24.8.0.**

`path.matchesGlob(path, pattern)` is stable. For example, `path.matchesGlob('src/app.js', 'src/*.js')` returns `true`.

### Filesystem watch event bursts

**Source batch: 24.3.0.**

The async iterator returned by `fs.promises.watch()` queues events that arrive between reads. It can deliver a burst of events even while the `for await` loop is processing an earlier event.

### Ignoring paths in `fs.watch()`

**Source batch: 25.5.0.**

Set the `ignore` option on `fs.watch()` to exclude paths from the watch. [Watch option](https://github.com/nodejs/node/pull/61433)

## Mounted virtual filesystems

### Mounted virtual filesystems

**Source batch: 26.4.0.**

The new `node:vfs` module provides virtual filesystems. When a path falls under a VFS mount, `node:fs/promises` routes operations on that path to the mounted filesystem. [VFS subsystem](https://github.com/nodejs/node/pull/63115) · [Promise API integration](https://github.com/nodejs/node/pull/63537)

### Synchronous writes to virtual file descriptors

**Source batch: 26.5.0.**

`fs.writeFileSync()` now accepts virtual file descriptors, so callers can write to an already-open virtual file. [Virtual file descriptor support](https://github.com/nodejs/node/pull/64165)

### Ownership of virtual filesystem symlinks

**Source batch: 26.7.0-update-2.**

On a virtual filesystem, `lchown()` now updates the symbolic link's own ownership metadata. [Virtual symlink ownership](https://github.com/nodejs/node/pull/64573)

### Changing virtual symlink modes in 26.6.0

**Source batch: nodejs-26.6.0-changelog-part-001.**

On a mounted virtual filesystem, `lchmod()` now changes the symbolic link’s own mode bits. [Virtual symlink mode](https://github.com/nodejs/node/pull/64350)

### Recursive directory creation through virtual symlinks in 26.6.0

**Source batch: nodejs-26.6.0-changelog-part-001.**

On a mounted virtual filesystem, `mkdir()` with `{ recursive: true }` now follows symlinks to directories. [Virtual directory creation](https://github.com/nodejs/node/pull/64287)

## Buffer allocation, backing storage, and search

### SlowBuffer migration

**Source batch: 24.0.0.** SlowBuffer removal and restoration.

24.0.0 removed `SlowBuffer`. 24.0.1 restored it as runtime-deprecated, so use `Buffer.allocUnsafeSlow(size)` to migrate either version.

**Source batch: 25.0.0.** `SlowBuffer` removal.

The `SlowBuffer` export restored in 24.0.1 is removed in 25.0.0. [SlowBuffer end of life](https://github.com/nodejs/node/pull/58220)

### Buffers backed by resizable ArrayBuffers

**Source batch: 23.1.0.**

`Buffer.from(arrayBuffer)` now tracks the length of a resizable `ArrayBuffer` when the `length` argument is omitted. Resizing the backing store changes the buffer's visible byte length.

```js
const backing = new ArrayBuffer(4, { maxByteLength: 8 });
const buffer = Buffer.from(backing);
backing.resize(8);
console.log(buffer.length); // 8
```

### Zero-filled allocations from `Buffer.allocUnsafe()`

**Source batch: 24.11.0.**

`Buffer.allocUnsafe(size)` could return zero-filled buffers in 24.11.0, and 24.11.1 restores the documented uninitialized allocation behavior. Use `Buffer.alloc(size)` when the bytes must start at zero. [Known issue](https://nodejs.org/en/blog/release/v24.11.0#known-issue) · [24.11.1 fix](https://nodejs.org/en/blog/release/v24.11.1#notable-changes)

### Buffer methods on Uint8Array in 24.13.1

**Source batch: 24.13.0.**

Buffer methods can be borrowed from `Buffer.prototype` and called with a plain `Uint8Array` as the receiver. [Buffer receiver support](https://github.com/nodejs/node/pull/56578)

### Larger Buffer pool

**Source batch: 24.18.0.**

`Buffer.poolSize` now defaults to 64 KiB (65,536 bytes). Code that estimates how much memory a pooled buffer can retain needs to account for the larger pool. [Buffer pool change](https://github.com/nodejs/node/pull/63597)

### Bounded Buffer searches

**Source batch: 24.20.0.**

`Buffer#indexOf()` and `Buffer#lastIndexOf()` accept an optional `end` argument to limit how far the search runs in the original buffer. [Search bounds](https://github.com/nodejs/node/pull/62390) · [Affected methods](https://github.com/nodejs/node/pull/62711)

```js
const buf = Buffer.from('abc,def');
buf.indexOf(',', 0, 'utf8', 2); // -1
```

## Classic stream lifecycle, composition, and consumption

### Private stream modules removed

**Source batch: 26.0.0.**

Node.js removed `_stream_wrap`, `_stream_readable`, `_stream_writable`, `_stream_duplex`, `_stream_transform`, and `_stream_passthrough`. [Module removal](https://github.com/nodejs/node/pull/60657)

### Pipeline destinations and error precedence

**Source batch: 23.0.0.** Closed pipeline destinations.

`stream.pipeline()` fails if a destination stream is already closed or destroyed. Pass a fresh writable when retrying a pipeline with a closed destination.

**Source batch: 25.9.0.** Pipeline error precedence.

When a stream error and an `AbortError` both occur in `stream.pipeline()`, the stream error takes precedence. [Pipeline error handling](https://github.com/nodejs/node/pull/62113)

### Abort reasons on streams

**Source batch: 23.1.0.**

A stream cancelled through `stream.addAbortSignal()` carries the signal's reason in the resulting `AbortError.cause`. Set the reason with `controller.abort(reason)` and read it from the stream error.

### Size-less readable stream reads

**Source batch: 26.0.0.**

For byte-mode streams, `readable.read()` with the size omitted can return one buffered chunk even when more data is queued. Call `read()` repeatedly until it returns `null` to drain the available data. [Readable change](https://github.com/nodejs/node/pull/60441)

### Stream composition and object mode

**Source batch: 25.4.0.** Readable composition and object mode.

`readable.compose()` returns the composed duplex directly. Check its `readableObjectMode` if downstream code depends on the object mode previously supplied by the implicit `Readable.from()` wrapper. [Composition change](https://github.com/nodejs/node/pull/60907)

**Source batch: 24.19.0.** Stable stream composition.

`stream.compose()` is now stable. [Stream composition stability](https://github.com/nodejs/node/pull/62562)

### Half-open duplexes in async iteration

**Source batch: 26.5.0.**

Async iteration over a half-open duplex stream now preserves its writable side when its readable side ends. [Duplex async iteration](https://github.com/nodejs/node/pull/64275)

### Destruction across duplex pairs in 24.16.0

**Source batch: nodejs-24.20.0-changelog-part-002.**

Destroying either stream returned by `duplexPair()` now destroys its peer. Code that uses `destroy()` as part of cleanup should account for both sides closing. [Duplex pair lifecycle](https://github.com/nodejs/node/pull/61098)

### String writes with buffer encoding

**Source batch: nodejs-26.6.0-changelog-part-002.**

In 26.3.0, writable streams reject string chunks passed with the `'buffer'` encoding. Use `writable.write('hello', 'utf8')` for text or pass `Buffer.from('hello')` as the chunk. [Writable encoding validation](https://github.com/nodejs/node/pull/63062)

### Reading a stream into a `Uint8Array`

**Source batch: 24.14.0.**

`bytes()` from `node:stream/consumers` reads the whole stream and resolves to a `Uint8Array`. [Stream consumer](https://github.com/nodejs/node/pull/60426)

```js
import { bytes } from 'node:stream/consumers';

const data = await bytes(new Response('hello').body);
```

### UTF-8 output streams in `node:fs`

**Source batch: 24.6.0.**

Use `fs.Utf8Stream` to write UTF-8 strings to a file descriptor, then call `end()` to finish the output.

```js
import { openSync, Utf8Stream } from 'node:fs';

const log = new Utf8Stream({ fd: openSync('app.log', 'a') });
log.write('Application started\n');
log.end();
```

## Web streams and adapters

### File-backed Web byte streams and closing

**Source batch: 23.8.0.** File handles always produce Web byte streams.

`fileHandle.readableWebStream()` now uses byte mode for every call. Use `.getReader({ mode: 'byob' })` on the returned stream to read into caller-supplied buffers.

**Source batch: 24.2.0.** Automatic closing for file-backed Web streams.

Pass `autoClose: true` to `FileHandle.readableWebStream()` to close the underlying file handle when the stream finishes. The default is `false`, so callers using the default must still close the handle themselves.

```js
import { open } from 'node:fs/promises';

const file = await open('message.txt');
console.log(await new Response(file.readableWebStream({ autoClose: true })).text());
```

### Web readable byte stream conversion

**Source batch: 25.4.0.**

`Readable.toWeb()` can now produce a Web readable byte stream, which supports bring-your-own-buffer readers obtained with `getReader({ mode: 'byob' })`. [Byte stream support](https://github.com/nodejs/node/pull/58664)

### Web duplex adapters and byte streams

**Source batch: nodejs-24.20.0-changelog-part-002.** Readable byte mode for duplex Web adapters in 24.15.0.

The `Duplex.toWeb()` option `type` was renamed to `readableType`. Use `Duplex.toWeb(duplex, { readableType: 'bytes' })` for a Web readable byte stream. [Option rename](https://github.com/nodejs/node/pull/61632)

**Source batch: 26.7.0-update-2.** Closing the Web writable side of a half-open duplex.

The writable side of a half-open duplex adapted with `Duplex.toWeb()` can now close without the previously uncaught adapter error. [Half-open duplex close](https://github.com/nodejs/node/pull/64161)

### Backpressure for adapted Web writable streams

**Source batch: 24.19.0.**

For a non-object-mode writable adapted with `Writable.toWeb()`, the Web writer's `desiredSize` now accounts for the bytes queued. [Writable stream backpressure](https://github.com/nodejs/node/pull/62986)

### Bring-your-own-buffer request views

**Source batch: 24.18.0.**

The non-null return type of `ReadableStreamBYOBRequest.view` is now narrowed to `Uint8Array`. [BYOB view type](https://github.com/nodejs/node/pull/63017)

### Web readable stream tee

**Source batch: 26.5.0.**

Node.js exposes `ReadableStreamTee` for splitting a web readable stream into two branches. [ReadableStreamTee exposure](https://github.com/nodejs/node/pull/64195)

## Experimental iterable streams

### Iterator-based streams

**Source batch: 25.9.0.**

The experimental `node:stream/iter` module provides iterator-based streaming APIs. [Stream iterator implementation](https://github.com/nodejs/node/pull/62066)

### Classic stream adapters for iterable streams

**Source batch: 24.20.0.**

In `node:stream/iter`, use `fromReadable(readable)` to adapt a classic readable as an iterable source and `fromWritable(writable)` to adapt a classic writable as a destination. [Classic stream adapters](https://github.com/nodejs/node/pull/62469)

### Iterable stream backpressure

**Source batch: 26.6.0.**

The experimental `node:stream/iter` APIs and QUIC's iterable streams now use a budget to control backpressure. [Iterable stream backpressure](https://github.com/nodejs/node/pull/64464)

### Nested async sources in iterable streams

**Source batch: 26.6.0.**

Pass async streamables directly to `from()` in `node:stream/iter`. The function now rejects async streamables nested within another source. [Nested async source validation](https://github.com/nodejs/node/pull/64352)

### Shared buffers in iterable stream consumers

**Source batch: 26.6.0.**

Iterable stream consumers now copy chunks backed by a `SharedArrayBuffer`, so later writes to the original shared buffer leave the consumed copy intact. [Shared buffer handling](https://github.com/nodejs/node/pull/64382)

### Omitting output from stateful iterable transforms

**Source batch: nodejs-24.20.0-changelog-part-001.**

Return `null` from a stateful transform in `node:stream/iter` to omit output for that step. [Stateful transform output](https://github.com/nodejs/node/pull/64462)

### Iterable broadcasts

**Source batch: 26.6.0.** Broadcast overflow errors.

In `node:stream/iter`, catch `RangeError` when handling broadcast overflow. [Broadcast overflow error](https://github.com/nodejs/node/pull/64420)

**Source batch: 26.7.0-update-2.** Empty writes to iterable broadcasts.

Broadcasts in `node:stream/iter` now skip zero-byte writes, so readers do not receive an empty chunk for those writes. [Empty broadcast writes](https://github.com/nodejs/node/pull/64772)

### Iterable stream cancellation and abort reasons

**Source batch: 26.7.0.** Cancellation when ending an iterable stream writer.

`Writer.end()` in `node:stream/iter` now honors its abort signal. Handle cancellation while ending the writer. [Writer cancellation](https://github.com/nodejs/node/pull/64727)

**Source batch: 26.7.0-update-2.** Abort reasons on iterable push streams.

A `node:stream/iter` push stream preserves the abort signal's reason when the signal cancels the stream. [Push signal abort reasons](https://github.com/nodejs/node/pull/64798)

**Source batch: nodejs-24.20.0-changelog-part-001.** Cancelling pending iterable stream reads.

In `node:stream/iter`, `pipeTo()` and `merge()` now observe cancellation while waiting for source data, including a `merge()` with a single source. `share()` and `broadcast()` now propagate the abort reason. [Pipe cancellation](https://github.com/nodejs/node/pull/64015) · [Merge cancellation](https://github.com/nodejs/node/pull/64445) · [Abort reasons](https://github.com/nodejs/node/pull/63358)
