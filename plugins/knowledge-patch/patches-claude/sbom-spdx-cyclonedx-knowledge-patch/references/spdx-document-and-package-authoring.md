# SPDX document and package authoring

## Document identity, creators, and review records

### Document namespaces identify individual revisions (spdx-2.3-core)

Use a unique absolute URI with a scheme as `DocumentNamespace` and assign a fresh URI to each document revision. The namespace can serve solely as an identifier, with `#` reserved for joining it to a local SPDX identifier in an element URI.

```text
DocumentNamespace: https://example.com/spdx/inventory-550e8400-e29b-41d4-a716-446655440000
```

### External document references identify a checksummed revision (spdx-2.3-core)

Each `ExternalDocumentRef` supplies a locally unique `DocumentRef-` identifier, the target document's namespace URI, and a checksum of the target document in SPDX file-checksum format. The identifier suffix accepts letters, digits, `.`, `-`, and `+`.

```text
ExternalDocumentRef: DocumentRef-upstream https://example.com/spdx/upstream-1 SHA1: d6a770ba38583ed4bb4525bd96e50461655d2759
```

### External document references in JSON (spdx-2.3-json-schema)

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

### Anonymous creators and optional contact details (spdx-2.3-core)

`Person:` and `Organization:` creator entries can use `anonymous` as the name and allow a parenthesized email address. Use a separate `Creator` entry for each participant or tool, including the version for each tool.

```text
Creator: Person: anonymous
Creator: Tool: inventory-1.0
```

### Creation and document comments (spdx-2.3-core)

In RDF, attach the creation comment as `rdfs:comment` on `spdx:CreationInfo` and the document comment as `rdfs:comment` on `spdx:SpdxDocument`. The corresponding `tag:value` fields are `CreatorComment` and `DocumentComment`, with text delimited by `<text>` and `</text>`.

```text
CreatorComment: <text>Package identities came from the release manifest.</text>
DocumentComment: <text>This inventory covers the Linux release.</text>
```

### Reviews and creation timestamps (spdx-2.3-core)

Record new reviews as `REVIEW` annotations and preserve the original `Created` timestamp when adding review information. A reviewer entry in the deprecated SPDX 1.2 compatibility section requires its own review date.

### Annotation and legacy review fields (spdx-2.3-json-schema)

Each JSON `annotations` item requires `comment`, `annotationDate`, `annotator`, and `annotationType` (`OTHER` or `REVIEW`). The legacy root array is spelled `revieweds`, with only `reviewDate` required on each item.

### Software creators and the SPDX organization (SPDX 3.0.1)

Use a `SoftwareAgent` for software acting as a creator in `createdBy`, and a `Tool` for software listed in `createdUsing`. Agent-valued fields such as `createdBy` also accept the built-in organization as the exact string `SpdxOrganization`.

```json
{"type":"CreationInfo","@id":"_:ci","created":"2026-12-01T12:00:00Z","specVersion":"3.0.1",
 "createdBy":["SpdxOrganization",{"type":"SoftwareAgent","spdxId":"urn:example:creator",
              "creationInfo":"_:ci","name":"Release service"}],
 "createdUsing":[{"type":"Tool","spdxId":"urn:example:scanner","creationInfo":"_:ci",
                  "name":"Inventory scanner"}]}
```

### Annotations (spdx-3.0.1-json-schema)

Create an `Annotation` element with one `subject` and an `annotationType` of `review` or `other`. The optional payload is `statement` with a `contentType` such as `text/plain`, and `creationInfo` records the annotation's creator and creation time.

```json
{"type":"Annotation","spdxId":"urn:example:review","creationInfo":"_:ci",
 "subject":"urn:example:pkg","annotationType":"review",
 "contentType":"text/plain","statement":"Package metadata checked."}
```

## Collections, document imports, and membership

### Document descriptions and package membership (spdx-2.3-json-schema)

The schema accepts `documentDescribes` at the root and `hasFiles` on a package as arrays of SPDX ID strings.

```json
{
  "documentDescribes": ["SPDXRef-Package"],
  "packages": [{
    "SPDXID": "SPDXRef-Package",
    "name": "example",
    "downloadLocation": "NOASSERTION",
    "hasFiles": ["SPDXRef-File"]
  }]
}
```

