---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0030-ditto-is-descriptive-not-prescriptive.md) · **English**

# ADR-0030: Ditto is descriptive, not prescriptive

## Context and Problem Statement

Others are doing useful work on similar problems, and technology and insight keep advancing.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* Each lifecycle step is defined by a contract: what comes in, what goes out, and what must be true afterwards.
* Any best-of-breed approach that meets the contract MAY plug in.
* The checks on every SSOT change (ledger, valid spec, Grounded) are contracts, not methods.

### Consequences

* Reviewers get fixed guarantees while the techniques underneath can change.

### Confirmation

Every step document states its contract separately from its current methods.

## More Information

Related: [ADR-0002](0002-every-ssot-change-passes-a-valid-spec-check.md), [ADR-0014](0014-grounded-no-rule-without-a-traced-test.md), [ADR-0033](0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md)
