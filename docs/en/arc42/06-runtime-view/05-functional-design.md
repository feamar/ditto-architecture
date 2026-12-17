[Nederlands](../../../nl/arc42/06-runtime-view/05-functional-design.md) · **English**

# Functional design

Walk every behaviour through the parts of the Target System, and close the design with the most important gate.

## Contract

**Comes in**

- A merged SSOT that passed its health checks.

**Goes out**

- A functional design (architecture) through which every behaviour is walked.
- A go/no-go decision: functional design complete.

**Must be true afterwards**

- The functional design is reviewed independently.
- Every risky assumption has a proof of concept, a decision that makes it not matter, or an accepted risk.
- The decisions it rests on are confirmed in the ledger.
- Named people decide the gate.

## Who

Agents draft; an independent reviewer checks; named, mandated people decide the gate.

## AI use

AI MAY draft the functional design. People review it and decide the gate. Within this, the organisation chooses which AI, if any, is used ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).

## Current methods (pluggable)

- An architecture document derived from RUP's Software Architecture Document.
- Proofs of concept for risky assumptions.

## Decisions

[ADR-0037](../../adr/0037-ssot-health-is-checked-before-tests-are-generated.md), [ADR-0041](../../adr/0041-go-no-go-gates.md), [ADR-0046](../../adr/0046-the-ssot-s-document-set.md)
