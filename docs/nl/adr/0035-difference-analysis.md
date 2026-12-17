---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0035-difference-analysis.md)

# ADR-0035: Verschilanalyse

## Context en probleemstelling

Legacycode wijkt vaak af van haar functionele spec.

## Overwogen opties

* Nog niet vastgelegd; er is maar één optie besproken.

## Besluit

* Geëxtraheerd gedrag MOET worden vergeleken met wat verder gezaghebbend is: de functionele spec, de wet, of beide.
* Elk verschil MOET besloten of standaard zijn, en de ledger zegt welke van de twee.

### Bevestiging

Elk item op de verschillenlijst heeft een ledgerregel met een status.

## Meer informatie

Gerelateerd: [ADR-0003](0003-accountability-instead-of-proof.md), [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0012](0012-decision-timebox-and-the-open-wiki.md)
