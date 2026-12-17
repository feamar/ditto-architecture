---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0023-release-flow.md)

# ADR-0023: Releaseverloop

## Context en probleemstelling

Releases hebben een vaste, controleerbare route nodig.

## Overwogen opties

* Nog niet vastgelegd; er is maar één optie besproken.

## Besluit

* Snapshot, releasetag, artefacten, productie-doelserver achter de I/O-laag (ADR-0024), parallelle run (ADR-0025), en, als eindbeeld, canary met blue/green (ADR-0027).

### Bevestiging

De pijplijnconfiguratie volgt dit verloop.

## Meer informatie

Gerelateerd: [ADR-0022](0022-only-all-green-snapshots-reach-production.md), [ADR-0024](0024-external-i-o-layer.md), [ADR-0025](0025-parallel-run-gates-real-releases.md), [ADR-0027](0027-canary-and-rollback-triggers.md)
