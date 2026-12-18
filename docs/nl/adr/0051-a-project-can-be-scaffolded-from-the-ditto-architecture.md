---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0051-a-project-can-be-scaffolded-from-the-ditto-architecture.md)

# ADR-0051: Een project kan worden opgezet vanuit de Ditto-architectuur

## Context en probleemstelling

Elk project dat Ditto gebruikt, zet dezelfde dingen op: de documentenset van de SSOT, de ledger, de begrippenlijst, de open wiki met het dashboard, de checks op elke pull request, en de instructies voor agents. Dat met de hand doen is traag, en projecten groeien uit elkaar. Een project dat toegang heeft tot deze architectuur, moet zichzelf snel kunnen opzetten en aan de slag kunnen. Gepland voor de volgende versie.

## Overwogen opties

* Een template-repository
* Een opdracht in de Ditto-plugin
* Instructies die een agent volgt

## Besluit

Gekozen optie: "Instructies die een agent volgt", omdat .

* Ditto MOET een scaffold bieden: een manier waarop een project dat toegang heeft tot deze architectuur, zichzelf in één keer opzet.
* De scaffold MOET opzetten wat elk project nodig heeft: de documentenset van de SSOT (ADR-0046), een lege ledger (ADR-0010), een begrippenlijst, de open wiki met het dashboard (ADR-0012, ADR-0034), de checks op elke pull request (ADR-0014, ADR-0037, ADR-0038, ADR-0049), en de instructies voor agents.
* Alles wat de scaffold opzet, MOET leesbaar en bruikbaar zijn voor mensen zonder AI (ADR-0044) en de documentatiestandaard volgen (ADR-0045).
* De scaffold MAG NIET de keuzes maken die bij de organisatie horen: de AI-inzet (ADR-0040), de tasktracker (ADR-0050), en CI/CD en omgevingen (ADR-0029). Hij MOET elk daarvan laten staan als gemarkeerd open punt dat de organisatie invult.
* Als een aanvaarde ADR verandert wat een project nodig heeft, MOET de scaffold mee veranderen.

### Gevolgen

* Nieuwe projecten beginnen op dezelfde manier, en snel. De scaffold hangt af van ADR-0046, die nog voorgesteld is: tot die is aanvaard, is de documentenset die de scaffold aanmaakt voorlopig.

### Bevestiging

Een project dat met de scaffold is opgezet, doorstaat elke check bij zijn eerste pull request, en noemt elke keuze van de organisatie als open punt.

## Meer informatie

Gerelateerd: [ADR-0029](0029-three-layers.md), [ADR-0030](0030-ditto-is-descriptive-not-prescriptive.md), [ADR-0040](0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md), [ADR-0044](0044-people-can-continue-without-ai.md), [ADR-0046](0046-the-ssot-s-document-set.md), [ADR-0050](0050-ditto-recommends-automated-integration-with-a-task-tracker.md)
