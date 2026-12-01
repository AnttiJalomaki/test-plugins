# CycloneDX security, provenance, and compliance

## Vulnerability status and contextual impact

### VEX version status and impact analysis (cyclonedx-1.6)

Each `affects` entry targets a component or service through `ref`, and each `versions` item picks either a literal `version` or a Package URL `vers:` range in `range`, with `status` defaulting to `affected` and also permitting `unaffected` or `unknown`. Report contextual impact in the separate `analysis` object, supply a justification for `not_affected`, and use `resolved_with_pedigree` when the affected component's pedigree carries verifiable remediation evidence.

```json
{"components":[{"type":"library","name":"Widget","bom-ref":"widget"}],
 "vulnerabilities":[{"id":"EXAMPLE-2024-01",
   "affects":[{"ref":"widget","versions":[{"range":"vers:npm/>=1.0.0|<2.0.0","status":"affected"}]}],
   "analysis":{"state":"not_affected","justification":"code_not_reachable","detail":"The application never invokes the affected feature."}
 }]}
```

In `ratings[].method`, use the exact spellings `CVSSv31` and `CVSSv4` for CVSS 3.1 and 4.0, or `SSVC` for Stakeholder Specific Vulnerability Categorization. The `ratings[].score` is numeric and the `vector` is textual.

## Formulation workflows, resources, and I/O

### Formulation workflows and task graphs (cyclonedx-1.6)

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

### Formulation resource references and I/O (cyclonedx-1.6)

Each input selects exactly one of `resource`, `parameters`, `environmentVars`, or `data`, and outputs use the same choice except for `parameters`. A resource reference contains either `ref` for a local or BOM-Link element reference or `externalReference` for a typed URI, and `data` wraps a required `content` string in an attachment.

```json
{"formulation":[{"workflows":[{
  "bom-ref":"build","uid":"build-42","taskTypes":["build"],
  "inputs":[{"parameters":[{"name":"profile","value":"release"}]}],
  "outputs":[{"type":"artifact","resource":{"externalReference":{"type":"distribution","url":"https://example.com/widget.tgz"}}}]
}]}]}
```

## Field attribution and sharing constraints

### Field-level citations (cyclonedx-1.7)

Use the top-level `citations` array to attribute specific BOM fields. Each entry requires a date-time `timestamp`, exactly one nonempty locator array, and at least one local reference in `attributedTo` (the data supplier) or `process` (a formulation process). Use RFC 6901 JSON Pointers in `pointers` across serializations, or use `expressions` with JSONPath for JSON, XPath for XML, and JSONPath by default for Protocol Buffers. An external reference of type `citation` can link to attributions in another BOM via BOM-Link.

```json
{"metadata":{"supplier":{"bom-ref":"supplier","name":"Example Supply"}},
 "components":[{"type":"library","name":"Widget","version":"2.1"}],
 "citations":[{"pointers":["/components/0/version"],
               "timestamp":"2025-10-21T12:00:00Z","attributedTo":"supplier"}]}
```

### Traffic Light Protocol distribution constraints (cyclonedx-1.7)

Set `metadata.distributionConstraints.tlp` to communicate sharing rules for the described data. The default is `CLEAR` and the other values are `GREEN`, `AMBER`, `AMBER_AND_STRICT`, and `RED`. `AMBER` permits need-to-know sharing with clients and within the organization, while `AMBER_AND_STRICT` limits it to the organization.

```json
{"metadata":{"distributionConstraints":{"tlp":"AMBER_AND_STRICT"}}}
```

## Standards, claims, evidence, and signatures

### Standards, claims, and attestations (cyclonedx-1.6)

Put reusable standards in top-level `definitions.standards`, use the published requirement code in `identifier`, and join requirement hierarchies or levels with the local `bom-ref` values in `parent` or `levels[].requirements`. In `declarations`, an attestation names its assessor and maps requirement references to claims or counterclaims, claims point to targets and supporting evidence, and optional conformance and confidence scores each range from 0 to 1.

