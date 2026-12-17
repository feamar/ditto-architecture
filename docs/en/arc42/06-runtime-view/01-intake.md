[Nederlands](../../../nl/arc42/06-runtime-view/01-intake.md) · **English**

# Intake

Turn a legacy system or a greenfield idea into a first draft of the SSOT.

## Contract

**Comes in**

- Legacy: source code and whatever spec and documentation exist.
- Greenfield: an idea and its users.

**Goes out**

- A draft SSOT.
- Legacy: extracted behaviour for the difference analysis.

**Must be true afterwards**

- Every extracted rule cites the place in the legacy code it came from.
- Every greenfield rule cites the decision, prototype or AI-fill it came from; gaps are marked AI-filled.

## Who

Reverse-engineering harness team (McKinsey with engineers and business experts); for greenfield, users reacting to prototypes.

## AI use

AI MAY extract behaviour and draft the SSOT. Every extracted rule cites its source. Within this, the organisation chooses which AI, if any, is used ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).

## Current methods (pluggable)

- Legacy: an extraction harness that reverse-engineers the legacy code.
- Greenfield: an idea framework refined by rapid prototypes.

## Decisions

[ADR-0001](../../adr/0001-ssot-is-the-hub.md), [ADR-0011](../../adr/0011-greenfield-ai-fills-gaps-iterate.md), [ADR-0035](../../adr/0035-difference-analysis.md)
