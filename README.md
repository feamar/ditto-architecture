**Nederlands** · [English](docs/en/README.md)

# Ditto-architectuur

**[Open de architectuurkaart →](https://feamar.github.io/ditto-architecture/map/?lang=nl)** Klik op een blok om in te zoomen; tabbladen wisselen tussen structuur, werking en deployment.

[![Systeemcontext van Ditto: de mensen en systemen rondom Ditto](docs/map/context.png)](https://feamar.github.io/ditto-architecture/map/?lang=nl)

Ditto is een AI-gedreven raamwerk voor de ontwikkelcyclus, om legacysystemen bij grote publieke organisaties zoals UWV te vervangen en om nieuwe systemen te bouwen. Deze repository bevat de architectuur ervan: de overdracht waaruit UWV zijn wiki opbouwt en waarmee de AI van projectteams het proces bepaalt dat zij volgen.

> **Status: werkversie.** Besluiten met de status Voorgesteld of In afwachting staan nog open.

## In één alinea

Een legacysysteem kan niet formeel bewezen gelijk zijn aan zijn herbouw. Ditto vervangt bewijs door verantwoording: elk gedrag is herleidbaar tot iemand die het mocht kiezen. Het bedoelde gedrag staat in één single source of truth (SSOT) die domeinexperts kunnen lezen. AI schrijft dat gedrag als testscenario's in een DSL, die een deterministische implementatie draait, en schrijft het ontwerp, het plan en de code; mensen controleren dat; en het resultaat wordt uitgeleverd met een eenvoudige weg terug. De herbouw is goed genoeg wanneer gemandateerde domeinexperts het oude en het nieuwe systeem niet meer uit elkaar kunnen houden, en elk bewust verschil is vastgelegd.

## Zo lees je deze repository

De architectuur volgt de indeling van [arc42](https://arc42.org); de diagrammen volgen het [C4-model](https://c4model.com).

| Onderdeel | |
|---|---|
| [Kaart](https://feamar.github.io/ditto-architecture/map/?lang=nl) ([bron](docs/map/index.html)) | Klikbare diagrammen: structuur (C4), werking en deployment. Klik op een blok om in te zoomen. |
| [1. Inleiding en doelen](docs/nl/arc42/01-introduction-and-goals.md) | Waar Ditto voor is, kwaliteitsdoelen, belanghebbenden |
| [2. Randvoorwaarden](docs/nl/arc42/02-constraints.md) | Wat niet te veranderen is |
| [3. Context en scope](docs/nl/arc42/03-context-and-scope.md) | Wie en wat er rond Ditto is; drie lagen; buiten scope |
| [4. Oplossingsstrategie](docs/nl/arc42/04-solution-strategy.md) | De paar grote ideeën |
| [5. Bouwstenen](docs/nl/arc42/05-building-block-view.md) | Containers en onderdelen |
| [6. Werking](docs/nl/arc42/06-runtime-view/README.md) | Elke stap in de levensloop als contract |
| [7. Deployment](docs/nl/arc42/07-deployment-view.md) | OTAP, CI/CD, doelserver, I/O-laag |
| [8. Overkoepelende concepten](docs/nl/arc42/08-crosscutting-concepts.md) | Ledger, gezag, geldige spec, Grounded, transparantie |
| [9. Architectuurbesluiten](docs/nl/adr/README.md) | Elk besluit, genummerd (MADR) |
| [10. Kwaliteitseisen](docs/nl/arc42/10-quality-requirements.md) | Hoe de kwaliteitsdoelen worden gemeten |
| [11. Risico's en technische schuld](docs/nl/arc42/11-risks-and-technical-debt.md) | Open besluiten en risico's |
| [12. Begrippenlijst](docs/nl/arc42/12-glossary.md) | Eén betekenis per term |
| [Bronnen](docs/nl/sources.md) | Werk van anderen waar Ditto uit put |
| [AGENTS.md](AGENTS.md) | Instructies voor AI-agents die deze repository lezen (Engels) |

## Principes

- **Beschrijvend, niet voorschrijvend.** Ditto beschrijft wat elke stap moet opleveren, niet welke tools of AI je gebruikt. Beproefde methoden zijn inwisselbaar, en de organisatie die Ditto gebruikt kiest binnen het contract van elke stap de AI-inzet die past bij doel en planning (ADR-0030, ADR-0040).
- **Mensen kunnen altijd zonder AI verder.** Elk document is leesbaar voor mensen en volgt een standaard die is afgeleid van RUP (ADR-0044, ADR-0045).
- **Verantwoording in plaats van bewijs** (ADR-0003). UWV kan zich geen publieke misser met AI veroorloven, dus verantwoording gaat voor snelheid.
- **De SSOT is de spil**; niets verandert gedrag behalve via de SSOT (ADR-0001).
- **Drie checks op elke SSOT-wijziging**: gezag (ledger), geldigheid (health checks), herleidbaarheid (Grounded).
- **Mensen beslissen** bij elke go/no-go-gate (ADR-0041).
- **Standaard transparant** (ADR-0034).
- **Dogfooding**: deze repository volgt dezelfde regels als een SSOT (ADR-0032).
- **Nederlands en Engels**: alle documentatie in beide talen, met Nederlands als standaard (ADR-0048).

## Voor wie

Eerst interne en externe reviewers; nieuwe leden van een projectteam, die binnen een dag moeten kunnen bijdragen aan een project dat Ditto gebruikt; de AI waarmee projectteams hun proces bepalen; en later het publiek.

## Over deze repository

Ditto beschrijft de mensen in een project dat het gebruikt (het projectteam), niet de mensen die Ditto zelf ontwikkelen (de Ditto-beheerders). Het eigen bestuur van deze repository staat daarom hier, niet in de architectuur:

- De **architectuureigenaar** beslist over de ADR's en staat erin als besluitnemer.
- Issues en pull requests hier gaan over de architectuur van Ditto. Iedereen kan een issue openen om iets te bevragen of voor te stellen; wijzigingen komen als pull requests die een ADR toevoegen of wijzigen.
- Besluiten in een project dat Ditto gebruikt, zoals wat het Target System moet doen, horen hier niet. Die lopen via de open wiki van dat project.
- Zolang de architectuur een werkversie is, corrigeert de architectuureigenaar ADR's op hun plek; de git-geschiedenis toont elke wijziging. Na de review worden geaccepteerde ADR's vervangen, nooit herschreven.
