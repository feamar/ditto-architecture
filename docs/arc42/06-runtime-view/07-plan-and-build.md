# Plan and build

Build the system from the design, in parallel where safe, until every test is green.

## Contract

**Comes in**

- Tests, technical design, the Enterprise Repo rules.

**Goes out**

- Code that passes every test in the O, T and A environments.

**Must be true afterwards**

- Grounded: no step forward with a rule that is not in a DSL or has no generated test.
- A person verifies the parallel split, recorded in the ledger.
- A hardening agent checks every rule is implemented sensibly.

## Who

Plan agent and build agents; a person verifies the plan.

## Current methods (pluggable)

- Several build agents working on independent parts at once, iterating until green.

## Still open

- What 'makes sense' means for the hardening agent ([ADR-0016](../../adr/0016-what-makes-sense-means-for-the-hardening-agent.md)).
- Instructions for the plan agent on parallel pitfalls ([ADR-0021](../../adr/0021-plan-agent-instructions-on-parallel-pitfalls.md)).

## Decisions

[ADR-0014](../../adr/0014-grounded-no-rule-without-a-traced-test.md), [ADR-0016](../../adr/0016-what-makes-sense-means-for-the-hardening-agent.md), [ADR-0019](../../adr/0019-the-plan-enables-parallel-building.md), [ADR-0020](../../adr/0020-parallel-split-ai-suggests-a-person-verifies.md), [ADR-0021](../../adr/0021-plan-agent-instructions-on-parallel-pitfalls.md)
