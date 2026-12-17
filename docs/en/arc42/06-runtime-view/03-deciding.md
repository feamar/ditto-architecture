[Nederlands](../../../nl/arc42/06-runtime-view/03-deciding.md) · **English**

# Deciding

Settle anything that needs a decision quickly, on clear authority.

## Contract

**Comes in**

- Differences, production defects, AI-filled gaps, unclear law.

**Goes out**

- A ledger entry with its authority and status.
- An SSOT update and a backlog item.

**Must be true afterwards**

- Authority follows [ADR-0004](../../adr/0004-authority-order.md).
- Decisions take hours, at most one or two days.
- Silence leaves the legacy behaviour in place, logged as defaulted.
- Unclear law and legal risk are never decided by agents.
- Every open question carries its level (large, medium, small), its state and who needs the answer.

## Who

Trained domain experts and policy people (the committee); mandated technical experts; a board member for legal risk; later, impact assessors of the organisation.

## AI use

AI MUST NOT decide. AI MAY prepare questions and summarise comments; people decide. Within this, the organisation chooses which AI, if any, is used ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).

## Current methods (pluggable)

- An open wiki where trained experts log in and answer questions online, as comments. The dashboard lives in the same wiki.
- Onboarding and collaboration sessions with decision sheets and small review blocks, before experts decide on their own.

## Decisions

[ADR-0004](../../adr/0004-authority-order.md), [ADR-0005](../../adr/0005-technical-experts-act-only-on-a-committee-mandate.md), [ADR-0006](../../adr/0006-the-target-system-implements-policy-not-law.md), [ADR-0007](../../adr/0007-ditto-never-decides-on-unclear-law.md), [ADR-0008](../../adr/0008-legal-risk-escalates-to-a-board-member.md), [ADR-0012](../../adr/0012-decision-timebox-and-the-open-wiki.md), [ADR-0013](../../adr/0013-experts-are-trained-before-deciding-alone.md)
