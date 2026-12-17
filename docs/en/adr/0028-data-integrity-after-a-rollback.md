---
status: proposed
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0028-data-integrity-after-a-rollback.md) · **English**

# ADR-0028: Data integrity after a rollback

## Context and Problem Statement

Data written by green during a failed canary may need repair. UWV's systems document rather than pay out instantly, so this is not urgent.

## Considered Options

* Additive-only schema changes and tagged writes, designed now
* Fit standard DevOps mitigation strategies in later

## Decision Outcome

Chosen option: "Fit standard DevOps mitigation strategies in later", because UWV's systems document rather than pay out instantly, so consequences flow slowly and attention is better spent elsewhere now.

* To be filled in later from standard DevOps mitigation strategies.

### Confirmation

To be decided together with the decision.

## More Information

Deferred: a placeholder to be filled in later.

Related: [ADR-0027](0027-canary-and-rollback-triggers.md)
