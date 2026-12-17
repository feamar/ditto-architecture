---
status: proposed
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0046-the-ssot-s-document-set.md)

# ADR-0046: De documentenset van de SSOT

## Context en probleemstelling

ADR-0045 zegt dat de SSOT een documentatiestandaard volgt die is afgeleid van RUP, maar niet welke documenten. Mensen moeten er zonder AI hun weg in kunnen vinden (ADR-0044), dus elk document heeft een duidelijk doel en een duidelijk moment waarop het af is.

## Overwogen opties

* De volledige set RUP-artefacten
* Een slanke set afgeleid van RUP, elk document met een doel en een moment waarop het af is

## Besluit

* Elk documenttype MOET zeggen waar het voor is, waaruit het wordt geschreven, wat het bevat, en wanneer het af is.
* Visie (uit de Vision van RUP): het hele systeem: het probleem, de gebruikers, de kern; elke functie en het increment waar die bij hoort; de randvoorwaarden en kwaliteitsniveaus die voor het hele Target System gelden, zoals privacy, bewaartermijnen en talen; de latere functies die de architectuur mogelijk moet houden.
* Incrementplan (uit het iteratieplan van RUP): waar één increment voor is, welke functies het uitlevert, en welk gedrag het toevoegt of wijzigt.
* Gedrag (uit het use-casemodel en de bedrijfsregels van RUP): elke gebruikersflow, elk achtergrondproces en elke bedrijfsregel, één keer genummerd en nooit hergebruikt. Elk MOET zijn contract noemen (invoer, uitvoer, wat waar blijft), zijn foutgevallen en randgevallen, zijn bron (ADR-0037) en zijn status in de ledger.
* Scenario's: elk gedrag door een agent geschreven in een DSL, gelabeld met het nummer van het gedrag. Een deterministische implementatie draait ze als tests (ADR-0036).
* Vaste documenten, bij elke stap actueel gehouden: de begrippenlijst, de valkuilen, de aannames en de procesregels. Elke procesregel MOET noemen wat haar afdwingt: een script, een persoon op een benoemd moment, of een bestand dat moet bestaan. Open vragen staan in de open wiki (ADR-0012).
* Architectuur (uit het Software Architecture Document van RUP): de onderdelen en de belangrijkste stromen. Elk gedrag MOET door de onderdelen worden gelopen: welke onderdelen meedoen, in welke volgorde, en welke toestand verandert. Gedrag dat niet door te lopen is, betekent dat de architectuur onvolledig is.
* Een HLD voor elk werkpakket; een LLD voor elke werkeenheid, met de bestanden die het toevoegt of wijzigt, de contracten die een grens overschrijden, en de tests met de gedragsnummers die ze dekken.
* Bij een legacysysteem stelt de extractie de Visie en het Gedrag op uit de legacycode; elk geëxtraheerd gedrag noemt zijn plek in de code.

### Gevolgen

* Te bevestigen zodra Ditto binnen UWV draait, aan de hand van echte projecten en de documentstructuur die UWV al heeft. Waar die verschillen, sluit Ditto aan bij de bestaande structuur van UWV, zolang de vier onderdelen en de regels hierboven blijven gelden.

### Bevestiging

Elk SSOT-document noemt zijn type en heeft de vier onderdelen: waarvoor, geschreven uit, bevat, af wanneer.

## Meer informatie

Gerelateerd: [ADR-0001](0001-ssot-is-the-hub.md), [ADR-0012](0012-decision-timebox-and-the-open-wiki.md), [ADR-0036](0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md), [ADR-0037](0037-ssot-health-is-checked-before-tests-are-generated.md), [ADR-0044](0044-people-can-continue-without-ai.md), [ADR-0045](0045-the-ssot-follows-a-documentation-standard-derived-from-rup.md)
