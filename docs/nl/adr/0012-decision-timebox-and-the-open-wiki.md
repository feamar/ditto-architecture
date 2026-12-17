---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0012-decision-timebox-and-the-open-wiki.md)

# ADR-0012: Timebox voor besluiten en de open wiki

## Context en probleemstelling

Nu AI de code schrijft, worden besluiten het knelpunt. Trage besluiten laten teams stilvallen en worden ten onrechte IT aangerekend.

## Overwogen opties

* Een timebox van twee weken met escalatie
* Uren in een open wiki, hooguit een of twee dagen

## Besluit

Gekozen optie: "Uren in een open wiki, hooguit een of twee dagen", omdat programmeren gaat nu sneller dan beslissen, en de open wiki past bij hoe experts werken.

* Vragen die een besluit nodig hebben, MOETEN worden geplaatst in een open wiki waar ingewerkte domeinexperts inloggen en in losse minuten online vragen beantwoorden, als commentaar. Het dashboard (ADR-0034) staat in dezelfde wiki.
* Consensus wordt een mandaat, de SSOT wordt bijgewerkt en de wijziging gaat op de backlog.
* Het streven is uren; de grens is een of twee dagen.
* Als er niet op tijd besloten wordt, blijft het legacygedrag staan en MOET dat worden vastgelegd als standaard.

### Gevolgen

* De snelheid van besluiten wordt gemeten op het dashboard.

### Bevestiging

Het dashboard toont de tijd tot besluit en markeert vragen die langer dan twee dagen open staan.

## Meer informatie

Gerelateerd: [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0013](0013-experts-are-trained-before-deciding-alone.md), [ADR-0034](0034-transparency-dashboard.md)
