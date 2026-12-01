# Data, I/O, and serialization

## Text streams, encodings, and file lifetimes

### UTF-8 mode by default

*(changelog-3-15)*

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

Python now enables UTF-8 mode by default. Pass an explicit `encoding=` to text I/O that reads or writes a legacy locale encoding.

### Korean codec aliases

*(3.15.0b3)*

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

The labels `KS_C_5601-1987` and `KS X 1001` now select CP949. Request `euc_kr` explicitly when you need the EUC-KR codec.

### Nonblocking text reads

*(whatsnew-3.14)*

A text stream’s `read()` can now raise `BlockingIOError` if bytes are temporarily unavailable. Handle that exception as a reason to wait for input and retry, separately from an empty string at EOF.

### File finalizer errors

*(whatsnew-3.13)*

If `IOBase` finalization calls `close()` and it raises, the exception now reaches `sys.unraisablehook()` in ordinary builds. Close file objects explicitly when the caller needs to handle errors from `close()`.

### Memory-map capabilities and ownership

*(whatsnew-3.13)*

`mmap.seek()` now returns the resulting absolute position. Memory maps also expose `seekable()` for file-like consumers that check this capability.

*(whatsnew-3.15)*

`mmap.mmap(..., trackfd=False)` on Windows leaves the supplied file handle unduplicated. `mmap.mmap.resize()` is now absent on platforms that lack support for the underlying operation.

## Containers and numeric data

### Frozen mappings

*(3.15.0b3)*

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Use `frozendict({"region": "eu"})` for an immutable mapping that can be hashed when its keys and values are hashable. In C extensions, use `PyFrozenDict_Check()` for frozen dictionaries or `PyAnyDict_Check()` to accept both ordinary and frozen dictionaries.

### Named sentinels

*(3.15.0b3)*

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Define `MISSING = sentinel("MISSING")` at module scope and compare with `value is MISSING`. Pass `repr="<missing>"` to customize its displayed representation. C extensions can test for this type with `PySentinel_Check()` or `PySentinel_CheckExact()`.

### Counter symmetric difference

*(changelog-3-15)*

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`collections.Counter` supports `^` for symmetric difference. For example, `Counter(a=2, b=1) ^ Counter(a=2, c=1)` yields `Counter(b=1, c=1)`.

### Taking bytes out of a `bytearray`

*(whatsnew-3.15)*

`buf.take_bytes()` consumes the entire buffer as `bytes`. Pass a positional count to consume a prefix and leave the rest in the buffer.

```python
buf = bytearray(b"abc\ndef")
assert buf.take_bytes(4) == b"abc\n"
assert buf == bytearray(b"def")
```

### Bytearray state after failures

*(2026-10-python-release-notes-1)*

If `bytearray.resize()` or `bytearray.take_bytes()` raises, the bytearray retains its contents.

*(2026-10-python-release-notes-2)*

Calling `bytearray.__init__()` on an existing instance with a list or tuple containing an integer outside `0`–`255` raises and leaves the instance empty.

### Hashing deeply nested containers

*(2026-10-python-release-notes-2)*

Hashing deeply nested `tuple` or `frozendict` objects can now raise `RecursionError`.

### Integer mathematics

*(whatsnew-3.15)*

Import `math.integer` to access the standard library's mathematical functions for integer arguments.

### Complex binary formats

*(3.15.0b3)*

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

`array` and `struct` use `Zf` for float complex and `Zd` for double complex. Earlier alpha codes `F` and `D` were removed, and `array.typecodes` is now a tuple because codes can span two characters.

### Half-precision arrays

*(changelog-3-15)*

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

Use `array.array('e', [0.5, 1.0])` to store half-precision floating-point values in an array.

### Unicode grapheme boundaries

*(3.15.0b3)*

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Use `list(unicodedata.iter_graphemes("e\u0301x"))` to split text into grapheme clusters, keeping a base character and its combining mark together.

## JSON, TOML, configuration, and display

### JSON array decoding

*(3.15.0b3)*

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Pass `array_hook` to `json.load()` or `json.loads()` to transform each decoded array. For example, `json.loads('[{"ids": [1, 2]}]', array_hook=tuple, object_pairs_hook=frozendict)` produces nested tuples and frozen mappings.

### TOML 1.1 parsing

*(whatsnew-3.15)*

`tomllib` accepts multiline inline tables with trailing commas, `\xHH` and `\e` in basic strings, and times with the seconds omitted. For example, `tomllib.loads('options = {\n cutoff = 14:15,\n}')` now parses.

### Structured TOML errors

*(3.14.0)*

