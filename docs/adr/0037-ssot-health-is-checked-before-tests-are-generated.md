---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
# ADR-0037: SSOT health is checked before tests are generated

## Context and Problem Statement

Tests are generated deterministically from the SSOT (ADR-0036), so a flaw in the spec becomes a flaw in the tests, faithfully. Bad spec leads to bad tests. That is preventable by checking the SSOT's health before a change is committed, instead of reviewing the code afterwards for whether it makes sense.

## Considered Options

* A hardening agent reviews the code afterwards for whether it makes sense
* Health checks on the SSOT before commit; tests only from a committed SSOT

## Decision Outcome

Chosen option: "Health checks on the SSOT before commit; tests only from a committed SSOT", because bad spec leads to bad tests, and checking the spec first prevents that.

* Every SSOT change MUST pass the SSOT health checks before it is committed. The valid-spec check (ADR-0002) is part of them.
* The test generator MUST only read a committed SSOT, so tests are only ever generated from a spec that passed its health checks.
* Quality is checked on the spec, not on the code: code is judged by the generated tests.

### Consequences

* ADR-0016 (a 'makes sense' review of the implementation) is superseded: the question moves upstream to the SSOT.

### Confirmation

The test generator refuses an SSOT version that has not passed its health checks; every generated test records the SSOT commit it came from.

## More Information

Related: [ADR-0002](0002-every-ssot-commit-passes-a-valid-spec-check.md), [ADR-0016](0016-what-makes-sense-means-for-the-hardening-agent.md), [ADR-0036](0036-tests-are-generated-deterministically-from-the-ssot.md)
