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

## Current methods (pluggable)

- Legacy: the McHarnas reverse-engineering harness.
- Greenfield: an idea framework refined by rapid prototypes.

## Decisions

[ADR-0001](../../adr/0001-ssot-is-the-hub.md), [ADR-0011](../../adr/0011-greenfield-ai-fills-gaps-iterate.md), [ADR-0035](../../adr/0035-difference-analysis.md)
