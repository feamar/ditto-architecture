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

Technical experts who know the system in production; domain experts.

## Current methods (pluggable)

- Comparison of code against spec and law, whichever exist.

## Decisions

[ADR-0009](../../adr/0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0035](../../adr/0035-difference-analysis.md)
