---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0038-checks-are-independent-and-proven.md) · **English**

# ADR-0038: Checks are independent and proven

## Context and Problem Statement

An agent's report on its own work ('all checks pass') comes from the same session that did the work. A check that has never failed may not be able to fail.

## Considered Options

* The agent that made a change also checks it
* Checks run by a script or a fresh session

## Decision Outcome

Chosen option: "Checks run by a script or a fresh session", because an agent reports what it guessed as confidently as what it checked.

* Every check (health checks, the scenario check, Grounded, the plan structure check) MUST be run by a script or by a fresh session that did not make the change. A check MUST NOT be taken on the word of the agent that made the change. In practice, checks run in CI on every pull request, followed by a review by a fresh session.
* A check counts only once it has been seen to fail on a real case, not only on a planted example.
* At every checkpoint, each new or changed entry in the glossary, the rules, the assumptions or the foot guns MUST be shown together with what it affects elsewhere in the SSOT.

### Consequences

* The impact view also serves impact assessors when law or policy changes.

### Confirmation

Every check run records who or what ran it, which differs from the author of the change; every check has a recorded real failure it caught.

## More Information

Related: [ADR-0002](0002-every-ssot-change-passes-a-valid-spec-check.md), [ADR-0037](0037-ssot-health-is-checked-before-tests-are-generated.md), [ADR-0039](0039-plan-structure-check.md)
