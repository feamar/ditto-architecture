# Tests

Turn every SSOT rule into tests that can be trusted.

## Contract

**Comes in**

- SSOT rules.

**Goes out**

- Hardened tests, each traced to a rule.

**Must be true afterwards**

- Every rule has at least one test.
- Tests are hardened automatically.

## Who

Agents generate and harden; developers review.

## Current methods (pluggable)

- Behaviour- and test-driven tests in a DSL.
- Fuzzing and mutation testing for hardening.

## Still open

- How deep hardening goes versus iteration time ([ADR-0017](../adr/0017-hardening-depth-versus-iteration-time.md)).

## Decisions

[ADR-0014](../adr/0014-grounded-no-rule-without-a-traced-test.md), [ADR-0017](../adr/0017-hardening-depth-versus-iteration-time.md)
