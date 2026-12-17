---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0011-greenfield-ai-fills-gaps-iterate.md)

# ADR-0011: Greenfield: AI vult gaten, itereren

## Context en probleemstelling

Bij greenfield is er geen legacycode om op terug te vallen. Snelle prototypes beantwoorden vragen van gebruikers sneller dan vooraf consensus zoeken.

## Overwogen opties

* De laatst afgesproken versie van het idee blijft staan
* AI vult het gat en markeert het als door AI ingevuld

## Besluit

Gekozen optie: "AI vult het gat en markeert het als door AI ingevuld", omdat snelle prototypes lossen vragen van gebruikers sneller op dan vooraf consensus zoeken.

* Bij greenfield MAG AI een gat zonder besluit invullen, en dat MOET worden gemarkeerd als door AI ingevuld.
* Ditto groeit toe naar het juiste product in plaats van het in één keer goed te willen doen; het doel is risico verkleinen.
* Items met juridisch risico worden nog steeds geëscaleerd (ADR-0008).

### Gevolgen

* Ditto loopt niet vast zonder legacycode; het begint bij het idee en wordt steeds preciezer.

### Bevestiging

Regels die AI invulde, worden op het dashboard geteld en in elke prototyperonde bekeken.

## Meer informatie

Gerelateerd: [ADR-0008](0008-legal-risk-escalates-to-a-board-member.md), [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md)
