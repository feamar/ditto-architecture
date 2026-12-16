# Tests

Turn every SSOT rule into tests that can be trusted, without an AI writing them.

## Contract

**Comes in**

- SSOT rules expressed in DSLs, from a committed SSOT that passed its health checks.

**Goes out**

- Hardened tests, each traced to the rule it was generated from.

**Must be true afterwards**

- Every rule has at least one generated test.
- The same SSOT always yields the same tests.
- Tests are hardened automatically.

## Who

A deterministic generator; no agent writes or edits tests.

## AI use

None. Tests are generated deterministically; no AI writes or edits them.

## Current methods (pluggable)

- Behaviour- and test-driven tests generated from DSLs.
- Fuzzing and mutation testing for hardening.

## Still open

- How deep hardening goes versus iteration time ([ADR-0017](../../adr/0017-hardening-depth-versus-iteration-time.md)).

## Decisions

[ADR-0014](../../adr/0014-grounded-no-rule-without-a-traced-test.md), [ADR-0017](../../adr/0017-hardening-depth-versus-iteration-time.md), [ADR-0036](../../adr/0036-tests-are-generated-deterministically-from-the-ssot.md), [ADR-0037](../../adr/0037-ssot-health-is-checked-before-tests-are-generated.md)
