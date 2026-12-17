---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0014-grounded-no-rule-without-a-traced-test.md) · **English**

# ADR-0014: Grounded: no rule without a traced test

## Context and Problem Statement

'A defect is a defect in the SSOT' only holds if every rule is tested. A rule without a test can be built wrong and still pass. Agents write each behaviour as tagged scenarios in a DSL (ADR-0036), so the trace from behaviour to test runs through the tag.

## Considered Options

* Show rules without tests on the dashboard only
* A gate before the build agents start
* A check on every pull request, before merge

## Decision Outcome

Chosen option: "A check on every pull request, before merge", because 'a defect is a defect in the SSOT' only holds if every rule is tested.

* Every SSOT behaviour MUST have scenarios in a DSL, tagged with the behaviour's number (ADR-0036).
* Every pull request MUST pass the Grounded check in CI before it is merged: every behaviour it adds or changes links to at least one scenario, and every scenario to the code that passes it.
* Whether the implementation is right is judged by those tests. Spec quality is checked before tests are generated (ADR-0037).

### Consequences

* Rules without tests are shown on the dashboard and should always be zero.

### Confirmation

CI blocks the merge of a pull request while a behaviour it touches has no tagged scenarios; the dashboard shows zero behaviours without scenarios.

## More Information

Related: [ADR-0002](0002-every-ssot-change-passes-a-valid-spec-check.md), [ADR-0033](0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md), [ADR-0036](0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md), [ADR-0037](0037-ssot-health-is-checked-before-tests-are-generated.md)
