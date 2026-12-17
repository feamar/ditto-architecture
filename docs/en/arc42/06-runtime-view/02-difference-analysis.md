[Nederlands](../../../nl/arc42/06-runtime-view/02-difference-analysis.md) · **English**

# Difference analysis

Find where the legacy code behaves differently from what was intended.

## Contract

**Comes in**

- Extracted behaviour.
- The functional spec, if available.
- The law, if applicable.

**Goes out**

- A difference list in the open wiki, one item per mismatch.

**Must be true afterwards**

- Every difference is decided or defaulted, and the ledger says which.

## Who

Technical experts who know the legacy system in production; domain experts.

## AI use

AI MAY find and describe differences. People decide them. Within this, the organisation chooses which AI, if any, is used ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).

## Current methods (pluggable)

- Comparison of code against spec and law, whichever exist.

## Decisions

[ADR-0009](../../adr/0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0035](../../adr/0035-difference-analysis.md)
