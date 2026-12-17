[Nederlands](../../../nl/arc42/06-runtime-view/06-plan.md) · **English**

# Plan

Split the work into work packages, before any technical design.

## Contract

**Comes in**

- A functional design that passed its gate.

**Goes out**

- Work packages, each marked independent or dependent.

**Must be true afterwards**

- The plan passes the structure check: no dependency cycles, no missing dependencies, every behaviour delivered by a work package.
- A person verifies the parallel split, recorded in the ledger.

## Who

A plan agent; a person verifies.

## AI use

AI MAY propose the work packages. A person verifies the parallel split. Within this, the organisation chooses which AI, if any, is used ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).

## Current methods (pluggable)

- Work packages that independent build agents can take in parallel.

## Still open

- Instructions for the plan agent on parallel pitfalls ([ADR-0021](../../adr/0021-plan-agent-instructions-on-parallel-pitfalls.md)).

## Decisions

[ADR-0019](../../adr/0019-the-plan-enables-parallel-building.md), [ADR-0020](../../adr/0020-parallel-split-ai-suggests-a-person-verifies.md), [ADR-0021](../../adr/0021-plan-agent-instructions-on-parallel-pitfalls.md), [ADR-0039](../../adr/0039-plan-structure-check.md)
