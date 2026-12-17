---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0003-accountability-instead-of-proof.md)

# ADR-0003: Verantwoording in plaats van bewijs

## Context en probleemstelling

Formeel bewijs dat een herbouw gelijkwaardig is aan een legacysysteem is er niet: systemen zoals IMF op OpenVMS leveren niet de analyses op die een modern systeem zou geven.

## Overwogen opties

* Formeel bewijs van gelijkwaardigheid
* Verantwoording: een ledger plus het oordeel van experts in een parallelle run

## Besluit

Gekozen optie: "Verantwoording: een ledger plus het oordeel van experts in een parallelle run", omdat formeel bewijs is niet mogelijk voor legacysystemen die geen moderne analyses opleveren.

* Elke regel en elk gedrag in de SSOT MOET via een ledgerregel herleidbaar zijn tot een gezaghebbende bron.
* De herbouw is goed genoeg wanneer gemandateerde domeinexperts het oude en het nieuwe systeem in een parallelle run niet meer uit elkaar kunnen houden, en elk bewust verschil in de ledger staat.

### Gevolgen

* Ditto vervangt 'bewijs dat het identiek is' door 'laat zien wie elk gedrag koos'. Het doel is niet identiek gedrag, maar niet te onderscheiden gedrag plus verantwoorde verschillen.

### Bevestiging

Elke regel in de SSOT heeft een ledgerregel, en het akkoord van de experts op de parallelle run is vastgelegd.

## Meer informatie

Gerelateerd: [ADR-0004](0004-authority-order.md), [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0025](0025-parallel-run-gates-real-releases.md)
