# Filesystems, Data, and Encoding

## Directory roots and symlink handling

### Path resolution within `os.Root`

(1.24-guide) `os.Root` allows `..` and symbolic links when resolution stays within the opened directory. For `root.Open("a/../b")`, Unix follows a symlink in `a` before resolving `..`, while Windows opens `b` even when `a` is missing.

### Platform guarantees of `os.Root`

(1.24-guide) On Unix, `Root` follows its directory across renames and allows traversal across mount points, including bind mounts. On Windows, the open root prevents renaming or deleting its directory and rejects reserved device names such as `NUL` and `COM1`.

On WASI, traversal protection depends on the host's sandboxing. With `GOOS=js`, the root follows a directory name, so renaming the directory can invalidate it and concurrent symlink changes can race with validation. On Plan 9, the root also uses a directory name and checks paths lexically.

### More operations within an `os.Root`

(1.25.0) `os.Root` now supports `MkdirAll`, `RemoveAll`, `ReadFile`, `WriteFile`, `Rename`, `Link`, `Symlink`, `Readlink`, `Chmod`, `Chown`, `Lchown`, and `Chtimes`.

### Symlinks in abstract filesystems

(1.25.0) `os.DirFS`, `(*os.Root).FS`, and `fstest.MapFS` implement `io/fs.ReadLinkFS`, which lets `tar.Writer.AddFS` and `os.CopyFS` preserve symlinks. `fstest.TestFS` tests the interface when present and skips symlink traversal.

## Windows files, users, and process handles

### Windows reparse-point handling

(1.23.0) On Windows, `os.Stat` now marks Unix sockets with `ModeSocket`. Under the default `winsymlink=1`, mount points lose `ModeSymlink` and `filepath.EvalSymlinks` skips them, while reparse points outside the symlink, Unix socket, and dedup-file cases report `ModeIrregular` (set `GODEBUG=winsymlink=0` to restore the previous reparse-point behavior).

### Windows volume paths

(1.23.0) `os.Readlink` and `filepath.EvalSymlinks` can now return volume paths without translating them to drive letters. Set `GODEBUG=winreadlinkvolume=0` to restore drive-letter normalization.

### Windows asynchronous file handles

(1.25.0) Pass a handle opened with `syscall.FILE_FLAG_OVERLAPPED` to `os.NewFile` to use asynchronous I/O and file deadlines, including for named pipes. A handle already associated with a completion port falls back to synchronous I/O with ineffective deadlines.

### Windows-specific open flags

(1.26.0) On Windows, combine `os.OpenFile` flags with platform flags such as `syscall.FILE_FLAG_OVERLAPPED` or `FILE_FLAG_SEQUENTIAL_SCAN`.

### Windows user lookups

(1.24.0) On Windows, `os/user.Current` works on Nano Server and returns the process owner when the calling thread impersonates another user. `Current`, `Lookup`, and `LookupId` support the built-in `SYSTEM`, `LOCAL SERVICE`, and `NETWORK SERVICE` accounts under `NT AUTHORITY`.

### Native process handles

(1.26.0) `(*os.Process).WithHandle` exposes the underlying process handle to a callback on Windows and provides a pidfd on Linux 5.4 or later.

## Archives and filesystem test failures

### Custom owner names in tar headers

(1.23.0) Pass a file info value implementing `tar.FileInfoNames` to `tar.FileInfoHeader` to supply the header's `Uname` and `Gname` in place of system lookups.

### Inspectable filesystem-test errors

(1.23.0) `fstest.TestFS` returns failures with an `Unwrap() []error` method, so callers can use `errors.Is` and `errors.As` to examine individual causes.

## JSON APIs and implementation compatibility

### JSON implementation, APIs, and fallback

(1.27) `encoding/json/v2` and `encoding/json/jsontext` are available without an experiment flag. Use the former for configurable marshaling and unmarshaling with stricter defaults, and the latter for low-level streaming. The existing `encoding/json` package now uses the v2 implementation with v1-compatible behavior.

(1.27.0) Build with `GOEXPERIMENT=nojsonv2` to restore the original `encoding/json` implementation if the new backend causes compatibility problems. The fallback is temporary.

(1.25.0) Run `GOEXPERIMENT=jsonv2 go test ./...` to exercise existing `encoding/json` code with the new implementation, which can return different error text. The same build flag exposes `encoding/json/v2` for the revised marshaling API and `encoding/json/jsontext` for syntax-level processing.

## Encoded output and database errors

### JPEG output compatibility

(1.26.0) The new `image/jpeg` encoder and decoder may produce different encoded bytes or decoded pixel values, so byte-for-byte test fixtures can need updates.

### DEFLATE output compatibility

(1.27.0) The DEFLATE encoder can produce different bytes for the same input, including through formats such as gzip and ZIP. Tests that compare exact compressed bytes may need updated fixtures.

### Wrapped SQL argument errors

(1.23.0) `database/sql` wraps errors from `driver.Valuer.Value` during argument conversion. Use `errors.Is` or `errors.As` to inspect the cause, which surfaces at `Scan` when using `QueryRow`.
