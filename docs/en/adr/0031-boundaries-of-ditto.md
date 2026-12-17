---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0031-boundaries-of-ditto.md) · **English**

# ADR-0031: Boundaries of Ditto

## Context and Problem Statement

Reviewers need to know what Ditto does not cover.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* Out of scope: in-depth checking of laws and norms (by the organisation, at UWV its AI department; possible extension).
* The organisation, not per project: infrastructure, environments and hardware.
* Deferred: data integrity after rollback (ADR-0028); how UWV communicates Ditto to the public.
* Not described: the people who develop Ditto itself. Ditto describes the roles in a project that uses it; how Ditto is maintained is not part of Ditto. The decision-maker named on these ADRs (the architecture owner) belongs to this repository's own governance, not to Ditto.

### Confirmation

Reviewers can check each boundary against the step documents.

## More Information

Related: [ADR-0006](0006-the-target-system-implements-policy-not-law.md), [ADR-0028](0028-data-integrity-after-a-rollback.md), [ADR-0029](0029-three-layers.md)
