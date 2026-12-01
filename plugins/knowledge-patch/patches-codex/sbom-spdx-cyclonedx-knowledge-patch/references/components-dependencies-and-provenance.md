# Components, Dependencies, and Provenance

## Describe collections and their members

### Document descriptions and package membership (`spdx-2.3-json-schema`)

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

### Described packages and the NTIA mapping (`spdx-2.3-package-model`)

Use `DESCRIBES` from `SPDXRef-DOCUMENT` when the document contains more than one package or standalone file set. The Annex K mapping for NTIA minimum elements calls for the document to describe at least one package and uses `PackageChecksum` for the component hash.

### Collection roots and member types (`spdx-3.0.1-model`)

Use a concrete subtype of `ElementCollection` such as `SpdxDocument` or `software_Sbom`, and supply at least one `rootElement` whenever `element` has entries. Exclude `SpdxDocument` instances from both arrays.

### Bundles and general BOMs (SPDX 3.0.1; `3.0.1`)

Use `Bundle` to group elements or `Bom` for a Core bill of materials. Both accept an optional string `context` alongside their member and root lists, and `software_Sbom` inherits it.

```json
{"type":"Bom","spdxId":"urn:example:bom","creationInfo":"_:ci",
 "context":"Production deployment","element":["urn:example:app"],"rootElement":["urn:example:app"]}
```

### Package, file, and SBOM fields (`spdx-3.0.1-json-schema`)

Packages use `software_packageVersion`, `software_packageUrl`, `software_downloadLocation`, `software_homePage`, and `software_sourceInfo` as optional fields. Software artifacts use a single `software_primaryPurpose` and an array for `software_additionalPurpose`, with values including `operatingSystem`, `filesystemImage`, `model`, and `deviceDriver`. On `software_File`, use `software_fileKind` of `file` or `directory` and an unprefixed `contentType` when needed.

For artifact provenance, use a single `suppliedBy` agent and array-valued `originatedBy`. The lifecycle fields are `builtTime`, `releaseTime`, and `validUntilTime`, and `supportLevel` is an array with values such as `limitedSupport`, `endOfSupport`, and `noAssertion`.

An SBOM uses type `software_Sbom`, with `element` and `rootElement` arrays and an optional `software_sbomType` array whose values are `analyzed`, `build`, `deployed`, `design`, `runtime`, and `source`.

```json
{"type":"software_Sbom","spdxId":"urn:example:sbom","creationInfo":"_:ci",
 "element":["urn:example:pkg"],"rootElement":["urn:example:pkg"],"software_sbomType":["build"]}
```

### Package names and granularity (`spdx-3.0.1-model`)

Every `software_Package` requires the Core `name` property. A package can represent a distribution at the level of an archive, directory, repository snapshot, container image, individual image layer, or collection of subpackages.

## Describe packages, files, and runtime components

### VCS download locations (`spdx-2.3-package-model`)

In `PackageDownloadLocation`, a VCS locator can identify a revision with `@` and a repository subpath with `#`. For Git branches or tags, prefer a fully qualified ref to avoid ambiguous names.

```text
PackageDownloadLocation: git+https://example.com/team/project.git@refs/tags/v1.2.0#components/widget
```

### Metadata-only packages (`spdx-2.3-package-model`)

Set `FilesAnalyzed: false` for a package described only by metadata and omit both `PackageVerificationCode` and `PackageLicenseInfoFromFiles`. Omitting `FilesAnalyzed` defaults it to `true`.

### Primary package purpose cardinality (`spdx-2.3-package-model`)

A package can record at most one `PrimaryPackagePurpose`, selected according to its intended use. The original 2.3 publication printed a cardinality of `0..*` for this field.

```text
PrimaryPackagePurpose: OPERATING-SYSTEM
```

### Package purpose and external reference values (`spdx-2.3-json-schema`)

For `primaryPackagePurpose`, use the exact JSON literals `OPERATING_SYSTEM` and `FILE` for those purposes. Each package `externalRefs` item requires `referenceType`, `referenceLocator`, and a `referenceCategory` of `OTHER`, `PERSISTENT-ID`, `SECURITY`, or `PACKAGE-MANAGER`, with locator syntax checked separately for the reference type.

