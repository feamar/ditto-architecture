---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0004-authority-order.md) · **English**

# ADR-0004: Authority order

## Context and Problem Statement

Several sources can say how the Target System should behave: the legacy code, technical experts, domain experts and policy makers, and the law. When they disagree, Ditto needs a fixed order.

## Considered Options

* Law at the top of the order
* Newest source wins, whatever its level
* Fixed order: committee, mandated technical experts, legacy code

## Decision Outcome

Chosen option: "Fixed order: committee, mandated technical experts, legacy code", because the Target System implements policy, not law, and date only breaks ties within a level.

* The committee of domain experts and policy people decides first.
* Technical experts decide second, and only with a committee mandate (ADR-0005).
* The extracted legacy code is the default when nobody decides.
* An authoritative source MAY revisit its own decisions, for example when law changes.
* Legal risk goes to a board member (ADR-0008).
* This order is the end state. In the first projects, the extracted legacy code leads: the committee decides only on dead code, gaps and catalogue values. Expert judgement gets more weight as projects mature (ADR-0047).

### Consequences

* Nobody takes authority; it is always handed down. Date only matters within the same level.

### Confirmation

A ledger audit shows that every decision's authority matches the order.

## More Information

Related: [ADR-0005](0005-technical-experts-act-only-on-a-committee-mandate.md), [ADR-0006](0006-the-target-system-implements-policy-not-law.md), [ADR-0008](0008-legal-risk-escalates-to-a-board-member.md), [ADR-0010](0010-ledger-entries-are-superseded-never-overwritten.md), [ADR-0047](0047-experts-validate-every-delivered-item.md)
