# Licensing, VEX, and Cryptography

## Record SPDX licenses, evidence, and attribution

### License list version syntax (`spdx-2.3-core`)

The optional `LicenseListVersion` records which SPDX License List release the creator used, in `M.N` major and minor form.

```text
LicenseListVersion: 3.17
```

### Omitted license and copyright fields (`spdx-2.3-json-schema`)

For packages, files, and snippets, an omitted `licenseConcluded` or `copyrightText` implies `NOASSERTION`. The same applies to omitted `licenseInfoInFiles` on files and `licenseInfoInSnippets` on snippets, and to omitted package `licenseInfoFromFiles` when `filesAnalyzed` is true or absent.

### Package license declarations (`spdx-2.3-package-model`)

Use `PackageLicenseDeclared` for license information from the package authors. Omission means `NOASSERTION`, and when your concluded license differs from the declared one, explain the difference in `PackageLicenseComments`.

### Package license evidence (SPDX 2.3; `2.3`)

Populate `packages[].licenseInfoFromFiles` with the distinct expression strings found in the member files' `licenseInfoInFiles` arrays. A file's `licenseInfoInFiles` and a snippet's `licenseInfoInSnippets` each record licensing found directly in that element and count as its declared licensing.

### Extracted license cross-references (`spdx-2.3-json-schema`)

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

### License cross-reference metadata (SPDX 2.3; `2.3`)

A license `crossRefs` item can record URL well-formedness with the boolean `isValid` and Wayback archive status with the boolean `isWayBackLink`. Use an integer for `order` and strings for the license-text matching status `match` and `timestamp`.

```json
{
  "url": "https://web.archive.org/web/20250101000000/https://example.org/license",
  "isValid": true,
  "isWayBackLink": true,
  "order": 1
}
```

### Attribution and file notices (SPDX 2.3; `2.3`)

Use `attributionTexts` as an array of acknowledgement strings on a package, file, or snippet. On a file, use `noticeText` for the text of legal notices found in the file and `fileContributors` for an array of contributor names.

```json
{
  "attributionTexts": ["Includes work from the Example Project."],
  "noticeText": "Redistributions must retain this notice.",
  "fileContributors": ["Lee Chen"]
}
```

### Attribution, copyright, and standards (SPDX 3.0.1; `3.0.1`)

On a software artifact, use an array of strings for `software_attributionText` and a single string for `software_copyrightText`. Use the unprefixed `standardName` string array to record applicable standards.

```json
{"type":"software_File","spdxId":"urn:example:module","creationInfo":"_:ci",
 "software_attributionText":["Includes work by the Example Project."],
 "software_copyrightText":"Copyright 2026 Example Project","standardName":["ISO/IEC 9899:2024"]}
```

### Simple license expressions (`spdx-3.0.1-json-schema`)

A `simplelicensing_LicenseExpression` is an element whose expression goes in `simplelicensing_licenseExpression`, with an optional `simplelicensing_licenseListVersion` and a `simplelicensing_customIdToUri` array of `DictionaryEntry` mappings. Refer to expression elements through `hasDeclaredLicense` or `hasConcludedLicense` relationships. In `SpdxDocument.dataLicense`, supply an expression, an expanded license-info node, or a reference string. `simplelicensing_SimpleLicensingText` carries a required `simplelicensing_licenseText` and has its own element ID.

```json
{"type":"simplelicensing_LicenseExpression","spdxId":"urn:example:license","creationInfo":"_:ci",
 "simplelicensing_licenseExpression":"MIT OR LicenseRef-Widget",
 "simplelicensing_customIdToUri":[{"type":"DictionaryEntry","key":"LicenseRef-Widget",
                                   "value":"https://example.com/licenses/widget"}]}
```

### Expanded license sets and operators (`spdx-3.0.1-json-schema`)

