---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0034-transparency-dashboard.md)

# ADR-0034: Transparantiedashboard

## Context en probleemstelling

Teams moeten zelf transparantie willen, en de overheid laten zien hoe je daarmee omgaat.

## Overwogen opties

* Doorlooptijden van infrastructuur op elk projectdashboard tonen
* Ze op het dashboard van de organisatie houden

## Besluit

Gekozen optie: "Ze op het dashboard van de organisatie houden", omdat infrastructuur wordt één keer geregeld en niet per project herhaald.

* Elk project MOET op zijn open wiki tonen: procesmetingen (DORA, doorlooptijd, MTTR, MTTD), een burn-down van verschillen, de gezondheid van de ledger (besloten, standaard, door AI ingevuld, tijd tot besluit), het gebruik van AI-tegoed, regels zonder tests, en open juridische risico's.
* Doorlooptijden van infrastructuur en hardware horen op het dashboard van de organisatie.

### Gevolgen

* De volledige set metingen is open.

### Bevestiging

Elk project heeft een dashboard met de genoemde metingen.

## Meer informatie

Gerelateerd: [ADR-0012](0012-decision-timebox-and-the-open-wiki.md), [ADR-0029](0029-three-layers.md)
