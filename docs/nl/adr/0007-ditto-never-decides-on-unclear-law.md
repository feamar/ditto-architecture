---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0007-ditto-never-decides-on-unclear-law.md)

# ADR-0007: Ditto beslist nooit over onduidelijke wetgeving

## Context en probleemstelling

Een agent die gist wat onduidelijke wetgeving betekent, neemt een beleidsbesluit waar niemand toestemming voor gaf.

## Overwogen opties

* Nog niet vastgelegd; er is maar één optie besproken.

## Besluit

* Bij onduidelijke wetgeving MOGEN agents NIET beslissen. De vraag MOET worden geëscaleerd naar de commissie en vastgelegd in de ledger.

### Gevolgen

* Onduidelijke wetgeving wordt zichtbaar, in plaats van stil in code te worden opgelost.

### Bevestiging

Het escalatielogboek toont elke vraag over onduidelijke wetgeving; geen ledgerregel over onduidelijke wetgeving mist het gezag van de commissie.

## Meer informatie

Gerelateerd: [ADR-0006](0006-the-target-system-implements-policy-not-law.md), [ADR-0008](0008-legal-risk-escalates-to-a-board-member.md)
