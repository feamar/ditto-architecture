---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0030-ditto-is-descriptive-not-prescriptive.md)

# ADR-0030: Ditto is beschrijvend, niet voorschrijvend

## Context en probleemstelling

Anderen doen nuttig werk aan vergelijkbare problemen, en techniek en inzicht blijven zich ontwikkelen.

## Overwogen opties

* Nog niet vastgelegd; er is maar één optie besproken.

## Besluit

* Elke stap in de levensloop is vastgelegd als contract: wat erin gaat, wat eruit komt, en wat daarna waar moet zijn.
* Elke beproefde aanpak die aan het contract voldoet, MAG worden ingezet.
* De checks op elke SSOT-wijziging (ledger, valid spec, Grounded) zijn contracten, geen methoden.

### Gevolgen

* Reviewers krijgen vaste garanties, terwijl de technieken eronder kunnen veranderen.

### Bevestiging

Elk stapdocument noemt zijn contract los van zijn huidige methoden.

## Meer informatie

Gerelateerd: [ADR-0002](0002-every-ssot-change-passes-a-valid-spec-check.md), [ADR-0014](0014-grounded-no-rule-without-a-traced-test.md), [ADR-0033](0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md)
