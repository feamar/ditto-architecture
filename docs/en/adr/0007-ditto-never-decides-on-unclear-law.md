---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0007-ditto-never-decides-on-unclear-law.md) · **English**

# ADR-0007: Ditto never decides on unclear law

## Context and Problem Statement

An agent that guesses what unclear law means makes a policy decision nobody authorised.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* When law is unclear, agents MUST NOT decide. The question MUST be escalated to the committee and logged in the ledger.

### Consequences

* Unclear law becomes visible instead of being quietly resolved in code.

### Confirmation

The escalation log shows every unclear-law question; no ledger entry on unclear law lacks committee authority.

## More Information

Related: [ADR-0006](0006-the-target-system-implements-policy-not-law.md), [ADR-0008](0008-legal-risk-escalates-to-a-board-member.md)
