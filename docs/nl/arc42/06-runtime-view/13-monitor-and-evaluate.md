**Nederlands** · [English](../../../en/arc42/06-runtime-view/13-monitor-and-evaluate.md)

# Monitoren en evalueren

Het Target System en de AI eromheen in productie volgen, en het resultaat beoordelen tegen waar het voor was.

## Contract

**Gaat erin**

- Het draaiende systeem.
- Het bedrijfsdoel en de kwaliteitsdoelen.

**Komt eruit**

- Monitoring en rapportage op het dashboard.
- Een evaluatie per release, in de ledger.

**Moet daarna waar zijn**

- Het Target System wordt gelogd en gemonitord.
- De inzet van AI-agents wordt gelogd en bewaakt op misbruik.
- Elke release wordt beoordeeld tegen het bedrijfsdoel en de kwaliteitsdoelen, niet alleen tegen het legacysysteem.
- De evaluatie voedt de gate voor wijzigen of uitfaseren.

## Wie

Technische experts; de commissie of, later, gemandateerde technische experts; de eigenaren van het bedrijfsdoel.

## AI-inzet

AI MAG helpen monitoren. Mensen evalueren en beslissen. Daarbinnen kiest de organisatie welke AI, als die er al is, wordt ingezet ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).

## Huidige methoden (inwisselbaar)

- Logging en metingen in productie.
- Het transparantiedashboard.

## Nog open

- Hoe misbruik van agents wordt opgemerkt ([ADR-0043](../../adr/0043-monitoring-and-evaluation.md)).

## Besluiten

[ADR-0034](../../adr/0034-transparency-dashboard.md), [ADR-0041](../../adr/0041-go-no-go-gates.md), [ADR-0043](../../adr/0043-monitoring-and-evaluation.md)
