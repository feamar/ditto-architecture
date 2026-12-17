---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0037-ssot-health-is-checked-before-tests-are-generated.md)

# ADR-0037: De gezondheid van de SSOT wordt getoetst voordat er tests komen

## Context en probleemstelling

Agents schrijven de tests op basis van de SSOT (ADR-0036), dus een fout in de spec wordt een fout in de tests. Slechte spec levert slechte tests op. Dat is te voorkomen door de gezondheid van de SSOT te toetsen voordat een wijziging wordt gemerged, in plaats van achteraf de code te beoordelen op of die klopt.

## Overwogen opties

* Een hardening agent beoordeelt de code achteraf op of die klopt
* Health checks op de SSOT vóór de merge; tests alleen vanuit een gemergde SSOT

## Besluit

Gekozen optie: "Health checks op de SSOT vóór de merge; tests alleen vanuit een gemergde SSOT", omdat slechte spec levert slechte tests op, en de spec eerst toetsen voorkomt dat.

* Elke pull request die de SSOT wijzigt, MOET de SSOT-health checks in CI doorstaan, samen met een review in een verse sessie (ADR-0038), voordat hij wordt gemerged:
  * Geldige spec (ADR-0002): geen tegenstrijdigheden, geen dubbelzinnigheid, elke term in de begrippenlijst, geen onopgeloste valkuilen.
  * Geen verboden woorden: de begrippenlijst noemt per term de woorden die je er niet voor gebruikt, en houdt een lijst bij van vervallen termen. Geen van beide MAG in de SSOT voorkomen.
  * Volledige regels: elke regel MOET het normale geval, de foutgevallen en de randgevallen noemen, zodat de scenario's die eruit voortkomen alle drie dekken.
  * Niets onbeslists als vaststaand: elke regel MOET een status in de ledger hebben. Alles wat nog niet besloten is, MOET een open vraag zijn in de open wiki, met een niveau (groot: kan de architectuur veranderen; middel: verandert gedrag; klein: een implementatiedetail), een status, en wie het antwoord nodig heeft.
  * Geen verborgen aannames: elke overtuiging waar de SSOT op steunt en die niemand koos, MOET zijn vastgelegd met wat haar onjuist zou maken, hoe dat zou blijken, hoeveel er breekt als ze onjuist is, en een terugvaloptie. Risicovolle aannames worden opgelost bij de gate voor het functioneel ontwerp (ADR-0041), niet bij elke pull request.
  * Valkuilen met vindplaats en datum: elke valkuil MOET noemen waar hij zit en wanneer hij voor het laatst is gecontroleerd.
  * Elke regel noemt zijn bron: een regel die uit een legacysysteem is gehaald, MOET de plek in de legacycode noemen waar hij vandaan komt; een greenfieldregel MOET het besluit, het prototype of de AI-invulling noemen waar hij vandaan komt.
* Agents MOGEN alleen scenario's schrijven op basis van een gemergde SSOT, zodat tests alleen ooit worden geschreven vanuit een spec die haar health checks doorstond.
* Kwaliteit wordt getoetst aan de spec, niet aan de code: de code wordt beoordeeld door de tests. Hoe checks draaien, regelt ADR-0038.

### Gevolgen

* ADR-0016 (een beoordeling achteraf van of de implementatie klopt) is vervangen: de vraag verschuift naar de SSOT.

### Bevestiging

Elke health check rapporteert apart; elk scenario legt vast uit welke SSOT-versie het is geschreven, en die versie moet haar health checks hebben doorstaan.

## Meer informatie

Gerelateerd: [ADR-0002](0002-every-ssot-change-passes-a-valid-spec-check.md), [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0016](superseded/0016-what-makes-sense-means-for-the-hardening-agent.md), [ADR-0036](0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md), [ADR-0038](0038-checks-are-independent-and-proven.md)
