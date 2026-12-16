---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
# ADR-0036: Tests are generated deterministically from the SSOT

## Context and Problem Statement

Tests written by AI agents would need their own checking, and the same SSOT could yield different tests on different runs. An earlier description in this architecture said agents write the tests; that was a misrecording.

## Considered Options

* Agents write tests from the SSOT
* A deterministic generator turns DSL rules into tests

## Decision Outcome

Chosen option: "A deterministic generator turns DSL rules into tests", because the same SSOT always yields the same tests, and every test traces to its rule by construction.

* SSOT rules MUST be expressed in DSLs.
* Tests MUST be generated from those DSLs by a deterministic process. No agent writes or edits tests.
* The same SSOT MUST always yield the same tests.

### Consequences

* Every test traces to its rule by construction, and test quality does not depend on an AI. Hardening (fuzzing, mutation testing) still applies (ADR-0017).

### Confirmation

Regenerating tests from an unchanged SSOT produces identical tests; test files carry the rule they were generated from.

## More Information

Related: [ADR-0002](0002-every-ssot-commit-passes-a-valid-spec-check.md), [ADR-0014](0014-grounded-no-rule-without-a-traced-test.md), [ADR-0017](0017-hardening-depth-versus-iteration-time.md)
