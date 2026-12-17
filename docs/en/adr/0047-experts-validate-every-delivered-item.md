---
status: proposed
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0047-experts-validate-every-delivered-item.md) · **English**

# ADR-0047: Experts validate every delivered item

## Context and Problem Statement

Feedback should not only arrive as defects after a release. Users and domain experts can judge each delivered item, and what they confirm is knowledge the SSOT should hold.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* Every delivered item MUST be validated by users and domain experts.
* Each confirmation or correction MUST be recorded in the ledger and brought back into the SSOT by the agents.
* Over time, expert judgement gets more weight in the SSOT. Until then, the extracted legacy code leads (ADR-0004).

### Consequences

* Gives a second feedback loop next to defects, and the evidence for shifting authority towards experts.

### Confirmation

To be decided together with the decision.

## More Information

Related: [ADR-0004](0004-authority-order.md), [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0034](0034-transparency-dashboard.md), [ADR-0041](0041-go-no-go-gates.md)
