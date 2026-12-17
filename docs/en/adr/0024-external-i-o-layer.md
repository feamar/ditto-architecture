---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0024-external-i-o-layer.md) · **English**

# ADR-0024: External I/O layer

## Context and Problem Statement

The rebuild should run on its real production server before it is connected to anything.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* The target server MUST sit behind an external I/O layer that keeps the Target System working when a connection is not there yet, offers API access for testing, and offers web-page-like simulations of external systems.

### Consequences

* How each simulator is checked against the real system is open.

### Confirmation

Before go-live, the target server is reachable only through the I/O layer.

## More Information

Related: [ADR-0023](0023-release-flow.md)
