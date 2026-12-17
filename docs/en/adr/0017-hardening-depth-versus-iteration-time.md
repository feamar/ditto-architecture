---
status: proposed
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0017-hardening-depth-versus-iteration-time.md) · **English**

# ADR-0017: Hardening depth versus iteration time

## Context and Problem Statement

Fuzzing and mutation testing are wanted, but deeper hardening makes each iteration slower.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* A boundary exists between hardening depth and iteration time. It MUST NOT go 100% either way.
* Where the boundary lies is to be decided.

### Consequences

* Open.

### Confirmation

To be decided together with the decision.

## More Information

Related: [ADR-0014](0014-grounded-no-rule-without-a-traced-test.md)
