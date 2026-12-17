---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0042-phasing-out-the-legacy-system.md)

# ADR-0042: Het legacysysteem uitfaseren

## Context en probleemstelling

Ditto vervangt legacysystemen, dus het oude systeem uitzetten hoort bij het werk en is geen bijzaak.

## Overwogen opties

* Nog niet vastgelegd; er is maar één optie besproken.

## Besluit

* Het legacysysteem wordt pas uitgefaseerd na een go/no-go-besluit (ADR-0041).
* De gebruikers MOETEN worden geïnformeerd voordat het uitgaat.
* De data, het geëxtraheerde gedrag en de legacycode MOETEN worden gearchiveerd, zodat elk eerder besluit herleidbaar blijft.
* Het uitfaseren MOET worden vastgelegd in de ledger.

### Gevolgen

* Bewaartermijnen en hoe gearchiveerde data leesbaar blijft, zijn nog open.

### Bevestiging

Een uitfasering heeft een gatebesluit, een vastlegging dat gebruikers zijn geïnformeerd, en een archieflocatie in de ledger.

## Meer informatie

Gerelateerd: [ADR-0003](0003-accountability-instead-of-proof.md), [ADR-0025](0025-parallel-run-gates-real-releases.md), [ADR-0041](0041-go-no-go-gates.md)
