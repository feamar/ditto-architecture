---
status: proposed
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0027-canary-and-rollback-triggers.md) · **English**

# ADR-0027: Canary and rollback triggers

## Context and Problem Statement

Standard DevOps: release to a few, watch closely, switch back in one move.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* Canary and blue/green are the end state. A project MAY still decide on a one-time cutover; how the two are reconciled is open.
* Power users are told about changes before they go live.
* A technical metric past its threshold, or a bug reported by a power user, MUST switch the load balancer back to blue.
* A reported bug MUST also trigger a data integrity check and go back to the SSOT as a defect.
* The thresholds are to be decided.

### Consequences

* Open: thresholds.

### Confirmation

To be decided together with the decision.

## More Information

Related: [ADR-0028](0028-data-integrity-after-a-rollback.md), [ADR-0033](0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md)
