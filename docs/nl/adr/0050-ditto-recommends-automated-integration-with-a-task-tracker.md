---
status: proposed
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0050-ditto-recommends-automated-integration-with-a-task-tracker.md)

# ADR-0050: Ditto raadt een geautomatiseerde koppeling met een tasktracker aan

## Context en probleemstelling

Bijna elke organisatie wil weten welke taken er in een project zijn vastgesteld en hoe ze vorderen, en zoekt dat in een tasktracker, zoals Jira of de issues van een GitHub-repository. Een tasktracker met de hand bijhouden is werk dat achterloopt. Ditto weet uit de SSOT, de ledger en de open wiki al wat er is vastgesteld en hoe ver het is. Welke tasktracker wordt gebruikt, kiest de organisatie: Ditto is beschrijvend (ADR-0030).

## Overwogen opties

* Nog niet vastgelegd; er is maar één optie besproken.

## Besluit

* Ditto raadt aan elk project automatisch te koppelen aan een tasktracker. De organisatie MAG elke tasktracker kiezen; Ditto MAG NIET voorschrijven welke.
* Waar een project is gekoppeld, MOETEN AI-agents de taken aanmaken en bijwerken, binnen de AI-inzet die de organisatie koos (ADR-0040).
* Taken MOETEN de functionele voortgang volgen, zoals de gebruikersflows en achtergrondprocessen in de SSOT, en de interacties met domeinexperts en technische experts: open vragen, besluiten en validaties (ADR-0012, ADR-0047). Elke taak MOET verwijzen naar het SSOT-onderdeel, de ledgerregel of de vraag in de open wiki die ze volgt.
* De voortgang van een taak MOET worden afgeleid uit de SSOT, de ledger en de open wiki. De tasktracker is een weergave daarvan: zij blijven de bron (ADR-0001), en niets wat alleen in de tasktracker verandert, verandert wat het Target System doet.
* Zonder AI MOGEN mensen de tasktracker met de hand bijhouden vanuit dezelfde bronnen (ADR-0044).

### Gevolgen

* De organisatie ziet welke taken er zijn vastgesteld en hoe ze vorderen, in de tasktracker die ze al gebruikt, zonder dat het projectteam die met de hand bijwerkt. Fouten gaan al naar hetzelfde systeem (ADR-0033).

### Bevestiging

Elke taak in een gekoppelde tasktracker verwijst naar het SSOT-onderdeel, de ledgerregel of de vraag in de open wiki die ze volgt, en haar status klopt met wat die bron zegt.

## Meer informatie

Gerelateerd: [ADR-0001](0001-ssot-is-the-hub.md), [ADR-0012](0012-decision-timebox-and-the-open-wiki.md), [ADR-0030](0030-ditto-is-descriptive-not-prescriptive.md), [ADR-0034](0034-transparency-dashboard.md), [ADR-0034](0034-transparency-dashboard.md), [ADR-0040](0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md), [ADR-0044](0044-people-can-continue-without-ai.md), [ADR-0047](0047-experts-validate-every-delivered-item.md)
