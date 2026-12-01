# Source Levels and Controls

The guidance in this reference is from SLSA 1.2.

## Scope, ownership, and adoption

Source L1–L4 describe how a source revision was produced and accepted by a
source control system (SCS), independently of the Build levels for artifacts.
The repository owner defines the process for creating revisions.

Adopting or raising a branch's Source level begins at the first qualifying
revision and applies forward.

## Roles and activity attribution

- Administrators perform privileged actions, such as changing history or
  security policy.
- Trusted people can propose and approve changes.
- Untrusted people may be permitted to propose or review changes.
- A trusted robot acts in explicitly authorized contexts, and its identity
  and code must be protected from unilateral influence.

From L2, the organization must use the SCS's identity management to restrict
sensitive actions by actor or role. The SCS must document how it identifies
actors and should attribute activity to authenticated identities.

## SCS capabilities and revision-level attestations

Choose an SCS capable of the intended level, with stable repository IDs,
immutable revision IDs unique within each repository, and human-readable
diffs for all plain-text changes.

The SCS must document how it preserves immutability for IDs that are not
content digests and should help reviewers interpret non-text changes.

The SCS must issue a Source Verification Summary Attestation (Source VSA)
for every revision at L1 or higher and make it available to anyone authorized
to access that revision. A revision without a Source VSA is L0.

## History preservation and branch-update evidence

At L2, record every named-reference change with its time, actor, and
resulting revision ID. Where the VCS records ancestry, enforce descendant-only
branch updates, and configure supported tags so they cannot move or be
deleted. Movable aliases such as `latest` are ordinary named references.

At L2 and above, the SCS must issue Source Provenance contemporaneously
with branch updates, make it available to consumers authorized to access
the revision, and use it to issue the Source VSA.

## Control continuity

From L2, demonstrate continuous enforcement where reliable history depends
on configured controls. Track each technical control claimed in a Source
VSA from the first revision it protected, and establish a new start revision
for that control after a lapse.

## Safe Expunging

At L2 and above, the organization may remove content or rewrite history
through a documented Safe Expunging Process solely for legal or privacy
compliance.

Document how requests and actions are tracked and preferably log removals
publicly where possible. The SCS should require an administrator and at
least one other trusted person to trigger expunging.

## Enforce technical controls on protected references

Source L3 requires configuring the SCS to enforce the organization's
technical controls on selected branches or tags. Document what each claimed
control means and provide evidence of continuous enforcement.

For example, a claim that revisions passed tests requires the SCS to enforce
the test check on the protected reference and record its enforcement in
contemporaneous attestations tied to the revision.

The SCS must support organization-defined Source VSA properties for enforced
controls and distribution of additional control attestations to authorized
consumers.

## Review the final change in context

At Source L4, a protected branch change needs agreement from two trusted
people before submission, using either arrangement:

- A trusted uploader and a different trusted reviewer.
- Two distinct trusted reviewers.

Approvals cover the final revision in its destination context, such as a
repository and branch, so subsequent edits and moves to another context
need review.

The SCS must show reviewers the result of accepting the change. Reviews
should cover security-relevant properties, and the organization may grant
a trusted robot a standing exception.
