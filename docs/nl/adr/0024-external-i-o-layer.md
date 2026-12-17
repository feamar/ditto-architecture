---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0024-external-i-o-layer.md)

# ADR-0024: Externe I/O-laag

## Context en probleemstelling

De herbouw moet op zijn echte productieserver draaien voordat hij ergens aan gekoppeld is.

## Overwogen opties

* Nog niet vastgelegd; er is maar één optie besproken.

## Besluit

* De doelserver MOET achter een externe I/O-laag staan die het Target System laat werken als een koppeling er nog niet is, API-toegang biedt om te testen, en externe systemen simuleert met webpagina's.

### Gevolgen

* Hoe elke simulator wordt getoetst aan het echte systeem, is open.

### Bevestiging

Vóór livegang is de doelserver alleen bereikbaar via de I/O-laag.

## Meer informatie

Gerelateerd: [ADR-0023](0023-release-flow.md)
