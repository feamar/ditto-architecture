---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0034-transparency-dashboard.md) · **English**

# ADR-0034: Transparency dashboard

## Context and Problem Statement

Teams should want transparency themselves and show government how to handle it.

## Considered Options

* Show infrastructure lead times on each project dashboard
* Keep them on the organisation's dashboard

## Decision Outcome

Chosen option: "Keep them on the organisation's dashboard", because infrastructure is set up once and is not repeated per project.

* Each project MUST publish, on its open wiki: process metrics (DORA, lead time, MTTR, MTTD), a difference burn-down, ledger health (decided, defaulted, AI-filled, time to decide), AI credit use, rules without tests, and open legal risks.
* Infrastructure and hardware lead times belong on the organisation's dashboard.

### Consequences

* The full metric set is open.

### Confirmation

Each project has a dashboard showing the listed metrics.

## More Information

Related: [ADR-0012](0012-decision-timebox-and-the-open-wiki.md), [ADR-0029](0029-three-layers.md)