### Package lifecycle dates (`spdx-2.3-package-model`)

`BuiltDate` records when the artifact was built, `ReleaseDate` when it was released, and `ValidUntilDate` when the supplier's support ends. Each is optional and takes one UTC timestamp in `YYYY-MM-DDThh:mm:ssZ` form.

```text
BuiltDate: 2022-11-01T10:00:00Z
ReleaseDate: 2022-11-03T10:00:00Z
ValidUntilDate: 2025-11-03T10:00:00Z
```

### File type arrays (SPDX 2.3; `2.3`)

Use `fileTypes` to assign multiple classifications to one file. The enum uses uppercase values, including `DOCUMENTATION`, `APPLICATION`, and `SPDX`.

```json
{"fileTypes": ["SOURCE", "TEXT"]}
```

### File origin during format conversion (SPDX 2.3; `2.3`)

When converting `files[].artifactOfs` project metadata between SPDX formats, preserve the DOAP project's `doap:name`, `doap:homepage`, and URI when known.

### Snippet range pointers (`spdx-2.3-json-schema`)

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

### Snippet ranges (`spdx-3.0.1-json-schema`)

A `software_Snippet` requires `software_snippetFromFile` and can supply `software_byteRange` and `software_lineRange` independently. Each range is a `PositiveIntegerRange` with `beginIntegerRange` and `endIntegerRange` both at least 1. Check endpoint ordering and file bounds separately.

```json
{"type":"software_Snippet","spdxId":"urn:example:snippet","creationInfo":"_:ci",
 "software_snippetFromFile":"urn:example:file",
 "software_lineRange":{"type":"PositiveIntegerRange","beginIntegerRange":10,"endIntegerRange":15}}
```

### Component minimum and runtime scope (`cyclonedx-1.6`)

Component records require only `type` and `name`, with `version` optional. Omitted `scope` means `required`, which also covers installed components blocked by configuration, while `optional` covers components unavailable to call and `excluded` covers test or other non-runtime usage.

### External runtime components and version ranges (`cyclonedx-1.7`)

Set `isExternal: true` for a runtime component supplied by the deployment environment. This flag is independent of `scope`, defaults to `false`, and must be false for `metadata.component`. An external component can use either a concrete `version` or a Package URL `vers:` string in `versionRange`. The schema checks the range's length, 1 to 4,096 characters, so validate the `vers:` syntax separately.

```json
{"components":[{"type":"platform","name":"Node.js","isExternal":true,
  "versionRange":"vers:npm/>=22.0.0|<23.0.0"}]}
```

### Platform components (`cyclonedx-1.7`)

Use component type `platform` to inventory execution environments such as interpreters, bytecode runtimes, and just-in-time compilers.

### Component and service tags (`cyclonedx-1.7`)

Use `tags` as an array of strings on a component or service to make it searchable by labels.

```json
{"services":[{"name":"Catalog","tags":["inventory"]}]}
```

## Identify and verify artifacts

### Persistent package identifiers (`spdx-2.3-package-model`)

Use `PERSISTENT-ID` with `swh` for a Software Heritage identifier or `gitoid` for a Git object identifier.

```text
ExternalRef: PERSISTENT-ID swh swh:1:cnt:94a9ed024d3859793618152ea559a168bbcbb5e2
ExternalRef: PERSISTENT-ID gitoid gitoid:blob:sha1:d8bcd58df2b14818b8237bb70c979d62c7df5747
```

### Checksum algorithm spellings (`spdx-2.3-json-schema`)

The checksum enum for packages, files, and external documents accepts `BLAKE3`, `BLAKE2b-256`, `BLAKE2b-384`, `BLAKE2b-512`, `SHA3-256`, `SHA3-384`, and `SHA3-512` with that exact casing. The schema checks `checksumValue` as a string, so check the expected lowercase hex encoding and digest length separately.

