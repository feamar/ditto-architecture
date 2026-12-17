**Nederlands** · [English](../../../en/arc42/06-runtime-view/05-functional-design.md)

# Functioneel ontwerp

Elk gedrag door de onderdelen van het Target System lopen, en het ontwerp afsluiten met de belangrijkste gate.

## Contract

**Gaat erin**

- Een gemergde SSOT die zijn health checks doorstond.

**Komt eruit**

- Een functioneel ontwerp (architectuur) waar elk gedrag doorheen is gelopen.
- Een go/no-go-besluit: functioneel ontwerp af.

**Moet daarna waar zijn**

- Het functioneel ontwerp is onafhankelijk gereviewd.
- Elke risicovolle aanname heeft een PoC, een besluit waardoor ze er niet meer toe doet, of een aanvaard risico.
- De besluiten waarop het rust, zijn bevestigd in de ledger.
- Benoemde mensen beslissen over de gate.

## Wie

Agents maken een concept; een onafhankelijke reviewer controleert; benoemde, gemandateerde mensen beslissen over de gate.

## AI-inzet

AI MAG het functioneel ontwerp opstellen. Mensen reviewen het en beslissen over de gate. Daarbinnen kiest de organisatie welke AI, als die er al is, wordt ingezet ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).

## Huidige methoden (inwisselbaar)

- Een architectuurdocument afgeleid van het Software Architecture Document uit RUP.
- PoC's voor risicovolle aannames.

## Besluiten

[ADR-0037](../../adr/0037-ssot-health-is-checked-before-tests-are-generated.md), [ADR-0041](../../adr/0041-go-no-go-gates.md), [ADR-0046](../../adr/0046-the-ssot-s-document-set.md)
