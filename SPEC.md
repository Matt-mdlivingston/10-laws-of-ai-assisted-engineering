# The 10 Laws of AI-Assisted Engineering

**Version 1.0.0**
**Status: Published standard**
**Author and steward: Matt Livingston, Livingston Labs**

This document is the authoritative text of the standard. The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are to be interpreted as described in RFC 2119.

Sections marked **Normative** state requirements for adoption. Sections marked **Informative** provide rationale, examples, and context, and are not requirements.

---

## Preamble (Informative)

AI coding tools multiply the output of an engineer. They do not multiply the engineer's judgment, and they do not transfer responsibility. Code produced with AI assistance enters the same systems, carries the same risks, and demands the same ownership as code written by hand.

This standard defines the working relationship between an engineer and an AI tool: a symbiotic one, in which the human leads, the AI accelerates, and each makes the other better. It rejects two failure modes equally: refusing AI assistance on principle, and accepting AI output without understanding, verification, or challenge.

The standard is written for professional software engineers, DevOps and IT practitioners, and for students learning the craft. It is tool-agnostic. It applies regardless of which AI system, editor, or platform an adopter uses.

## Definitions (Normative)

- **Engineer**: the human practitioner who directs the work and owns the result, regardless of job title or experience level.
- **AI tool**: any system that generates, completes, transforms, or reviews code, configuration, documentation, or operational commands at the engineer's request.
- **Output**: anything an AI tool produces that an engineer considers for use.
- **Adoption**: an individual or organization publicly committing to practice these laws, recorded in ADOPTERS.md.

---

## Law 1: You Lead. AI Follows. (Normative)

The engineer MUST decide what is being built, what good looks like, and whether the result is acceptable. The engineer MUST NOT delegate those decisions to an AI tool. If the output breaks, fails, or causes harm, it is the engineer's code and the engineer's responsibility.

*Informative:* AI is a tool with unusual leverage, not a colleague with accountability. The engineer who cannot say why a system was built the way it was built has not led the work, whatever produced the code.

## Law 2: If You Can't Explain It, You Don't Own It. (Normative)

An engineer MUST NOT ship, merge, or deploy output they cannot explain in their own words: what it does, how it does it, and what happens on inputs other than the expected ones. An engineer who cannot yet explain output SHOULD use the AI tool to interrogate it, and MUST treat unexplained output as unfinished work, not finished work.

*Informative:* The practical test is teaching. Explain the code line by line, trace it with a different input, predict where it fails. If you can't teach it, you don't own it yet.

## Law 3: Spec First. Prompt Second. (Normative)

Before requesting output for any non-trivial task, the engineer MUST define the problem in their own terms: the goal, the inputs, the outputs, the constraints, and the edge cases that matter. The specification SHOULD exist outside the prompt, in a form another engineer could review.

*Informative:* A clear spec makes the engineer smarter and the AI measurably better. Prompting without one produces fluent output aimed at a target nobody defined.

## Law 4: Small Pieces. Test Each One. (Normative)

Engineers MUST direct AI tools to produce work in small, individually testable increments, and MUST verify each increment before building on it. Engineers SHOULD NOT accept large, monolithic output drops that cannot be read, tested, or trusted as a unit.

*Informative:* This holds in software, DevOps, and IT alike. A 20-line change you tested beats a 2,000-line generation you admired.

## Law 5: Read It Like a Reviewer. (Normative)

The engineer MUST read all output critically before use, as if reviewing a pull request from a fast, confident, occasionally careless contributor. The review MUST check at minimum: Does it match the spec? Did it invent APIs, data, or behavior? Did it miss a constraint? Is it more complicated than the problem requires?

*Informative:* AI output is confident even when it is wrong. Confidence is a style, not evidence.

## Law 6: Prove It. Don't Trust It. (Normative)

Output MUST be verified by evidence before it is relied on: tests run, edge cases exercised, behavior observed. "It looks right" MUST NOT be accepted as verification. Verification SHOULD include at least one case designed to make the output fail, not only cases designed to make it pass.

*Informative:* Trust in this standard is earned per change, by proof, never granted to the tool in general.

## Law 7: Challenge the First Answer. (Normative)

For any decision that matters, the engineer MUST challenge the AI tool's first answer before accepting it: asking for an alternative and its trade-offs, where the answer could fail, and what it assumed that was never stated. Engineers MUST NOT treat the first plausible answer as the considered one.

*Informative:* The first answer is the average answer. Engineering judgment lives in the second and third questions.

## Law 8: Debug with Evidence. (Normative)

When something fails, the engineer MUST form a hypothesis before re-prompting ("I think X, because Y") and MUST give the AI tool the real evidence: the actual error, the actual code, the actual conditions. Engineers MUST NOT debug by blind, repeated re-prompting with no new information.

*Informative:* An AI tool given evidence is a debugging partner. An AI tool given guesses returns better-dressed guesses.

## Law 9: Teach the AI. Learn from It. (Normative)

The engineer SHOULD improve the AI tool's work deliberately: better context, concrete examples, explicit constraints, and corrections when it errs. The engineer SHOULD also use the tool for their own growth: asking it to quiz them, explain differently, or review code they wrote themselves. Engineers MUST NOT let AI use atrophy the skills Laws 1 through 8 depend on.

*Informative:* This is the symbiosis clause. The engineer makes the AI better at this problem; the AI makes the engineer better at the craft. If either direction stops, the relationship has failed.

## Law 10: No Secrets. No Shortcuts. Sign Your Work. (Normative)

Engineers MUST NOT place secrets, credentials, or private data into prompts or tools not approved to receive them. Engineers MUST NOT present AI output as solely their own work where disclosure is expected, and MUST be able to state what the AI contributed and what they verified themselves. Engineers MUST know when not to use AI at all, including where policy, law, safety, or the learning goal forbids it, and MUST NOT use it there.

*Informative:* Signing your work means your name stands behind the result and your account of how it was made is honest. Both halves matter.

---

## Conformance (Normative)

An individual adopter conforms to this standard when they practice Laws 1 through 10 in their AI-assisted work. An organization conforms when its engineering policies, review practices, and training are consistent with these laws. Adoption is declared by adding an entry to ADOPTERS.md through the process in CONTRIBUTING.md. Conformance is self-attested; this standard has no certification body.

## Versioning (Normative)

This standard is versioned with Semantic Versioning. Changes to the normative text of any law require a major version increment. Clarifications, new examples, and informative additions require a minor increment. Corrections of errors that do not change meaning require a patch increment. The process for proposing changes is defined in GOVERNANCE.md and CONTRIBUTING.md.
