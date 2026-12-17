---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0035-difference-analysis.md) · **English**

# ADR-0035: Difference analysis

## Context and Problem Statement

Legacy code often differs from its functional spec.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* Extracted behaviour MUST be compared with whatever else is authoritative: the functional spec, the law, or both.
* Every difference MUST be decided or defaulted, and the ledger says which.

### Confirmation

Every item on the difference list has a ledger entry with a status.

## More Information

Related: [ADR-0003](0003-accountability-instead-of-proof.md), [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0012](0012-decision-timebox-and-the-open-wiki.md)
