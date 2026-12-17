---
status: proposed
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0049-every-build-pull-request-carries-a-source-report.md)

# ADR-0049: Elke build-pull request heeft een bronnenrapport

## Context en probleemstelling

Een build-pull request verandert code voor een of meer gedragingen. Wie hem reviewt, en de gebruikers en domeinexperts die het resultaat later valideren (ADR-0047), moeten zien waar elk gedrag vandaan komt en waar de bronnen het oneens zijn. Elke regel noemt in de SSOT al zijn bron (ADR-0037), maar verspreid over veel documenten. Ingebracht in een review door een lid van een projectteam, en bevestigd door de architectuureigenaar.

## Overwogen opties

* Nog niet vastgelegd; er is maar één optie besproken.

## Besluit

* Elke pull request van een bouwagent MOET een bronnenrapport hebben.
* Voor elk gedrag dat de pull request toevoegt of wijzigt, MOET het bronnenrapport het nummer van het gedrag geven, elke bron waar het vandaan komt (bijvoorbeeld de legacycode, een handleiding of de functionele documentatie) en de status in de ledger.
* Waar die bronnen elkaar tegenspreken, MOET het bronnenrapport dat zeggen en de ledgerregel noemen die het verschil beslechtte (ADR-0035).
* Het bronnenrapport MOET leesbaar zijn voor mensen zonder AI (ADR-0044).
* Het bronnenrapport is de basis voor de review van de pull request (ADR-0038) en voor de validatie van het opgeleverde item door gebruikers en domeinexperts (ADR-0047).

### Gevolgen

* Reviewers en experts zien per pull request waar elke wijziging op rust, zonder in de SSOT te hoeven zoeken.

### Bevestiging

CI controleert dat elke pull request van een bouwagent een bronnenrapport heeft dat elk gedrag dekt dat hij toevoegt of wijzigt.

## Meer informatie

Gerelateerd: [ADR-0035](0035-difference-analysis.md), [ADR-0037](0037-ssot-health-is-checked-before-tests-are-generated.md), [ADR-0038](0038-checks-are-independent-and-proven.md), [ADR-0044](0044-people-can-continue-without-ai.md), [ADR-0047](0047-experts-validate-every-delivered-item.md)
