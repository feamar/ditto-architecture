---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0006-the-target-system-implements-policy-not-law.md)

# ADR-0006: Het Target System voert beleid uit, geen wet

## Context en probleemstelling

Wetgeving bereikt een systeem pas nadat ze in beleid is vertaald. Als de wet bovenaan de gezagsvolgorde stond, zouden agents de wet zelf interpreteren.

## Overwogen opties

* De wet bovenaan de gezagsvolgorde
* De SSOT beschrijft beleid; wetgeving komt alleen via beleid binnen

## Besluit

Gekozen optie: "De SSOT beschrijft beleid; wetgeving komt alleen via beleid binnen", omdat wetgeving moet eerst in beleid worden vertaald voordat een systeem haar kan uitvoeren.

* De SSOT beschrijft beleid. Wetgeving komt alleen via beleid binnen.
* De commissie vertaalt wetgeving in beleid; later nemen impactanalisten van de organisatie die rol over.
* Diepgaande toetsing aan wetten en normen doet de organisatie (bij UWV de AI-afdeling) en valt buiten de scope van Ditto (ADR-0031).

### Gevolgen

* Domeinexperts beoordelen of het Target System het beleid goed uitvoert.

### Bevestiging

Regels in de SSOT verwijzen naar het beleid dat ze uitvoeren.

## Meer informatie

Gerelateerd: [ADR-0004](0004-authority-order.md), [ADR-0007](0007-ditto-never-decides-on-unclear-law.md)
