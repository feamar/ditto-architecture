---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0025-parallel-run-gates-real-releases.md) · **English**

# ADR-0025: Parallel run gates real releases

## Context and Problem Statement

Domain experts are the only ones who can judge that the rebuild works like the old system.

## Considered Options

* A parallel run before every deployment
* A parallel run before real canary releases only; demos are exempt

## Decision Outcome

Chosen option: "A parallel run before real canary releases only; demos are exempt", because early deployments are agile artifacts to learn from, not releases.

* Before the legacy system is phased out, mandated domain experts MUST compare old and new on production data, including output products such as a citizen's request to read their file.
* The run also validates any data migration, for example from OpenVMS to Linux or Windows.
* It ends when experts find no differences for a set period. Differences go to the open wiki.

### Consequences

* How long 'no differences' must last, and who mandates the experts, is open.

### Confirmation

The experts' sign-off of the no-differences period is in the ledger before the first canary.

## More Information

Related: [ADR-0003](0003-accountability-instead-of-proof.md), [ADR-0012](0012-decision-timebox-and-the-open-wiki.md), [ADR-0026](0026-demo-releases-versus-production-releases.md)
