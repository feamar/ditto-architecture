---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md)

# ADR-0033: Een fout in het product is een fout in de SSOT

## Context en probleemstelling

Zodra tests, ontwerp en plan uit de SSOT zijn afgeleid en gehard, betekent verkeerd gedrag dat de SSOT het verkeerd of onvolledig beschreef.

## Overwogen opties

* Fouten in de code oplossen
* Fouten in de SSOT oplossen en opnieuw afleiden

## Besluit

Gekozen optie: "Fouten in de SSOT oplossen en opnieuw afleiden", omdat afgeleide artefacten mogen nooit loskomen van de SSOT.

* Fouten en afwijkingen van verwacht gedrag MOETEN worden vastgelegd, vanuit de wiki gekoppeld aan de tasktracker (ADR-0050), en opgelost in de SSOT, niet in de code.

### Bevestiging

Elk foutticket verwijst naar de SSOT-wijziging die de fout oplost.

## Meer informatie

Gerelateerd: [ADR-0001](0001-ssot-is-the-hub.md), [ADR-0014](0014-grounded-no-rule-without-a-traced-test.md)
