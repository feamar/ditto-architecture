---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0002-every-ssot-change-passes-a-valid-spec-check.md) · **English**

# ADR-0002: Every SSOT change passes a valid-spec check

## Context and Problem Statement

An SSOT that contradicts itself or can be read two ways gives agents room to guess. Earlier drafts called this check 'self-improving'; it does not improve the spec, it refuses changes that make it worse.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* Every pull request that changes the SSOT MUST be checked, before it is merged, for whether it leaves the SSOT free of contradictions and ambiguity, every term defined in the glossary, and no foot gun unresolved.
* A change that fails the check MUST NOT be merged. It goes back to its author or to the open wiki.

### Consequences

* Together with the ledger (authority) and Grounded (traceability), this is one of three checks on every SSOT change.

### Confirmation

CI blocks the merge of a pull request that fails the valid-spec check; the result is recorded with the pull request.

## More Information

Related: [ADR-0001](0001-ssot-is-the-hub.md), [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0014](0014-grounded-no-rule-without-a-traced-test.md)
