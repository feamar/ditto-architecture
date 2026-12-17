**Nederlands** · [English](../../en/arc42/08-crosscutting-concepts.md)

# 8. Overkoepelende concepten

## De ledger
Elke regel is herleidbaar tot een gezaghebbende bron. Elke ledgerregel is besloten, standaard of door AI ingevuld, en wordt vervangen, nooit overschreven. Mandaten en akkoorden zijn ook ledgerregels. [ADR-0009](../adr/0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0010](../adr/0010-ledger-entries-are-superseded-never-overwritten.md)

## Gezag
Eerst de commissie, dan gemandateerde technische experts, en de legacycode als standaard. Agents beslissen nooit over onduidelijke wetgeving of juridisch risico. [ADR-0004](../adr/0004-authority-order.md) tot en met [ADR-0008](../adr/0008-legal-risk-escalates-to-a-board-member.md)

## SSOT-health checks
Bij elke pull request die de SSOT wijzigt: in CI, gevolgd door een review in een verse sessie, vóór de merge. Zo wordt geen test geschreven op basis van een spec die niet geslaagd is. Slechte spec levert slechte tests op, dus de kwaliteit wordt getoetst aan de spec, niet aan de code. [ADR-0037](../adr/0037-ssot-health-is-checked-before-tests-are-generated.md)

- Geldige spec: geen tegenstrijdigheden, geen dubbelzinnigheid, elke term in de begrippenlijst, geen onopgeloste valkuilen ([ADR-0002](../adr/0002-every-ssot-change-passes-a-valid-spec-check.md)).
- Geen verboden woorden: geen woord dat de begrippenlijst afraadt, en geen vervallen term.
- Volledige regels: normaal geval, foutgevallen en randgevallen.
- Niets onbeslists als vaststaand: elke regel heeft een status in de ledger; open vragen staan in de wiki, met een niveau.
- Geen verborgen aannames: elke aanname staat vastgelegd met hoe ze onjuist zou blijken; risicovolle worden opgelost bij de gate voor het functioneel ontwerp.
- Valkuilen met vindplaats en datum.
- Elke regel noemt zijn bron: een plek in de legacycode, of een besluit, prototype of AI-invulling bij greenfield.

## Onafhankelijke, beproefde checks
Checks draaien in CI bij elke pull request, gevolgd door een review in een verse sessie, en nooit op het woord van de agent die de wijziging maakte. Een check telt pas mee zodra hij een echte fout heeft gevangen. Elk controlemoment toont wat er veranderde en wat dat raakt. [ADR-0038](../adr/0038-checks-are-independent-and-proven.md)

## Grounded, en tests in een DSL
Een agent schrijft elk gedrag als scenario's in een DSL, gelabeld met het nummer van het gedrag; een deterministische implementatie draait ze, en een script of verse sessie toetst ze aan de SSOT. Grounded blokkeert de merge van een pull request zolang een gedrag dat hij raakt geen scenario's heeft. [ADR-0014](../adr/0014-grounded-no-rule-without-a-traced-test.md), [ADR-0036](../adr/0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md)

## Bronnenrapport
Elke pull request van een bouwagent heeft een bronnenrapport: voor elk gedrag dat hij toevoegt of wijzigt, het nummer van het gedrag, de bronnen, de status in de ledger, en waar de bronnen elkaar tegenspreken, met de ledgerregel die dat beslechtte. CI controleert dat het rapport er is; de review in een verse sessie en de experts die het opgeleverde item valideren, lezen het. [ADR-0049](../adr/0049-every-build-pull-request-carries-a-source-report.md)

## De mens in de lus
AI stelt voor; mensen controleren ontwerpen en de parallelle opdeling. Hun akkoord wordt vastgelegd. [ADR-0020](../adr/0020-parallel-split-ai-suggests-a-person-verifies.md)

## Contracten, geen methoden, en geen AI
Elke stap in de levensloop heeft een vast contract; methoden zijn inwisselbaar. Elke stap zegt wat AI er wel en niet mag, en daarbinnen kiest de organisatie per project de AI-inzet, gegeven doel en planning. [ADR-0030](../adr/0030-ditto-is-descriptive-not-prescriptive.md), [ADR-0040](../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)

## Transparantie
Alles wat meetbaar is, staat op het dashboard, dat deel is van de open wiki van het project. [ADR-0034](../adr/0034-transparency-dashboard.md)

## Taken bijhouden
Ditto raadt aan elk project automatisch te koppelen aan een tasktracker naar keuze van de organisatie, zoals Jira of de issues van een GitHub-repository; Ditto schrijft er geen voor. AI-agents maken de taken aan en werken ze bij; die volgen de functionele voortgang: gebruikersflows, achtergrondprocessen, en de interacties met domeinexperts en technische experts. De voortgang van elke taak wordt afgeleid uit de SSOT, de ledger en de open wiki, die de bron blijven. [ADR-0050](../adr/0050-ditto-recommends-automated-integration-with-a-task-tracker.md)

## Dogfooding
Deze repository volgt dezelfde regels als een SSOT. [ADR-0032](../adr/0032-github-is-the-communication-layer.md)

## Gates, monitoring en uitfaseren
Mensen nemen vijf go/no-go-besluiten: start; functioneel ontwerp af, de belangrijkste, met een onafhankelijke review, elke risicovolle aanname opgelost en besluiten bevestigd; naar acceptatie en implementatie; naar productie; en wijzigen of uitfaseren. Elk besluit is een ledgerregel. In productie worden het Target System en de inzet van AI-agents gemonitord, en elke release wordt beoordeeld tegen het bedrijfsdoel. Een vervangen legacysysteem wordt pas uitgefaseerd na een gatebesluit, met de gebruikers geïnformeerd en de data, de code en het geëxtraheerde gedrag gearchiveerd. [ADR-0041](../adr/0041-go-no-go-gates.md), [ADR-0042](../adr/0042-phasing-out-the-legacy-system.md), [ADR-0043](../adr/0043-monitoring-and-evaluation.md)

## Menselijke terugvaloptie
Na elk aantal stappen met AI kunnen mensen zonder AI verder. Elk artefact (SSOT, ledger, ontwerp, plan, tests, code) is leesbaar en bruikbaar voor mensen; zoeklagen en indexen zijn alleen hulpmiddelen. De documentatie volgt een standaard die is afgeleid van RUP. [ADR-0044](../adr/0044-people-can-continue-without-ai.md), [ADR-0045](../adr/0045-the-ssot-follows-a-documentation-standard-derived-from-rup.md)

## Validatie door experts
Gebruikers en domeinexperts valideren elk opgeleverd item. Hun bevestigingen en correcties worden vastgelegd in de ledger en terug de SSOT in gebracht. Voorlopig is de geëxtraheerde legacycode leidend; het oordeel van experts weegt in de loop van de tijd zwaarder. [ADR-0047](../adr/0047-experts-validate-every-delivered-item.md)

## Nederlands en Engels
Alle documentatie bestaat in het Nederlands en het Engels, met een taalkeuze bovenaan; Nederlands is de standaard. [ADR-0048](../adr/0048-documentation-in-dutch-and-english.md)
