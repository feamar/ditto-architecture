---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0045-the-ssot-follows-a-documentation-standard-derived-from-rup.md) · **English**

# ADR-0045: The SSOT follows a documentation standard derived from RUP

## Context and Problem Statement

Human-readable documentation needs a standard that people already know. The Rational Unified Process (RUP) offers one, and the technical design already follows it (HLD and LLD).

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* The SSOT and the technical design MUST follow a documentation standard derived from RUP.
* Agents write the behaviours as scenarios in a DSL for testing (ADR-0036); the RUP documents stay readable on their own and remain the source.

### Consequences

* Which RUP document types the SSOT uses is still to be written down.

### Confirmation

Every SSOT and design document names the RUP document type it follows.

## More Information

Related: [ADR-0001](0001-ssot-is-the-hub.md), [ADR-0036](0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md), [ADR-0044](0044-people-can-continue-without-ai.md)
