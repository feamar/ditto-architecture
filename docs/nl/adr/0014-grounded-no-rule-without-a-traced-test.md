---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0014-grounded-no-rule-without-a-traced-test.md)

# ADR-0014: Grounded: geen regel zonder herleidbare test

## Context en probleemstelling

'Een fout is een fout in de SSOT' klopt alleen als elke regel getest is. Een regel zonder test kan verkeerd gebouwd worden en toch slagen. Agents schrijven elk gedrag als gelabelde scenario's in een DSL (ADR-0036), dus de lijn van gedrag naar test loopt via het label.

## Overwogen opties

* Regels zonder tests alleen op het dashboard tonen
* Een gate voordat de bouwagents beginnen
* Een check bij elke pull request, vóór de merge

## Besluit

Gekozen optie: "Een check bij elke pull request, vóór de merge", omdat 'een fout is een fout in de SSOT' klopt alleen als elke regel getest is.

* Elk gedrag in de SSOT MOET scenario's in een DSL hebben, gelabeld met het nummer van het gedrag (ADR-0036).
* Elke pull request MOET vóór de merge de Grounded-check in CI doorstaan: elk gedrag dat hij toevoegt of wijzigt, verwijst naar minstens één scenario, en elk scenario naar de code die het doorstaat.
* Of de implementatie klopt, beoordelen die tests. De kwaliteit van de spec wordt getoetst voordat tests worden geschreven (ADR-0037).

### Gevolgen

* Regels zonder tests staan op het dashboard en horen altijd nul te zijn.

### Bevestiging

CI blokkeert de merge van een pull request zolang een gedrag dat hij raakt geen gelabelde scenario's heeft; het dashboard toont nul gedrag zonder scenario's.

## Meer informatie

Gerelateerd: [ADR-0002](0002-every-ssot-change-passes-a-valid-spec-check.md), [ADR-0033](0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md), [ADR-0036](0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md), [ADR-0037](0037-ssot-health-is-checked-before-tests-are-generated.md)