### Adler-32 checksums (`spdx-2.3-package-model`)

SPDX 2.3 adds `ADLER32` to the recognized algorithms for both package and file checksums. The default algorithm for `PackageChecksum` is `SHA1`.

### Package verification code object (`spdx-2.3-json-schema`)

If a package includes `packageVerificationCode`, the object requires `packageVerificationCodeValue` and accepts an optional `packageVerificationCodeExcludedFiles` array of strings.

```json
{
  "packageVerificationCode": {
    "packageVerificationCodeValue": "da39a3ee5e6b4b0d3255bfef95601890afd80709",
    "packageVerificationCodeExcludedFiles": ["./inventory.spdx.json"]
  }
}
```

### Verification when embedding an SPDX document (`spdx-2.3-package-model`)

When shipping the SPDX document inside the package, exclude it from the files used to compute `PackageVerificationCode` and record its path in the tag's exclusion clause. Leave the optional `PackageChecksum` unset for that package.

```text
PackageVerificationCode: d6a770ba38583ed4bb4525bd96e50461655d2758 (excludes: ./package.spdx)
```

### Artifact identifiers and hash validation (`cyclonedx-1.6`)

`omniborId` and `swhid` are arrays of strings even for one identifier, and producers must check the respective identifier syntax. For `hashes`, use `alg` and `content` with spellings such as `SHA-256` or `BLAKE3`, and check the algorithm's digest length separately because the schema applies the same set of allowed hex lengths to every algorithm.

### External identifiers and references (`spdx-3.0.1-json-schema`)

Each `ExternalIdentifier` in `externalIdentifier` requires an `identifier` and an `externalIdentifierType` such as `cpe23`, `cve`, `gitoid`, `packageUrl`, or `swhid`. It can include an `identifierLocator` array and `issuingAuthority` string. Use the separate `externalRef` array for `ExternalRef` records with a `locator` array and a type such as `securityAdvisory`, `securityFix`, `vcs`, `sourceArtifact`, `secureSoftwareAttestation`, `vulnerabilityDisclosureReport`, or `vulnerabilityExploitabilityAssessment`. Both `externalRefType` and `locator` are optional in the schema.

```json
{"type":"software_Package","spdxId":"urn:example:pkg","creationInfo":"_:ci",
 "externalIdentifier":[{"type":"ExternalIdentifier","externalIdentifierType":"packageUrl",
                        "identifier":"pkg:npm/widget@1.0.0"}],
 "externalRef":[{"type":"ExternalRef","externalRefType":"securityAdvisory",
                 "locator":["https://example.com/advisories/42"]}]}
```

### Typed external references (`cyclonedx-1.6`)

Use `source-distribution` for a source archive, `distribution` for a download location, and `distribution-intake` for the publication destination. For linked disclosure documents use `vulnerability-assertion` for a VDR, `exploitability-statement` for a VEX, and `rfc-9116` for a security.txt document.

### Metadata on external references (`cyclonedx-1.7`)

An individual `externalReferences[]` entry accepts `properties` alongside its URL, type, and optional hashes. Use them for metadata about the referenced resource itself.

### Hashes and content identifiers (`spdx-3.0.1-json-schema`)

Use `verifiedUsing` entries of type `Hash` or `PackageVerificationCode` with `algorithm` and `hashValue`. Algorithm spellings include `sha256`, `sha3_256`, `blake2b256`, and `adler32`. A `PackageVerificationCode` can also carry a `packageVerificationCodeExcludedFile` array. Use `software_ContentIdentifier` in `verifiedUsing` or `software_contentIdentifier`, with `software_contentIdentifierType` of `gitoid` or `swhid` and a `software_contentIdentifierValue` string.

```json
{"type":"software_File","spdxId":"urn:example:file","creationInfo":"_:ci",
 "verifiedUsing":[{"type":"Hash","algorithm":"sha256",
                   "hashValue":"e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"}],
 "software_contentIdentifier":[{"type":"software_ContentIdentifier","software_contentIdentifierType":"gitoid",
   "software_contentIdentifierValue":"gitoid:blob:sha1:e69de29bb2d1d6434b8b29ae775ad8c2e48c5391"}]}
```

