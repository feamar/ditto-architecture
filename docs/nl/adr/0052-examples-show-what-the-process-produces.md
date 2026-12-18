---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0052-examples-show-what-the-process-produces.md)

# ADR-0052: Voorbeelden laten zien wat het proces oplevert

## Context en probleemstelling

Mensen begrijpen een proces sneller als ze zien wat het oplevert. Het dashboard is het duidelijkste geval: een lijst met metingen zegt minder dan een dashboard met realistische cijfers. Hetzelfde geldt voor een SSOT-document, een ledgerregel, een scenario in een DSL, een bronnenrapport, een vraag in de open wiki of een taak in de tasktracker. Gepland voor de volgende versie.

## Overwogen opties

* Nog niet vastgelegd; er is maar één optie besproken.

## Besluit

* Deze architectuur MOET voorbeelden bevatten van wat delen van het proces opleveren, te beginnen met het dashboard (ADR-0034).
* Elk voorbeeld MOET de stap noemen die het oplevert en de ADR's die het volgt.
* Voorbeelden MOETEN verzonnen zijn en MOETEN zeggen dat het voorbeelden zijn. Ze MOGEN NIET echte gegevens van de organisatie of over burgers bevatten.
* Voorbeelden MOETEN dezelfde regels volgen als de rest van deze repository: termen zoals in de begrippenlijst, geen tegenspraak met een ADR (ADR-0032), en in het Nederlands en het Engels (ADR-0048).
* Een voorbeeld laat één manier zien om aan het contract van een stap te voldoen. Het is geen voorgeschreven formaat (ADR-0030).

### Gevolgen

* Reviewers, nieuwe leden van projectteams en de organisatie zien wat Ditto oplevert voordat een project draait.

### Bevestiging

Elk voorbeeld noemt zijn stap en ADR's, draagt een voorbeeldlabel, en heeft een Nederlandse en een Engelse versie.

## Meer informatie

Gerelateerd: [ADR-0030](0030-ditto-is-descriptive-not-prescriptive.md), [ADR-0033](0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md), [ADR-0034](0034-transparency-dashboard.md), [ADR-0048](0048-documentation-in-dutch-and-english.md), [ADR-0049](0049-every-build-pull-request-carries-a-source-report.md), [ADR-0050](0050-ditto-recommends-automated-integration-with-a-task-tracker.md)