`tomllib.TOMLDecodeError` exposes `msg`, `doc`, `pos`, `lineno`, and `colno`. Read the line and column directly for diagnostics. If constructing the exception, supply `(msg, doc, pos)` since free-form constructor arguments are deprecated.

### Configuration write validation

*(3.14.0)*

`configparser.ConfigParser.write()` raises `configparser.InvalidWriteError` when the output would be read back incorrectly by the same parser. Handle this error where applications save configuration assembled from user-supplied keys.

### Pretty-printing defaults

*(3.15.0b3)*

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

`pprint` now defaults to `indent=4` and `width=88`. With the default `compact=False`, multiline containers open on one line and indent their contents on the following lines. Remove `expand=` from code written against alpha 8.

## Serialization and persistent storage

### Copying and pickling itertools iterators

*(whatsnew-3.14)*

`itertools` iterators no longer support `copy.copy()`, `copy.deepcopy()`, or pickling. If you need to resume iteration after serialization, save the input and progress separately so the iterator can be reconstructed.

### Marshal formats and reader compatibility

*(3.14.0)*

Marshal format 5 supports slices. Use `marshal.dumps(slice(1, 5), 5)` for a reader that supports format 5 and retain an older format for compatible values when targeting older readers.

*(changelog-3-15)*

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

Marshal format 6 supports `frozendict`. Use `marshal.dumps(frozendict(a=1), 6)` for a format 6 reader, or explicitly select an older format for compatible values when targeting older readers.

### Pickle frame boundaries

*(changelog-3-15)*

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

The C pickle decoder now raises `pickle.UnpicklingError` if an opcode argument crosses a frame boundary or a frame starts before the previous one ends. Custom writers must keep each opcode and its argument within the frame.

### Reusing an unpickler for independent records

*(2026-10-python-release-notes-2)*

Call `unpickler.memo.clear()` between independently pickled records to reuse a `pickle.Unpickler` on the same stream.

### SQLite calling conventions

*(whatsnew-3.15)*

`sqlite3.connect()` takes every argument after `database` by keyword, as in `sqlite3.connect(path, timeout=10)`. Pass the first three arguments to `create_function()` and `create_aggregate()` positionally, and pass the leading argument to `set_authorizer()`, `set_progress_handler()`, and `set_trace_callback()` positionally.

### Compaction after shelf deletions

*(changelog-3-15)*

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

Call `reorganize()` on a shelf to reclaim storage left by deleted entries. The method is also available on databases opened with `dbm.dumb` or `dbm.sqlite`.

## Base encodings and checksums

### Base encoding padding and canonical forms

*(3.15.0b3)*

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

`base64.urlsafe_b64decode()` now accepts unpadded input by default. Pass `padded=True` to require padding where needed and `canonical=True` to reject nonzero padding bits.

*(whatsnew-3.15)*

Use `padded=` on `b32encode()`, `b32decode()` and their `b32hex` counterparts, or on `b64encode()` and `b64decode()`. The decoders also take `canonical=True` to reject noncanonical input, as in `base64.b32decode(b'ME', padded=False, canonical=True)`.

*(changelog-3-15)*

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

In default non-strict mode, Base64 decoding continues past an interior `=`. Pass `ignorechars=` to `base64.b64decode()` or `binascii.a2b_base64()` to allow additional ignored characters, and use `canonical=True` with Base85, Ascii85, and Z85 decoders when a canonical representation is required.

### Combining zlib checksums

*(changelog-3-15)*

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`zlib.crc32_combine()` and `zlib.adler32_combine()` combine checksums of consecutive chunks. For example, `zlib.crc32_combine(zlib.crc32(left), zlib.crc32(right), len(right))` gives the CRC of `left + right`.

### File digests and nonblocking input

*(3.14.0)*

`hashlib.file_digest()` raises `BlockingIOError` if a nonblocking file has no input ready. Use a blocking file or feed a hash object incrementally as data becomes available.

## Compression and archives

### Compressed-file mode attributes

*(3.13.0)*

`gzip.GzipFile.mode` now returns `'rb'` or `'wb'` in place of its integer codes. A readable handle from `ZipFile.open()` reports `'rb'`.

### Reproducible gzip output

*(3.14.0)*

`gzip.compress(data)` now defaults to `mtime=0` and always writes 255 as the gzip header's OS byte. Use `gzip.compress(data, mtime=None)` to include the current time.

### ZIP timestamps in reproducible builds

*(3.14.0)*

`ZipFile.writestr()` uses `SOURCE_DATE_EPOCH` when assigning the timestamp to an entry named by a string. Pass a `ZipInfo` with an explicit timestamp when the entry needs its own date.

### Decompression after errors

*(3.15.0b3)*

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

