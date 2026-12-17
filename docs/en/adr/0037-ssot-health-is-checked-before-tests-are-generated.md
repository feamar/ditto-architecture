---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0037-ssot-health-is-checked-before-tests-are-generated.md) · **English**

# ADR-0037: SSOT health is checked before tests are generated

## Context and Problem Statement

Agents write the tests from the SSOT (ADR-0036), so a flaw in the spec becomes a flaw in the tests. Bad spec leads to bad tests. That is preventable by checking the SSOT's health before a change is merged, instead of reviewing the code afterwards for whether it makes sense.

## Considered Options

* A hardening agent reviews the code afterwards for whether it makes sense
* Health checks on the SSOT before merge; tests only from a merged SSOT

## Decision Outcome

Chosen option: "Health checks on the SSOT before merge; tests only from a merged SSOT", because bad spec leads to bad tests, and checking the spec first prevents that.

* Every pull request that changes the SSOT MUST pass the SSOT health checks in CI, together with a review by a fresh session (ADR-0038), before it is merged:
  * Valid spec (ADR-0002): no contradictions, no ambiguity, every term in the glossary, no unresolved foot guns.
  * No forbidden words: for each term the glossary names the words not to use for it, and keeps a list of retired terms. Neither MAY appear in the SSOT.
  * Complete rules: every rule MUST state its normal case, its failure cases and its edge cases, so the scenarios written from it cover all three.
  * Nothing undecided written as settled: every rule MUST have a ledger status. Anything undecided MUST be an open question in the open wiki, with its level (large: could change the architecture; medium: changes behaviour; small: an implementation detail), its state, and who needs the answer.
  * No hidden assumptions: every belief the SSOT depends on that nobody chose MUST be recorded with what would prove it wrong, how that would be detected, how much breaks if it is wrong, and a fallback. Risky assumptions are resolved at the functional design gate (ADR-0041), not in every pull request.
  * Foot guns anchored and dated: every foot gun MUST name where it lives and when it was last verified.
  * Every rule names its source: a rule extracted from a legacy system MUST cite the place in the legacy code it came from; a greenfield rule MUST cite the decision, prototype or AI-fill it came from.
* Agents MUST only write scenarios from a merged SSOT, so tests are only ever written from a spec that passed its health checks.
* Quality is checked on the spec, not on the code: code is judged by the tests. How checks are run is set in ADR-0038.

### Consequences

* ADR-0016 (a 'makes sense' review of the implementation) is superseded: the question moves upstream to the SSOT.

### Confirmation

Each health check reports separately; every scenario records the SSOT version it was written from, and that version must have passed its health checks.

## More Information

Related: [ADR-0002](0002-every-ssot-change-passes-a-valid-spec-check.md), [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0016](superseded/0016-what-makes-sense-means-for-the-hardening-agent.md), [ADR-0036](0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md), [ADR-0038](0038-checks-are-independent-and-proven.md)
