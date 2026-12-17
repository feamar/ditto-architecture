---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0041-go-no-go-gates.md)

# ADR-0041: Go/no-go-gates

## Context en probleemstelling

Een vervanging mag alleen verder als de mensen die ervoor verantwoordelijk zijn dat zeggen, op een paar bekende momenten.

## Overwogen opties

* Agents beslissen wanneer een stap klaar is
* Benoemde, gemandateerde mensen beslissen bij vijf gates

## Besluit

Gekozen optie: "Benoemde, gemandateerde mensen beslissen bij vijf gates", omdat UWV kan zich geen publieke misser met AI veroorloven, dus mensen blijven verantwoordelijk voor elke stap vooruit.

* Een Ditto-project heeft vijf go/no-go-gates, elk besloten door benoemde, gemandateerde mensen en nooit door een agent:
  * Start: het bedrijfsdoel en de eisen zijn duidelijk, en de AI-inzet voor het project is gekozen en goedgekeurd (ADR-0040).
  * Functioneel ontwerp af, voordat het plan wordt gemaakt. Dit is de belangrijkste gate: het functioneel ontwerp is onafhankelijk gereviewd; elke risicovolle aanname heeft een PoC, een besluit waardoor ze er niet meer toe doet, of een aanvaard risico; en de besluiten waarop het rust, zijn bevestigd in de ledger.
  * Naar acceptatie en implementatie: de SSOT doorstaat haar health checks en de code is volledig groen op A.
  * Naar productie: de parallelle run is goedgekeurd door de gemandateerde experts; gebruikers zijn geïnformeerd over wat er verandert.
  * Wijzigen of uitfaseren: de evaluatie (ADR-0043) laat zien of het Target System verder moet veranderen of moet worden uitgefaseerd.
* Elk gatebesluit MOET een ledgerregel zijn, met wie besliste en op basis van welk bewijs.

### Gevolgen

* De precieze criteria per gate moeten nog worden geschreven.

### Bevestiging

Elke gate heeft een ledgerregel met wie besliste en op basis van welk bewijs.

## Meer informatie

Gerelateerd: [ADR-0003](0003-accountability-instead-of-proof.md), [ADR-0022](0022-only-all-green-snapshots-reach-production.md), [ADR-0025](0025-parallel-run-gates-real-releases.md), [ADR-0040](0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md), [ADR-0042](0042-phasing-out-the-legacy-system.md), [ADR-0043](0043-monitoring-and-evaluation.md)