```json
{
  "definitions":{"standards":[{"name":"Release Policy","requirements":[
    {"bom-ref":"req","identifier":"1.1","text":"Retain a release test record."}
  ],"levels":[{"identifier":"basic","requirements":["req"]}]}]},
  "declarations":{
    "targets":{"components":[{"type":"application","name":"Widget","bom-ref":"app"}]},
    "assessors":[{"bom-ref":"reviewer","thirdParty":false,"organization":{"name":"Release Team"}}],
    "evidence":[{"bom-ref":"record","description":"Release test record"}],
    "claims":[{"bom-ref":"claim","target":"app","predicate":"Release test record retained","evidence":["record"]}],
    "attestations":[{"assessor":"reviewer","map":[{"requirement":"req","claims":["claim"],"conformance":{"score":1}}]}]
  }
}
```

### OpenCRE requirement mappings (cyclonedx-1.7)

Put Common Requirements Enumeration identifiers in `definitions.standards[].requirements[].openCre`. The array takes strings in the form `CRE:<digits>-<digits>`.

```json
{"definitions":{"standards":[{"name":"Release Policy","requirements":[
  {"identifier":"1.1","openCre":["CRE:764-507"]}
]}]}}
```

### Compliance evidence records (cyclonedx-1.7-update-2)

In `declarations.evidence[]`, put an embedded artifact in `data[].contents.attachment` or link it with `data[].contents.url`, and use `propertyName` for a name from the CycloneDX Property Taxonomy. Use `created` and `expires` to record when the evidence was produced and when it ceases to be valid, and identify its `author` and `reviewer` with organizational contact objects.

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.7",
  "declarations": {"evidence": [{
    "bom-ref": "test-report",
    "expires": "2027-01-01T00:00:00Z",
    "reviewer": {"name": "Lee"},
    "data": [{"contents": {"url": "https://example.com/release-tests.json"}}]
  }]}
}
```

### Counter-evidence and mitigation references (cyclonedx-1.7-update-2)

Use `declarations.claims[].counterEvidence` and `declarations.claims[].mitigationStrategies` for arrays of local references to evidence records. For mitigations specific to an attestation’s conformance assessment, put the references in `declarations.attestations[].map[].conformance.mitigationStrategies`.

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.7",
  "declarations": {
    "targets": {"organizations": [{"bom-ref": "team", "name": "Release Team"}]},
    "evidence": [
      {"bom-ref": "late-review", "description": "One review was completed after release."},
      {"bom-ref": "review-gate", "description": "The release pipeline now requires a completed review."}
    ],
    "claims": [{
      "target": "team",
      "predicate": "The team completes reviews before release.",
      "counterEvidence": ["late-review"],
      "mitigationStrategies": ["review-gate"]
    }]
  }
}
```

### Compliance affirmations (cyclonedx-1.6)

Use `declarations.affirmation` for a statement covering all declarations and its authorized signatories. Each signatory must satisfy exactly one of the schema's branches, an enveloped JSF `signature` or the pair `organization` and `externalReference`.

```json
{"declarations":{"affirmation":{"statement":"Accepted for release","signatories":[
  {"name":"Lee","organization":{"name":"Release Team"},
   "externalReference":{"type":"digital-signature","url":"https://example.com/release.sig"}}
]}}}
```

### Declaration signatures (cyclonedx-1.7-update-2)

Use an enveloped JSON Signature Format signature in `declarations.signature` to sign the declaration set. The `attestations[]`, `claims[]`, `evidence[]`, and `affirmation` objects each also accept their own `signature`.

### Declaration validation limits (cyclonedx-1.7-update-2)

The JSON schema accepts empty objects for assessors, attestations, attestation map entries, claims, and evidence. It checks declaration reference strings for nonzero length, so verify that each resolves to the intended `bom-ref` within the BOM.

## Patents and patent assertions

### Patent inventories and assertions (cyclonedx-1.7)

Put patents and families in `definitions.patents`. A patent requires `patentNumber`, a two-letter uppercase `jurisdiction`, and `patentLegalStatus`. A family requires `familyId` and can list local patent references in `members`. If either object supplies `priorityApplication`, include `applicationNumber`, `jurisdiction`, and `filingDate`.

On a component or service, each `patentAssertions` entry requires an `assertionType` such as `ownership`, `license`, `third-party-claim`, or `non-assertion` and an `asserter` (an inline organization or contact, or its local reference). Use `patentRefs` for the referenced patent or family IDs. For an inline `asserter`, include a distinguishing field such as an organization's `url` array or a contact's `email` so the object matches exactly one schema branch. For external material, use reference types `patent`, `patent-family`, and `patent-assertion`.

