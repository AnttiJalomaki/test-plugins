# XML, SOAP, Text, and Media

## DOM, SimpleXML, and XML parsing

### Legacy DOM APIs (8.4-migration)

`DOMImplementation::getFeature()` was removed, and cloning a `DOMXPath` now throws `Error`. `DOM_PHP_ERR` and the properties `DOMDocument::$actualEncoding`, `DOMDocument::$config`, `DOMEntity::$actualEncoding`, `DOMEntity::$encoding`, and `DOMEntity::$version` are deprecated.

### DOM property visibility (2026-11-php-release-notes)

Previously readonly DOM properties are now declared `public private(set)`. Inspect access with `ReflectionProperty::isReadable()` and `isWritable()`. External writes now raise a private-set visibility error.

### XInclude option for Dom XML documents (2026-11-php-release-notes)

Omit `LIBXML_XINCLUDE` when creating a `Dom\XMLDocument`. The loader no longer accepts this flag.

### SimpleXML iterator position (8.4-migration)

Methods such as `SimpleXMLElement::asXML()` and `getName()`, and casts to string, now preserve the iterator position during traversal. Call `rewind()` to reset it explicitly.

### Scalar XPath results in SimpleXML (8.5-migration)

`SimpleXMLElement::xpath()` now warns and returns `false` when the expression yields a scalar, such as `count(//item)`. Check for `false` separately from an empty node set.

### XML parser callbacks (8.4-migration)

`xml_set_object()`, bare method-name strings, and empty-string handler removal are deprecated. Register an object method as a callable such as `xml_set_character_data_handler($parser, [$receiver, 'onText'])`, and pass `null` to clear the handler.

### XML reader and writer errors (8.4-migration)

`XMLReader::open()` and `XMLReader::XML()` now throw `ValueError` for invalid character encodings. XMLReader and XMLWriter also throw `ValueError` for string inputs where NUL bytes previously triggered a warning.

### Large inputs for the XML parser

PHP 8.4 adds `XML_OPTION_PARSE_HUGE` to relax parser limits for large XML documents. Enable it before parsing with `xml_parser_set_option($parser, XML_OPTION_PARSE_HUGE, true)`.

### Moving nodes between DOM documents

`DOMDocument::adoptNode()` is implemented in PHP 8.3. Adopt a node into the target document and append it there to move the original node.

```php
$source = new DOMDocument();
$source->loadXML('<item/>');
$target = new DOMDocument();
$target->appendChild($target->adoptNode($source->documentElement));
```

### Namespace registration in DOMXPath

PHP 8.0 lets one `DOMXPath` instance control automatic registration of in-scope namespaces for both `query()` and `evaluate()`. Use `new DOMXPath($document, false)` or set `$xpath->registerNodeNamespaces = false` to disable it.

### PHP callables in XPath and XSLT (8.4.0)

`DOMXPath::registerPhpFunctions()` and `XSLTProcessor::registerPhpFunctions()` accept any PHP callable. `DOMXPath::registerPhpFunctionNS()` exposes a callable as a namespaced XPath function.

```php
$doc = new DOMDocument();
$doc->loadXML('<root/>');
$xpath = new DOMXPath($doc);
$xpath->registerNamespace('app', 'urn:app');
$xpath->registerPhpFunctionNS('urn:app', 'upper', 'strtoupper');
echo $xpath->evaluate('app:upper("hello")');
```

## XSL transformations

### XSL transformation errors (8.4-migration)

`XSLTProcessor::setParameter()` throws `ValueError` for arguments containing NUL bytes, and `importStyleSheet()` throws `TypeError` for a non-XML object. A PHP callback that cannot be invoked during evaluation now causes an exception.

### XSL parameter quoting (8.4.0)

`XSLTProcessor::setParameter()` accepts parameter values that contain both single and double quotes.

### Namespaced XSL parameters (8.5.0)

