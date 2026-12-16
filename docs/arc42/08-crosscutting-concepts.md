# 8. Crosscutting concepts

## The ledger
Every rule traces to an authoritative source. Each entry is decided, defaulted or AI-filled, and is superseded, never overwritten. Mandates and sign-offs are entries too. [ADR-0009](../adr/0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0010](../adr/0010-ledger-entries-are-superseded-never-overwritten.md)

## Authority
Committee first, mandated technical experts second, legacy code as default. Unclear law and legal risk are never decided by agents. [ADR-0004](../adr/0004-authority-order.md) to [ADR-0008](../adr/0008-legal-risk-escalates-to-a-board-member.md)

## SSOT health checks
Before every SSOT commit, and so before any test is generated: no contradictions, no ambiguity, every term in the glossary, no open foot guns. Bad spec leads to bad tests, so quality is checked on the spec, not on the code. [ADR-0002](../adr/0002-every-ssot-commit-passes-a-valid-spec-check.md), [ADR-0037](../adr/0037-ssot-health-is-checked-before-tests-are-generated.md)

## Grounded and deterministic tests
Every rule is expressed in a DSL; tests are generated from it deterministically, so every test traces to its rule by construction. [ADR-0014](../adr/0014-grounded-no-rule-without-a-traced-test.md), [ADR-0036](../adr/0036-tests-are-generated-deterministically-from-the-ssot.md)

## Human in the loop
AI suggests; people verify designs and the parallel split. Their sign-off is recorded. [ADR-0020](../adr/0020-parallel-split-ai-suggests-a-person-verifies.md)

## Contracts, not methods
Each lifecycle step has a fixed contract; methods are pluggable. [ADR-0030](../adr/0030-ditto-is-descriptive-not-prescriptive.md)

## Transparency
Everything measurable is published on the dashboard. [ADR-0034](../adr/0034-transparency-dashboard.md)

## Dogfooding
This repository follows the same rules as an SSOT. [ADR-0032](../adr/0032-github-is-the-communication-layer.md)
