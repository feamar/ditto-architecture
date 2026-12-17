---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0003-accountability-instead-of-proof.md) · **English**

# ADR-0003: Accountability instead of proof

## Context and Problem Statement

Formal proof that a rebuild is equivalent to a legacy system is not available: systems such as IMF on OpenVMS do not yield the analytics a modern system would.

## Considered Options

* Formal proof of equivalence
* Accountability: a ledger plus expert judgement in a parallel run

## Decision Outcome

Chosen option: "Accountability: a ledger plus expert judgement in a parallel run", because formal proof is not available for legacy systems that do not yield modern analytics.

* Every rule and behaviour in the SSOT MUST trace, through a ledger entry, to an authoritative source.
* The rebuild is good enough when mandated domain experts can no longer tell the old and new system apart in a parallel run, and every deliberate difference is on record in the ledger.

### Consequences

* Ditto replaces 'prove it is identical' with 'show who chose each behaviour'. The goal is not identity but indistinguishable behaviour plus accounted-for differences.

### Confirmation

Every SSOT rule has a ledger entry, and the expert sign-off of the parallel run is on record.

## More Information

Related: [ADR-0004](0004-authority-order.md), [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0025](0025-parallel-run-gates-real-releases.md)
