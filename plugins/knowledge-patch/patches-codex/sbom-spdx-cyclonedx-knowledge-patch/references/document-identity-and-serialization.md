# Document Identity and Serialization

## Choose a serialization and preserve ordering

### Supported serializations and lossless conversion (`spdx-2.3-core`)

SPDX 2.3 requires lossless conversion among YAML 1.2, JSON, RDF/XML, `tag:value`, and `.xls`. The conformance chapter lists generic XML as in development.

### Package and file order in `tag:value` (`spdx-2.3-core`)

Group a package's fields before its file blocks, which belong to that package until the next package starts unless an explicit relationship specifies otherwise. Put standalone files before the first package, start package and file blocks with their respective name fields, and use separate package blocks and an explicit relationship for subpackages.

### Snippet placement in `tag:value` (`spdx-2.3-core`)

Start a snippet block with its snippet identifier and put it after the associated file block when that file is present. The next file or package ends the file's snippet set unless an explicit relationship specifies otherwise.

### Media type version parameter (`cyclonedx-1.6`)

Use the optional `version` parameter to identify a specific specification version, as in `application/vnd.cyclonedx+json; version=1.6` or `application/vnd.cyclonedx+xml; version=1.6`. The overview also lists `application/x.vnd.cyclonedx+protobuf` for Protocol Buffers and recognizes `*.cdx.json` and `*.cdx.xml` as alternatives to `bom.json` and `bom.xml`.

### RDF formats and document limits (`spdx-3.0.1-specification`)

SPDX 3 data can be exchanged in RDF formats such as JSON-LD 1.1, Turtle, N-Triples, and RDF/XML. Each serialization can define at most one `SpdxDocument`.

### Links to serialized artifacts (`spdx-3.0.1-specification`)

Represent the serialized bytes as an `Artifact` and link to it from the logical `SpdxDocument` with a `serializedInArtifact` relationship. The relationship can target multiple serialized forms of the same document.

### Serialization-native document metadata (`spdx-3.0.1-specification`)

Use the chosen format’s native representation for document properties it can express and serialize the remaining properties on `SpdxDocument`. JSON-LD permits extra namespace mappings in a separate object in `@context`, with `namespaceMap` available when emitting the schema’s single-string context.

### Canonical JSON serialization (`spdx-3.0.1-specification`)

Emit the JSON-LD content as UTF-8 JSON on one line with no whitespace outside strings, and sort each object’s unique keys by name using only characters in ASCII `0x21`–`0x7F` for keys. Write base-10 integers without leading zeros, use lowercase JSON literals, and escape quotation marks, backslashes, and U+0000–U+001F in strings.

```json
{"algorithm":"sha256","hashValue":"ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad","type":"Hash"}
```

## Identify revisions and link documents

### Document namespaces identify individual revisions (`spdx-2.3-core`)

Use a unique absolute URI with a scheme as `DocumentNamespace` and assign a fresh URI to each document revision. The namespace can serve solely as an identifier, with `#` reserved for joining it to a local SPDX identifier in an element URI.

```text
DocumentNamespace: https://example.com/spdx/inventory-550e8400-e29b-41d4-a716-446655440000
```

### External document references identify a checksummed revision (`spdx-2.3-core`)

Each `ExternalDocumentRef` supplies a locally unique `DocumentRef-` identifier, the target document's namespace URI, and a checksum of the target document in SPDX file-checksum format. The identifier suffix accepts letters, digits, `.`, `-`, and `+`.

```text
ExternalDocumentRef: DocumentRef-upstream https://example.com/spdx/upstream-1 SHA1: d6a770ba38583ed4bb4525bd96e50461655d2759
```

### External document references in JSON (`spdx-2.3-json-schema`)

In `externalDocumentRefs`, the target namespace goes in `spdxDocument`, the local reference identifier in `externalDocumentId`, and the digest in a `checksum` object.

