# Source Levels and Controls

The following guidance is attributed to SLSA 1.2.

## Scope and adoption

Source L1–L4 describe how a source revision was produced and accepted by a
source control system (SCS), independently of the Build levels for artifacts.
The repository owner defines the process for creating revisions. Adopting or
raising a branch's Source level begins at the first qualifying revision and
applies forward.

## Actors, trust, and attribution

- Administrators perform privileged actions such as changing history or
  security policy.
- Trusted people can propose and approve changes.
- Untrusted people may be permitted to propose or review changes.
- A trusted robot acts in explicitly authorized contexts. Its identity and code
  must be protected from unilateral influence.

From L2, the organization must use the SCS's identity management to restrict
sensitive actions by actor or role. The SCS must document how it identifies
actors and should attribute activity to authenticated identities.

## Revision identity, diffs, and L1 attestations

Choose an SCS capable of the intended level, with:

- Stable repository IDs.
- Immutable revision IDs unique within each repository.
- Human-readable diffs for all plain-text changes.

The SCS must document how it preserves immutability for IDs that are not content
digests and should help reviewers interpret non-text changes.

At L1 or higher, the SCS must issue a Source Verification Summary Attestation
(Source VSA) for every revision and make it available to anyone authorized to
access that revision. A revision without a Source VSA is L0.

See [Verification summaries and provenance](verification-summaries-and-provenance.md)
for Source VSA identity and claim fields.

## History and provenance at L2

Record every named-reference change with its time, actor, and resulting revision
ID. Where the VCS records ancestry, enforce descendant-only branch updates.
Configure supported tags so they cannot move or be deleted. Movable aliases
such as `latest` are ordinary named references.

At L2 and above, the SCS must issue Source Provenance contemporaneously with
branch updates, make it available to consumers authorized to access the
revision, and use it to issue the Source VSA.

## Control continuity

From L2, demonstrate continuous enforcement where reliable history depends on
configured controls. Track each technical control claimed in a Source VSA from
the first revision it protected. After a lapse, establish a new start revision
for that control.

## Safe expunging

At L2 and above, the organization may remove content or rewrite history through
a documented Safe Expunging Process solely for legal or privacy compliance.
Document how requests and actions are tracked and preferably log removals
publicly where possible.

The SCS should require an administrator and at least one other trusted person
to trigger expunging.

## Enforced controls on protected references at L3

Configure the SCS to enforce the organization's technical controls on selected
branches or tags. Document what each claimed control means and provide evidence
of continuous enforcement.

For example, a claim that revisions passed tests requires the SCS to enforce
the test check on the protected reference and record its enforcement in
contemporaneous attestations tied to the revision.

The SCS must support organization-defined Source VSA properties for enforced
controls and distribution of additional control attestations to authorized
consumers.

## Final, context-specific review at L4

A protected branch change needs agreement from two trusted people before
submission: either a trusted uploader and a different trusted reviewer, or two
distinct trusted reviewers.

Approvals cover the final revision in its destination context, such as a
repository and branch. Subsequent edits and moves to another context need
review.

The SCS must show reviewers the result of accepting the change. Reviews should
cover security-relevant properties. The organization may grant a trusted robot
a standing exception.
