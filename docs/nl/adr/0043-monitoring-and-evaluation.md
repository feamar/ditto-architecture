---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0043-monitoring-and-evaluation.md)

# ADR-0043: Monitoren en evalueren

## Context en probleemstelling

Live gaan is niet het einde: het Target System en de AI waarmee het wordt gebouwd en onderhouden, moeten worden gevolgd, en het resultaat moet worden beoordeeld tegen waar het voor was.

## Overwogen opties

* Nog niet vastgelegd; er is maar één optie besproken.

## Besluit

* In productie MOET het Target System worden gelogd en gemonitord, met rapportage via het dashboard (ADR-0034).
* De inzet van AI-agents MOET worden gelogd en bewaakt op misbruik.
* Na elke release MOET het resultaat worden beoordeeld tegen het bedrijfsdoel en de kwaliteitsdoelen, niet alleen tegen het legacysysteem.
* Elke evaluatie MOET worden vastgelegd in de ledger en voedt de gate voor wijzigen of uitfaseren (ADR-0041).

### Gevolgen

* Hoe misbruik van agents wordt opgemerkt, is nog open.

### Bevestiging

Het dashboard toont de monitoring in productie en de inzet van agents; elke release heeft een evaluatie in de ledger.

## Meer informatie

Gerelateerd: [ADR-0027](0027-canary-and-rollback-triggers.md), [ADR-0034](0034-transparency-dashboard.md), [ADR-0041](0041-go-no-go-gates.md)
