---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
# ADR-0002: Every SSOT commit passes a valid-spec check

## Context and Problem Statement

An SSOT that contradicts itself or can be read two ways gives agents room to guess. Earlier drafts called this check 'self-improving'; it does not improve the spec, it refuses changes that make it worse.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* Before every commit to the SSOT, an agent MUST check that the change leaves the SSOT free of contradictions and ambiguity, that every term is defined in the glossary, and that no foot gun is left unresolved.
* A change that fails the check MUST NOT be committed. It goes back to its author or to the open wiki.

### Consequences

* Together with the ledger (authority) and Grounded (traceability), this is one of three checks on every SSOT change.

### Confirmation

Every SSOT commit carries a recorded, passing valid-spec check; a commit hook blocks failing changes.

## More Information

Related: [ADR-0001](0001-ssot-is-the-hub.md), [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0014](0014-grounded-no-rule-without-a-traced-test.md)