Use `expandedlicensing_ConjunctiveLicenseSet` for AND and `expandedlicensing_DisjunctiveLicenseSet` for OR, each with at least two entries in `expandedlicensing_member`. Fields for general license info, such as `SpdxDocument.dataLicense`, accept the compact constants `expandedlicensing_NoneLicense` and `expandedlicensing_NoAssertionLicense`. Use `expandedlicensing_OrLaterOperator` with `expandedlicensing_subjectLicense` for a listed or custom license, and `expandedlicensing_WithAdditionOperator` with both `expandedlicensing_subjectAddition` and `expandedlicensing_subjectExtendableLicense`. `expandedlicensing_subjectExtendableLicense` can point to an or-later node. The addition can point to a listed exception or custom addition and requires `expandedlicensing_additionText` when written inline.

```json
{"type":"expandedlicensing_WithAdditionOperator","spdxId":"urn:example:with","creationInfo":"_:ci",
 "expandedlicensing_subjectExtendableLicense":{
   "type":"expandedlicensing_OrLaterOperator","spdxId":"urn:example:orlater","creationInfo":"_:ci",
   "expandedlicensing_subjectLicense":"urn:example:base-license"},
 "expandedlicensing_subjectAddition":"urn:example:exception"}
```

### Expanded license text and list versions (SPDX 3.0.1; `3.0.1`)

Both `expandedlicensing_CustomLicense` and `expandedlicensing_ListedLicense` require their text in `simplelicensing_licenseText`. Listed licenses and listed exceptions can record release history with the string fields `expandedlicensing_listVersionAdded` and `expandedlicensing_deprecatedVersion`.

```json
{"type":"expandedlicensing_CustomLicense","spdxId":"urn:example:custom-license","creationInfo":"_:ci",
 "name":"Example License","simplelicensing_licenseText":"Permission is granted to copy this file."}
```

### Equivalent licensing representations (`spdx-3.0.1-specification`)

SimpleLicensing and ExpandedLicensing express the same licensing information in different forms, so an interchange can select either representation.

## Represent CycloneDX license choices

### License choices and acknowledgements (`cyclonedx-1.6`)

A `licenses` array contains either `license` wrappers, whose payload each requires exactly one of `id` or `name`, or a single `expression` item. Set `acknowledgement` to `declared` or `concluded` on the license payload or expression item and put observed licenses in the component's `evidence.licenses`.

```json
{"components":[
  {"type":"library","name":"Widget","licenses":[{"expression":"MIT OR Apache-2.0","acknowledgement":"concluded"}]},
  {"type":"library","name":"Helper","licenses":[{"license":{"name":"Example License","acknowledgement":"declared"}}]}
]}
```

### Mixed licenses and expression details (`cyclonedx-1.7`)

A `licenses` array can mix `license` wrappers and multiple `expression` entries. An expression can carry its own `bom-ref`, commercial `licensing` data, and `properties`. Attach text or a URL for a term in the expression through `expressionDetails[]` with a required `licenseIdentifier` and optional `text`, `url`, and `bom-ref`.

```json
{"metadata":{"licenses":[
  {"license":{"name":"Documentation Terms"}},
  {"expression":"MIT OR LicenseRef-Widget","bom-ref":"license-choice",
   "expressionDetails":[{"licenseIdentifier":"LicenseRef-Widget",
                         "url":"https://example.com/licenses/widget"}]}
]}}
```

## Describe vulnerabilities and VEX assessments

### Package security references (`spdx-2.3-package-model`)

Use the `SECURITY` reference type `advisory` for advisories and vulnerability reports, including CSAF or OSV documents, and `fix` for a patch or revision containing a fix. Use `url` for general security information.

```text
ExternalRef: SECURITY advisory https://example.com/security/advisories/42.json
ExternalRef: SECURITY fix https://example.com/security/patches/42.patch
```

### VEX version status and impact analysis (`cyclonedx-1.6`)

Each `affects` entry targets a component or service through `ref`, and each `versions` item picks either a literal `version` or a Package URL `vers:` range in `range`, with `status` defaulting to `affected` and also permitting `unaffected` or `unknown`. Report contextual impact in the separate `analysis` object, supply a justification for `not_affected`, and use `resolved_with_pedigree` when the affected component's pedigree carries verifiable remediation evidence.