```json
{
  "externalDocumentRefs": [{
    "externalDocumentId": "DocumentRef-upstream",
    "spdxDocument": "https://example.com/spdx/upstream-1",
    "checksum": {
      "algorithm": "SHA1",
      "checksumValue": "d6a770ba38583ed4bb4525bd96e50461655d2759"
    }
  }]
}
```

### JSON validation and BOM revisions (`cyclonedx-1.6`)

The official Draft-07 schema closes the root object and requires only `bomFormat` and `specVersion`. Set `specVersion` to `"1.6"` explicitly because the schema accepts any string there, and make the sibling `spdx.schema.json` and `jsf-0.82.schema.json` available when validating SPDX license IDs and enveloped signatures, respectively.

When supplied, `serialNumber` uses a lowercase `urn:uuid:` value. The integer `version` starts at 1 by default, increments by one when revising the same BOM, and lets consumers select the newest revision for a given serial number.

```json
{"bomFormat":"CycloneDX","specVersion":"1.6","serialNumber":"urn:uuid:3e671687-395b-41f5-a30f-a58921a69b79","version":2}
```

### BOM-Link and local references (`cyclonedx-1.6`)

A BOM-Link uses `urn:cdx:<uuid>/<bom-version>` with the lowercase UUID from the target BOM's serial number and a positive revision without leading zeros. Add `#<bom-ref>` for an element in that revision, use the complete link in fields such as `externalReferences[].url`, and keep local `bom-ref` values unique throughout the BOM and clear of the reserved `urn:cdx:` prefix.

```json
{"externalReferences":[
  {"type":"bom","url":"urn:cdx:3e671687-395b-41f5-a30f-a58921a69b79/2"},
  {"type":"evidence","url":"urn:cdx:3e671687-395b-41f5-a30f-a58921a69b79/2#analysis"}
]}
```

### JSON-LD envelopes and node references (`spdx-3.0.1-json-schema`)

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

### Document imports and profiles (`spdx-3.0.1-json-schema`)

Each `ExternalMap` record in the `SpdxDocument.import` array requires `externalSpdxId` and permits `locationHint`, `definingArtifact`, and `verifiedUsing`. Use `namespaceMap` entries of type `NamespaceMap` with both `namespace` and `prefix`, and use the exact profile strings `simpleLicensing` and `expandedLicensing` in the `profileConformance` array.

```json
{"type":"SpdxDocument","spdxId":"urn:example:doc","creationInfo":"_:ci",
 "profileConformance":["core","software","simpleLicensing"],
 "namespaceMap":[{"type":"NamespaceMap","prefix":"upstream","namespace":"https://example.com/spdx/"}],
 "import":[{"type":"ExternalMap","externalSpdxId":"https://example.com/spdx/widget",
            "locationHint":"https://example.com/inventory.json"}]}
```

### Import artifact nodes (SPDX 3.0.1; `3.0.1`)

In an `ExternalMap`, set `definingArtifact` to an artifact reference or embed a concrete artifact node. Use an inline `software_File` to describe a serialized inventory and record its media type.

```json
{"type":"ExternalMap","externalSpdxId":"urn:upstream:library",
 "definingArtifact":{"type":"software_File","spdxId":"urn:upstream:inventory",
                     "creationInfo":"_:ci","contentType":"application/ld+json"}}
```

## Record creators, tools, and comments

### Anonymous creators and optional contact details (`spdx-2.3-core`)

`Person:` and `Organization:` creator entries can use `anonymous` as the name and allow a parenthesized email address. Use a separate `Creator` entry for each participant or tool, including the version for each tool.

```text
Creator: Person: anonymous
Creator: Tool: inventory-1.0
```

### Creation and document comments (`spdx-2.3-core`)

In RDF, attach the creation comment as `rdfs:comment` on `spdx:CreationInfo` and the document comment as `rdfs:comment` on `spdx:SpdxDocument`. The corresponding `tag:value` fields are `CreatorComment` and `DocumentComment`, with text delimited by `<text>` and `</text>`.

```text
CreatorComment: <text>Package identities came from the release manifest.</text>
DocumentComment: <text>This inventory covers the Linux release.</text>
```

