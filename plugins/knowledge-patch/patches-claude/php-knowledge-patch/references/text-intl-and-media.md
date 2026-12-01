# Text, Internationalization, and Media

Select guidance by topic; release attributions identify when each change applies.

## String conversions and formatting

### Byte conversions (8.5-migration)

`chr()` deprecates integers outside 0–255, and `ord()` deprecates strings whose length differs from one byte.

### Default trim characters (2026-11-php-release-notes)

`trim()`, `ltrim()`, and `rtrim()` now strip form feed (`\f`) by default. Supply an explicit character mask when those bytes need to be retained.

### Phonetic matching (2026-11-php-release-notes)

`metaphone()` is deprecated. Use a userland phonetic matching library.

### Endianness in binary format strings (2026-11-php-release-notes)

`pack()` and `unpack()` accept `<` and `>` endianness modifiers for little- and big-endian format codes.

## Regular expressions

### PCRE open lower bounds (8.4-migration)

Bundled PCRE2 10.44 parses `{,3}` as a quantifier with a lower bound of zero. Escape the braces in patterns that need to match that text literally.

### PCRE brace spacing and capture names (8.4.0)

Bundled PCRE2 10.44 accepts spaces inside braces in Perl-compatible constructs such as `a{ 2,3 }` and raises the limit on named capture group names from 32 to 128.

### PCRE lookaround patterns (8.5-migration)

PCRE is now compiled without `PCRE2_EXTRA_ALLOW_LOOKAROUND_BSK`, so patterns that use `\K` inside a lookaround are rejected.

### Byte matching in UTF-8 regexes

PHP 8.4.25 and 8.5.10 forbid `\C` in UTF-8 patterns such as `/\C/u`. Use `.` to match a Unicode character, with the `s` modifier if it should also match newlines. Use byte mode for patterns that need to consume individual bytes.

### Literal NUL bytes in regex patterns

PHP 8.2 accepts a literal NUL byte inside a regex pattern. For example, `preg_match("/a\0b/", "a\0b")` returns `1`.

## Multibyte encoding

### MBString argument validation (8.4-migration)

The entity maps passed to `mb_encode_numericentity()` and `mb_decode_numericentity()` must contain only integers. Invalid maps, invalid `mb_http_input()` types, and NUL bytes in the `mb_http_output()` encoding now cause `ValueError`.

### MBString substring indices (8.4-migration)

For strings with encoding errors, `mb_substr()` now interprets character indices consistently with `mb_strpos()`. With SJIS-Mac input, indices count the Unicode code points the source characters map to, including multiple code points from a single character.

### Non-strict encoding detection

In PHP 8.3, `mb_detect_encoding($text, $encodings, strict: false)` can return the closest candidate even when all candidate encodings contain errors. Use strict mode when a match must be valid.

### Shift-JIS compatibility mappings

PHP 8.1.8 restores the pre-8.1 Shift-JIS mappings for bytes `0x5C` and `0x7E`. Use 8.1.8 or later on that branch when those mappings matter for conversion.

### MBString regex and object conversion (2026-11-php-release-notes)

The mbregex API is deprecated, as is passing objects to `mb_convert_variables()`.

### MBString encoding detection (2026-11-php-release-notes)

Changing `mbstring.detect_order` with `ini_set()` now updates the active order reported by `mb_detect_order()`. The default list for `zh-CN` now includes GB18030-2022.

## Internationalization and locales

### Intl argument validation (8.4-migration)

`ResourceBundle::get()`, `resourcebundle_get()`, and bundle offset access throw `TypeError` for invalid offset types and `ValueError` for empty strings or indices outside the signed 32-bit range. Invalid locales now throw `ValueError` in the `IntlDateFormatter` and `NumberFormatter` constructors.

### Intl error reporting (8.5-migration)

The `intl.error_level` setting is deprecated. Check Intl errors in code or set `intl.use_exceptions=1` to handle them as exceptions.

### Locale lookup failures

On PHP 8.4.24 and 8.5.9, `Locale::lookup()` and `locale_lookup()` return `null` when a language tag cannot be canonicalized, even if a fallback locale was supplied. Handle `null` explicitly when the application requires a fallback for invalid input.

### Intl calendar date overloads (8.4-migration)

Passing more than two arguments to `IntlCalendar::set()` or `intlcal_set()` is deprecated. Use `setDate()` or `setDateTime()` for those calls, and use `IntlGregorianCalendar::createFromDate()` or `createFromDateTime()` for date arguments formerly passed to the constructor or `intlgregcal_create_instance()`.

