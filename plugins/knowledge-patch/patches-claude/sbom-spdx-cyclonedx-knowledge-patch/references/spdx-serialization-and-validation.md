# SPDX serialization and validation

## Serialization formats, block order, and conversion

### Supported serializations and lossless conversion (spdx-2.3-core)

SPDX 2.3 requires lossless conversion among YAML 1.2, JSON, RDF/XML, `tag:value`, and `.xls`. The conformance chapter lists generic XML as in development.

### Package and file order in `tag:value` (spdx-2.3-core)

Group a package's fields before its file blocks, which belong to that package until the next package starts unless an explicit relationship specifies otherwise. Put standalone files before the first package, start package and file blocks with their respective name fields, and use separate package blocks and an explicit relationship for subpackages.

### Snippet placement in `tag:value` (spdx-2.3-core)

Start a snippet block with its snippet identifier and put it after the associated file block when that file is present. The next file or package ends the file's snippet set unless an explicit relationship specifies otherwise.

### File origin during format conversion (SPDX 2.3)

When converting `files[].artifactOfs` project metadata between SPDX formats, preserve the DOAP project's `doap:name`, `doap:homepage`, and URI when known.

### RDF formats and document limits (spdx-3.0.1-specification)

SPDX 3 data can be exchanged in RDF formats such as JSON-LD 1.1, Turtle, N-Triples, and RDF/XML. Each serialization can define at most one `SpdxDocument`.

### Links to serialized artifacts (spdx-3.0.1-specification)

Represent the serialized bytes as an `Artifact` and link to it from the logical `SpdxDocument` with a `serializedInArtifact` relationship. The relationship can target multiple serialized forms of the same document.

### Serialization-native document metadata (spdx-3.0.1-specification)

Use the chosen format’s native representation for document properties it can express and serialize the remaining properties on `SpdxDocument`. JSON-LD permits extra namespace mappings in a separate object in `@context`, with `namespaceMap` available when emitting the schema’s single-string context.

## JSON-LD representation and canonical JSON

### JSON-LD envelopes and node references (spdx-3.0.1-json-schema)

Use a Draft 2020-12 validator and set `@context` to the exact string shown below. The root can hold an `@graph` array of typed objects or a single typed object beside `@context`. Use compact class names in `type`, such as `SpdxDocument` and `software_Package`.

Elements require an IRI in `spdxId` and a `creationInfo` value. Supporting objects such as `CreationInfo` and `Hash` can carry an optional `@id`. Where a field accepts a class reference, supply an IRI or blank-node ID string or inline the complete typed object. An inline `CreationInfo` requires `created`, a nonempty `createdBy` array of agents, and `specVersion`. Its optional `createdUsing` array points to tools.

```json
{
  "@context": "https://spdx.org/rdf/3.0.1/spdx-context.jsonld",
  "@graph": [
    {"type":"SpdxDocument","spdxId":"urn:example:doc","creationInfo":"_:ci",
     "element":["urn:example:pkg"],"rootElement":["urn:example:pkg"]},
    {"type":"CreationInfo","@id":"_:ci","created":"2024-12-17T12:00:00Z",
     "createdBy":["urn:example:team"],"specVersion":"3.0.1"},
    {"type":"Organization","spdxId":"urn:example:team","creationInfo":"_:ci","name":"Release Team"},
    {"type":"software_Package","spdxId":"urn:example:pkg","creationInfo":"_:ci",
     "name":"Widget","software_packageVersion":"1.0"}
  ]
}
```

### JSON-LD names and array cardinality (spdx-3.0.1-model)

Use the lowercase defining profile as the prefix for classes and properties, as in `expandedlicensing_CustomLicense` and `dataset_datasetType`, and leave Core terms such as `Person` unprefixed. Use a JSON array for any property that allows multiple values, even when supplying one value.

### Canonical JSON serialization (spdx-3.0.1-specification)

Emit the JSON-LD content as UTF-8 JSON on one line with no whitespace outside strings, and sort each object’s unique keys by name using only characters in ASCII `0x21`–`0x7F` for keys. Write base-10 integers without leading zeros, use lowercase JSON literals, and escape quotation marks, backslashes, and U+0000–U+001F in strings.

```json
{"algorithm":"sha256","hashValue":"ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad","type":"Hash"}
```

## Schema requirements and semantic checks

### Document and element validation minimums (spdx-2.3-json-schema)

The Draft-07 schema requires root `SPDXID`, `creationInfo`, `dataLicense`, `name`, and `spdxVersion`, and treats `documentNamespace` as optional. Inside `creationInfo`, supply `created` and at least one string in `creators`.

- Package items require `SPDXID`, `name`, and `downloadLocation`.
- File items require `SPDXID`, `fileName`, and a nonempty `checksums` array. The package `checksums` array is optional and may be empty.
- Snippet items require `SPDXID`, `snippetFromFile`, and a nonempty `ranges` array.

