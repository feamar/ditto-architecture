---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0025-parallel-run-gates-real-releases.md)

# ADR-0025: De parallelle run is de poort voor echte releases

## Context en probleemstelling

Alleen domeinexperts kunnen beoordelen of de herbouw werkt zoals het oude systeem.

## Overwogen opties

* Een parallelle run vóór elke deployment
* Een parallelle run alleen vóór echte canary-releases; demo's zijn uitgezonderd

## Besluit

Gekozen optie: "Een parallelle run alleen vóór echte canary-releases; demo's zijn uitgezonderd", omdat vroege deployments zijn agile artefacten om van te leren, geen releases.

* Voordat het legacysysteem wordt uitgefaseerd, MOETEN gemandateerde domeinexperts oud en nieuw vergelijken op productiedata, inclusief uitvoerproducten zoals het verzoek van een burger om zijn dossier in te zien.
* De run valideert ook een eventuele datamigratie, bijvoorbeeld van OpenVMS naar Linux of Windows.
* De run eindigt als experts gedurende een vaste periode geen verschillen vinden. Verschillen gaan naar de open wiki.

### Gevolgen

* Hoe lang 'geen verschillen' moet duren, en wie de experts mandateert, is open.

### Bevestiging

Het akkoord van de experts op de periode zonder verschillen staat in de ledger vóór de eerste canary.

## Meer informatie

Gerelateerd: [ADR-0003](0003-accountability-instead-of-proof.md), [ADR-0012](0012-decision-timebox-and-the-open-wiki.md), [ADR-0026](0026-demo-releases-versus-production-releases.md)
