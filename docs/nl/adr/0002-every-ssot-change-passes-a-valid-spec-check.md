---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0002-every-ssot-change-passes-a-valid-spec-check.md)

# ADR-0002: Elke SSOT-wijziging doorstaat een valid-spec-check

## Context en probleemstelling

Een SSOT die zichzelf tegenspreekt of op twee manieren te lezen is, geeft agents ruimte om te gissen. Eerdere versies noemden deze check 'zelfverbeterend'; hij verbetert de spec niet, hij weigert wijzigingen die haar slechter maken.

## Overwogen opties

* Nog niet vastgelegd; er is maar één optie besproken.

## Besluit

* Elke pull request die de SSOT wijzigt, MOET vóór de merge worden gecontroleerd op of de SSOT daarna vrij is van tegenstrijdigheden en dubbelzinnigheid, elke term in de begrippenlijst staat, en geen valkuil onopgelost blijft.
* Een wijziging die de check niet doorstaat, MAG NIET worden gemerged. Ze gaat terug naar de auteur of naar de open wiki.

### Gevolgen

* Samen met de ledger (gezag) en Grounded (herleidbaarheid) is dit een van de drie checks op elke SSOT-wijziging.

### Bevestiging

CI blokkeert de merge van een pull request die de valid-spec-check niet doorstaat; het resultaat wordt bij de pull request vastgelegd.

## Meer informatie

Gerelateerd: [ADR-0001](0001-ssot-is-the-hub.md), [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0014](0014-grounded-no-rule-without-a-traced-test.md)
