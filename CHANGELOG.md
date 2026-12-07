# Changelog

All notable changes to The 10 Laws of AI-Assisted Engineering are recorded here. The format follows Keep a Changelog, and this project adheres to Semantic Versioning.

## [Unreleased]

## [1.1.0] - 2026-12-06

Steward-approved clarification release, reconciling the standard with its charter presentation at mdlivingston.com.

### Added

- **Canonical text clause** (SPEC.md): this document is the authoritative text; the website charter, the younger-kids version, and all other presentations are informative renderings, and this document governs where they differ.
- **Annex A: Applications** (informative): each law applied in production and in K–12 education, adapted from the charter presentation — with two corrections: the determinism slogan replaced with the accurate claim (ordinary code runs the same way every time; a model's answer can change and can be confidently wrong), and a robotics "sensor trigger" example removed, as it described a platform this standard does not cover.
- Definitions: **Generated artifact**, **Third-party code**, and **Prototype**.

### Changed (clarifications; no law's intent changed)

- **Law 2 scope:** the comprehension duty governs code the engineer submits as their own work. It does not require explaining generated artifacts or third-party internals — it does require understanding the behavior and failure modes of what the work relies on.
- **Law 4 scope:** labeled throwaway prototypes may be built in larger steps; the exemption ends at the prototype's boundary and no prototype is promoted without rework.
- **Law 5 checklist** now explicitly covers invented packages and dependencies, and an informative note separates the three verification laws: Law 5 is reading, Law 6 is evidence from running, Law 7 is deciding between options.
- **Law 6:** verification evidence must fit the claim — deterministic where behavior is deterministic; repeated trials, stated thresholds, and evaluation suites where the system itself is probabilistic. "Trust only deterministic tests" was never the standard's position and is now explicitly not required.
- **Law 10** restructured into three separately checkable duties — (a) secrets and data, (b) provenance and attribution, (c) knowing when not to use AI. Package vetting is assigned to Law 5 review, where it belongs.


## [1.0.0] - 2026-12-06

### Added

- Initial publication of the standard: SPEC.md with the 10 laws in normative RFC 2119 language, a conformance definition, and versioning rules.
- README.md with the quick-start adoption path.
- GOVERNANCE.md: Benevolent Dictator stewardship, decision process, and the rule that every change lands by pull request.
- CONTRIBUTING.md with the RFC workflow, and issue templates for clarification reports and amendment proposals.
- ADOPTERS.md, seeded with the founding adopter.
- examples/younger-kids-version.md: the 10 laws rewritten for ages 6 to 9.
- License: Creative Commons Attribution 4.0 International (CC BY 4.0).
