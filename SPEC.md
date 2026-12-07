# The 10 Laws of AI-Assisted Engineering

**Version 1.1.0**
**Status: Published standard**
**Author and steward: Matt Livingston, Livingston Labs**

This document is the authoritative text of the standard. The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are to be interpreted as described in RFC 2119.

Sections marked **Normative** state requirements for adoption. Sections marked **Informative** provide rationale, examples, and context, and are not requirements.

**Canonical text.** This document is the authoritative text of the standard. The charter presentation at mdlivingston.com, the younger-kids version, and all other presentations are informative renderings of this text. Where any presentation differs from this document, this document governs. Version 1.1.0 reconciles the standard with its charter presentation: the normative laws are unchanged in intent, their scope is clarified, and the charter's production and K–12 applications are incorporated as informative Annex A.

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
- **Generated artifact**: output produced mechanically from source a human controls — compiler output, code generated from a schema or interface definition, lockfiles, and similar. Generated artifacts are verified through their source and their tests, not read line by line.
- **Third-party code**: libraries, packages, and dependencies the engineer did not write, whether or not an AI tool suggested them.
- **Prototype**: code written to answer a question, explicitly labeled throwaway before it is written. A prototype becomes production code only by being reworked under all ten laws; it is never promoted by renaming it.

---

## Law 1: You Lead. AI Follows. (Normative)

The engineer MUST decide what is being built, what good looks like, and whether the result is acceptable. The engineer MUST NOT delegate those decisions to an AI tool. If the output breaks, fails, or causes harm, it is the engineer's code and the engineer's responsibility.

*Informative:* AI is a tool with unusual leverage, not a colleague with accountability. The engineer who cannot say why a system was built the way it was built has not led the work, whatever produced the code.

## Law 2: If You Can't Explain It, You Don't Own It. (Normative)

An engineer MUST NOT ship, merge, or deploy output they cannot explain in their own words: what it does, how it does it, and what happens on inputs other than the expected ones. An engineer who cannot yet explain output SHOULD use the AI tool to interrogate it, and MUST treat unexplained output as unfinished work, not finished work.

*Scope:* This law governs code the engineer writes or submits as their own work. It does not require explaining generated artifacts or the internals of third-party code. It does require understanding the behavior, interface, and failure modes of any generated artifact or dependency the engineer's work relies on — "the library handles it" is not an explanation of what your system does when the library fails.

*Informative:* The practical test is teaching. Explain the code line by line, trace it with a different input, predict where it fails. If you can't teach it, you don't own it yet.

## Law 3: Spec First. Prompt Second. (Normative)

Before requesting output for any non-trivial task, the engineer MUST define the problem in their own terms: the goal, the inputs, the outputs, the constraints, and the edge cases that matter. The specification SHOULD exist outside the prompt, in a form another engineer could review.

*Informative:* A clear spec makes the engineer smarter and the AI measurably better. Prompting without one produces fluent output aimed at a target nobody defined.

## Law 4: Small Pieces. Test Each One. (Normative)

Engineers MUST direct AI tools to produce work in small, individually testable increments, and MUST verify each increment before building on it. Engineers SHOULD NOT accept large, monolithic output drops that cannot be read, tested, or trusted as a unit.

*Scope:* A labeled prototype (see Definitions) MAY be built in larger steps to answer its question faster. The exemption ends at the prototype's boundary: no prototype code is merged, deployed, or submitted as finished work without being reworked in increments that satisfy this law.

*Informative:* This holds in software, DevOps, and IT alike. A 20-line change you tested beats a 2,000-line generation you admired.

## Law 5: Read It Like a Reviewer. (Normative)

The engineer MUST read all output critically before use, as if reviewing a pull request from a fast, confident, occasionally careless contributor. The review MUST check at minimum: Does it match the spec? Did it invent APIs, packages, dependencies, data, or behavior? Did it miss a constraint? Is it more complicated than the problem requires?

*Informative:* AI output is confident even when it is wrong. Confidence is a style, not evidence. Law 5 is about *reading* — it happens before the code runs. Law 6 is about *evidence from running it*. Law 7 is about *deciding* between options. A change needs all three, in that order.

## Law 6: Prove It. Don't Trust It. (Normative)

Output MUST be verified by evidence before it is relied on: tests run, edge cases exercised, behavior observed. "It looks right" MUST NOT be accepted as verification. Verification SHOULD include at least one case designed to make the output fail, not only cases designed to make it pass.

The evidence MUST fit the claim. Where behavior is deterministic, verification SHOULD be deterministic: the same test, run twice, gives the same result. Where the system itself is probabilistic — an AI feature, a model-backed endpoint — verification MUST use the strongest evidence that exists for such systems: repeated trials, stated pass thresholds, and evaluation suites run before and after the change. "The system is probabilistic" is never a reason to skip verification; it is a reason to verify statistically instead of once.

*Informative:* Trust in this standard is earned per change, by proof, never granted to the tool in general.

## Law 7: Challenge the First Answer. (Normative)

For any decision that matters, the engineer MUST challenge the AI tool's first answer before accepting it: asking for an alternative and its trade-offs, where the answer could fail, and what it assumed that was never stated. Engineers MUST NOT treat the first plausible answer as the considered one.

*Informative:* The first answer is the average answer. Engineering judgment lives in the second and third questions. Law 7 is not about correctness — Laws 5 and 6 establish whether an answer *works*. Law 7 is about whether it is the *right* answer: its costs, its alternatives, and what it quietly assumed.

## Law 8: Debug with Evidence. (Normative)

When something fails, the engineer MUST form a hypothesis before re-prompting ("I think X, because Y") and MUST give the AI tool the real evidence: the actual error, the actual code, the actual conditions. Engineers MUST NOT debug by blind, repeated re-prompting with no new information.