`XSLTProcessor::getParameter()`, `setParameter()`, and `removeParameter()` use the supplied namespace URI for an unqualified parameter name. A Clark name or QName provides the namespace itself.

### XSL template evaluation limits (8.4.0)

Set `XSLTProcessor::$maxTemplateDepth` to limit template recursion and `XSLTProcessor::$maxTemplateVars` to limit template variables during evaluation.

## SOAP clients, servers, and schemas

### SoapClient properties (8.4-migration)

`SoapClient::$httpurl` now holds a `Soap\Url`, `$sdl` holds a `Soap\Sdl`, and `$typemap` holds an array when set. Replace `is_resource()` guards with explicit null checks.

### SOAP builds with immediate symbol resolution (8.4-migration)

SOAP has an optional dependency on the session extension. Load the session extension when using SOAP on a PHP build configured with `--enable-rtld-now` to avoid startup errors.

### SOAP session persistence (8.4.0)

SOAP session persistence works with the PHP session extension loaded as a shared module.

### SOAP function registration (8.4-migration)

`SoapServer::addFunction()` now deprecates integer arguments, including `SOAP_FUNCTIONS_ALL`. Pass an array of function names. To preserve registration of all functions, flatten the array returned by `get_defined_functions()`.

### SOAP request overrides (8.5-migration)

`SoapClient::__doRequest()` adds the optional `?string $uriParserClass = null` parameter. Update subclass overrides to accept it. Pass `Uri\Rfc3986\Uri::class` or `Uri\WhatWg\Url::class` to select the corresponding parser, or leave it `null` to use `parse_url()`.

### Namespace-qualified SOAP class maps (8.4.0)

Use Clark notation in a SOAP `classmap` key to target a schema type by namespace and local name, as in `['classmap' => ['{urn:orders}Order' => Order::class]]`.

### SOAP class maps (2026-11-php-release-notes)

`SoapClient` and `SoapServer` reject integer keys in `classmap` arrays. Invalid class maps passed to `SoapClient` now raise `TypeError` or `ValueError`.

### SOAP schema and hex validation (2026-11-php-release-notes)

SOAP rejects odd-length `xsd:hexBinary` values and out-of-range integers in schema occurrence constraints and restriction facets. It also rejects negative `minOccurs` and `maxOccurs` values.

### SOAP DateTime serialization (8.4.0)

SOAP serializes `DateTimeInterface` values as dates or times when the schema expects a type such as `xsd:dateTime`.

### SOAP HTTP header arrays

`SoapClient` accepts an array for the HTTP stream context's `header` option in PHP 8.2.24 and 8.3.13. For example, pass `stream_context_create(['http' => ['header' => ['X-Request-ID: 42']]])` as the client's `stream_context` option.

### Backed enums in SOAP requests

PHP 8.3.13 lets `SoapClient` convert a backed enum case to its scalar backing value. Code targeting that release can pass the case directly when the SOAP type expects its backing value.

### SOAP schema enumeration cases (8.5.0)

`SoapClient::__getTypes()` now includes enumeration cases in its schema output.

### SOAP 1.2 fault languages (8.5.0)

Pass the optional `lang` argument to `SoapFault::__construct()` or `SoapServer::fault()` to set `xml:lang` on SOAP 1.2 fault reason text.

## Intl, locale formatting, and spoofing checks

### Intl error reporting (8.5-migration)

The `intl.error_level` setting is deprecated. Check Intl errors in code or set `intl.use_exceptions=1` to handle them as exceptions.

### Intl argument validation (8.4-migration)

`ResourceBundle::get()`, `resourcebundle_get()`, and bundle offset access throw `TypeError` for invalid offset types and `ValueError` for empty strings or indices outside the signed 32-bit range. Invalid locales now throw `ValueError` in the `IntlDateFormatter` and `NumberFormatter` constructors.

### Intl calendar date overloads (8.4-migration)

