---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0044-people-can-continue-without-ai.md)

# ADR-0044: Mensen kunnen zonder AI verder

## Context en probleemstelling

AI kan tijdens een project onbeschikbaar, onbetaalbaar of onaanvaardbaar worden, en UWV kan zich niet veroorloven dan vast te lopen. Ditto heeft daarom een terugvaloptie nodig: na elk aantal stappen met AI moeten mensen zonder AI verder kunnen.

## Overwogen opties

* Documenten alleen voor agents optimaliseren
* Elk artefact leesbaar en bruikbaar voor mensen zonder AI

## Besluit

Gekozen optie: "Elk artefact leesbaar en bruikbaar voor mensen zonder AI", omdat UWV moet een project op elk moment met de hand kunnen voortzetten.

* Elk artefact dat Ditto oplevert, MOET leesbaar en bruikbaar zijn voor mensen zonder AI: de SSOT, de ledger, het technisch ontwerp, het plan, de tests en de code.
* Geen stap MAG haar resultaat alleen achterlaten in een vorm die alleen een AI kan gebruiken. Zoeklagen en indexen zijn hulpmiddelen; de leesbare documenten zijn de bron.
* Instructies voor agents MOETEN in gewone taal zijn geschreven, zodat mensen dezelfde stappen met de hand kunnen volgen.
* Code MOET de richtlijnen uit de Enterprise Repo volgen (ADR-0015), zodat mensen haar kunnen onderhouden.

### Gevolgen

* Ditto maakt UWV nooit afhankelijk van AI. Het betekent ook dat AI in zo weinig stappen kan worden ingezet als de organisatie kiest (ADR-0040).

### Bevestiging

Reviewers kunnen zien dat elk artefact gewone, leesbare tekst is volgens de documentatiestandaard, dat instructies voor agents in gewone taal zijn, en dat geen resultaat alleen in een index of een model bestaat.

## Meer informatie

Gerelateerd: [ADR-0001](0001-ssot-is-the-hub.md), [ADR-0015](0015-design-and-code-follow-the-enterprise-repo.md), [ADR-0040](0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md), [ADR-0045](0045-the-ssot-follows-a-documentation-standard-derived-from-rup.md)
