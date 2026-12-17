---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0045-the-ssot-follows-a-documentation-standard-derived-from-rup.md)

# ADR-0045: De SSOT volgt een documentatiestandaard afgeleid van RUP

## Context en probleemstelling

Leesbare documentatie heeft een standaard nodig die mensen al kennen. Het Rational Unified Process (RUP) biedt er een, en het technisch ontwerp volgt die al (HLD en LLD).

## Overwogen opties

* Nog niet vastgelegd; er is maar één optie besproken.

## Besluit

* De SSOT en het technisch ontwerp MOETEN een documentatiestandaard volgen die is afgeleid van RUP.
* Agents schrijven het gedrag als scenario's in een DSL om te testen (ADR-0036); de RUP-documenten blijven op zichzelf leesbaar en blijven de bron.

### Gevolgen

* Welke RUP-documenttypen de SSOT gebruikt, moet nog worden vastgelegd.

### Bevestiging

Elk SSOT- en ontwerpdocument noemt het RUP-documenttype dat het volgt.

## Meer informatie

Gerelateerd: [ADR-0001](0001-ssot-is-the-hub.md), [ADR-0036](0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md), [ADR-0044](0044-people-can-continue-without-ai.md)
