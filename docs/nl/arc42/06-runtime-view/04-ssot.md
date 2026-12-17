**Nederlands** · [English](../../../en/arc42/06-runtime-view/04-ssot.md)

# Single source of truth

Het bedoelde gedrag vastleggen in een vorm die domeinexperts kunnen lezen en waar agents op kunnen bouwen.

## Contract

**Gaat erin**

- Concepten uit de intake, besliste verschillen, gemandateerde besluiten, fouten.

**Komt eruit**

- Gebruikersflows, achtergrondprocessen, bedrijfsregels, uitwerking op PRD-niveau, een begrippenlijst en de ledger.
- Input voor het functioneel ontwerp, het plan en de scenario's.

**Moet daarna waar zijn**

- Elke wijziging heeft een ledgerregel (gezag).
- Elke pull request die de SSOT wijzigt, doorstaat de health checks in CI en een review in een verse sessie voordat hij wordt gemerged (geldigheid).
- Elk gedrag krijgt gelabelde scenario's, gecontroleerd bij elke pull request (herleidbaarheid).

## Wie

Agents schrijven en controleren; domeinexperts lezen en beslissen.

## AI-inzet

AI MAG SSOT-wijzigingen opstellen. Health checks draaien in CI en in een verse sessie, nooit door de agent die de wijziging maakte. Daarbinnen kiest de organisatie welke AI, als die er al is, wordt ingezet ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).

## Huidige methoden (inwisselbaar)

- RULE-bestanden met een zoeklaag (huidige keuze bij UWV, zie de wiki).

## Besluiten

[ADR-0001](../../adr/0001-ssot-is-the-hub.md), [ADR-0002](../../adr/0002-every-ssot-change-passes-a-valid-spec-check.md), [ADR-0003](../../adr/0003-accountability-instead-of-proof.md), [ADR-0009](../../adr/0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0010](../../adr/0010-ledger-entries-are-superseded-never-overwritten.md), [ADR-0033](../../adr/0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md), [ADR-0037](../../adr/0037-ssot-health-is-checked-before-tests-are-generated.md), [ADR-0038](../../adr/0038-checks-are-independent-and-proven.md)