```json
{"components":[{"type":"library","name":"Widget","bom-ref":"widget"}],
 "vulnerabilities":[{"id":"EXAMPLE-2024-01",
   "affects":[{"ref":"widget","versions":[{"range":"vers:npm/>=1.0.0|<2.0.0","status":"affected"}]}],
   "analysis":{"state":"not_affected","justification":"code_not_reachable","detail":"The application never invokes the affected feature."}
 }]}
```

In `ratings[].method`, use the exact spellings `CVSSv31` and `CVSSv4` for CVSS 3.1 and 4.0, or `SSVC` for Stakeholder Specific Vulnerability Categorization. The `ratings[].score` is numeric and the `vector` is textual.

### Vulnerability assessments (`spdx-3.0.1-json-schema`)

Represent a vulnerability as a `security_Vulnerability` element and assessments as separate relationship elements with `from`, `to`, and `relationshipType`. The `security_CvssV2VulnAssessmentRelationship`, `security_CvssV3VulnAssessmentRelationship`, and `security_CvssV4VulnAssessmentRelationship` types all require `security_score` and `security_vectorString`. The v3 and v4 classes also require `security_severity` of `critical`, `high`, `medium`, `low`, or `none`.

Use `security_EpssVulnAssessmentRelationship` with both `security_probability` and `security_percentile`. Like the CVSS score, these accept a number or a decimal string, with range checks left to the consumer. `security_SsvcVulnAssessmentRelationship` requires `security_decisionType` of `act`, `attend`, `track`, or `trackStar`, and `security_ExploitCatalogVulnAssessmentRelationship` requires `security_catalogType` of `kev` or `other`, a boolean `security_exploited`, and `security_locator`. The optional `security_assessedElement` can point to the software artifact assessed.

```json
{"type":"security_EpssVulnAssessmentRelationship","spdxId":"urn:example:epss","creationInfo":"_:ci",
 "from":"urn:example:vuln","to":["urn:example:pkg"],"relationshipType":"affects",
 "security_assessedElement":"urn:example:pkg","security_probability":0.04,"security_percentile":0.71}
```

### VEX status subclasses (`spdx-3.0.1-json-schema`)

Encode the status in the class name by using `security_VexAffectedVulnAssessmentRelationship`, `security_VexFixedVulnAssessmentRelationship`, `security_VexNotAffectedVulnAssessmentRelationship`, or `security_VexUnderInvestigationVulnAssessmentRelationship`. The affected class requires `security_actionStatement`. The not-affected class allows `security_impactStatement` and a `security_justificationType` such as `componentNotPresent` or `vulnerableCodeNotInExecutePath`. Supply the inherited `relationshipType` as well and check that it agrees with the status class during semantic validation.

```json
{"type":"security_VexNotAffectedVulnAssessmentRelationship","spdxId":"urn:example:vex","creationInfo":"_:ci",
 "from":"urn:example:vuln","to":["urn:example:pkg"],"relationshipType":"doesNotAffect",
 "security_justificationType":"componentNotPresent"}
```

### Vulnerability and VEX record metadata (SPDX 3.0.1; `3.0.1`)

Vulnerability records and assessment relationships each accept `security_publishedTime`, `security_modifiedTime`, and `security_withdrawnTime` for their own timeline. VEX relationships accept optional strings `security_vexVersion` and `security_statusNotes`, plus `security_actionStatementTime` for an affected assessment or `security_impactStatementTime` for a not-affected assessment.

```json
{"type":"security_VexNotAffectedVulnAssessmentRelationship","spdxId":"urn:example:vex","creationInfo":"_:ci",
 "from":"urn:example:vulnerability","to":["urn:example:app"],"relationshipType":"doesNotAffect",
 "security_vexVersion":"2","security_impactStatement":"The affected component is absent.",
 "security_impactStatementTime":"2026-12-01T12:00:00Z"}
```

## Model cryptographic assets and protocols

### Cryptographic asset types and protocol references (`cyclonedx-1.6`)

