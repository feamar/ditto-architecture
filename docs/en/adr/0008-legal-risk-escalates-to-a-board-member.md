---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0008-legal-risk-escalates-to-a-board-member.md) · **English**

# ADR-0008: Legal risk escalates to a board member

## Context and Problem Statement

Some decisions carry legal risk that only someone with board-level accountability can accept. These initiatives need board support in any case.

## Considered Options

* The committee decides on legal risk
* A board member decides, possibly delegated to a cluster leader

## Decision Outcome

Chosen option: "A board member decides, possibly delegated to a cluster leader", because these initiatives need board support anyway, and legal risk needs a named, accountable person.

* Items with legal risk MUST appear on the dashboard and escalate to a board member, who MAY delegate to a cluster leader.
* Legal-risk items MUST NOT default to the legacy behaviour.
* This applies to greenfield projects too.

### Consequences

* Every accepted legal risk has a named, accountable person behind it.

### Confirmation

The dashboard lists open legal risks; no legal-risk entry has the status defaulted.

## More Information

Related: [ADR-0007](0007-ditto-never-decides-on-unclear-law.md), [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0012](0012-decision-timebox-and-the-open-wiki.md)
