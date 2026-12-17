---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0011-greenfield-ai-fills-gaps-iterate.md) · **English**

# ADR-0011: Greenfield: AI fills gaps, iterate

## Context and Problem Statement

In greenfield there is no legacy code to default to. Rapid prototypes resolve questions for users faster than seeking consensus up front.

## Considered Options

* The last agreed version of the idea stands
* AI fills the gap and marks it AI-filled

## Decision Outcome

Chosen option: "AI fills the gap and marks it AI-filled", because rapid prototyping resolves issues for users faster than seeking consensus up front.

* In greenfield, a gap with no decision MAY be filled by AI and MUST be marked AI-filled.
* Ditto iterates towards the right product rather than aiming to be right the first time; the aim is to de-risk.
* Legal-risk items still escalate (ADR-0008).

### Consequences

* Ditto does not fail without legacy code; it starts from the idea and grows more precise.

### Confirmation

AI-filled entries are counted on the dashboard and reviewed in each prototype round.

## More Information

Related: [ADR-0008](0008-legal-risk-escalates-to-a-board-member.md), [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md)