```json
{"metadata":{"supplier":{"bom-ref":"supplier","name":"Example Supply"}},
 "definitions":{"patents":[
   {"bom-ref":"patent-1","patentNumber":"US987654321","jurisdiction":"US","patentLegalStatus":"granted"},
   {"bom-ref":"family-1","familyId":"family-001","members":["patent-1"]}
 ]},
 "components":[{"type":"library","name":"Widget","patentAssertions":[
   {"assertionType":"license","asserter":"supplier","patentRefs":["family-1"]}
 ]}]}
```

## Cryptographic assets, algorithms, and links

### Cryptographic asset types and protocol references (cyclonedx-1.6)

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

### Cryptographic algorithm and curve identifiers (cyclonedx-1.7)

Under `cryptoProperties.algorithmProperties`, `ellipticCurve` supersedes the deprecated free-form `curve`. Both `ellipticCurve` and the optional `algorithmFamily` resolve their accepted identifiers from the sibling `cryptography-defs.schema.json`. For key wrapping, set `primitive` to `key-wrap`.

### Typed links between cryptographic assets (cyclonedx-1.7)

In `certificateProperties`, `relatedCryptoMaterialProperties`, and `protocolProperties`, use `relatedCryptographicAssets` entries with a free-form `type` and a local `ref`. This replaces the deprecated certificate `signatureAlgorithmRef` and `subjectPublicKeyRef`, related material's `algorithmRef`, and protocol `cryptoRefArray`.

```json
{"components":[
  {"type":"cryptographic-asset","name":"Service key","bom-ref":"key",
   "cryptoProperties":{"assetType":"related-crypto-material","relatedCryptoMaterialProperties":{"type":"public-key"}}},
  {"type":"cryptographic-asset","name":"Service certificate","cryptoProperties":{
   "assetType":"certificate","certificateProperties":{"relatedCryptographicAssets":[{"type":"publicKey","ref":"key"}]}}}
]}
```

## Certificates and related cryptographic material

### Certificates and cryptographic material (cyclonedx-1.6)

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

### Certificate lifecycle and extensions (cyclonedx-1.7)

In `certificateProperties`, `certificateFileExtension` supersedes the deprecated `certificateExtension`. Supply `certificateState` as an array of objects with either a predefined `state` (`pre-activation`, `active`, `suspended`, `deactivated`, `revoked`, or `destroyed`) or a custom `name` with an optional `description`. Both forms accept `reason`, and lifecycle timestamps go in the separate `creationDate`, `activationDate`, `deactivationDate`, `revocationDate`, and `destructionDate` fields.

Each `certificateExtensions` item takes either a `commonExtensionName` and string `commonExtensionValue`, or a `customExtensionName` with optional string `customExtensionValue`. Use a hash object for `fingerprint` in either `certificateProperties` or `relatedCryptoMaterialProperties`. The schema describes the certificate fingerprint as hashing the certificate with its signature excluded.

```json
{"components":[{"type":"cryptographic-asset","name":"Service certificate","cryptoProperties":{
  "assetType":"certificate","certificateProperties":{
    "certificateFileExtension":"pem","certificateState":[{"state":"active"}],
    "certificateExtensions":[{"commonExtensionName":"keyUsage","commonExtensionValue":"digitalSignature"}]
  }}}]}
```

## Protocols, cipher suites, and IKEv2 transforms

### Protocol types and TLS cipher suites (cyclonedx-1.7)

`protocolProperties.type` accepts `dtls`, `quic`, `eap-aka`, `eap-aka-prime`, `prins`, and `5g-aka`. Inside `protocolProperties.cipherSuites[]`, use the string arrays `tlsGroups` for named key exchange groups and `tlsSignatureSchemes` for supported signature schemes.

```json
{"components":[{"type":"cryptographic-asset","name":"TLS 1.3","cryptoProperties":{
  "assetType":"protocol","protocolProperties":{"type":"tls","version":"1.3","cipherSuites":[
    {"name":"TLS_AES_128_GCM_SHA256","tlsGroups":["x25519"],"tlsSignatureSchemes":["ed25519"]}
  ]}}}]}
```

### Structured IKEv2 transforms (cyclonedx-1.7)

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
