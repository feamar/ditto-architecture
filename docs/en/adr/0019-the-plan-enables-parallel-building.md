---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0019-the-plan-enables-parallel-building.md) · **English**

# ADR-0019: The plan enables parallel building

## Context and Problem Statement

Not every part of the Target System has to be built one after another.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* The plan comes before the technical design and MUST split the work into work packages, marking which are independent, so different agents can build them in parallel.
* Each work package then goes through: precise requirements as scenarios (ADR-0036), an HLD, an LLD per work unit, and only then building.

### Consequences

* Build time drops; the safety of the split is covered by ADR-0020.

### Confirmation

The plan marks every part as independent or dependent.

## More Information

Related: [ADR-0020](0020-parallel-split-ai-suggests-a-person-verifies.md), [ADR-0021](0021-plan-agent-instructions-on-parallel-pitfalls.md)
