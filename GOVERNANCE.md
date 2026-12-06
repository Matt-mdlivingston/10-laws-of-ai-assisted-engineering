# Governance

## Stewardship model

The 10 Laws of AI-Assisted Engineering is stewarded under a Benevolent Dictator model, held by its founder, Matt Livingston (Livingston Labs). The steward's job is to protect the standard's core philosophy: the human leads, the AI is a tool, and ownership never transfers to the machine.

As the adopter community grows, the steward may appoint a Core Maintainer Committee from active contributors and adopters. Any such change will be recorded in this file and in CHANGELOG.md.

## Decision process

1. **Clarifications and examples** (minor or patch changes): decided by the steward or a maintainer after public discussion in the linked issue. Lazy consensus applies: a proposal with no reasoned objection after 7 days may proceed.
2. **Amendments to the normative text of a law** (major changes): require a Proposal / Amendment issue stating the problem, the proposed wording, and the backward-compatibility impact, followed by a pull request. The steward decides after at least 14 days of public discussion. Dissenting views are recorded in the issue before it closes.
3. **New laws or removal of a law**: treated as amendments, with the additional requirement that the proposal explain why the existing 10 cannot carry the idea.

## Versioning

Releases follow Semantic Versioning, as defined in SPEC.md:

- **Major** (x.0.0): normative wording of a law changes, a law is added, or a law is removed.
- **Minor** (1.x.0): clarifications, new informative material, new examples or adoption guides.
- **Patch** (1.0.x): error corrections that do not change meaning.

Each release is tagged in this repository (v1.0.0, v1.1.0, and so on) and summarized in CHANGELOG.md.

## Branch protection and the audit trail

All changes to the standard, including the steward's, land through pull requests against the protected `main` branch. Direct pushes to `main` are not permitted. This keeps every change timestamped, authored, discussed, and reversible: the public record is the governance record.

## Code of conduct

Discussion is about wording, evidence, and practice, never about people. Disagreement with a proposal is welcome and expected; contempt for a contributor is not. The steward may close discussion that stops being about the standard.
