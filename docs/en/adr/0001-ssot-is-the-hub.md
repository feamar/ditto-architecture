---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0001-ssot-is-the-hub.md) · **English**

# ADR-0001: SSOT is the hub

## Context and Problem Statement

Rebuilding a legacy system with AI produces many artifacts: tests, designs, plans, code. If each can be changed on its own, they drift apart and nobody can say what the Target System is meant to do.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* The single source of truth (SSOT) is the one place where intended behaviour is described: user flows, background processes, business rules, a glossary and the ledger.
* Tests, technical design, plan and code MUST be generated from the SSOT.
* Every input (extraction, difference analysis, decisions, defects) MUST enter through the SSOT.
* Generated artifacts MUST NOT be edited to change behaviour; the SSOT is changed instead and the artifacts are regenerated.

### Consequences

* Ditto is a hub, not a pipeline. Reviewers can check one place to see what the Target System should do.

### Confirmation

Generated files are only changed by regeneration; reviews reject manual edits that change behaviour.

## More Information

Related: [ADR-0002](0002-every-ssot-change-passes-a-valid-spec-check.md), [ADR-0003](0003-accountability-instead-of-proof.md), [ADR-0033](0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md)
