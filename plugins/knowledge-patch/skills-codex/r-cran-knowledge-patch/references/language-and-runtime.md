# Language and Runtime

## Objects, namespaces, and Tcl/Tk

### Attributes on `NULL` and primitive functions
Version boundary: Changed in R 4.6.0

`structure(NULL, name = value)` is defunct, and setting attributes on a primitive function now errors. Changing the environment of a primitive function now leaves it unchanged and warns, with an error planned later.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Namespace argument and version validation
Version boundary: Changed in R 4.6.0

`requireNamespace()` errors on unmatched arguments even when the namespace is already loaded, so spell `quietly` in full. An invalid `versionCheck` argument signals an error, and an unmet version requirement reports an error and returns `FALSE`.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Symbols passed to `all()`
Version boundary: Changed in R 4.6.1

Passing a symbol to `all()` now signals an error, as in `all(quote(x))`.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Names returned by `getGenerics()`
Version boundary: Changed in R 4.6.1

For generics defined in multiple packages, the data part of `methods::getGenerics()` now contains the generic function names, where it previously listed package names.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Coercion to S4 superclasses extending S3 classes
Version boundary: Changed in R 4.6.1

`methods::as()` now correctly coerces an S4 object to an S4 superclass that extends an old-style (S3) class. Previously it returned only the S3 part.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Tcl/Tk child commands
Version boundary: Deprecated in R 4.6.0

Three `tk*.slaves()` functions are deprecated in favor of their `tk*.child()` replacements, which require Tcl/Tk 8.6 or newer.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

## Vectors, strings, and summaries

### Open-ended substring indices
Version boundary: Added in R 4.6.0

`substr()` and `substring()` accept `NULL` as the ending index to go through the end of the string, including in replacement calls.

```r
x <- "foobar"
substr(x, 4L, NULL) <- "baz"
```

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Joint recycling in `sequence()`
Version boundary: Added in R 4.6.0

Pass `recycle = TRUE` to recycle `nvec`, `from`, and `by` jointly, or opt in using the `R_sequence_recycle` environment variable. The previous behavior remains the default for now.

```r
sequence(2L, from = 1L, by = c(1L, 2L), recycle = TRUE)
```

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Sequences along non-vector objects
Version boundary: Changed in R 4.6.2

`seq.int()` now handles non-vector objects correctly when generating a sequence along the supplied object.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Character and complex summaries
Version boundary: Changed in R 4.6.0

`summary.default()` gives more detail for character vectors and takes `character.method = "factor"` to produce factor-style counts, including for character columns in a data frame. For complex vectors, `polar` selects polar or Cartesian coordinates.

```r
summary(data.frame(group = c("b", "a", "b")), character.method = "factor")
summary(c(1 + 2i, 2 + 3i), polar = TRUE)
```

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Flat-table conversions
Version boundary: Changed in R 4.6.0

`ftable.default()` and `as.table.ftable()` gain `perm`, with a backward-compatible default. `as.table.ftable()` now leaves `dim()` unnamed by default, and `named.dim = TRUE` restores the previous behavior.

```r
as.table(ftable(Titanic), named.dim = TRUE)
```

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Non-ASCII abbreviations
Version boundary: Changed in R 4.6.1

`abbreviate()` now handles lowercase and uppercase non-ASCII characters more reliably in labels.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Infinite precision in `zapsmall()`
Version boundary: Changed in R 4.6.1

When `x` contains an infinite value, `zapsmall(x, digits = Inf)` now returns `x` unchanged.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

## Dates and times

### Time zones in `POSIXlt` subassignment
Version boundary: Changed in R 4.6.0

When assigning into a `POSIXlt` object, R converts the incoming value to the destination object's time zone before assignment. Concatenating `POSIXlt` values now also preserves sub-second precision.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### `POSIXlt` matrix conversion and missing time zones
Version boundary: Changed in R 4.6.1

`as.matrix()` on a `POSIXlt` object again returns a numeric matrix. Concatenation and subassignment also work in more cases, including for objects without a `"tzone"` attribute.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Fractional seconds in `strptime()`
Version boundary: Changed in R 4.6.2

`strptime()` ignores digits immediately following `%OS` in the format, so `%OS2` parses fractional seconds like `%OS`. Out-of-range `%OS` values return `NA`.

```r
strptime("2000-01-01 12:34:56.789", "%Y-%m-%d %H:%M:%OS2", tz = "UTC")$sec
```

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Weekdays and week numbers in the C locale
Version boundary: Changed in R 4.6.2

In the `C` locale, `strptime()` now accepts `0` for `%w` in valid inputs and returns `NA` for invalid `%U` or `%W` week numbers.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

## Files, downloads, and session options

### Comments in DCF input
Version boundary: Added in R 4.6.0

`read.dcf()` skips lines that begin with `#`.

```r
read.dcf(textConnection(c("# Local package metadata", "Package: example")))
```

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Literal file patterns
Version boundary: Added in R 4.6.0

`list.files()` can match `pattern` literally, including characters that would otherwise have regular-expression meanings.

```r
list.files(pattern = "[draft]", fixed = TRUE)
```

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Windows home expansion for non-ASCII user names
Version boundary: Changed in R 4.6.2

On Windows, `path.expand("~")` should now work for non-ASCII user names when neither `HOME` nor `USER` is set.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Windows file copies that preserve timestamps
Version boundary: Changed in R 4.6.2

On Windows, `file.copy()` now preserves the file time when requested, and concurrent attempts to open the source file should work reliably during the timestamp copy.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Libcurl basic authentication via netrc
Version boundary: Added in R 4.6.0

For downloads with `method = "libcurl"`, basic HTTP credentials can come from a netrc file whose path is set with `options(netrc = ...)`.

```r
options(netrc = path.expand("~/.netrc"))
```

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Session quiet option
Version boundary: Added in R 4.6.0

The logical `quiet` option defaults to `FALSE` and is set by `--quiet` and similar command-line options. You can change it during the session with `options(quiet = TRUE)`.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>
