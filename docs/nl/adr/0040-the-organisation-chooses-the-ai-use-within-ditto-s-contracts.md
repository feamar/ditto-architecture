---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)

# ADR-0040: De organisatie kiest de AI-inzet binnen de contracten van Ditto

## Context en probleemstelling

UWV kan zich geen publieke misser met AI veroorloven. Welke AI aanvaardbaar is, hangt af van het doel, de planning en wat de organisatie kan verantwoorden, en dat verandert met techniek en inzicht. Ditto is beschrijvend (ADR-0030), dus legt ook de AI niet vast.

## Overwogen opties

* Ditto schrijft de AI-modellen en tools voor
* De organisatie kiest de AI-inzet binnen de contracten van Ditto

## Besluit

Gekozen optie: "De organisatie kiest de AI-inzet binnen de contracten van Ditto", omdat Ditto is beschrijvend, en de aanvaardbare AI-inzet hangt af van doel, planning en risico.

* Ditto schrijft per stap contracten voor, inclusief waar AI NIET MAG beslissen of iets opleveren: mensen beslissen (ADR-0004), de tests achter de DSL draaien deterministisch (ADR-0036), en mensen nemen elk go/no-go-besluit (ADR-0041).
* Binnen die contracten kiest de organisatie, via wie ze daarvoor mandateert (bij UWV de AI-afdeling), per project en gegeven doel en planning: of AI in een stap wordt ingezet, welke modellen en tools, van welke leverancier, en waar ze draaien.
* Elke keuze MOET in de ledger worden vastgelegd met het akkoord van wie de organisatie mandateerde.
* Elk stapdocument zegt wat AI in die stap wel en niet mag, zodat de organisatie een AI-inzet kan kiezen die daarbij past.

### Gevolgen

* Ditto is bruikbaar met elke AI-inzet die de organisatie goedkeurt, ook met heel weinig AI als het risico daarom vraagt.

### Bevestiging

De ledger van elk project bevat de AI-keuzes met het akkoord van wie de organisatie mandateerde; elk stapdocument heeft een paragraaf AI-inzet.

## Meer informatie

Gerelateerd: [ADR-0004](0004-authority-order.md), [ADR-0030](0030-ditto-is-descriptive-not-prescriptive.md), [ADR-0036](0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md), [ADR-0041](0041-go-no-go-gates.md)
