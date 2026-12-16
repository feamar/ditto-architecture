---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
# ADR-0014: Grounded: no rule without a traced test

## Context and Problem Statement

'A defect is a defect in the SSOT' only holds if every rule is tested. A rule without a test can be built wrong and still pass. Tests are generated deterministically from the SSOT through DSLs (ADR-0036), so a rule that is expressed in the DSL has its tests by construction.

## Considered Options

* Show rules without tests on the dashboard only
* A hard gate: every rule in a DSL, with generated tests, before moving forward

## Decision Outcome

Chosen option: "A hard gate: every rule in a DSL, with generated tests, before moving forward", because 'a defect is a defect in the SSOT' only holds if every rule is tested.

* Every SSOT rule MUST be expressed in a DSL from which its tests are generated.
* Agents MUST NOT move forward unless every SSOT rule links to at least one generated test, and every test to the code that passes it.
* Whether the implementation is right is judged by those generated tests. Spec quality is checked before tests are generated (ADR-0037).

### Consequences

* Rules without tests are shown on the dashboard and should always be zero.

### Confirmation

The plan agent refuses to proceed while a rule is not expressed in a DSL or lacks generated tests; the dashboard shows zero rules without tests.

## More Information

Related: [ADR-0002](0002-every-ssot-commit-passes-a-valid-spec-check.md), [ADR-0033](0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md), [ADR-0036](0036-tests-are-generated-deterministically-from-the-ssot.md), [ADR-0037](0037-ssot-health-is-checked-before-tests-are-generated.md)
