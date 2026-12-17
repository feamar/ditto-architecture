---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0009-decided-defaulted-and-ai-filled-are-recorded-apart.md)

# ADR-0009: Besloten, standaard en door AI ingevuld worden apart vastgelegd

## Context en probleemstelling

Als stilte wordt vastgelegd als instemming, kan een reviewer niet zien welk gedrag iemand echt koos.

## Overwogen opties

* Stilte telt als instemming
* Besloten, standaard en door AI ingevuld worden apart vastgelegd

## Besluit

Gekozen optie: "Besloten, standaard en door AI ingevuld worden apart vastgelegd", omdat reviewers moeten kunnen zien welk gedrag niemand koos.

* Elke ledgerregel MOET één status hebben: besloten (een gemandateerd orgaan koos het), standaard (niemand koos; de legacycode blijft staan) of door AI ingevuld (een gat bij greenfield dat AI invulde).
* Een regel met status standaard of door AI ingevuld MAG NIET worden vastgelegd als besloten.

### Gevolgen

* Reviewers zien precies welk gedrag niemand koos.

### Bevestiging

Elke ledgerregel heeft precies één status; het dashboard telt de regels per status.

## Meer informatie

Gerelateerd: [ADR-0003](0003-accountability-instead-of-proof.md), [ADR-0011](0011-greenfield-ai-fills-gaps-iterate.md), [ADR-0012](0012-decision-timebox-and-the-open-wiki.md)