Represent an algorithm, certificate, protocol, or related material as a `cryptographic-asset` component and select `cryptoProperties.assetType` from `algorithm`, `certificate`, `protocol`, and `related-crypto-material`, using the corresponding properties object. In a protocol's `cipherSuites`, `identifiers` are strings and `algorithms` are local asset references, while IKEv2 transforms use `ikev2TransformTypes` with reference arrays such as `encr` and `ke` and a boolean `esn`.

```json
{"components":[
  {"type":"cryptographic-asset","name":"AES-128-GCM","bom-ref":"aes-gcm","cryptoProperties":{
    "assetType":"algorithm","algorithmProperties":{"primitive":"ae","parameterSetIdentifier":"128","mode":"gcm","classicalSecurityLevel":128}
  }},
  {"type":"cryptographic-asset","name":"TLS 1.3","cryptoProperties":{
    "assetType":"protocol","protocolProperties":{"type":"tls","version":"1.3",
      "cipherSuites":[{"name":"TLS_AES_128_GCM_SHA256","identifiers":["0x1301"],"algorithms":["aes-gcm"]}]}
  }}
]}
```

### Certificates and cryptographic material (`cyclonedx-1.6`)

In `certificateProperties`, `signatureAlgorithmRef` and `subjectPublicKeyRef` point to separate assets and `notValidBefore` and `notValidAfter` are date-time strings. In `relatedCryptoMaterialProperties`, use a type such as `public-key`, a lifecycle `state` such as `active`, `size` in bits, and `securedBy.algorithmRef` for a protecting algorithm distinct from the generating `algorithmRef`.

```json
{"components":[
  {"type":"cryptographic-asset","name":"ECDSA","bom-ref":"ecdsa","cryptoProperties":{"assetType":"algorithm"}},
  {"type":"cryptographic-asset","name":"Service public key","bom-ref":"service-key","cryptoProperties":{
    "assetType":"related-crypto-material","relatedCryptoMaterialProperties":{"type":"public-key","algorithmRef":"ecdsa","state":"active","size":256}
  }},
  {"type":"cryptographic-asset","name":"Service certificate","cryptoProperties":{
    "assetType":"certificate","certificateProperties":{"signatureAlgorithmRef":"ecdsa","subjectPublicKeyRef":"service-key"}
  }}
]}
```

### Cryptographic algorithm and curve identifiers (`cyclonedx-1.7`)

Under `cryptoProperties.algorithmProperties`, `ellipticCurve` supersedes the deprecated free-form `curve`. Both `ellipticCurve` and the optional `algorithmFamily` resolve their accepted identifiers from the sibling `cryptography-defs.schema.json`. For key wrapping, set `primitive` to `key-wrap`.

### Typed links between cryptographic assets (`cyclonedx-1.7`)

In `certificateProperties`, `relatedCryptoMaterialProperties`, and `protocolProperties`, use `relatedCryptographicAssets` entries with a free-form `type` and a local `ref`. This replaces the deprecated certificate `signatureAlgorithmRef` and `subjectPublicKeyRef`, related material's `algorithmRef`, and protocol `cryptoRefArray`.

```json
{"components":[
  {"type":"cryptographic-asset","name":"Service key","bom-ref":"key",
   "cryptoProperties":{"assetType":"related-crypto-material","relatedCryptoMaterialProperties":{"type":"public-key"}}},
  {"type":"cryptographic-asset","name":"Service certificate","cryptoProperties":{
   "assetType":"certificate","certificateProperties":{"relatedCryptographicAssets":[{"type":"publicKey","ref":"key"}]}}}
]}
```

### Protocol types and TLS cipher suites (`cyclonedx-1.7`)

`protocolProperties.type` accepts `dtls`, `quic`, `eap-aka`, `eap-aka-prime`, `prins`, and `5g-aka`. Inside `protocolProperties.cipherSuites[]`, use the string arrays `tlsGroups` for named key exchange groups and `tlsSignatureSchemes` for supported signature schemes.

```json
{"components":[{"type":"cryptographic-asset","name":"TLS 1.3","cryptoProperties":{
  "assetType":"protocol","protocolProperties":{"type":"tls","version":"1.3","cipherSuites":[
    {"name":"TLS_AES_128_GCM_SHA256","tlsGroups":["x25519"],"tlsSignatureSchemes":["ed25519"]}
  ]}}}]}
```

