---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
# ADR-0017: Hardening depth versus iteration time

## Context and Problem Statement

Fuzzing and mutation testing are wanted, but deeper hardening makes each iteration slower. The boundary between the two must not go 100% either way.

## Considered Options

* Full hardening on every iteration
* Hardening only before release
* Light hardening on every iteration, full hardening before the gate to production

## Decision Outcome

Chosen option: "Light hardening on every iteration, full hardening before the gate to production", because iterations stay fast and production still gets full hardening.

* Every build iteration MUST run light hardening: a time-boxed sample of fuzzing and mutation testing.
* Before the gate to production (ADR-0041), full fuzzing and mutation testing MUST run and pass.
* How much time light hardening gets is set per project and recorded in the ledger.

### Consequences

* Iterations stay fast, while nothing reaches production without full hardening.

### Confirmation

The evidence for the gate to production includes passing full fuzzing and mutation results; iteration logs show the light runs.

## More Information

Related: [ADR-0014](0014-grounded-no-rule-without-a-traced-test.md), [ADR-0036](0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md), [ADR-0041](0041-go-no-go-gates.md)
