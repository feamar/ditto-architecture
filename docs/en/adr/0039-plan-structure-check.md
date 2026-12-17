---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0039-plan-structure-check.md) · **English**

# ADR-0039: Plan structure check

## Context and Problem Statement

A plan with missing or circular dependencies, or a behaviour no work package delivers, lets gaps through to the build.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* Before building starts, the plan MUST pass a structure check: no dependency cycles, no dependency on an item that does not exist, and every SSOT behaviour delivered by a work package.

### Consequences

* Strengthens Grounded: a rule is not only tested but also planned.

### Confirmation

The structure check runs before the first work package starts, and its result is on the dashboard.

## More Information

Related: [ADR-0014](0014-grounded-no-rule-without-a-traced-test.md), [ADR-0019](0019-the-plan-enables-parallel-building.md), [ADR-0038](0038-checks-are-independent-and-proven.md)
