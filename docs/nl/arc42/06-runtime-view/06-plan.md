**Nederlands** · [English](../../../en/arc42/06-runtime-view/06-plan.md)

# Plan

Het werk opdelen in werkpakketten, vóór enig technisch ontwerp.

## Contract

**Gaat erin**

- Een functioneel ontwerp dat zijn gate doorstond.

**Komt eruit**

- Werkpakketten, elk gemarkeerd als onafhankelijk of afhankelijk.

**Moet daarna waar zijn**

- Het plan doorstaat de structuurcheck: geen kringafhankelijkheden, geen ontbrekende afhankelijkheden, elk gedrag geleverd door een werkpakket.
- Een mens controleert de parallelle opdeling, vastgelegd in de ledger.

## Wie

Een planagent; een mens controleert.

## AI-inzet

AI MAG de werkpakketten voorstellen. Een mens controleert de parallelle opdeling. Daarbinnen kiest de organisatie welke AI, als die er al is, wordt ingezet ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).

## Huidige methoden (inwisselbaar)

- Werkpakketten die onafhankelijke bouwagents parallel kunnen oppakken.

## Nog open

- Instructies voor de planagent over valkuilen bij parallel werk ([ADR-0021](../../adr/0021-plan-agent-instructions-on-parallel-pitfalls.md)).

## Besluiten

[ADR-0019](../../adr/0019-the-plan-enables-parallel-building.md), [ADR-0020](../../adr/0020-parallel-split-ai-suggests-a-person-verifies.md), [ADR-0021](../../adr/0021-plan-agent-instructions-on-parallel-pitfalls.md), [ADR-0039](../../adr/0039-plan-structure-check.md)
