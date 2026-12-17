---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md) · **English**

# ADR-0036: Agents write tests in a DSL; a deterministic implementation runs them

## Context and Problem Statement

The SSOT says what should be built, in documents people can read. Tests need a precise, executable form. An agent interprets the SSOT and writes it as scenarios in a DSL, and the DSL has a deterministic test implementation behind it, so the same scenarios always run as the same tests. Agents therefore write the tests, by writing the DSL. An earlier version of this decision said no agent writes tests; that was wrong.

## Considered Options

* Agents write executable test code directly
* Tests are generated from the SSOT without an agent
* Agents write scenarios in a DSL; a deterministic implementation runs them

## Decision Outcome

Chosen option: "Agents write scenarios in a DSL; a deterministic implementation runs them", because the SSOT stays readable for people, the DSL is precise and can be checked, and running it is deterministic.

* An agent MUST write each SSOT behaviour as scenarios in a DSL, tagged with the behaviour's number, covering its normal case, its failure cases and its edge cases.
* Agents MUST only write scenarios from a merged SSOT that passed its health checks (ADR-0037).
* Every DSL MUST have a deterministic test implementation: the same scenarios always run as the same tests.
* Before scenarios are used to judge code, they MUST be checked against the SSOT by a script or a fresh session that did not write them (ADR-0038).
* Scenarios MUST be readable by people (ADR-0044).

### Consequences

* Every test traces to its behaviour through its tag. Because an agent interprets the SSOT, the scenarios get their own independent check. Hardening (fuzzing, mutation testing) still applies (ADR-0017).

### Confirmation

Every scenario carries a behaviour number and the SSOT commit it was written from; the independent check of scenarios against the SSOT is recorded; running the same scenarios twice gives the same tests.

## More Information

Related: [ADR-0002](0002-every-ssot-change-passes-a-valid-spec-check.md), [ADR-0014](0014-grounded-no-rule-without-a-traced-test.md), [ADR-0017](0017-hardening-depth-versus-iteration-time.md), [ADR-0037](0037-ssot-health-is-checked-before-tests-are-generated.md), [ADR-0038](0038-checks-are-independent-and-proven.md), [ADR-0044](0044-people-can-continue-without-ai.md)