### BOM creators, component authors, and tools (`cyclonedx-1.6`)

Use `metadata.manufacturer` for the BOM-producing organization and `metadata.component.manufacturer` for the organization that created the subject component, replacing deprecated `metadata.manufacture`. The BOM and component each have an `authors` array of contacts, replacing the component's legacy `author` string, and the preferred `tools` object accepts `components` and `services` arrays in both BOM metadata and vulnerability records.

```json
{"metadata":{
  "manufacturer":{"name":"Inventory Team"},
  "component":{"type":"application","name":"Widget","authors":[{"name":"Lee"}]},
  "tools":{"components":[{"type":"application","name":"Inventory Scanner"}]}
}}
```

### Software creators and the SPDX organization (SPDX 3.0.1; `3.0.1`)

Use a `SoftwareAgent` for software acting as a creator in `createdBy`, and a `Tool` for software listed in `createdUsing`. Agent-valued fields such as `createdBy` also accept the built-in organization as the exact string `SpdxOrganization`.

```json
{"type":"CreationInfo","@id":"_:ci","created":"2026-12-01T12:00:00Z","specVersion":"3.0.1",
 "createdBy":["SpdxOrganization",{"type":"SoftwareAgent","spdxId":"urn:example:creator",
              "creationInfo":"_:ci","name":"Release service"}],
 "createdUsing":[{"type":"Tool","spdxId":"urn:example:scanner","creationInfo":"_:ci",
                  "name":"Inventory scanner"}]}
```

## Attach reviews, annotations, and citations

### Reviews and creation timestamps (`spdx-2.3-core`)

Record new reviews as `REVIEW` annotations and preserve the original `Created` timestamp when adding review information. A reviewer entry in the deprecated SPDX 1.2 compatibility section requires its own review date.

### Annotation and legacy review fields (`spdx-2.3-json-schema`)

Each JSON `annotations` item requires `comment`, `annotationDate`, `annotator`, and `annotationType` (`OTHER` or `REVIEW`). The legacy root array is spelled `revieweds`, with only `reviewDate` required on each item.

### Annotations (`spdx-3.0.1-json-schema`)

Create an `Annotation` element with one `subject` and an `annotationType` of `review` or `other`. The optional payload is `statement` with a `contentType` such as `text/plain`, and `creationInfo` records the annotation's creator and creation time.

```json
{"type":"Annotation","spdxId":"urn:example:review","creationInfo":"_:ci",
 "subject":"urn:example:pkg","annotationType":"review",
 "contentType":"text/plain","statement":"Package metadata checked."}
```

### Annotation subjects and authors (`cyclonedx-1.6`)

An annotation requires `subjects`, `annotator`, `timestamp`, and `text`. Subjects can use local references or BOM-Link element references, and the annotator contains exactly one of `organization`, `individual`, `component`, or `service`.

```json
{"components":[{"type":"application","name":"Widget","bom-ref":"app"}],
 "annotations":[{"subjects":["app"],"annotator":{"individual":{"name":"Lee"}},
 "timestamp":"2024-04-09T12:00:00Z","text":"Inventory confirmed against release artifacts."}]}
```

### Field-level citations (`cyclonedx-1.7`)

Use the top-level `citations` array to attribute specific BOM fields. Each entry requires a date-time `timestamp`, exactly one nonempty locator array, and at least one local reference in `attributedTo` (the data supplier) or `process` (a formulation process). Use RFC 6901 JSON Pointers in `pointers` across serializations, or use `expressions` with JSONPath for JSON, XPath for XML, and JSONPath by default for Protocol Buffers. An external reference of type `citation` can link to attributions in another BOM via BOM-Link.

```json
{"metadata":{"supplier":{"bom-ref":"supplier","name":"Example Supply"}},
 "components":[{"type":"library","name":"Widget","version":"2.1"}],
 "citations":[{"pointers":["/components/0/version"],
               "timestamp":"2025-10-21T12:00:00Z","attributedTo":"supplier"}]}
```