### Described packages and the NTIA mapping (spdx-2.3-package-model)

Use `DESCRIBES` from `SPDXRef-DOCUMENT` when the document contains more than one package or standalone file set. The Annex K mapping for NTIA minimum elements calls for the document to describe at least one package and uses `PackageChecksum` for the component hash.

### Bundles and general BOMs (SPDX 3.0.1)

Use `Bundle` to group elements or `Bom` for a Core bill of materials. Both accept an optional string `context` alongside their member and root lists, and `software_Sbom` inherits it.

```json
{"type":"Bom","spdxId":"urn:example:bom","creationInfo":"_:ci",
 "context":"Production deployment","element":["urn:example:app"],"rootElement":["urn:example:app"]}
```

### Collection roots and member types (spdx-3.0.1-model)

Use a concrete subtype of `ElementCollection` such as `SpdxDocument` or `software_Sbom`, and supply at least one `rootElement` whenever `element` has entries. Exclude `SpdxDocument` instances from both arrays.

### Collection profile default (spdx-3.0.1-model)

Every collection must conform to Core regardless of its declared profiles. When `profileConformance` is omitted, assume `core`.

### Document imports and profiles (spdx-3.0.1-json-schema)

Each `ExternalMap` record in the `SpdxDocument.import` array requires `externalSpdxId` and permits `locationHint`, `definingArtifact`, and `verifiedUsing`. Use `namespaceMap` entries of type `NamespaceMap` with both `namespace` and `prefix`, and use the exact profile strings `simpleLicensing` and `expandedLicensing` in the `profileConformance` array.

```json
{"type":"SpdxDocument","spdxId":"urn:example:doc","creationInfo":"_:ci",
 "profileConformance":["core","software","simpleLicensing"],
 "namespaceMap":[{"type":"NamespaceMap","prefix":"upstream","namespace":"https://example.com/spdx/"}],
 "import":[{"type":"ExternalMap","externalSpdxId":"https://example.com/spdx/widget",
            "locationHint":"https://example.com/inventory.json"}]}
```

### Import artifact nodes (SPDX 3.0.1)

In an `ExternalMap`, set `definingArtifact` to an artifact reference or embed a concrete artifact node. Use an inline `software_File` to describe a serialized inventory and record its media type.

```json
{"type":"ExternalMap","externalSpdxId":"urn:upstream:library",
 "definingArtifact":{"type":"software_File","spdxId":"urn:upstream:inventory",
                     "creationInfo":"_:ci","contentType":"application/ld+json"}}
```

## Package metadata and file descriptions

### VCS download locations (spdx-2.3-package-model)

In `PackageDownloadLocation`, a VCS locator can identify a revision with `@` and a repository subpath with `#`. For Git branches or tags, prefer a fully qualified ref to avoid ambiguous names.

```text
PackageDownloadLocation: git+https://example.com/team/project.git@refs/tags/v1.2.0#components/widget
```

### Metadata-only packages (spdx-2.3-package-model)

Set `FilesAnalyzed: false` for a package described only by metadata and omit both `PackageVerificationCode` and `PackageLicenseInfoFromFiles`. Omitting `FilesAnalyzed` defaults it to `true`.

### Primary package purpose cardinality (spdx-2.3-package-model)

A package can record at most one `PrimaryPackagePurpose`, selected according to its intended use. The original 2.3 publication printed a cardinality of `0..*` for this field.

```text
PrimaryPackagePurpose: OPERATING-SYSTEM
```

### Package purpose and external reference values (spdx-2.3-json-schema)

For `primaryPackagePurpose`, use the exact JSON literals `OPERATING_SYSTEM` and `FILE` for those purposes. Each package `externalRefs` item requires `referenceType`, `referenceLocator`, and a `referenceCategory` of `OTHER`, `PERSISTENT-ID`, `SECURITY`, or `PACKAGE-MANAGER`, with locator syntax checked separately for the reference type.

### Package lifecycle dates (spdx-2.3-package-model)

`BuiltDate` records when the artifact was built, `ReleaseDate` when it was released, and `ValidUntilDate` when the supplier's support ends. Each is optional and takes one UTC timestamp in `YYYY-MM-DDThh:mm:ssZ` form.

