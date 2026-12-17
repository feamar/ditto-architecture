---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0010-ledger-entries-are-superseded-never-overwritten.md)

# ADR-0010: Ledgerregels worden vervangen, nooit overschreven

## Context en probleemstelling

Besluiten veranderen, bijvoorbeeld als de wet verandert. Ze overschrijven zou verbergen wat het Target System eerder deed en waarom.

## Overwogen opties

* Oude besluiten overschrijven
* Vervangen, en beide zichtbaar houden

## Besluit

Gekozen optie: "Vervangen, en beide zichtbaar houden", omdat iedereen moet kunnen zien wat het Target System toen deed en waarom het veranderde.

* Een nieuw besluit MOET het oude vervangen met een verwijzing en een reden. Beide MOETEN zichtbaar blijven.

### Gevolgen

* Iedereen kan zien wat het Target System op elk moment deed en waarom het veranderde.

### Bevestiging

De ledger wordt alleen aangevuld; de geschiedenis toont elke vervangen regel.

## Meer informatie

Gerelateerd: [ADR-0004](0004-authority-order.md), [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md)
