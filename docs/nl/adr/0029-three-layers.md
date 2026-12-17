---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0029-three-layers.md)

# ADR-0029: Drie lagen

## Context en probleemstelling

Sommige dingen worden één keer voor de organisatie geregeld, andere per project, en sommige horen voor iedereen open te zijn.

## Overwogen opties

* Twee lagen: project en organisatie
* Drie lagen: open-sourcekern, organisatie, project

## Besluit

Gekozen optie: "Drie lagen: open-sourcekern, organisatie, project", omdat een open-sourcekern laat iedereen nagaan hoe Ditto werkt.

* Open-sourcekern: het Ditto-proces en de Claude Code-plugin (MIT-licentie).
* Organisatie: wat de organisatie die Ditto gebruikt één keer regelt voor al haar projecten: bestuurlijke steun, codeerregels (bij UWV de Enterprise Repo), CI/CD, OTAP-omgevingen, hardware, productiemetingen, een dashboard over projecten heen.
* Project: intake, SSOT en ledger, bouwen, release en het projectdashboard.

### Gevolgen

* Waar precies de grens ligt tussen de kern en de organisatie, is open.

### Bevestiging

De documentatie van elk onderdeel noemt de laag waar het bij hoort.

## Meer informatie

Gerelateerd: [ADR-0015](0015-design-and-code-follow-the-enterprise-repo.md), [ADR-0034](0034-transparency-dashboard.md)
