---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
# ADR-0014: Grounded: no rule without a traced test

## Context and Problem Statement

'A defect is a defect in the SSOT' only holds if every rule is tested. A rule without a test can be built wrong and still pass.

## Considered Options

* Show rules without tests on the dashboard only
* A hard gate: no moving forward without a traced test

## Decision Outcome

Chosen option: "A hard gate: no moving forward without a traced test", because 'a defect is a defect in the SSOT' only holds if every rule is tested.

* Agents MUST NOT move forward unless every SSOT rule links to at least one test, and every test to the code that passes it.
* A hardening agent MUST check that every rule is implemented and that the implementation makes sense (ADR-0016).

### Consequences

* Rules without tests are shown on the dashboard and should always be zero.

### Confirmation

The plan agent refuses to proceed while a rule lacks a test; the dashboard shows zero rules without tests.

## More Information

Related: [ADR-0002](0002-every-ssot-commit-passes-a-valid-spec-check.md), [ADR-0016](0016-what-makes-sense-means-for-the-hardening-agent.md), [ADR-0033](0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md)
