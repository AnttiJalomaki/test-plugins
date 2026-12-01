# Language and Runtime

## Mutation and argument validation

### Attribute mutation restrictions (r-4.6.0)

`structure(NULL, label = "empty")` is now defunct, and assigning attributes to a primitive function raises an error. Setting a primitive function's environment warns and leaves the function untouched.

### Namespace load validation (r-4.6.0)

`requireNamespace()` rejects invalid `versionCheck` values and rejects unmatched arguments even when the namespace is loaded. It returns `FALSE` when the installed package fails the version requirement.

### Invalid cut breaks (r-4.6.1)

An empty block supplied as `breaks`, as in `cut(1:11, {})`, now raises an error.

### Symbols passed to all() (r-4.6.1)

Passing a symbol to `all()`, for example `all(quote(x))`, now raises an error.

## Strings and abbreviations

### Open-ended substrings (r-4.6.0)

`substr()`, `substring()`, and their replacement forms accept `NULL` for the stop position to use the end of each string, as in `substring("abcdef", 3, NULL)`.

### Non-ASCII abbreviations (r-4.6.1)

`abbreviate()` now uses wide-character case detection and conversion, which can change the abbreviations it generates for non-ASCII labels.

## Membership, sequences, tables, and summaries

### Negated membership (r-4.6.0)

Base R now provides `%notin%`. For example, `c("a", "b") %notin% "a"` gives the same logical vector as negating `%in%`.

### Sequence recycling (r-4.6.0)

Joint recycling of `nvec`, `from`, and `by` is opt-in via `R_sequence_recycle` or an explicit argument such as `sequence(c(2, 1), from = 1:3, by = 1, recycle = TRUE)`.

### Non-vector sequence inputs (2026-12-r-and-cran-documentation)

`seq.int()` now handles non-vector objects passed to `along.with`.

### Flat-table conversion (r-4.6.0)

The default `ftable()` method and the `as.table()` method for flat tables take a `perm` argument for dimension order. Use `as.table(ft, named.dim = TRUE)` to preserve the earlier behavior of naming the result's dimension vector.

### Multiple argument matches (r-4.6.0)

`match.arg()` accepts the new `several.ok = "all"` mode, as in `match.arg(c("mean", "median"), c("mean", "median", "mode"), several.ok = "all")`.

### Character and complex summaries (r-4.6.0)

The default `summary()` provides richer character and complex summaries. Request factor-style counts with `summary(c("a", "b", "a"), character.method = "factor")` or select polar versus Cartesian coordinates for complex values with `polar`.

## Files, downloads, and session options

### Literal file patterns (r-4.6.0)

Use `list.files(pattern = "data.csv", fixed = TRUE)` to match a literal pattern in names, including the dot.

### DCF comments (r-4.6.0)

`read.dcf()` treats lines beginning with `#` as comments.

### Runtime quiet option (r-4.6.0)

R's `--quiet` flag now sets the logical option `quiet`, which defaults to `FALSE` and can be changed during the session with `options(quiet = TRUE)`.

### netrc authentication (r-4.6.0)

Supply credentials for basic HTTP authentication with the `libcurl` download method by setting `options(netrc = "/path/to/netrc")`.

### Internal tar path preservation (r-4.6.0)

`untar("archive.tar", tar = "internal", extras = "-P")` extracts files using the paths recorded in the archive unchanged.

### Windows home folders with non-ASCII user names (2026-12-r-and-cran-documentation)

On Windows, `path.expand("~")` handles non-ASCII user names when both `HOME` and `USER` are unset.

### Windows file copies that preserve timestamps (2026-12-r-and-cran-documentation)

On Windows, `file.copy("source.txt", "copy.txt", copy.date = TRUE)` now preserves the modification time and allows concurrent opens of the source during timestamp copying.

## Dates, times, and time zones

### POSIXlt conversions and assignment (r-4.6.0)

Date and date-time parsing handles character `"Inf"`, and concatenating `POSIXlt` values preserves subsecond precision. Subassignment converts the incoming timestamp to the target's time zone before inserting it.

### POSIXlt matrix conversion and missing time zones (r-4.6.1)

`as.matrix()` on a `POSIXlt` object again returns a numeric matrix. The `POSIXlt` methods for concatenation and subassignment also handle more cases where the `tzone` attribute is absent.

### Fractional seconds in strptime() (2026-12-r-and-cran-documentation)

`strptime()` ignores consecutive digits immediately after `%OS` in the format, leaving fractional-second parsing unchanged by the suffix. Out-of-range seconds parsed with `%OS` yield `NA`.

```r
strptime("2026-12-01 10:11:12.345", "%Y-%m-%d %H:%M:%OS2", tz = "UTC")
```

### Weekdays and week numbers in the C locale (2026-12-r-and-cran-documentation)

In the `C` locale, `strptime()` accepts `0` for Sunday in valid `%w` input and returns `NA` for invalid `%U` or `%W` week numbers.

## S4 generics and coercion

### Names returned by getGenerics() (r-4.6.1)

When more than one package defines a generic, the data part of `methods::getGenerics()` now contains the generic function's name.

### Coercion to S4 superclasses of S3 origin (r-4.6.1)

When the requested S4 superclass extends an old-style (S3) class, `methods::as()` now returns an object of that S4 superclass.

## Tcl/Tk integration

### Tcl/Tk compatibility (r-4.6.0)

Treat the patch component of `tcltk::tclVersion()` as optional when parsing versions such as `8.7a5` and `9.0b1`. The `tk*.slaves()` functions are deprecated in favor of `tk*.child()`, which require Tcl/Tk 8.6 or later.