```text
BuiltDate: 2022-11-01T10:00:00Z
ReleaseDate: 2022-11-03T10:00:00Z
ValidUntilDate: 2025-11-03T10:00:00Z
```

### File type arrays (SPDX 2.3)

Use `fileTypes` to assign multiple classifications to one file. The enum uses uppercase values, including `DOCUMENTATION`, `APPLICATION`, and `SPDX`.

```json
{"fileTypes": ["SOURCE", "TEXT"]}
```

### Attribution and file notices (SPDX 2.3)

Use `attributionTexts` as an array of acknowledgement strings on a package, file, or snippet. On a file, use `noticeText` for the text of legal notices found in the file and `fileContributors` for an array of contributor names.

```json
{
  "attributionTexts": ["Includes work from the Example Project."],
  "noticeText": "Redistributions must retain this notice.",
  "fileContributors": ["Lee Chen"]
}
```

### Package names and granularity (spdx-3.0.1-model)

Every `software_Package` requires the Core `name` property. A package can represent a distribution at the level of an archive, directory, repository snapshot, container image, individual image layer, or collection of subpackages.

### Package, file, and SBOM fields (spdx-3.0.1-json-schema)

Packages use `software_packageVersion`, `software_packageUrl`, `software_downloadLocation`, `software_homePage`, and `software_sourceInfo` as optional fields. Software artifacts use a single `software_primaryPurpose` and an array for `software_additionalPurpose`, with values including `operatingSystem`, `filesystemImage`, `model`, and `deviceDriver`. On `software_File`, use `software_fileKind` of `file` or `directory` and an unprefixed `contentType` when needed.

For artifact provenance, use a single `suppliedBy` agent and array-valued `originatedBy`. The lifecycle fields are `builtTime`, `releaseTime`, and `validUntilTime`, and `supportLevel` is an array with values such as `limitedSupport`, `endOfSupport`, and `noAssertion`.

An SBOM uses type `software_Sbom`, with `element` and `rootElement` arrays and an optional `software_sbomType` array whose values are `analyzed`, `build`, `deployed`, `design`, `runtime`, and `source`.

```json
{"type":"software_Sbom","spdxId":"urn:example:sbom","creationInfo":"_:ci",
 "element":["urn:example:pkg"],"rootElement":["urn:example:pkg"],"software_sbomType":["build"]}
```

### Attribution, copyright, and standards (SPDX 3.0.1)

On a software artifact, use an array of strings for `software_attributionText` and a single string for `software_copyrightText`. Use the unprefixed `standardName` string array to record applicable standards.

```json
{"type":"software_File","spdxId":"urn:example:module","creationInfo":"_:ci",
 "software_attributionText":["Includes work by the Example Project."],
 "software_copyrightText":"Copyright 2026 Example Project","standardName":["ISO/IEC 9899:2024"]}
```

### Snippet ranges (spdx-3.0.1-json-schema)

A `software_Snippet` requires `software_snippetFromFile` and can supply `software_byteRange` and `software_lineRange` independently. Each range is a `PositiveIntegerRange` with `beginIntegerRange` and `endIntegerRange` both at least 1. Check endpoint ordering and file bounds separately.

```json
{"type":"software_Snippet","spdxId":"urn:example:snippet","creationInfo":"_:ci",
 "software_snippetFromFile":"urn:example:file",
 "software_lineRange":{"type":"PositiveIntegerRange","beginIntegerRange":10,"endIntegerRange":15}}
```

## Checksums, verification codes, and external identifiers

### Verification when embedding an SPDX document (spdx-2.3-package-model)

When shipping the SPDX document inside the package, exclude it from the files used to compute `PackageVerificationCode` and record its path in the tag's exclusion clause. Leave the optional `PackageChecksum` unset for that package.

```text
PackageVerificationCode: d6a770ba38583ed4bb4525bd96e50461655d2758 (excludes: ./package.spdx)
```

### Package verification code object (spdx-2.3-json-schema)

If a package includes `packageVerificationCode`, the object requires `packageVerificationCodeValue` and accepts an optional `packageVerificationCodeExcludedFiles` array of strings.

```json
{
  "packageVerificationCode": {
    "packageVerificationCodeValue": "da39a3ee5e6b4b0d3255bfef95601890afd80709",
    "packageVerificationCodeExcludedFiles": ["./inventory.spdx.json"]
  }
}
```

