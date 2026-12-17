---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0019-the-plan-enables-parallel-building.md)

# ADR-0019: Het plan maakt parallel bouwen mogelijk

## Context en probleemstelling

Niet elk deel van het Target System hoeft na elkaar gebouwd te worden.

## Overwogen opties

* Nog niet vastgelegd; er is maar één optie besproken.

## Besluit

* Het plan komt vóór het technisch ontwerp en MOET het werk opdelen in werkpakketten, met aangegeven welke onafhankelijk zijn, zodat verschillende agents ze parallel kunnen bouwen.
* Elk werkpakket doorloopt daarna: precieze eisen als scenario's (ADR-0036), een HLD, een LLD per werkeenheid, en pas dan bouwen.

### Gevolgen

* De bouwtijd daalt; de veiligheid van de opdeling regelt ADR-0020.

### Bevestiging

Het plan markeert elk deel als onafhankelijk of afhankelijk.

## Meer informatie

Gerelateerd: [ADR-0020](0020-parallel-split-ai-suggests-a-person-verifies.md), [ADR-0021](0021-plan-agent-instructions-on-parallel-pitfalls.md)
