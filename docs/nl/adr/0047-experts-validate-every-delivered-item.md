---
status: proposed
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0047-experts-validate-every-delivered-item.md)

# ADR-0047: Experts valideren elk opgeleverd item

## Context en probleemstelling

Terugkoppeling hoort niet alleen te komen als fout na een release. Gebruikers en domeinexperts kunnen elk opgeleverd item beoordelen, en wat zij bevestigen is kennis die in de SSOT hoort.

## Overwogen opties

* Nog niet vastgelegd; er is maar één optie besproken.

## Besluit

* Elk opgeleverd item MOET worden gevalideerd door gebruikers en domeinexperts.
* Elke bevestiging of correctie MOET worden vastgelegd in de ledger en door de agents terug de SSOT in worden gebracht.
* In de loop van de tijd weegt het oordeel van experts zwaarder in de SSOT. Tot die tijd is de geëxtraheerde legacycode leidend (ADR-0004).

### Gevolgen

* Geeft een tweede terugkoppelingslus naast fouten, en het bewijs om gezag naar experts te verschuiven.

### Bevestiging

Wordt samen met het besluit bepaald.

## Meer informatie

Gerelateerd: [ADR-0004](0004-authority-order.md), [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0034](0034-transparency-dashboard.md), [ADR-0041](0041-go-no-go-gates.md)
