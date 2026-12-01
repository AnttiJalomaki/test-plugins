---
name: slsa-knowledge-patch
description: SLSA
version: "1.2"
license: MIT
metadata:
  author: Nevaberry
---


# SLSA Source Controls and Attestations

Load this skill when assessing Source levels, configuring source control
system (SCS) controls, or issuing and consuming Source attestations.
It covers revision acceptance, control continuity, review, Source Verification
Summary Attestations (Source VSAs), and Source Provenance.

## Reference index

| Reference | Topics |
| --- | --- |
| [Source Levels and Controls](references/source-levels-and-controls.md) | Source scope, roles, SCS capabilities, history, continuity, expunging, protected references, final review |
| [Source Verification Summaries and Provenance](references/verification-summaries-and-provenance.md) | Attestation issuance, revision identity, Source VSA example, level values, custom claims, provenance formats and issuer checks |

## Compatibility constraints

### A revision without a Source VSA is L0

The SCS must issue a Source VSA for every revision at L1 or higher.
It must make that attestation available to anyone authorized to access
the revision. A revision without a Source VSA is L0.

At L2 and above, the SCS must issue Source Provenance contemporaneously
with branch updates, make it available to consumers authorized to access
the revision, and use it to issue the Source VSA.

### Source L4 has no wire value in the enumerated list

Set `verifiedLevels` to the highest Source level met, with any additional
claims alongside it. The specification enumerates `SLSA_SOURCE_LEVEL_0`
through `SLSA_SOURCE_LEVEL_3`, leaving the wire value for Source L4
unspecified in that list.

### Adoption and control continuity have starting revisions

The repository owner defines the process for creating revisions.
Adopting or raising a branch's Source level begins at the first qualifying
revision and applies forward.

From L2, demonstrate continuous enforcement where reliable history depends
on configured controls. Track each technical control claimed in a Source
VSA from the first revision it protected. After a lapse, establish a new
start revision for that control.

## Source scope and SCS capabilities

Source L1–L4 describe how a source revision was produced and accepted by
an SCS, independently of the Build levels for artifacts.

Choose an SCS capable of the intended level, with:

- Stable repository IDs.
- Immutable revision IDs unique within each repository.
- Human-readable diffs for all plain-text changes.

The SCS must document how it preserves immutability for IDs that are not
content digests. It should help reviewers interpret non-text changes.

## Actors, authorization, and attribution

Administrators perform privileged actions, such as changing history or
security policy. Trusted people can propose and approve changes.
Untrusted people may be permitted to propose or review changes.

A trusted robot acts in explicitly authorized contexts. Its identity and
code must be protected from unilateral influence.

From L2, the organization must use the SCS's identity management to restrict
sensitive actions by actor or role. The SCS must document how it identifies
actors and should attribute activity to authenticated identities.

## History and exceptional removal

### Preserve named-reference history at L2

Record every named-reference change with its time, actor, and resulting
revision ID. Where the VCS records ancestry, enforce descendant-only branch
updates. Configure supported tags so they cannot move or be deleted.
Movable aliases such as `latest` are ordinary named references.

### Limit Safe Expunging to its stated purpose

At L2 and above, the organization may remove content or rewrite history
through a documented Safe Expunging Process solely for legal or privacy
compliance. Document how requests and actions are tracked.

Preferably log removals publicly where possible. The SCS should require an
administrator and at least one other trusted person to trigger expunging.

## Enforced controls and final review

### Source L3: enforce controls on selected branches or tags

Configure the SCS to enforce the organization's technical controls on
selected branches or tags. Document what each claimed control means and
provide evidence of continuous enforcement.

A claim that revisions passed tests requires the SCS to enforce the test
check on the protected reference and record its enforcement in
contemporaneous attestations tied to the revision.

The SCS must support organization-defined Source VSA properties for enforced
controls and distribution of additional control attestations to authorized
consumers.

### Source L4: review the final revision in its destination context

A protected branch change needs agreement from two trusted people before
submission: either a trusted uploader and a different trusted reviewer,
or two distinct trusted reviewers.

Approvals cover the final revision in its destination context, such as a
repository and branch. Subsequent edits and moves to another context need
review.

The SCS must show reviewers the result of accepting the change. Reviews
should cover security-relevant properties. The organization may grant a
trusted robot a standing exception.

## Bind a Source VSA to the revision

Use an in-toto Statement with the SLSA Verification Summary predicate.
Bind the repository URI in `predicate.resourceUri` and the revision ID in
`subject[].digest`. Use `subject[].uri` as a human investigation link.

An SCS with non-cryptographic revision IDs must define a canonical digest
type whose values include the repository.

The recommended `subject[].annotations.sourceRefs` contains an issuer-defined,
potentially incomplete list of references pointing to the revision at
issuance. Use fully qualified names for Git refs.

The attestation reference includes the complete Source VSA example and
the non-cryptographic revision ID example.

## Custom claims and provenance checks

The SCS must enforce the `ORG_SOURCE_` prefix for organization-defined
claims. Organizations can use `ORG_SOURCE_INTERNAL_` to mark claims intended
for internal use.

`dependencyLevels` may be empty or describe dependencies such as Git
submodules.

The SCS defines and documents Source Provenance formats and explains how
each type supports the revision properties reported in the Source VSA.

The VSA issuer must check that every provenance attestation comes from the
expected issuer for its type. Consumers can use the underlying evidence
to cross-check a VSA or apply their own more detailed policy.
