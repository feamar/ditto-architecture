---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0005-technical-experts-act-only-on-a-committee-mandate.md)

# ADR-0005: Technische experts handelen alleen met mandaat van de commissie

## Context en probleemstelling

De commissie is er niet gedurende het hele leven van het Target System. De technische experts die het in productie draaien, zijn er het langst.

## Overwogen opties

* Ingrepen in productie zijn tijdelijk en gaan binnen een vaste termijn terug naar de commissie
* Technische experts handelen alleen met mandaat van de commissie

## Besluit

Gekozen optie: "Technische experts handelen alleen met mandaat van de commissie", omdat gezag wordt altijd overgedragen, zodat de keten ongebroken blijft.

* Technische experts MOGEN gedrag alleen veranderen als de commissie hen heeft gemandateerd voor doorlopend beheer van de applicatie.
* Onder dat mandaat MOGEN ze eerdere besluiten van de commissie overrulen om praktische productieproblemen op te lossen.
* Elk mandaat MOET als ledgerregel worden vastgelegd.

### Gevolgen

* Vroeg in de levensloop staan technische experts in de tweede rij; later dragen zij de verantwoordelijkheid. De keten van gezag blijft ongebroken.

### Bevestiging

Elke wijziging door een technische expert verwijst naar een mandaat in de ledger.

## Meer informatie

Gerelateerd: [ADR-0004](0004-authority-order.md), [ADR-0010](0010-ledger-entries-are-superseded-never-overwritten.md)