### Locale-aware list formatting (8.5.0)

`IntlListFormatter` is available with ICU 67 or later. Choose `TYPE_AND`, `TYPE_OR`, or `TYPE_UNITS` for the list style and `WIDTH_WIDE`, `WIDTH_SHORT`, or `WIDTH_NARROW` for the width.

### Intl date pattern skeletons (2026-11-php-release-notes)

Use the static methods `IntlDatePatternGenerator::getSkeleton()` and `getBaseSkeleton()` to derive a skeleton or base skeleton from a date pattern.

### Intl number ranges (2026-11-php-release-notes)

`IntlNumberRangeFormatter` formats an interval of two numbers using a locale and a number skeleton. It also lets callers choose the collapse type and how to display a range when the formatted endpoints coincide.

### Locale-sensitive comparison and sorting (2026-11-php-release-notes)

`strcoll()` and `SORT_LOCALE_STRING` are deprecated. Use `Collator::compare()`, `Collator::sort()`, `Collator::asort()`, or `Collator::sortWithSortKeys()` as appropriate.

### Intl build dependencies (2026-11-php-release-notes)

Building Intl no longer requires the ICU IO library.

## Unicode spoofing

### Spoofchecker restriction levels

PHP 8.4.22 exposed `Spoofchecker` restriction-level APIs on all supported ICU versions. From 8.4.23, those APIs require ICU 53 or later. Check availability before calling `Spoofchecker::setRestrictionLevel()` on builds that use older ICU versions.

### Unicode spoofing checks (2026-11-php-release-notes)

`SpoofChecker` adds `getSkeleton()`, `getBidiSkeleton()`, and `areBidiConfusable()` for skeleton-based comparisons, including bidirectional text.

## Date and time

### ISO 8601 date periods (8.4-migration)

The ISO 8601 string overload of the `DatePeriod` constructor is deprecated. Use the named factory.

```php
$period = DatePeriod::createFromISO8601String('R3/2024-11-21T00:00:00Z/P1D');
```

### ISO week dates with idate

PHP 8.2 lets `idate('N', $timestamp)` return the ISO weekday and `idate('o', $timestamp)` return the ISO week-numbering year.

### Time durations (2026-11-php-release-notes)

The Date extension adds `Time\Duration` for representing durations.

## Validation, JSON, and numeric operations

### Exception-based filtering (8.5.0)

Use `FILTER_THROW_ON_FAILURE` to make validation failures throw an exception, as in `filter_var($input, FILTER_VALIDATE_INT, FILTER_THROW_ON_FAILURE)`. Combining it with `FILTER_NULL_ON_FAILURE` throws `ValueError`.

### JSON error locations (2026-11-php-release-notes)

Decoder error messages from `json_last_error_msg()` and thrown `JsonException` instances now include the error location. An unterminated JSON string is reported as a syntax error.

### Previous prime with GMP (2026-11-php-release-notes)

`gmp_prevprime()` finds the previous prime and accepts an optional `$definitely_prime` output argument to report whether the result is definitely prime.

### GMP shift and power operands (2026-11-php-release-notes)

GMP power and shift operations now reject GMP right operands outside the `unsigned long` range. Converting a fractional float operand to an integer for these operations is deprecated.

## Images and metadata

### GD argument validation (8.4-migration)

Invalid quality values now throw `ValueError` in `imagejpeg()`, `imagewebp()`, `imagepng()`, and `imageavif()`, as do invalid speed values in `imageavif()`. The same exception applies to invalid scaling modes or overflowing or underflowing dimensions in `imagescale()`, and to overflowing or underflowing `sub` or `plus` arguments to `imagefilter()` with `IMG_FILTER_SCATTER`.

### Removed image rotation argument

PHP 8.3 removes the unused `ignore_transparent` argument to `imagerotate()`. Pass just the image, angle, and background color.

### EXIF timezone offsets (8.5.0)

PHP's EXIF reader recognizes the `OffsetTime*` tags that carry timezone offsets for image timestamps.

### HEIF and HEIC images (8.5.0)

The EXIF reader and `getimagesize()` support HEIF and HEIC images.

### SVG dimensions and formats (8.5.0)

With ext-libxml loaded, `getimagesize()` supports SVG, and `image_type_to_extension()` and `image_type_to_mime_type()` accept `IMAGETYPE_SVG`. The `getimagesize()` result now has `width_unit` and `height_unit` keys that default to `px` and can differ from each other.

### WebP EXIF metadata (2026-11-php-release-notes)

The EXIF extension can read metadata from WebP images.
