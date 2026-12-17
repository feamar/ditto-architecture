---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0005-technical-experts-act-only-on-a-committee-mandate.md) · **English**

# ADR-0005: Technical experts act only on a committee mandate

## Context and Problem Statement

The committee will not be available for the whole life of the Target System. The technical experts who run it in production are the most continuous presence.

## Considered Options

* Production overrides are temporary and go back to the committee within a set time
* Technical experts act only on a committee mandate

## Decision Outcome

Chosen option: "Technical experts act only on a committee mandate", because authority is always handed down, so the chain stays unbroken.

* Technical experts MAY change behaviour only when the committee has mandated them for continuous service on the application.
* Under that mandate they MAY override earlier committee decisions to solve practical production problems.
* Every mandate MUST be recorded as a ledger entry.

### Consequences

* Early in the lifecycle technical experts take the back rank; later they carry the responsibility. The chain of authority stays unbroken.

### Confirmation

Every change by a technical expert references a mandate entry in the ledger.

## More Information

Related: [ADR-0004](0004-authority-order.md), [ADR-0010](0010-ledger-entries-are-superseded-never-overwritten.md)