If libbz2 reports a decompression error, the associated `bz2.BZ2Decompressor` becomes unusable. Create a fresh decompressor to process another stream.

### Invalid data at zlib flush

*(2026-10-python-release-notes-1)*

`zlib.Decompress.flush()` can raise `zlib.error` on invalid compressed data. Include the flush call in the same error handling as decompression.

### String forms of ZIP paths

*(2026-10-python-release-notes-2)*

`str(zipfile.Path(...))` renders a nameless backing archive, such as a `ZipFile` opened over `io.BytesIO`, as `:zipfile:`. The archive root’s string representation drops the trailing slash.

### ZIP directory creation errors

*(2026-10-python-release-notes-2)*

`zipfile.ZipFile.mkdir()` raises `ValueError` if the archive is closed or a writable member handle is still open.

### Filters on tar link fallback

*(whatsnew-3.14)*

Tar extraction now reapplies the filter when a link is replaced by a copy of another archive member, which can raise `tarfile.LinkFallbackError`. With `errorlevel=0`, rejected members are skipped.

### Tar link paths that resolve to the extraction directory

*(2026-10-python-release-notes-2)*

`tarfile.tar_filter()` now rejects a link member if the member’s own path resolves to the extraction destination directory, matching `tarfile.data_filter()`.

### Tar extraction by names with trailing slashes

*(2026-10-python-release-notes-2)*

`tarfile.TarFile.extract()` accepts member names ending in `/`, including those returned by `TarFile.getnames()`.

## XML, HTML, and audio

### Flushing incremental XML parsers

*(whatsnew-3.13)*

With Expat reparse deferral, a `feed()` may leave parsing work pending. Call `flush()` on `XMLPullParser`, `XMLParser`, or the SAX `ExpatParser` when pending input needs to be processed immediately.

### Large ElementTree inputs

*(2026-10-python-release-notes-1)*

The C implementation of `xml.etree.ElementTree` now accepts XML input larger than 2 GiB.

### Encoding declarations in decoded XML

*(2026-10-python-release-notes-1)*

`ElementTree.parse()` uses already-decoded text as supplied when reading from a text stream. Open the source in binary mode when the XML declaration should determine how bytes are decoded.

### XML whitespace handling

*(2026-10-python-release-notes-1)*

`xml.dom` and `xml.etree.ElementTree` now use XML whitespace rules. Characters such as U+00A0 are preserved when indenting, canonicalizing with `strip_text=True`, or parsing with DOM's `whitespace-in-element-content` feature disabled.

### Reentering an Expat parser

*(2026-10-python-release-notes-2)*

Calling `Parse()` or `ParseFile()` on an active `xml.parsers.expat` parser from one of its own handlers raises `RuntimeError`.

### HTML parser compatibility

*(changelog-3-15)*

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`HTMLParser` follows HTML5 rules more closely for malformed markup. For example, `</ script>` leaves a script block open, `--!>` terminates a comment, and `close()` delivers the text of an unterminated script block.

### Floating-point WAVE audio

*(whatsnew-3.15)*

To work with IEEE floating-point WAVE samples, read the frame format with `getformat()` and set it with `setformat()` or the seventh item of `Wave_write.setparams()`. A six-item `setparams()` tuple selects PCM.

## Dates and locales

### Years in `strptime()` formats

*(whatsnew-3.15)*

A format containing `%d` without a year directive now raises `ValueError`. When parsing a stand-alone month and day, supply a reference year that allows February 29, as in `datetime.strptime('02/29/2000', '%m/%d/%Y')`.

### Additional strptime directives

*(changelog-3-15)*

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`strptime()` accepts `%D` and `%F` as date shorthands, `%n` and `%t` for whitespace, and `%:z` for a colon-delimited UTC offset. For example, `datetime.strptime('2026-12-01 +02:00', '%F %:z')` parses a date with a fixed offset.

### ISO 8601 end-of-day parsing

*(3.14.0)*

`datetime.fromisoformat("2025-10-01T24:00")` represents midnight at the start of October 2. `time.fromisoformat("24:00")` returns midnight without a date.

### Locale eras and alternate digits

*(3.14.0)*

`locale.nl_langinfo(locale.ERA)` can now return several era definitions, and `locale.nl_langinfo(locale.ALT_DIGITS)` can return up to 100 digit symbols. Both use semicolon-delimited strings. Some lookups temporarily switch `LC_CTYPE` to the queried category's locale, which can affect other threads.

### Locale modifiers and default-locale lookup

*(whatsnew-3.15)*

`locale.setlocale()` accepts language codes with `@` modifiers, which `locale.getlocale()` now preserves. The deprecation of `locale.getdefaultlocale()` has been reversed.