### Structured IKEv2 transforms (`cyclonedx-1.7`)

Use object arrays for `encr`, `prf`, `integ`, `ke`, and `auth` in `protocolProperties.ikev2TransformTypes`. The string reference arrays are deprecated. Each object can point to an algorithm via `algorithm`. Use `name` for `encr`, `prf`, `integ`, and `auth`, integer `group` for `ke`, and optional integer `keyLength` for `encr`.

```json
{"components":[
  {"type":"cryptographic-asset","name":"AES-128-GCM","bom-ref":"aes-gcm",
   "cryptoProperties":{"assetType":"algorithm"}},
  {"type":"cryptographic-asset","name":"IKEv2","cryptoProperties":{
   "assetType":"protocol","protocolProperties":{"type":"ike","version":"2","ikev2TransformTypes":{
     "encr":[{"name":"ENCR_AES_GCM_16","keyLength":128,"algorithm":"aes-gcm"}],"ke":[{"group":19}]
   }}}}
]}
```

### Certificate lifecycle and extensions (`cyclonedx-1.7`)

In `certificateProperties`, `certificateFileExtension` supersedes the deprecated `certificateExtension`. Supply `certificateState` as an array of objects with either a predefined `state` (`pre-activation`, `active`, `suspended`, `deactivated`, `revoked`, or `destroyed`) or a custom `name` with an optional `description`. Both forms accept `reason`, and lifecycle timestamps go in the separate `creationDate`, `activationDate`, `deactivationDate`, `revocationDate`, and `destructionDate` fields.

Each `certificateExtensions` item takes either a `commonExtensionName` and string `commonExtensionValue`, or a `customExtensionName` with optional string `customExtensionValue`. Use a hash object for `fingerprint` in either `certificateProperties` or `relatedCryptoMaterialProperties`. The schema describes the certificate fingerprint as hashing the certificate with its signature excluded.

```json
{"components":[{"type":"cryptographic-asset","name":"Service certificate","cryptoProperties":{
  "assetType":"certificate","certificateProperties":{
    "certificateFileExtension":"pem","certificateState":[{"state":"active"}],
    "certificateExtensions":[{"commonExtensionName":"keyUsage","commonExtensionValue":"digitalSignature"}]
  }}}]}
```

## Inspect license policies and vulnerability reports with sbom-utility

### License policy reports (`conformance-and-interoperability`)

`license list` defaults to JSON CycloneDX `LicenseChoice` objects. Add `--summary` for flattened rows with resource identifiers and a `usage-policy` of `allow`, `deny`, or `needs-review` from `license.json`. Use `--config-license` to supply a policy file and `license policy` to inspect its rules.

```sh
sbom-utility license list -i bom.json --summary --format json --where 'usage-policy=^needs-review$' -q
```

### License results with missing policy mappings (`sbom-utility`)

A license report without `--summary` omits resource associations, while summary rows expose `bom-location` values such as `metadata.licenses`, `metadata.component`, `components`, and `services`. An unmatched license ID or name has `usage-policy` `UNDEFINED`, and a license expression with one undefined term and one concrete policy uses the more permissive result for `OR` and the stricter result for `AND`, with a warning.

```sh
sbom-utility license list -i bom.json --summary --where 'usage-policy=^UNDEFINED$' -q
```

### Inspecting license policy entries (`sbom-utility`)

The default license policy is embedded, and a replacement supplied with `--config-license` uses a path relative to the executable. In `license policy`, the `id` filter also accepts the older spelling `spdx-id`, and the default report includes aliases, annotations, and notes for policy entries.

```sh
sbom-utility license policy --config-license policy.json --where 'id=^MIT$' -q
```

### Vulnerability report summaries (`sbom-utility`)

The tabular report sorts by vulnerability ID and then creation date, both descending. With `--summary`, the report displays `id`, `cvss-severity`, `source-name`, `published`, and `description`.

```sh
sbom-utility vulnerability list -i bom.json --summary --format csv -q
```
