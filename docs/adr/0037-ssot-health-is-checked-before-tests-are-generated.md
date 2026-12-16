---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
# ADR-0037: SSOT health is checked before tests are generated

## Context and Problem Statement

Tests are generated deterministically from the SSOT (ADR-0036), so a flaw in the spec becomes a flaw in the tests, faithfully. Bad spec leads to bad tests. That is preventable by checking the SSOT's health before a change is committed, instead of reviewing the code afterwards for whether it makes sense.

## Considered Options

* A hardening agent reviews the code afterwards for whether it makes sense
* Health checks on the SSOT before commit; tests only from a committed SSOT

## Decision Outcome

Chosen option: "Health checks on the SSOT before commit; tests only from a committed SSOT", because bad spec leads to bad tests, and checking the spec first prevents that.

* Every SSOT change MUST pass the SSOT health checks before it is committed:
  * Valid spec (ADR-0002): no contradictions, no ambiguity, every term in the glossary, no unresolved foot guns.
  * No forbidden words: for each term the glossary names the words not to use for it, and keeps a list of retired terms. Neither MAY appear in the SSOT.
  * Complete rules: every rule MUST state its normal case, its failure cases and its edge cases, all in the DSL, so the generated tests cover all three.
  * Nothing undecided written as settled: every rule MUST have a ledger status. Anything undecided MUST be an open question in the open wiki, with its level (large: could change the architecture; medium: changes behaviour; small: an implementation detail), its state, and who needs the answer.
  * No hidden assumptions: every belief the SSOT depends on that nobody chose MUST be recorded with what would prove it wrong, how that would be detected, how much breaks if it is wrong, and a fallback. A high-fragility assumption MUST get a proof of concept, or a decision that makes it not matter, before anything is built on it.
  * Foot guns anchored and dated: every foot gun MUST name where it lives and when it was last verified.
  * Every rule names its source: a rule extracted from a legacy system MUST cite the place in the legacy code it came from; a greenfield rule MUST cite the decision, prototype or AI-fill it came from.
* The test generator MUST only read a committed SSOT, so tests are only ever generated from a spec that passed its health checks.
* Quality is checked on the spec, not on the code: code is judged by the generated tests. How checks are run is set in ADR-0038.

### Consequences

* ADR-0016 (a 'makes sense' review of the implementation) is superseded: the question moves upstream to the SSOT.

### Confirmation

Each health check reports separately; the test generator refuses an SSOT version that has not passed its health checks; every generated test records the SSOT commit it came from.

## More Information

Related: [ADR-0002](0002-every-ssot-commit-passes-a-valid-spec-check.md), [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0016](0016-what-makes-sense-means-for-the-hardening-agent.md), [ADR-0036](0036-tests-are-generated-deterministically-from-the-ssot.md), [ADR-0038](0038-checks-are-independent-and-proven.md)
