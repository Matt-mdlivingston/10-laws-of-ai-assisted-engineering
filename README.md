# The 10 Laws of AI-Assisted Engineering

An open standard for engineers who use AI as a tool, and stay engineers while they do it.

**You lead. AI follows.**

AI coding tools multiply output. They do not multiply judgment, and they do not transfer responsibility. These 10 laws define the working relationship: the human decides, directs, challenges, and verifies; the AI accelerates. Each makes the other better. Neither replaces the other.

## The 10 Laws

1. **You Lead. AI Follows.** You decide what gets built and whether it is good enough. If it breaks, it is your code now.
2. **If You Can't Explain It, You Don't Own It.** Never ship code you cannot explain line by line, in your own words.
3. **Spec First. Prompt Second.** Problem, inputs, outputs, edge cases, before you prompt.
4. **Small Pieces. Test Each One.** One small, testable piece at a time. No monolithic AI dumps.
5. **Read It Like a Reviewer.** AI is confident even when it is wrong. Review every line like a pull request.
6. **Prove It. Don't Trust It.** "It looks right" is not a test. Get evidence, including a case designed to fail.
7. **Challenge the First Answer.** Ask for another way, the trade-off, where it fails, what it assumed.
8. **Debug with Evidence.** Hypothesis first, then show the AI the real error and the real code.
9. **Teach the AI. Learn from It.** Better context, examples, and corrections flow down. Quizzing, explanation, and review flow back up.
10. **No Secrets. No Shortcuts. Sign Your Work.** No private data in prompts, no claiming AI work as solely yours, and know when not to use it at all.

The full normative text, with RFC 2119 requirement language and conformance rules, is in [SPEC.md](SPEC.md). SPEC.md is the authoritative text of the standard (currently v1.1.0); the charter presentation at mdlivingston.com and other renderings are informative, and SPEC.md governs where they differ.

## Adopt it

1. Read [SPEC.md](SPEC.md).
2. Practice the laws in your AI-assisted work, or align your team's review and training practices with them.
3. Add yourself or your organization to [ADOPTERS.md](ADOPTERS.md) with a pull request, following [CONTRIBUTING.md](CONTRIBUTING.md).

## Contribute

This standard improves through a lightweight RFC process. Clarifications, edge cases, and adoption guides from other fields are welcome. Amendments to the laws themselves require the fuller proposal process. See [CONTRIBUTING.md](CONTRIBUTING.md) and [GOVERNANCE.md](GOVERNANCE.md).

## Implementations and teaching materials

- **Ignite**, by Livingston Labs: a learning platform whose first lesson, Lesson 0 "You Lead, AI Follows," teaches these laws to young engineers, and whose AI copilot is deliberately fallible so students practice Laws 5 through 8 on it.
- A younger-students version of the laws (ages 6 to 9) is in [examples/younger-kids-version.md](examples/younger-kids-version.md).

## License

The text of this standard is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0). See [LICENSE](LICENSE). Share it, translate it, teach it, with attribution.

## Steward

Founded and stewarded by Matt Livingston, Livingston Labs. Governance: [GOVERNANCE.md](GOVERNANCE.md). Version history: [CHANGELOG.md](CHANGELOG.md).