### Checks beyond the schema (spdx-2.3-json-schema)

Modeled objects reject extra keys, while items in `files[].artifactOfs` are open objects. Check namespace presence, identifier syntax and uniqueness, reference resolution, timestamp syntax, license expressions, and file membership when `filesAnalyzed` is false separately from schema validation.

### Checksum algorithm spellings (spdx-2.3-json-schema)

The checksum enum for packages, files, and external documents accepts `BLAKE3`, `BLAKE2b-256`, `BLAKE2b-384`, `BLAKE2b-512`, `SHA3-256`, `SHA3-384`, and `SHA3-512` with that exact casing. The schema checks `checksumValue` as a string, so check the expected lowercase hex encoding and digest length separately.

### Snippet range pointers (spdx-2.3-json-schema)

Each range requires `startPointer` and `endPointer`, and each pointer requires a file SPDX ID in `reference`. The schema accepts optional integer `offset` (bytes) and `lineNumber` fields independently, so verify the byte range and consistency with `snippetFromFile` separately.

```json
{
  "SPDXID": "SPDXRef-Snippet",
  "snippetFromFile": "SPDXRef-File",
  "ranges": [{
    "startPointer": {"reference": "SPDXRef-File", "offset": 10},
    "endPointer": {"reference": "SPDXRef-File", "offset": 25}
  }]
}
```

### Structural validation limits (spdx-3.0.1-json-schema)

The schema accepts an empty `@graph`, duplicate IDs, unresolved references, and a `SpdxDocument` with only its type, ID, and creation info. Check document and profile requirements, ID uniqueness, reference targets, and URI validity separately. The IRI check chiefly requires a colon with text on each side and excludes the blank-node prefix `_:`, while fields such as `software_downloadLocation` and `externalSpdxId` use a plain string check.

Use UTC timestamps with whole seconds and a literal `Z` for `created`, relationship times, and other modeled timestamp fields. Calendar validity needs its own check, and `specVersion` and `simplelicensing_licenseListVersion` are checked against SemVer syntax, so verify their intended versions separately.

### Inline extensions and CycloneDX properties (spdx-3.0.1-json-schema)

Root objects and graph nodes reject unknown fields. Put custom extension fields in an inline `extension` object with an IRI-valued `type`, since a direct graph node must match a class accepted by the schema. For `extension_CdxPropertiesExtension`, emit a nonempty `extension_cdxProperty` array of `extension_CdxPropertyEntry` objects, each with a required `extension_cdxPropName` and optional string `extension_cdxPropValue`. Validate this payload separately when reading an inline extension, where the broader schema branch can accept malformed entries.

```json
{"type":"software_Package","spdxId":"urn:example:pkg","creationInfo":"_:ci",
 "extension":[{"type":"extension_CdxPropertiesExtension","extension_cdxProperty":[
   {"type":"extension_CdxPropertyEntry","extension_cdxPropName":"example:channel",
    "extension_cdxPropValue":"stable"}]}]}
```

### Duplicate keys in the schema (SPDX 3.0.1)

The schema repeats the `extension` property and its `prop_Element_extension` definition with identical values. If a strict JSON loader rejects duplicate keys, keep one copy of each in the local schema used for validation.

## Validation commands and editor integration

### Structural validation commands (spdx-3.0.1-model)

Use the versioned 3.0.1 schema with either the `ajv-cli` package and a local schema file or `check-jsonschema` and the schema URL directly.

```sh
wget -O spdx-3-schema.json https://spdx.org/schema/3.0.1/spdx-json-schema.json
ajv validate --spec=draft2020 -s spdx-3-schema.json -d inventory.jsonld
```

```sh
check-jsonschema --schemafile https://spdx.org/schema/3.0.1/spdx-json-schema.json inventory.jsonld
```

### Semantic validation with SHACL (spdx-3.0.1-model)

Pass the 3.0.1 Turtle model to pySHACL as both the shapes graph and the ontology graph. Verify external SPDX IDs manually when pySHACL flags them, since it treats references described by `SpdxDocument.import` as unresolved.

```sh
pyshacl \
  --shacl https://spdx.org/rdf/3.0.1/spdx-model.ttl \
  --ont-graph https://spdx.org/rdf/3.0.1/spdx-model.ttl \
  inventory.jsonld
```

### Schema validation while editing (spdx-3.0.1-model)

With JSON validation enabled in Visual Studio Code, associate your SPDX JSON filenames with the 3.0.1 schema in `settings.json`.

```json
{
  "json.schemas": [
    {
      "fileMatch": ["*.spdx3.json"],
      "url": "https://spdx.org/schema/3.0.1/spdx-json-schema.json"
    }
  ]
}
```

## Tool conformance

### Tool conformance by profile (spdx-3.0.1-specification)

To claim conformance at a profile, a tool must support both import and export in at least one defined SPDX serialization, including the data required by that profile. A tool can claim Lite without separate Software or Licensing compliance, even though Lite uses classes from both.
