---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md) · **English**

# ADR-0033: A defect in the product is a defect in the SSOT

## Context and Problem Statement

Once tests, design and plan are generated from the SSOT and hardened, a wrong behaviour means the SSOT described it wrongly or incompletely.

## Considered Options

* Fix defects in the code
* Fix defects in the SSOT and regenerate

## Decision Outcome

Chosen option: "Fix defects in the SSOT and regenerate", because generated artifacts must never drift from the SSOT.

* Defects and deviations from expected behaviour MUST be logged, linked from the wiki to the task tracker (ADR-0050), and fixed in the SSOT, not in the code.

### Confirmation

Every defect ticket links to the SSOT change that fixes it.

## More Information

Related: [ADR-0001](0001-ssot-is-the-hub.md), [ADR-0014](0014-grounded-no-rule-without-a-traced-test.md)
