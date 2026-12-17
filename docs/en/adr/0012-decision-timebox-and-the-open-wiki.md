---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0012-decision-timebox-and-the-open-wiki.md) · **English**

# ADR-0012: Decision timebox and the open wiki

## Context and Problem Statement

With AI writing the code, decisions become the bottleneck. Slow decisions leave teams idle and are wrongly blamed on IT.

## Considered Options

* A two-week timebox with escalation
* Hours in an open wiki, one or two days at most

## Decision Outcome

Chosen option: "Hours in an open wiki, one or two days at most", because coding is now faster than deciding, and the open wiki fits how experts work.

* Issues that need a decision MUST be posted in an open wiki where trained domain experts log in and answer questions online, as comments, in spare minutes. The dashboard (ADR-0034) lives in the same wiki.
* Consensus becomes a mandate, the SSOT is updated, and the change goes on the backlog.
* The target is hours; the limit is one or two days.
* When no decision is made in time, the legacy behaviour stands and MUST be logged as defaulted.

### Consequences

* Decision speed is measured on the dashboard.

### Confirmation

The dashboard shows time to decide and flags items open longer than two days.

## More Information

Related: [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0013](0013-experts-are-trained-before-deciding-alone.md), [ADR-0034](0034-transparency-dashboard.md)
