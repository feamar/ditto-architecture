---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0023-release-flow.md) · **English**

# ADR-0023: Release flow

## Context and Problem Statement

Releases need a fixed, reviewable path.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* Snapshot, release tag, artifacts, target production server behind the I/O layer (ADR-0024), parallel run (ADR-0025), and, as the end state, canary with blue/green (ADR-0027).

### Confirmation

The pipeline configuration follows this flow.

## More Information

Related: [ADR-0022](0022-only-all-green-snapshots-reach-production.md), [ADR-0024](0024-external-i-o-layer.md), [ADR-0025](0025-parallel-run-gates-real-releases.md), [ADR-0027](0027-canary-and-rollback-triggers.md)
