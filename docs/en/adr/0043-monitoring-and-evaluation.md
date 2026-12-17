---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0043-monitoring-and-evaluation.md) · **English**

# ADR-0043: Monitoring and evaluation

## Context and Problem Statement

Going live is not the end: the Target System and the AI used to build and maintain it must be watched, and the result judged against what it was for.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* In production, the Target System MUST be logged and monitored, and reported on through the dashboard (ADR-0034).
* The use of AI agents MUST be logged and watched for misuse.
* After each release, the result MUST be evaluated against the business goal and the quality goals, not only against the legacy system.
* Every evaluation MUST be recorded in the ledger and feeds the change-or-phase-out gate (ADR-0041).

### Consequences

* How misuse of agents is detected is still open.

### Confirmation

The dashboard shows production monitoring and agent use; each release has an evaluation entry in the ledger.

## More Information

Related: [ADR-0027](0027-canary-and-rollback-triggers.md), [ADR-0034](0034-transparency-dashboard.md), [ADR-0041](0041-go-no-go-gates.md)
