[Nederlands](../../../nl/arc42/06-runtime-view/07-requirements-and-scenarios.md) · **English**

# Requirements and scenarios

Per work package, write precise requirements as scenarios, and make them tests that can be trusted.

## Contract

**Comes in**

- A work package.
- Its behaviours, from a merged SSOT that passed its health checks.

**Goes out**

- Scenarios in a DSL, each tagged with its behaviour.
- Hardened tests that run them.

**Must be true afterwards**

- Every behaviour has scenarios for its normal, failure and edge cases.
- Scenarios are checked against the SSOT by a script or a fresh session.
- The same scenarios always run as the same tests.
- Tests are hardened automatically.

## Who

An agent writes the scenarios; a deterministic implementation runs them; a script or fresh session checks them against the SSOT.

## AI use

AI MAY write the scenarios in the DSL. The implementation that runs them is deterministic. Within this, the organisation chooses which AI, if any, is used ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).

## Current methods (pluggable)

- Behaviour- and test-driven scenarios in a DSL, such as Gherkin, with a deterministic implementation.
- Fuzzing and mutation testing for hardening.

## Still open

- How deep hardening goes versus iteration time ([ADR-0017](../../adr/0017-hardening-depth-versus-iteration-time.md)).

## Decisions

[ADR-0014](../../adr/0014-grounded-no-rule-without-a-traced-test.md), [ADR-0017](../../adr/0017-hardening-depth-versus-iteration-time.md), [ADR-0036](../../adr/0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md), [ADR-0037](../../adr/0037-ssot-health-is-checked-before-tests-are-generated.md), [ADR-0038](../../adr/0038-checks-are-independent-and-proven.md)