### Adler-32 checksums (spdx-2.3-package-model)

SPDX 2.3 adds `ADLER32` to the recognized algorithms for both package and file checksums. The default algorithm for `PackageChecksum` is `SHA1`.

### Package security references (spdx-2.3-package-model)

Use the `SECURITY` reference type `advisory` for advisories and vulnerability reports, including CSAF or OSV documents, and `fix` for a patch or revision containing a fix. Use `url` for general security information.

```text
ExternalRef: SECURITY advisory https://example.com/security/advisories/42.json
ExternalRef: SECURITY fix https://example.com/security/patches/42.patch
```

### Persistent package identifiers (spdx-2.3-package-model)

Use `PERSISTENT-ID` with `swh` for a Software Heritage identifier or `gitoid` for a Git object identifier.

```text
ExternalRef: PERSISTENT-ID swh swh:1:cnt:94a9ed024d3859793618152ea559a168bbcbb5e2
ExternalRef: PERSISTENT-ID gitoid gitoid:blob:sha1:d8bcd58df2b14818b8237bb70c979d62c7df5747
```

### Hashes and content identifiers (spdx-3.0.1-json-schema)

Use `verifiedUsing` entries of type `Hash` or `PackageVerificationCode` with `algorithm` and `hashValue`. Algorithm spellings include `sha256`, `sha3_256`, `blake2b256`, and `adler32`. A `PackageVerificationCode` can also carry a `packageVerificationCodeExcludedFile` array. Use `software_ContentIdentifier` in `verifiedUsing` or `software_contentIdentifier`, with `software_contentIdentifierType` of `gitoid` or `swhid` and a `software_contentIdentifierValue` string.

```json
{"type":"software_File","spdxId":"urn:example:file","creationInfo":"_:ci",
 "verifiedUsing":[{"type":"Hash","algorithm":"sha256",
                   "hashValue":"e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"}],
 "software_contentIdentifier":[{"type":"software_ContentIdentifier","software_contentIdentifierType":"gitoid",
   "software_contentIdentifierValue":"gitoid:blob:sha1:e69de29bb2d1d6434b8b29ae775ad8c2e48c5391"}]}
```

### External identifiers and references (spdx-3.0.1-json-schema)

Each `ExternalIdentifier` in `externalIdentifier` requires an `identifier` and an `externalIdentifierType` such as `cpe23`, `cve`, `gitoid`, `packageUrl`, or `swhid`. It can include an `identifierLocator` array and `issuingAuthority` string. Use the separate `externalRef` array for `ExternalRef` records with a `locator` array and a type such as `securityAdvisory`, `securityFix`, `vcs`, `sourceArtifact`, `secureSoftwareAttestation`, `vulnerabilityDisclosureReport`, or `vulnerabilityExploitabilityAssessment`. Both `externalRefType` and `locator` are optional in the schema.

```json
{"type":"software_Package","spdxId":"urn:example:pkg","creationInfo":"_:ci",
 "externalIdentifier":[{"type":"ExternalIdentifier","externalIdentifierType":"packageUrl",
                        "identifier":"pkg:npm/widget@1.0.0"}],
 "externalRef":[{"type":"ExternalRef","externalRefType":"securityAdvisory",
                 "locator":["https://example.com/advisories/42"]}]}
```

## Dependencies, relationship direction, and completeness

### Dependency relationships in JSON (SPDX 2.3)

Use `relationships` entries with `spdxElementId`, `relationshipType`, and `relatedSpdxElement` to replace the deprecated `files[].fileDependencies` array of file IDs, which the schema still accepts. With `BUILD_DEPENDENCY_OF`, `DEV_DEPENDENCY_OF`, or `RUNTIME_DEPENDENCY_OF`, put the dependency in `spdxElementId`.

```json
{
  "relationships": [{
    "spdxElementId": "SPDXRef-Compiler",
    "relationshipType": "BUILD_DEPENDENCY_OF",
    "relatedSpdxElement": "SPDXRef-App"
  }]
}
```

### Relationship completeness (spdx-2.3-package-model)

Use `NONE` on the right to assert there are no other targets of that relationship type, and `NOASSERTION` to explicitly leave that question open. An omitted or partially listed relationship type leaves completeness unspecified.