## Express dependencies and completeness

### Relationship completeness (`spdx-2.3-package-model`)

Use `NONE` on the right to assert there are no other targets of that relationship type, and `NOASSERTION` to explicitly leave that question open. An omitted or partially listed relationship type leaves completeness unspecified.

```text
Relationship: SPDXRef-Widget DEPENDS_ON NONE
Relationship: SPDXRef-Widget CONTAINS NOASSERTION
```

### Linking a dependency manifest (`spdx-2.3-package-model`)

Use `DEPENDENCY_MANIFEST_OF` from the manifest file to the package whose dependencies it lists. Use one manifest to define a given dependency graph.

```text
Relationship: SPDXRef-Manifest DEPENDENCY_MANIFEST_OF SPDXRef-Widget
```

### Linking requirements and design specifications (`spdx-2.3-package-model`)

SPDX 2.3 adds `REQUIREMENT_DESCRIPTION_FOR` for a requirement statement and `SPECIFICATION_FOR` for a design specification. Point the relationship from the element carrying that information to the element it covers.

```text
Relationship: SPDXRef-Requirements REQUIREMENT_DESCRIPTION_FOR SPDXRef-Widget
Relationship: SPDXRef-Design SPECIFICATION_FOR SPDXRef-Widget
```

### Dependency relationships in JSON (SPDX 2.3; `2.3`)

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

### Relationships and lifecycle scope (`spdx-3.0.1-json-schema`)

Give each relationship its own ID and creation info, a single `from`, and a nonempty `to` array even for one target. Use lower camel case values such as `dependsOn`, `hasDependencyManifest`, and `hasSpecification` for `relationshipType`, and use `complete`, `incomplete`, or `noAssertion` for optional `completeness`. Element-valued endpoints also accept `NoneElement` and `NoAssertionElement`.

Use `LifecycleScopedRelationship` for a relationship that carries `scope`, whose values are `build`, `design`, `development`, `other`, `runtime`, and `test`.

```json
{"type":"LifecycleScopedRelationship","spdxId":"urn:example:dep","creationInfo":"_:ci",
 "from":"urn:example:pkg","to":["urn:example:lib"],"relationshipType":"dependsOn",
 "scope":"runtime","completeness":"complete"}
```

### Relationships with no targets or no assertion (`spdx-3.0.1-model`)

Set `to` to a singleton containing the `NoneElement` individual to assert that the relationship has zero targets. Use `NoAssertionElement` in `to` to leave the existence of targets unspecified.

### Dependency completeness and implementations (`cyclonedx-1.6`)

Include an explicit empty `dependsOn` array for known leaf nodes and treat omitted nodes as having unknown dependencies. Use `dependencies[].provides` for local references to specifications or other components the subject implements, which records an implementation independently of whether it is used.

```json
{"components":[
  {"type":"library","name":"Widget Library","bom-ref":"lib"},
  {"type":"data","name":"Widget Format","bom-ref":"format","data":[{"type":"definition"}]}
],"dependencies":[{"ref":"lib","dependsOn":[],"provides":["format"]},{"ref":"format","dependsOn":[]}]}
```

### Composition coverage (`cyclonedx-1.6`)

Use `compositions[].aggregate` to express coverage for the listed assembly, dependency, or vulnerability references, for example `unknown` or `incomplete_third_party_only`. Coverage applies to the explicitly listed references and stops at nested constituents or transitive dependencies.

```json
{"components":[{"type":"application","name":"Widget","bom-ref":"app"}],
 "compositions":[{"aggregate":"unknown","dependencies":["app"]}]}
```

## Record lifecycle evidence and build provenance

### Lifecycle metadata (`cyclonedx-1.6`)

Each `metadata.lifecycles` entry takes either a predefined `phase` or a custom `name` with an optional `description`. The phase enum is `design`, `pre-build`, `build`, `post-build`, `operations`, `discovery`, and `decommission`.

