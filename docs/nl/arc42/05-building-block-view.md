**Nederlands** · [English](../../en/arc42/05-building-block-view.md)

# 5. Bouwstenen

Open de [kaart](../../map/index.html#containers) voor de klikbare C4-diagrammen.

## Niveau 2: containers

| Container | Verantwoordelijkheid | Soort |
|---|---|---|
| Extractieharnas | Haalt gedrag uit legacycode | Tool (harnas) |
| Open wiki | Waar experts vragen beantwoorden en mandaten vormen; bevat ook het dashboard | Samenwerkingstool |
| SSOT | Flows, processen, regels, begrippenlijst en de ledger | Opslag |
| Scenario-agent | Schrijft elk gedrag als gelabelde scenario's in een DSL | Agent |
| Testimplementatie | Draait de DSL-scenario's als tests, deterministisch | Deterministische tool |
| Ontwerp- en planagents | Delen het werk op in werkpakketten; schrijven het HLD en het LLD per werkeenheid | Agents, gecontroleerd door mensen |
| Bouwagents | Bouwen onafhankelijke werkpakketten parallel tot elke test groen is | Agents |

De checks (health checks, scenariocheck, Grounded) zijn geen containers: ze draaien in CI bij elke pull request, gevolgd door een review in een verse sessie. Zie de [werking](06-runtime-view/09-build.md).

Buiten Ditto: Enterprise Repo, CI/CD, doelserver, en de tasktracker, als de organisatie er een koppelt (ADR-0050).

## Niveau 3: SSOT

Gebruikersflows, achtergrondprocessen, bedrijfsregels, uitwerking op PRD-niveau met ondubbelzinnig gemaakte valkuilen, de begrippenlijst en de ledger.

## Niveau 3: ontwerp- en planagents

De ontwerpagent schrijft HLD en LLD binnen de regels van de Enterprise Repo; ontwikkelaars controleren ze. De planagent deelt het werk op in werkpakketten, vóór het technisch ontwerp; een mens controleert de opdeling en het akkoord is een ledgerregel.
