---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0042-phasing-out-the-legacy-system.md) · **English**

# ADR-0042: Phasing out the legacy system

## Context and Problem Statement

Ditto replaces legacy systems, so switching the old system off is part of the job, not an afterthought.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* The legacy system is phased out only after a go/no-go decision (ADR-0041).
* Its users MUST be informed before it is switched off.
* Its data, the extracted behaviour and the legacy code MUST be archived, so any past decision can still be traced.
* The phase-out MUST be recorded in the ledger.

### Consequences

* Retention periods and how archived data stays readable are still open.

### Confirmation

A phase-out has a gate decision, a record that users were informed, and an archive location in the ledger.

## More Information

Related: [ADR-0003](0003-accountability-instead-of-proof.md), [ADR-0025](0025-parallel-run-gates-real-releases.md), [ADR-0041](0041-go-no-go-gates.md)
