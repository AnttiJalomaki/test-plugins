# Data, I/O, and serialization

## Binary data and buffers

### Taking bytes out of a bytearray

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Version boundary: Added in 3.15.0a2

Use `buffer.take_bytes()` to take the contents out of a `bytearray` as a `bytes` object.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Optional Base32 and Base64 padding

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Version boundary: Changed in 3.15.0a8

The `padded` keyword on Base32 and Base64 codecs in `binascii` and `base64` controls whether encoders may emit padding and whether decoders require it. `base64.urlsafe_b64decode("Zg")` now returns `b"f"` with default settings.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Complex number format codes

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Version boundary: Changed in 3.15.0b1

`array` and `struct` support `Zf` for float complex and `Zd` for double complex. `array.typecodes` is now a tuple, and `array` and `memoryview` drop the old `F` and `D` formats. The `ctypes` types `c_float_complex`, `c_double_complex`, and `c_longdouble_complex` now have `_type_` codes `Zf`, `Zd`, and `Zg`, respectively.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Bytearray state after failed reinitialization
Version boundary: Changed in 3.15.2

A `bytearray` is left empty if `bytearray.__init__()` fails on a list or tuple containing an integer outside `range(256)`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Retaining a raw I/O read buffer
Version boundary: Changed in 3.15.0a3

`io.RawIOBase.read()` raises `BufferError` if the underlying I/O class keeps a reference to the mutable read buffer.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Taking a prefix out of a bytearray
Version boundary: Added in 3.15

Pass a count to `bytearray.take_bytes()` to return that many leading bytes and remove only that prefix from the buffer.

```python
buffer = bytearray(b"abcd")
assert buffer.take_bytes(2) == b"ab"
assert buffer == b"cd"
```

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Constructing and reinitializing Struct objects
Version boundary: Deprecated in 3.15

Calling `struct.Struct.__new__()` without a `format` argument or calling `__init__()` on an already initialized `Struct` is deprecated. Both uses are scheduled for removal in 3.20.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

## Configuration files and serialization

### ConfigParser writes that cannot round-trip
Version boundary: Changed in 3.14.0a6

`ConfigParser.write()` raises `configparser.InvalidWriteError` if it detects that the resulting file could not be read back accurately by the same parser.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Custom JSON array decoding

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Version boundary: Added in 3.15.0a8

Pass `array_hook` to transform each decoded JSON array. It also works through `json.load()` starting in 3.15.0b2.

```python
import json

data = json.loads('{"ids": [1, 2]}', object_pairs_hook=frozendict, array_hook=tuple)
assert data["ids"] == (1, 2)
```

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### TOML 1.1 parsing
Version boundary: Changed in 3.15

`tomllib` accepts TOML 1.1, including newlines and trailing commas in inline tables, `\xHH` and `\e` in basic strings, and times with the seconds omitted. Valid TOML 1.0 documents parse as before.

```toml
job = {
    start = 14:15,
    label = "\x41",
}
```

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Pretty-printer formatting defaults
Version boundary: Changed in 3.15.0b1

`pprint` defaults to `indent=4` and `width=88`. The default `compact=False` layout starts a new line after opening brackets and parentheses and indents the contents. It replaces the prerelease `expand=True` option.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Marshal format 6
Version boundary: Changed in 3.15.0a7

`marshal` format version 6 adds support for serializing `frozendict` objects.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## SQLite

### SQLite connection and callback arguments
Version boundary: Changed in 3.15

All `sqlite3.connect()` parameters after `database` are keyword-only. The first three arguments of `Connection.create_function()` and `create_aggregate()`, and the first argument of `set_authorizer()`, `set_progress_handler()`, and `set_trace_callback()`, are positional-only.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### SQLite percentile functions on Android and Windows
Version boundary: Added in 3.15.0rc3

Python’s Android and Windows builds enable SQLite’s `median()` and `percentile()` functions with SQLite 3.53.4.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## XML parsing and serialization

### Large XML inputs in ElementTree
Version boundary: Changed in 3.15.1

The C implementation of `xml.etree.ElementTree` accepts input larger than 2 GiB. It feeds the input to Expat in chunks, removing the previous `OverflowError` at that size.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### ElementTree parsing of decoded text
Version boundary: Changed in 3.15.1

The C implementation of `xml.etree.ElementTree.parse()` ignores the document's declared encoding when the input is already decoded to `str`, matching `XMLParser.feed()` and `fromstring()`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Reentering an Expat parser
Version boundary: Changed in 3.15.2

`xml.parsers.expat` raises `RuntimeError` if a handler calls `Parse()` or `ParseFile()` on the parser that invoked it.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Validation when serializing XML with minidom
Version boundary: Changed in 3.15.3

`xml.dom.minidom` now quotes a system identifier with whichever quote it does not contain. Serialization raises `ValueError` for a system identifier containing both quotes, an invalid public identifier or one without a system identifier, a comment ending in `-`, or a processing instruction containing `?>` in its data or using the reserved target `xml`. The checks cover XML structure only.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Archives and compression

### Tar links at the extraction destination
Version boundary: Changed in 3.15.2

`tarfile.tar_filter()` rejects link members whose path resolves to the extraction destination directory itself, matching `tarfile.data_filter()`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### String forms of ZIP paths
Version boundary: Changed in 3.15.2

`str()` on a `zipfile.Path` uses `:zipfile:` in place of the archive filename when the archive has none, as with a ZIP opened from `io.BytesIO`. The string form of the archive root omits the trailing slash.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Damaged streams in concatenated compressed data
Version boundary: Changed in 3.15.3

`lzma.LZMAFile` and `lzma.decompress()`, and their `bz2` equivalents, now raise an error for a damaged `.xz` or bzip2 stream following another stream. Previously they treated the damage and all following data as trailing data.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>
