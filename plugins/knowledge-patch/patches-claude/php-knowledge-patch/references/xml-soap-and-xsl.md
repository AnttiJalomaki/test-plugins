# XML, SOAP, and XSL

Select guidance by topic; release attributions identify when each change applies.

## DOM and document movement

### Legacy DOM APIs (8.4-migration)

`DOMImplementation::getFeature()` was removed, and cloning a `DOMXPath` now throws `Error`. `DOM_PHP_ERR` and the properties `DOMDocument::$actualEncoding`, `DOMDocument::$config`, `DOMEntity::$actualEncoding`, `DOMEntity::$encoding`, and `DOMEntity::$version` are deprecated.

### XInclude option for Dom XML documents (2026-11-php-release-notes)

Omit `LIBXML_XINCLUDE` when creating a `Dom\XMLDocument`. The loader no longer accepts this flag.

### DOM property visibility (2026-11-php-release-notes)

Previously readonly DOM properties are now declared `public private(set)`. Inspect access with `ReflectionProperty::isReadable()` and `isWritable()`. External writes now raise a private-set visibility error.

### Moving nodes between DOM documents

`DOMDocument::adoptNode()` is implemented in PHP 8.3. Adopt a node into the target document and append it there to move the original node.

```php
$source = new DOMDocument();
$source->loadXML('<item/>');
$target = new DOMDocument();
$target->appendChild($target->adoptNode($source->documentElement));
```

## XPath and SimpleXML

### SimpleXML iterator position (8.4-migration)

Methods such as `SimpleXMLElement::asXML()` and `getName()`, and casts to string, now preserve the iterator position during traversal. Call `rewind()` to reset it explicitly.

### Scalar XPath results in SimpleXML (8.5-migration)

`SimpleXMLElement::xpath()` now warns and returns `false` when the expression yields a scalar, such as `count(//item)`. Check for `false` separately from an empty node set.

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

## XML parsing and writing

### XML parser callbacks (8.4-migration)

`xml_set_object()`, bare method-name strings, and empty-string handler removal are deprecated. Register an object method as a callable such as `xml_set_character_data_handler($parser, [$receiver, 'onText'])`, and pass `null` to clear the handler.

### XML reader and writer errors (8.4-migration)

`XMLReader::open()` and `XMLReader::XML()` now throw `ValueError` for invalid character encodings. XMLReader and XMLWriter also throw `ValueError` for string inputs where NUL bytes previously triggered a warning.

### Large inputs for the XML parser

PHP 8.4 adds `XML_OPTION_PARSE_HUGE` to relax parser limits for large XML documents. Enable it before parsing with `xml_parser_set_option($parser, XML_OPTION_PARSE_HUGE, true)`.

## SOAP connections and overrides

### SoapClient properties (8.4-migration)

`SoapClient::$httpurl` now holds a `Soap\Url`, `$sdl` holds a `Soap\Sdl`, and `$typemap` holds an array when set. Replace `is_resource()` guards with explicit null checks.

### SOAP builds with immediate symbol resolution (8.4-migration)

SOAP has an optional dependency on the session extension. Load the session extension when using SOAP on a PHP build configured with `--enable-rtld-now` to avoid startup errors.

### SOAP request overrides (8.5-migration)

`SoapClient::__doRequest()` adds the optional `?string $uriParserClass = null` parameter. Update subclass overrides to accept it. Pass `Uri\Rfc3986\Uri::class` or `Uri\WhatWg\Url::class` to select the corresponding parser, or leave it `null` to use `parse_url()`.

### SOAP session persistence (8.4.0)

SOAP session persistence works with the PHP session extension loaded as a shared module.

### SOAP HTTP header arrays

`SoapClient` accepts an array for the HTTP stream context's `header` option in PHP 8.2.24 and 8.3.13. For example, pass `stream_context_create(['http' => ['header' => ['X-Request-ID: 42']]])` as the client's `stream_context` option.

## SOAP types, class maps, and faults

### SOAP function registration (8.4-migration)

`SoapServer::addFunction()` now deprecates integer arguments, including `SOAP_FUNCTIONS_ALL`. Pass an array of function names. To preserve registration of all functions, flatten the array returned by `get_defined_functions()`.

### Namespace-qualified SOAP class maps (8.4.0)

Use Clark notation in a SOAP `classmap` key to target a schema type by namespace and local name, as in `['classmap' => ['{urn:orders}Order' => Order::class]]`.

### SOAP class maps (2026-11-php-release-notes)

`SoapClient` and `SoapServer` reject integer keys in `classmap` arrays. Invalid class maps passed to `SoapClient` now raise `TypeError` or `ValueError`.

### SOAP schema and hex validation (2026-11-php-release-notes)

SOAP rejects odd-length `xsd:hexBinary` values and out-of-range integers in schema occurrence constraints and restriction facets. It also rejects negative `minOccurs` and `maxOccurs` values.

### SOAP DateTime serialization (8.4.0)

SOAP serializes `DateTimeInterface` values as dates or times when the schema expects a type such as `xsd:dateTime`.

### Backed enums in SOAP requests

PHP 8.3.13 lets `SoapClient` convert a backed enum case to its scalar backing value. Code targeting that release can pass the case directly when the SOAP type expects its backing value.

### SOAP schema enumeration cases (8.5.0)

`SoapClient::__getTypes()` now includes enumeration cases in its schema output.

### SOAP 1.2 fault languages (8.5.0)

Pass the optional `lang` argument to `SoapFault::__construct()` or `SoapServer::fault()` to set `xml:lang` on SOAP 1.2 fault reason text.

## XSL transformations

### XSL transformation errors (8.4-migration)

`XSLTProcessor::setParameter()` throws `ValueError` for arguments containing NUL bytes, and `importStyleSheet()` throws `TypeError` for a non-XML object. A PHP callback that cannot be invoked during evaluation now causes an exception.

### XSL parameter quoting (8.4.0)

`XSLTProcessor::setParameter()` accepts parameter values that contain both single and double quotes.

### Namespaced XSL parameters (8.5.0)

`XSLTProcessor::getParameter()`, `setParameter()`, and `removeParameter()` use the supplied namespace URI for an unqualified parameter name. A Clark name or QName provides the namespace itself.

### XSL template evaluation limits (8.4.0)

Set `XSLTProcessor::$maxTemplateDepth` to limit template recursion and `XSLTProcessor::$maxTemplateVars` to limit template variables during evaluation.