```text
Relationship: SPDXRef-Widget DEPENDS_ON NONE
Relationship: SPDXRef-Widget CONTAINS NOASSERTION
```

### Linking a dependency manifest (spdx-2.3-package-model)

Use `DEPENDENCY_MANIFEST_OF` from the manifest file to the package whose dependencies it lists. Use one manifest to define a given dependency graph.

```text
Relationship: SPDXRef-Manifest DEPENDENCY_MANIFEST_OF SPDXRef-Widget
```

### Linking requirements and design specifications (spdx-2.3-package-model)

SPDX 2.3 adds `REQUIREMENT_DESCRIPTION_FOR` for a requirement statement and `SPECIFICATION_FOR` for a design specification. Point the relationship from the element carrying that information to the element it covers.

```text
Relationship: SPDXRef-Requirements REQUIREMENT_DESCRIPTION_FOR SPDXRef-Widget
Relationship: SPDXRef-Design SPECIFICATION_FOR SPDXRef-Widget
```

### Relationships and lifecycle scope (spdx-3.0.1-json-schema)

Give each relationship its own ID and creation info, a single `from`, and a nonempty `to` array even for one target. Use lower camel case values such as `dependsOn`, `hasDependencyManifest`, and `hasSpecification` for `relationshipType`, and use `complete`, `incomplete`, or `noAssertion` for optional `completeness`. Element-valued endpoints also accept `NoneElement` and `NoAssertionElement`.

Use `LifecycleScopedRelationship` for a relationship that carries `scope`, whose values are `build`, `design`, `development`, `other`, `runtime`, and `test`.

```json
{"type":"LifecycleScopedRelationship","spdxId":"urn:example:dep","creationInfo":"_:ci",
 "from":"urn:example:pkg","to":["urn:example:lib"],"relationshipType":"dependsOn",
 "scope":"runtime","completeness":"complete"}
```

### Relationships with no targets or no assertion (spdx-3.0.1-model)

Set `to` to a singleton containing the `NoneElement` individual to assert that the relationship has zero targets. Use `NoAssertionElement` in `to` to leave the existence of targets unspecified.

## Package licensing and extracted license records

### License list version syntax (spdx-2.3-core)

The optional `LicenseListVersion` records which SPDX License List release the creator used, in `M.N` major and minor form.

```text
LicenseListVersion: 3.17
```

### Package license declarations (spdx-2.3-package-model)

Use `PackageLicenseDeclared` for license information from the package authors. Omission means `NOASSERTION`, and when your concluded license differs from the declared one, explain the difference in `PackageLicenseComments`.

### Omitted license and copyright fields (spdx-2.3-json-schema)

For packages, files, and snippets, an omitted `licenseConcluded` or `copyrightText` implies `NOASSERTION`. The same applies to omitted `licenseInfoInFiles` on files and `licenseInfoInSnippets` on snippets, and to omitted package `licenseInfoFromFiles` when `filesAnalyzed` is true or absent.

### Package license evidence (SPDX 2.3)

Populate `packages[].licenseInfoFromFiles` with the distinct expression strings found in the member files' `licenseInfoInFiles` arrays. A file's `licenseInfoInFiles` and a snippet's `licenseInfoInSnippets` each record licensing found directly in that element and count as its declared licensing.

### Extracted license cross-references (spdx-2.3-json-schema)

Entries in `hasExtractedLicensingInfos` require `licenseId` and `extractedText`. They can carry plain URL strings in `seeAlsos` and structured URL details in `crossRefs`, where only `url` is required.

```json
{
  "hasExtractedLicensingInfos": [{
    "licenseId": "LicenseRef-Example",
    "extractedText": "Permission is granted to copy this example.",
    "crossRefs": [{"url": "https://example.com/license", "isLive": true}]
  }]
}
```

### License cross-reference metadata (SPDX 2.3)

A license `crossRefs` item can record URL well-formedness with the boolean `isValid` and Wayback archive status with the boolean `isWayBackLink`. Use an integer for `order` and strings for the license-text matching status `match` and `timestamp`.

```json
{
  "url": "https://web.archive.org/web/20250101000000/https://example.org/license",
  "isValid": true,
  "isWayBackLink": true,
  "order": 1
}
```
