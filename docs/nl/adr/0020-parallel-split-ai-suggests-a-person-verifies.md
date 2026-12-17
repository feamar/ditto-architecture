---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0020-parallel-split-ai-suggests-a-person-verifies.md)

# ADR-0020: Parallelle opdeling: AI stelt voor, een mens controleert

## Context en probleemstelling

Agents die parallel bouwen, gaan meestal mis waar hun delen elkaar raken.

## Overwogen opties

* De interfaces van elk domein vastleggen in het LLD en integratietests toevoegen
* AI stelt de opdeling voor en een mens controleert haar

## Besluit

Gekozen optie: "AI stelt de opdeling voor en een mens controleert haar", omdat een mens in de lus vangt wat instructies missen, en de planagent krijgt instructies voor veelvoorkomende valkuilen (ADR-0021).

* De AI stelt voor welke delen parallel gebouwd kunnen worden. Een mens MOET de opdeling controleren.
* Het akkoord van die persoon MOET als ledgerregel worden vastgelegd.

### Gevolgen

* Reviewers zien wie elke parallelle opdeling goedkeurde.

### Bevestiging

Elk plan met parallelle delen heeft een akkoord in de ledger.

## Meer informatie

Gerelateerd: [ADR-0019](0019-the-plan-enables-parallel-building.md), [ADR-0021](0021-plan-agent-instructions-on-parallel-pitfalls.md)
