---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0008-legal-risk-escalates-to-a-board-member.md)

# ADR-0008: Juridisch risico gaat naar een bestuurder

## Context en probleemstelling

Sommige besluiten dragen juridisch risico dat alleen iemand met verantwoordelijkheid op bestuursniveau mag aanvaarden. Deze initiatieven hebben hoe dan ook bestuurlijke steun nodig.

## Overwogen opties

* De commissie beslist over juridisch risico
* Een bestuurder beslist, eventueel overgedragen aan een clusterleider

## Besluit

Gekozen optie: "Een bestuurder beslist, eventueel overgedragen aan een clusterleider", omdat deze initiatieven hebben hoe dan ook bestuurlijke steun nodig, en juridisch risico vraagt om een benoemde, verantwoordelijke persoon.

* Items met juridisch risico MOETEN op het dashboard verschijnen en worden geëscaleerd naar een bestuurder, die dat MAG overdragen aan een clusterleider.
* Items met juridisch risico MOGEN NIET terugvallen op het legacygedrag.
* Dit geldt ook voor greenfieldprojecten.

### Gevolgen

* Achter elk aanvaard juridisch risico staat een benoemde, verantwoordelijke persoon.

### Bevestiging

Het dashboard toont open juridische risico's; geen regel met juridisch risico heeft de status standaard.

## Meer informatie

Gerelateerd: [ADR-0007](0007-ditto-never-decides-on-unclear-law.md), [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0012](0012-decision-timebox-and-the-open-wiki.md)
