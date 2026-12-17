---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0010-ledger-entries-are-superseded-never-overwritten.md) · **English**

# ADR-0010: Ledger entries are superseded, never overwritten

## Context and Problem Statement

Decisions change, for example when law changes. Overwriting them would hide what the Target System did before and why.

## Considered Options

* Overwrite old decisions
* Supersede, keeping both visible

## Decision Outcome

Chosen option: "Supersede, keeping both visible", because anyone must be able to see what the Target System did then and why it changed.

* A new decision MUST supersede the old one with a reference and a reason. Both MUST stay visible.

### Consequences

* Anyone can see what the Target System did at any time and why it changed.

### Confirmation

The ledger is append-only; its history shows every superseded entry.

## More Information

Related: [ADR-0004](0004-authority-order.md), [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md)
