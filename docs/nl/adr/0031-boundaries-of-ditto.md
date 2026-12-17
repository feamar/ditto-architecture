---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0031-boundaries-of-ditto.md)

# ADR-0031: Grenzen van Ditto

## Context en probleemstelling

Reviewers moeten weten wat Ditto niet dekt.

## Overwogen opties

* Nog niet vastgelegd; er is maar één optie besproken.

## Besluit

* Buiten scope: diepgaande toetsing aan wetten en normen (door de organisatie, bij UWV de AI-afdeling; mogelijke uitbreiding).
* De organisatie, niet per project: infrastructuur, omgevingen en hardware.
* Uitgesteld: data-integriteit na een rollback (ADR-0028); hoe UWV het publiek over Ditto vertelt.
* Niet beschreven: de mensen die Ditto zelf ontwikkelen. Ditto beschrijft de rollen in een project dat het gebruikt; hoe Ditto wordt beheerd, is geen deel van Ditto. De besluitnemer in deze ADR's (de architectuureigenaar) hoort bij het eigen bestuur van deze repository, niet bij Ditto.

### Bevestiging

Reviewers kunnen elke grens toetsen aan de stapdocumenten.

## Meer informatie

Gerelateerd: [ADR-0006](0006-the-target-system-implements-policy-not-law.md), [ADR-0028](0028-data-integrity-after-a-rollback.md), [ADR-0029](0029-three-layers.md)