```json
{"metadata":{"lifecycles":[{"phase":"post-build"},{"name":"acceptance-test"}]}}
```

### Component identification evidence (`cyclonedx-1.6`)

Emit `evidence.identity` as an array in 1.6 even for one field, while accepting the deprecated single-object form on input. Each identity requires `field`, each method requires `technique` and a numeric `confidence` from 0 to 1, each occurrence requires `location`, and each call-stack frame requires `module`.

```json
{"components":[{"type":"library","name":"Widget","evidence":{
  "identity":[{"field":"name","concludedValue":"Widget","methods":[{"technique":"manifest-analysis","confidence":1}]}],
  "occurrences":[{"location":"lib/widget.jar","line":0}],
  "callstack":{"frames":[{"module":"widget","function":"run"}]}
}}]}
```

### Build provenance (`spdx-3.0.1-json-schema`)

A `build_Build` element requires `build_buildType` and accepts `build_buildId`, `build_buildStartTime`, and `build_buildEndTime`. Source URIs, entry points, and hashes go in the arrays `build_configSourceUri`, `build_configSourceEntrypoint`, and `build_configSourceDigest`. Encode `build_environment` and `build_parameter` as arrays of `DictionaryEntry` objects with a string `key` and optional string `value`.

```json
{"type":"build_Build","spdxId":"urn:example:build","creationInfo":"_:ci",
 "build_buildType":"https://example.com/build/types/release","build_buildId":"build-42",
 "build_configSourceUri":["https://example.com/source"],
 "build_configSourceEntrypoint":["Makefile"],
 "build_parameter":[{"type":"DictionaryEntry","key":"profile","value":"release"}]}
```

### Build identifier scope (`spdx-3.0.1-model`)

Assign `build_buildId` to identify the build within the developer's local scope. Use `build_buildType` for the URI identifying the type of toolchain, platform, or infrastructure used for the build.

### Build configuration digests (SPDX 3.0.1; `3.0.1`)

Each `build_configSourceDigest` entry is an inline `Hash` or a reference to one. For graph links from a build, the relationship vocabulary includes `hasInput`, `hasOutput`, and `usesTool`.

```json
{"type":"build_Build","spdxId":"urn:example:build","creationInfo":"_:ci",
 "build_buildType":"https://example.org/build/release",
 "build_configSourceDigest":[{"type":"Hash","algorithm":"sha256",
                             "hashValue":"ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad"}]}
```

### Formulation workflows and task graphs (`cyclonedx-1.6`)

Use `formulation[].workflows` to describe manufacturing or deployment, with `bom-ref`, deployment-scoped `uid`, and `taskTypes` required on each workflow and task. Use `taskDependencies` for workflow task ordering, `runtimeTopology` for runtime component edges, and `steps[].commands[].executed` for the command text.

```json
{"formulation":[{"workflows":[{
  "bom-ref":"build-flow","uid":"build-42","taskTypes":["build","test"],
  "tasks":[
    {"bom-ref":"build","uid":"build-42-build","taskTypes":["build"],"steps":[{"commands":[{"executed":"make"}]}]},
    {"bom-ref":"test","uid":"build-42-test","taskTypes":["test"]}
  ],
  "taskDependencies":[{"ref":"test","dependsOn":["build"]},{"ref":"build","dependsOn":[]}]
}]}]}
```

### Formulation resource references and I/O (`cyclonedx-1.6`)

Each input selects exactly one of `resource`, `parameters`, `environmentVars`, or `data`, and outputs use the same choice except for `parameters`. A resource reference contains either `ref` for a local or BOM-Link element reference or `externalReference` for a typed URI, and `data` wraps a required `content` string in an attachment.

```json
{"formulation":[{"workflows":[{
  "bom-ref":"build","uid":"build-42","taskTypes":["build"],
  "inputs":[{"parameters":[{"name":"profile","value":"release"}]}],
  "outputs":[{"type":"artifact","resource":{"externalReference":{"type":"distribution","url":"https://example.com/widget.tgz"}}}]
}]}]}
```
