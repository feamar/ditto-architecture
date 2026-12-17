---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md)

# ADR-0036: Agents schrijven tests in een DSL; een deterministische implementatie draait ze

## Context en probleemstelling

De SSOT zegt wat er gebouwd moet worden, in documenten die mensen kunnen lezen. Tests hebben een precieze, uitvoerbare vorm nodig. Een agent interpreteert de SSOT en schrijft die als scenario's in een DSL, en achter de DSL zit een deterministische testimplementatie, zodat dezelfde scenario's altijd als dezelfde tests draaien. Agents schrijven de tests dus, door de DSL te schrijven. Een eerdere versie van dit besluit zei dat geen agent tests schrijft; dat was onjuist.

## Overwogen opties

* Agents schrijven direct uitvoerbare testcode
* Tests worden zonder agent uit de SSOT gegenereerd
* Agents schrijven scenario's in een DSL; een deterministische implementatie draait ze

## Besluit

Gekozen optie: "Agents schrijven scenario's in een DSL; een deterministische implementatie draait ze", omdat de SSOT blijft leesbaar voor mensen, de DSL is precies en te controleren, en het draaien ervan is deterministisch.

* Een agent MOET elk gedrag uit de SSOT schrijven als scenario's in een DSL, gelabeld met het nummer van het gedrag, voor het normale geval, de foutgevallen en de randgevallen.
* Agents MOGEN alleen scenario's schrijven op basis van een gemergde SSOT die haar health checks doorstond (ADR-0037).
* Elke DSL MOET een deterministische testimplementatie hebben: dezelfde scenario's draaien altijd als dezelfde tests.
* Voordat scenario's code beoordelen, MOETEN ze worden getoetst aan de SSOT door een script of een verse sessie die ze niet schreef (ADR-0038).
* Scenario's MOETEN leesbaar zijn voor mensen (ADR-0044).

### Gevolgen

* Elke test is via zijn label herleidbaar tot zijn gedrag. Omdat een agent de SSOT interpreteert, krijgen de scenario's een eigen onafhankelijke check. Hardening (fuzzing, mutatietesten) blijft gelden (ADR-0017).

### Bevestiging

Elk scenario draagt een gedragsnummer en de SSOT-commit waaruit het is geschreven; de onafhankelijke toetsing van scenario's aan de SSOT wordt vastgelegd; dezelfde scenario's twee keer draaien geeft dezelfde tests.

## Meer informatie

Gerelateerd: [ADR-0002](0002-every-ssot-change-passes-a-valid-spec-check.md), [ADR-0014](0014-grounded-no-rule-without-a-traced-test.md), [ADR-0017](0017-hardening-depth-versus-iteration-time.md), [ADR-0037](0037-ssot-health-is-checked-before-tests-are-generated.md), [ADR-0038](0038-checks-are-independent-and-proven.md), [ADR-0044](0044-people-can-continue-without-ai.md)
