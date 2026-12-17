[Nederlands](../../../nl/arc42/06-runtime-view/04-ssot.md) · **English**

# Single source of truth

Hold the intended behaviour in a form domain experts can read and agents can build from.

## Contract

**Comes in**

- Drafts from intake, decided differences, mandated decisions, defects.

**Goes out**

- User flows, background processes, business rules, PRD-level drill-down, a glossary and the ledger.
- Input for the functional design, the plan and the scenarios.

**Must be true afterwards**

- Every change has a ledger entry (authority).
- Every pull request that changes the SSOT passes the health checks in CI and a fresh-session review before it is merged (validity).
- Every behaviour gets tagged scenarios, checked on every pull request (traceability).

## Who

Agents write and check; domain experts read and decide.

## AI use

AI MAY draft SSOT changes. Health checks run in CI and in a fresh session, never by the agent that made the change. Within this, the organisation chooses which AI, if any, is used ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).

## Current methods (pluggable)

- RULE files with a search layer (current UWV choice, see the wiki).

## Decisions

[ADR-0001](../../adr/0001-ssot-is-the-hub.md), [ADR-0002](../../adr/0002-every-ssot-change-passes-a-valid-spec-check.md), [ADR-0003](../../adr/0003-accountability-instead-of-proof.md), [ADR-0009](../../adr/0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0010](../../adr/0010-ledger-entries-are-superseded-never-overwritten.md), [ADR-0033](../../adr/0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md), [ADR-0037](../../adr/0037-ssot-health-is-checked-before-tests-are-generated.md), [ADR-0038](../../adr/0038-checks-are-independent-and-proven.md)