Passing more than two arguments to `IntlCalendar::set()` or `intlcal_set()` is deprecated. Use `setDate()` or `setDateTime()` for those calls, and use `IntlGregorianCalendar::createFromDate()` or `createFromDateTime()` for date arguments formerly passed to the constructor or `intlgregcal_create_instance()`.

### Locale lookup failures

On PHP 8.4.24 and 8.5.9, `Locale::lookup()` and `locale_lookup()` return `null` when a language tag cannot be canonicalized, even if a fallback locale was supplied. Handle `null` explicitly when the application requires a fallback for invalid input.

### Spoofchecker restriction levels

PHP 8.4.22 exposed `Spoofchecker` restriction-level APIs on all supported ICU versions. From 8.4.23, those APIs require ICU 53 or later. Check availability before calling `Spoofchecker::setRestrictionLevel()` on builds that use older ICU versions.

### Locale-aware list formatting (8.5.0)

`IntlListFormatter` is available with ICU 67 or later. Choose `TYPE_AND`, `TYPE_OR`, or `TYPE_UNITS` for the list style and `WIDTH_WIDE`, `WIDTH_SHORT`, or `WIDTH_NARROW` for the width.

### Intl date pattern skeletons (2026-11-php-release-notes)

Use the static methods `IntlDatePatternGenerator::getSkeleton()` and `getBaseSkeleton()` to derive a skeleton or base skeleton from a date pattern.

### Intl number ranges (2026-11-php-release-notes)

`IntlNumberRangeFormatter` formats an interval of two numbers using a locale and a number skeleton. It also lets callers choose the collapse type and how to display a range when the formatted endpoints coincide.

### Unicode spoofing checks (2026-11-php-release-notes)

`SpoofChecker` adds `getSkeleton()`, `getBidiSkeleton()`, and `areBidiConfusable()` for skeleton-based comparisons, including bidirectional text.

### Locale-sensitive comparison and sorting (2026-11-php-release-notes)

`strcoll()` and `SORT_LOCALE_STRING` are deprecated. Use `Collator::compare()`, `Collator::sort()`, `Collator::asort()`, or `Collator::sortWithSortKeys()` as appropriate.

## MBString and text processing

### MBString argument validation (8.4-migration)

The entity maps passed to `mb_encode_numericentity()` and `mb_decode_numericentity()` must contain only integers. Invalid maps, invalid `mb_http_input()` types, and NUL bytes in the `mb_http_output()` encoding now cause `ValueError`.

### MBString substring indices (8.4-migration)

For strings with encoding errors, `mb_substr()` now interprets character indices consistently with `mb_strpos()`. With SJIS-Mac input, indices count the Unicode code points the source characters map to, including multiple code points from a single character.

### MBString regex and object conversion (2026-11-php-release-notes)

The mbregex API is deprecated, as is passing objects to `mb_convert_variables()`.

### MBString encoding detection (2026-11-php-release-notes)

Changing `mbstring.detect_order` with `ini_set()` now updates the active order reported by `mb_detect_order()`. The default list for `zh-CN` now includes GB18030-2022.

### Non-strict encoding detection

In PHP 8.3, `mb_detect_encoding($text, $encodings, strict: false)` can return the closest candidate even when all candidate encodings contain errors. Use strict mode when a match must be valid.

### Shift-JIS compatibility mappings

PHP 8.1.8 restores the pre-8.1 Shift-JIS mappings for bytes `0x5C` and `0x7E`. Use 8.1.8 or later on that branch when those mappings matter for conversion.

### Default trim characters (2026-11-php-release-notes)

`trim()`, `ltrim()`, and `rtrim()` now strip form feed (`\f`) by default. Supply an explicit character mask when those bytes need to be retained.

### Phonetic matching (2026-11-php-release-notes)

`metaphone()` is deprecated. Use a userland phonetic matching library.

## GD, EXIF, and image formats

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
