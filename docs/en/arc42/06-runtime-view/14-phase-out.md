[Nederlands](../../../nl/arc42/06-runtime-view/14-phase-out.md) · **English**

# Phase out the legacy system

Switch the replaced system off without losing what it did or why.

## Contract

**Comes in**

- A go/no-go decision to phase out.
- The legacy system, its data and its users.

**Goes out**

- A switched-off legacy system.
- An archive of its data, its code and the extracted behaviour.

**Must be true afterwards**

- Users are informed before the legacy system is switched off.
- Data, code and extracted behaviour are archived, so past decisions stay traceable.
- The phase-out is recorded in the ledger.

## Who

The people who take the go/no-go decision; technical experts.

## AI use

AI MUST NOT decide to phase out. People do. Within this, the organisation chooses which AI, if any, is used ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).

## Current methods (pluggable)

- Archiving and decommissioning according to the organisation's own procedures.

## Still open

- Retention periods, and how archived data stays readable ([ADR-0042](../../adr/0042-phasing-out-the-legacy-system.md)).

## Decisions

[ADR-0041](../../adr/0041-go-no-go-gates.md), [ADR-0042](../../adr/0042-phasing-out-the-legacy-system.md)
