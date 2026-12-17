# Build

Per work package, build until every test is green, and merge only after the checks pass.

## Contract

**Comes in**

- The scenarios, HLD and LLD of a work package.
- The Enterprise Repo rules.

**Goes out**

- Code that passes every test in the O, T and A environments, merged into main.

**Must be true afterwards**

- Every pull request passes, in CI, the health checks, the scenario check and Grounded, and then a fresh-session review, before it is merged.
- Independent work packages are built in parallel.

## Who

Build agents; CI; a fresh session that did not write the change.

## AI use

AI MAY build. Checks run in CI and in a fresh session that did not write the change. Within this, UWV’s AI department chooses which AI, if any, is used ([ADR-0040](../../adr/0040-uwv-s-ai-department-chooses-the-ai-use-within-ditto-s-contra.md)).

## Current methods (pluggable)

- Several build agents working on independent work packages at once, iterating until green.

## Decisions

[ADR-0014](../../adr/0014-grounded-no-rule-without-a-traced-test.md), [ADR-0019](../../adr/0019-the-plan-enables-parallel-building.md), [ADR-0038](../../adr/0038-checks-are-independent-and-proven.md)
