---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0009-decided-defaulted-and-ai-filled-are-recorded-apart.md) · **English**

# ADR-0009: Decided, defaulted and AI-filled are recorded apart

## Context and Problem Statement

If silence is recorded as agreement, a reviewer cannot tell which behaviour anyone actually chose.

## Considered Options

* Silence counts as agreement
* Decided, defaulted and AI-filled are recorded apart

## Decision Outcome

Chosen option: "Decided, defaulted and AI-filled are recorded apart", because reviewers must be able to see which behaviour no person chose.

* Every ledger entry MUST carry one status: decided (a mandated body chose it), defaulted (nobody chose; the legacy code stands) or AI-filled (a greenfield gap filled by AI).
* A defaulted or AI-filled entry MUST NOT be recorded as decided.

### Consequences

* Reviewers can see exactly which behaviour no person chose.

### Confirmation

Every ledger entry has exactly one status; the dashboard counts entries per status.

## More Information

Related: [ADR-0003](0003-accountability-instead-of-proof.md), [ADR-0011](0011-greenfield-ai-fills-gaps-iterate.md), [ADR-0012](0012-decision-timebox-and-the-open-wiki.md)
