---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0022-only-all-green-snapshots-reach-production.md)

# ADR-0022: Alleen volledig groene snapshots gaan naar productie

## Context en probleemstelling

Code pushen en 'het in de praktijk proberen' maakt productie tot testomgeving.

## Overwogen opties

* Nog niet vastgelegd; er is maar één optie besproken.

## Besluit

* Er wordt pas een snapshot gemaakt als elke test groen is in de A-omgeving.
* Alleen zulke snapshots MOGEN door CI/CD naar productie worden gebracht.

### Bevestiging

CI/CD accepteert alleen snapshots met een groene run in de A-omgeving erbij.

## Meer informatie

Gerelateerd: [ADR-0023](0023-release-flow.md)
