# Contributing

Thank you for helping make this standard clearer and more useful. Contributions happen in the open, through issues and pull requests.

## What we want

- **Typo and wording fixes** that do not change meaning (patch).
- **Clarifications**: places where a law can be read two ways, with the reading you found ambiguous (minor).
- **Edge cases** from real practice: situations the laws should speak to and currently do not.
- **Adoption guides** for specific fields (software, DevOps, IT, data, security, education) in `examples/`, written from real use.
- **Translations** of SPEC.md and README.md.

## What is out of scope

- Tool-specific instructions. The standard is tool-agnostic on purpose; vendor how-tos belong in your own implementation guide, not here.
- Proposals to weaken ownership (Laws 1, 2, and 10 are the load-bearing walls; proposals to remove them will be declined, though their wording can be debated).
- Promotional content for any product, including the steward's.

## The RFC workflow

1. **Open an issue first.** Use the Clarification / Ambiguity template for readings that conflict, or the Proposal / Amendment template for changes to normative text. The amendment template asks for the problem, your proposed wording, and the backward-compatibility impact. All three are required before a pull request.
2. **Discuss.** Give the discussion at least 7 days (14 for amendments). Answer objections with evidence or examples where you can.
3. **Open a pull request** referencing the issue. One change per pull request. Update CHANGELOG.md under "Unreleased" in the same pull request.
4. **Review and merge.** All changes land by pull request, the steward's included. See GOVERNANCE.md for who decides what.

## Adding yourself to ADOPTERS.md

Adoption pull requests need only the adopter entry: name (individual or organization), a link, what you build or teach, and the date of adoption. No discussion period is required. Adoption is self-attested, as SPEC.md states.

## Style

- Write plainly. Short sentences over clever ones.
- Normative text uses RFC 2119 keywords (MUST, SHOULD, MAY) deliberately; do not add them casually in informative text.
- Every law keeps its headline in the form used in SPEC.md so implementations, posters, and lessons stay in sync.
