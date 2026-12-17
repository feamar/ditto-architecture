---
status: proposed
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0028-data-integrity-after-a-rollback.md)

# ADR-0028: Data-integriteit na een rollback

## Context en probleemstelling

Data die green tijdens een mislukte canary schreef, moet misschien hersteld worden. De systemen van UWV documenteren vooral en betalen niet direct uit, dus dit is niet urgent.

## Overwogen opties

* Nu al alleen toevoegende schemawijzigingen en gelabelde schrijfacties ontwerpen
* Later standaard DevOps-strategieën inpassen

## Besluit

Gekozen optie: "Later standaard DevOps-strategieën inpassen", omdat de systemen van UWV documenteren vooral en betalen niet direct uit, dus gevolgen komen langzaam en de aandacht is nu beter elders besteed.

* Wordt later ingevuld vanuit standaard DevOps-strategieën.

### Bevestiging

Wordt samen met het besluit bepaald.

## Meer informatie

Uitgesteld: een placeholder die later wordt ingevuld.

Gerelateerd: [ADR-0027](0027-canary-and-rollback-triggers.md)
