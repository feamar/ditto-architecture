---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0038-checks-are-independent-and-proven.md)

# ADR-0038: Checks zijn onafhankelijk en beproefd

## Context en probleemstelling

Het verslag van een agent over zijn eigen werk ('alle checks geslaagd') komt uit dezelfde sessie die het werk deed. Een check die nooit is gezakt, kan misschien niet zakken.

## Overwogen opties

* De agent die een wijziging maakte, controleert haar ook
* Checks draaien als script of in een verse sessie

## Besluit

Gekozen optie: "Checks draaien als script of in een verse sessie", omdat een agent meldt wat hij gokte even stellig als wat hij controleerde.

* Elke check (health checks, de scenariocheck, Grounded, de structuurcheck van het plan) MOET draaien als script of in een verse sessie die de wijziging niet maakte. Een check MAG NIET worden aangenomen op het woord van de agent die de wijziging maakte. In de praktijk draaien checks in CI bij elke pull request, gevolgd door een review in een verse sessie.
* Een check telt pas mee zodra is gezien dat hij zakt op een echt geval, niet alleen op een geplant voorbeeld.
* Bij elk controlemoment MOET elke nieuwe of gewijzigde regel in de begrippenlijst, de regels, de aannames of de valkuilen worden getoond, samen met wat die elders in de SSOT raakt.

### Gevolgen

* Dit zicht op impact helpt ook impactanalisten als wet of beleid verandert.

### Bevestiging

Elke checkrun legt vast wie of wat hem draaide, en dat is niet de auteur van de wijziging; elke check heeft een vastgelegde echte fout die hij ving.

## Meer informatie

Gerelateerd: [ADR-0002](0002-every-ssot-change-passes-a-valid-spec-check.md), [ADR-0037](0037-ssot-health-is-checked-before-tests-are-generated.md), [ADR-0039](0039-plan-structure-check.md)
