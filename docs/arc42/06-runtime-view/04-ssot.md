# Single source of truth

Hold the intended behaviour in a form domain experts can read and agents can build from.

## Contract

**Comes in**

- Drafts from intake, decided differences, mandated decisions, defects.

**Goes out**

- User flows, background processes, business rules, PRD-level drill-down, a glossary and the ledger.
- Input for tests and technical design.

**Must be true afterwards**

- Every change has a ledger entry (authority).
- Every change passes the SSOT health checks before it is committed (validity), run by a script or a fresh session.
- Every rule has a traced test before building starts (traceability).

## Who

Agents write and check; domain experts read and decide.

## AI use

AI MAY draft SSOT changes. Health checks run as a script or in a fresh session, never by the agent that made the change. Within this, UWV’s AI department chooses which AI, if any, is used ([ADR-0040](../../adr/0040-uwv-s-ai-department-chooses-the-ai-use-within-ditto-s-contra.md)).

## Current methods (pluggable)

- RULE files with a search layer (current UWV choice, see the wiki).

## Decisions

[ADR-0001](../../adr/0001-ssot-is-the-hub.md), [ADR-0002](../../adr/0002-every-ssot-commit-passes-a-valid-spec-check.md), [ADR-0003](../../adr/0003-accountability-instead-of-proof.md), [ADR-0009](../../adr/0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0010](../../adr/0010-ledger-entries-are-superseded-never-overwritten.md), [ADR-0033](../../adr/0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md), [ADR-0037](../../adr/0037-ssot-health-is-checked-before-tests-are-generated.md), [ADR-0038](../../adr/0038-checks-are-independent-and-proven.md)
