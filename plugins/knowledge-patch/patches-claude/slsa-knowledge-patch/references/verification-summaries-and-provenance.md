# Source Verification Summaries and Provenance

The following guidance is attributed to SLSA 1.2.

## Issuance and access

The SCS must issue a Source Verification Summary Attestation (Source VSA) for
every revision at L1 or higher and make it available to anyone authorized to
access that revision. A revision without a Source VSA is L0.

At L2 and above, the SCS must issue Source Provenance contemporaneously with
branch updates, make it available to consumers authorized to access the
revision, and use it to issue the Source VSA.

## Bind a Source VSA to a revision

Use an in-toto Statement with the SLSA Verification Summary predicate. Bind
the repository URI in `predicate.resourceUri` and the revision ID in
`subject[].digest`. Use `subject[].uri` as a human investigation link.

An SCS with non-cryptographic revision IDs must define a canonical digest type
whose values include the repository, such as
`svn_revision_id: svn+https://svn.example.com/project/trunk@2019`.

The recommended `subject[].annotations.sourceRefs` contains an issuer-defined,
potentially incomplete list of references pointing to the revision at issuance.
Use fully qualified names for Git refs.

```json
{
  "_type": "https://in-toto.io/Statement/v1",
  "subject": [{
    "uri": "https://example.com/project/commit/9a04d1ee393b5be2773b1ce204f61fe0fd02366a",
    "digest": {"gitCommit": "9a04d1ee393b5be2773b1ce204f61fe0fd02366a"},
    "annotations": {"sourceRefs": ["refs/heads/main"]}
  }],
  "predicateType": "https://slsa.dev/verification_summary/v1",
  "predicate": {
    "verifier": {"id": "https://example.com/source-verifier"},
    "timeVerified": "2025-11-24T12:00:00Z",
    "resourceUri": "git+https://example.com/project",
    "policy": {"uri": "https://example.com/source-policy"},
    "verificationResult": "PASSED",
    "verifiedLevels": ["SLSA_SOURCE_LEVEL_3"]
  }
}
```

## Level claims and organization-defined properties

Set `verifiedLevels` to the highest Source level met, with any additional claims
alongside it. The specification enumerates `SLSA_SOURCE_LEVEL_0` through
`SLSA_SOURCE_LEVEL_3`, leaving the wire value for Source L4 unspecified in that
list.

The SCS must enforce the `ORG_SOURCE_` prefix for organization-defined claims.
Organizations can use `ORG_SOURCE_INTERNAL_` to mark claims intended for
internal use. `dependencyLevels` may be empty or describe dependencies such as
Git submodules.

At L3, the SCS must support organization-defined Source VSA properties for
enforced controls and distribution of additional control attestations to
authorized consumers. See [Source levels and controls](source-levels-and-controls.md)
for control enforcement and continuity requirements.

## SCS-defined provenance and issuer checks

The SCS defines and documents the formats for Source Provenance and explains
how each type supports the revision properties reported in the Source VSA.

The VSA issuer must check that every provenance attestation comes from the
expected issuer for its type. Consumers can use the underlying evidence to
cross-check a VSA or apply their own more detailed policy.