*Informative:* An AI tool given evidence is a debugging partner. An AI tool given guesses returns better-dressed guesses.

## Law 9: Teach the AI. Learn from It. (Normative)

The engineer SHOULD improve the AI tool's work deliberately: better context, concrete examples, explicit constraints, and corrections when it errs. The engineer SHOULD also use the tool for their own growth: asking it to quiz them, explain differently, or review code they wrote themselves. Engineers MUST NOT let AI use atrophy the skills Laws 1 through 8 depend on.

*Informative:* This is the symbiosis clause. The engineer makes the AI better at this problem; the AI makes the engineer better at the craft. If either direction stops, the relationship has failed.

## Law 10: No Secrets. No Shortcuts. Sign Your Work. (Normative)

Law 10 carries three distinct duties. They share one root — an honest record of how the work was made — and they are stated separately so each can be practiced and checked on its own.

**(a) Secrets and data.** Engineers MUST NOT place secrets, credentials, or private data into prompts or tools not approved to receive them.

**(b) Provenance and attribution.** Engineers MUST NOT present AI output as solely their own work where disclosure is expected, and MUST be able to state what the AI contributed and what they verified themselves.

**(c) Knowing when not to use it.** Engineers MUST know when not to use AI at all, including where policy, law, safety, or the learning goal forbids it, and MUST NOT use it there.

*Informative:* Signing your work means your name stands behind the result and your account of how it was made is honest. Both halves matter. Where AI output affects people — recommendations, rankings, generated text presented as fact — duty (b) extends to the output itself: the engineer SHOULD check it for material errors and bias before it ships, for the same reason they check code. Vetting third-party packages an AI tool proposes is not part of this law; it is part of review under Law 5, whose checklist covers invented packages and dependencies.

---

---

## Annex A: Applications (Informative)

The same laws, applied in two settings. This annex states no requirements; it shows what the normative text demands in practice. It is the text presented in the charter at mdlivingston.com, reconciled with this document.

**Law 1 — Human Ownership.** *In production:* You own every line merged under your name. "The model generated it" is never an acceptable post-mortem root cause. *In K–12:* Students act as the lead architect from day one — defending their design choices and treating AI as an assistant, not an autopilot.

**Law 2 — Comprehension.** *In production:* Uncomprehended code is unmaintainable debt; if you cannot trace how state moves through a system, you cannot safely change it. *In K–12:* Explain-Back Checks replace passive copy-pasting — learners trace inputs, outputs, and state changes before they run the code.

**Law 3 — Prior Specification.** *In production:* Ambiguous prompts produce brittle abstractions; a clear interface, data contract, or mini-spec first constrains generation to a design that can be tested. *In K–12:* Students sketch the logic, define inputs and outputs, and set test criteria before they use the AI assistant.

**Law 4 — Atomic Increments.** *In production:* Small, single-responsibility diffs keep review load low, isolate regressions, and preserve an audit trail of human decisions. *In K–12:* Learners build one behavior or function at a time, verifying a working checkpoint before adding the next piece.

**Law 5 — Adversarial Review.** *In production:* Language models optimize for plausibility, not truth, and routinely produce subtle logic flaws, non-existent APIs, and plausible-but-false dependencies. Review accordingly. *In K–12:* Students read code statically before pressing Run — flagging assumptions, needless complexity, and mismatches against the spec.

**Law 6 — Empirical Proof.** *In production:* Probabilistic generation requires verification gates before merge: tests, integration checks, linting, and runtime assertions. *In K–12:* Through deliberately fallible AI exercises, students learn that ordinary code runs the same way every time, while a model's answer can change — and can be confidently wrong. Correctness must be proven, not assumed.

**Law 7 — Technical Dissent.** *In production:* Strong engineers evaluate latency, memory, security, and maintainability trade-offs, and make the model defend its reasoning and propose alternatives. *In K–12:* Students record the key moments where challenging the AI's first suggestion led to a simpler or more robust solution.

**Law 8 — Falsifiable Diagnosis.** *In production:* Pasting stack traces blindly leads to symptom masking, deleted assertions, and regressions. Form a hypothesis, test it, then fix the cause. *In K–12:* Learners say "I think X failed because Y; I expect Z" before asking for help, and return to the last known-good state when stuck.

**Law 9 — Bidirectional Leverage.** *In production:* Engineers improve output with structured context, domain examples, and explicit constraints, while using AI as a sparring partner for their own designs. *In K–12:* Students keep build logs of prompt iterations and corrections, and use AI in tutor mode — having it question their logic and expose gaps in their understanding.

**Law 10 — Provenance & Integrity.** *In production:* Never expose credentials, PII, or proprietary code to unauthorized endpoints; validate third-party packages; record provenance in commit messages. *In K–12:* Students learn data privacy hygiene, practice recognizing bias in AI outputs, and build the habit of declaring AI assistance wherever it shaped the work.

## Conformance (Normative)

An individual adopter conforms to this standard when they practice Laws 1 through 10 in their AI-assisted work. The scope notes in Laws 2 and 4 are part of conformance: generated artifacts, third-party internals, and labeled prototypes are treated exactly as those notes describe, and no other exceptions are implied. An organization conforms when its engineering policies, review practices, and training are consistent with these laws. Adoption is declared by adding an entry to ADOPTERS.md through the process in CONTRIBUTING.md. Conformance is self-attested; this standard has no certification body.

## Versioning (Normative)

This standard is versioned with Semantic Versioning. Changes to the normative text of any law require a major version increment. Clarifications, new examples, and informative additions require a minor increment. Corrections of errors that do not change meaning require a patch increment. The process for proposing changes is defined in GOVERNANCE.md and CONTRIBUTING.md.
