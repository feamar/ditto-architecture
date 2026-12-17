---
status: proposed
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0046-the-ssot-s-document-set.md) · **English**

# ADR-0046: The SSOT's document set

## Context and Problem Statement

ADR-0045 says the SSOT follows a documentation standard derived from RUP, but not which documents. People must be able to find their way through them without AI (ADR-0044), so each document needs a clear purpose and a clear point at which it is done.

## Considered Options

* The full RUP artefact set
* A lean set derived from RUP, each document with a purpose and a ready point

## Decision Outcome

* Every document type MUST state what it is for, what it is written from, what it holds, and when it is ready.
* Vision (from RUP's Vision): the whole system: the problem, the users, the core; every feature and the increment it belongs to; the constraints and quality levels that hold across the Target System, such as privacy, retention and languages; the later features the architecture must keep possible.
* Increment plan (from RUP's iteration plan): what one increment is for, the features it releases, and the behaviours it adds or changes.
* Behaviours (from RUP's use-case model and business rules): every user flow, background process and business rule, numbered once and never reused. Each MUST state its contract (inputs, outputs, what stays true), its failure cases and its edge cases, its source (ADR-0037) and its ledger status.
* Scenarios: each behaviour written by an agent in a DSL, tagged with the behaviour's number. A deterministic implementation runs them as tests (ADR-0036).
* Standing documents, kept current in every step: the glossary, the foot guns, the assumptions, and the process rules. Each process rule MUST name what enforces it: a script, a person at a named moment, or a file that must exist. Open questions live in the open wiki (ADR-0012).
* Architecture (from RUP's Software Architecture Document): the parts and the key flows. Every behaviour MUST be walked through the parts: which parts take part, in what order, and what state changes. A behaviour that cannot be walked through means the architecture is incomplete.
* HLD for each work package; LLD for each work unit, naming the files it adds or changes, the contracts that cross a boundary, and the tests with the behaviour numbers they cover.
* For a legacy system, the extraction drafts the Vision and the Behaviours from the legacy code; every extracted behaviour cites its place in the code.

### Consequences

* To be confirmed once Ditto runs inside UWV, against real project structure and the document structure UWV already has in place. Where they differ, UWV's existing structure is adapted to, as long as the four parts and the rules above hold.

### Confirmation

Every SSOT document names its type and has the four parts: for, written from, holds, ready when.

## More Information

Related: [ADR-0001](0001-ssot-is-the-hub.md), [ADR-0012](0012-decision-timebox-and-the-open-wiki.md), [ADR-0036](0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md), [ADR-0037](0037-ssot-health-is-checked-before-tests-are-generated.md), [ADR-0044](0044-people-can-continue-without-ai.md), [ADR-0045](0045-the-ssot-follows-a-documentation-standard-derived-from-rup.md)
