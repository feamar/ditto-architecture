---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0039-plan-structure-check.md)

# ADR-0039: Structuurcheck van het plan

## Context en probleemstelling

Een plan met ontbrekende of kringvormige afhankelijkheden, of een gedrag dat geen werkpakket levert, laat gaten door naar het bouwen.

## Overwogen opties

* Nog niet vastgelegd; er is maar één optie besproken.

## Besluit

* Voordat er gebouwd wordt, MOET het plan een structuurcheck doorstaan: geen kringafhankelijkheden, geen afhankelijkheid van iets dat niet bestaat, en elk gedrag in de SSOT geleverd door een werkpakket.

### Gevolgen

* Versterkt Grounded: een regel wordt niet alleen getest, maar ook gepland.

### Bevestiging

De structuurcheck draait voordat het eerste werkpakket begint, en het resultaat staat op het dashboard.

## Meer informatie

Gerelateerd: [ADR-0014](0014-grounded-no-rule-without-a-traced-test.md), [ADR-0019](0019-the-plan-enables-parallel-building.md), [ADR-0038](0038-checks-are-independent-and-proven.md)
