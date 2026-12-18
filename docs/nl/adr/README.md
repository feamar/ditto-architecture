**Nederlands** · [English](../../en/adr/README.md)

# Architectuurbesluiten

Geschreven in het formaat [MADR 4.0](https://adr.github.io/madr), met één toevoeging van Ditto: regels in het besluit gebruiken MOET, MAG NIET en MAG (meervoud: MOETEN, MOGEN NIET, MOGEN), zodat agents ze kunnen volgen. (De Engelse versie gebruikt MUST, MUST NOT en MAY; die betekenen hetzelfde.) Elk besluit heeft een vast nummer; agents verwijzen naar besluiten op nummer. Aanvaarde besluiten zijn bindend; voorgestelde zijn nog open; vervangen besluiten blijven zichtbaar.

Zolang de architectuur een werkversie is, corrigeert de architectuureigenaar besluiten ter plekke; de git-geschiedenis toont elke wijziging. Na review worden aanvaarde besluiten vervangen, nooit herschreven.

Besluiten waarvan we weten dat ze eraan komen, maar die nog niet zijn geschreven, staan in [upcoming.md](upcoming.md).

## Principes

| # | Besluit | Status |
|---|---|---|
| [ADR-0001](0001-ssot-is-the-hub.md) | De SSOT is de spil | Aanvaard |
| [ADR-0003](0003-accountability-instead-of-proof.md) | Verantwoording in plaats van bewijs | Aanvaard |
| [ADR-0030](0030-ditto-is-descriptive-not-prescriptive.md) | Ditto is beschrijvend, niet voorschrijvend | Aanvaard |
| [ADR-0040](0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md) | De organisatie kiest de AI-inzet binnen de contracten van Ditto | Aanvaard |
| [ADR-0044](0044-people-can-continue-without-ai.md) | Mensen kunnen zonder AI verder | Aanvaard |
| [ADR-0048](0048-documentation-in-dutch-and-english.md) | Documentatie in het Nederlands en het Engels | Aanvaard |
| [ADR-0032](0032-github-is-the-communication-layer.md) | GitHub is de communicatielaag | Aanvaard |
| [ADR-0033](0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md) | Een fout in het product is een fout in de SSOT | Aanvaard |

## Gezag en de ledger

| # | Besluit | Status |
|---|---|---|
| [ADR-0004](0004-authority-order.md) | Gezagsvolgorde | Aanvaard |
| [ADR-0005](0005-technical-experts-act-only-on-a-committee-mandate.md) | Technische experts handelen alleen met mandaat van de commissie | Aanvaard |
| [ADR-0006](0006-the-target-system-implements-policy-not-law.md) | Het Target System voert beleid uit, geen wet | Aanvaard |
| [ADR-0007](0007-ditto-never-decides-on-unclear-law.md) | Ditto beslist nooit over onduidelijke wetgeving | Aanvaard |
| [ADR-0008](0008-legal-risk-escalates-to-a-board-member.md) | Juridisch risico gaat naar een bestuurder | Aanvaard |
| [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md) | Besloten, standaard en door AI ingevuld worden apart vastgelegd | Aanvaard |
| [ADR-0010](0010-ledger-entries-are-superseded-never-overwritten.md) | Ledgerregels worden vervangen, nooit overschreven | Aanvaard |
| [ADR-0047](0047-experts-validate-every-delivered-item.md) | Experts valideren elk opgeleverd item | Voorgesteld |

## Beslissen

| # | Besluit | Status |
|---|---|---|
| [ADR-0011](0011-greenfield-ai-fills-gaps-iterate.md) | Greenfield: AI vult gaten, itereren | Aanvaard |
| [ADR-0012](0012-decision-timebox-and-the-open-wiki.md) | Timebox voor besluiten en de open wiki | Aanvaard |
| [ADR-0013](0013-experts-are-trained-before-deciding-alone.md) | Experts worden ingewerkt voordat ze zelfstandig beslissen | Aanvaard |

## SSOT en checks

| # | Besluit | Status |
|---|---|---|
| [ADR-0045](0045-the-ssot-follows-a-documentation-standard-derived-from-rup.md) | De SSOT volgt een documentatiestandaard afgeleid van RUP | Aanvaard |
| [ADR-0046](0046-the-ssot-s-document-set.md) | De documentenset van de SSOT | Voorgesteld |
| [ADR-0002](0002-every-ssot-change-passes-a-valid-spec-check.md) | Elke SSOT-wijziging doorstaat een valid-spec-check | Aanvaard |
| [ADR-0035](0035-difference-analysis.md) | Verschilanalyse | Aanvaard |
| [ADR-0037](0037-ssot-health-is-checked-before-tests-are-generated.md) | De gezondheid van de SSOT wordt getoetst voordat er tests komen | Aanvaard |
| [ADR-0038](0038-checks-are-independent-and-proven.md) | Checks zijn onafhankelijk en beproefd | Aanvaard |
| [ADR-0014](0014-grounded-no-rule-without-a-traced-test.md) | Grounded: geen regel zonder herleidbare test | Aanvaard |

## Tests, ontwerp, plan en bouwen

| # | Besluit | Status |
|---|---|---|
| [ADR-0036](0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md) | Agents schrijven tests in een DSL; een deterministische implementatie draait ze | Aanvaard |
| [ADR-0015](0015-design-and-code-follow-the-enterprise-repo.md) | Ontwerp en code volgen de Enterprise Repo | Aanvaard |
| [ADR-0017](0017-hardening-depth-versus-iteration-time.md) | Diepte van hardening tegenover iteratietijd | Voorgesteld |
| [ADR-0018](0018-size-of-domains-and-functions.md) | Omvang van domeinen en functies | Voorgesteld |
| [ADR-0019](0019-the-plan-enables-parallel-building.md) | Het plan maakt parallel bouwen mogelijk | Aanvaard |
| [ADR-0020](0020-parallel-split-ai-suggests-a-person-verifies.md) | Parallelle opdeling: AI stelt voor, een mens controleert | Aanvaard |
| [ADR-0021](0021-plan-agent-instructions-on-parallel-pitfalls.md) | Instructies voor de planagent over valkuilen bij parallel werk | Voorgesteld |
| [ADR-0039](0039-plan-structure-check.md) | Structuurcheck van het plan | Aanvaard |
| [ADR-0049](0049-every-build-pull-request-carries-a-source-report.md) | Elke build-pull request heeft een bronnenrapport | Aanvaard |

## Release

| # | Besluit | Status |
|---|---|---|
| [ADR-0022](0022-only-all-green-snapshots-reach-production.md) | Alleen volledig groene snapshots gaan naar productie | Aanvaard |
| [ADR-0023](0023-release-flow.md) | Releaseverloop | Aanvaard |
| [ADR-0024](0024-external-i-o-layer.md) | Externe I/O-laag | Aanvaard |
| [ADR-0025](0025-parallel-run-gates-real-releases.md) | De parallelle run is de poort voor echte releases | Aanvaard |
| [ADR-0026](0026-demo-releases-versus-production-releases.md) | Demoreleases tegenover productiereleases | Voorgesteld |
| [ADR-0027](0027-canary-and-rollback-triggers.md) | Triggers voor canary en rollback | Voorgesteld |
| [ADR-0028](0028-data-integrity-after-a-rollback.md) | Data-integriteit na een rollback | Placeholder |

## Gates, monitoring en uitfaseren

| # | Besluit | Status |
|---|---|---|
| [ADR-0041](0041-go-no-go-gates.md) | Go/no-go-gates | Aanvaard |
| [ADR-0043](0043-monitoring-and-evaluation.md) | Monitoren en evalueren | Aanvaard |
| [ADR-0042](0042-phasing-out-the-legacy-system.md) | Het legacysysteem uitfaseren | Aanvaard |

## Organisatie en scope

| # | Besluit | Status |
|---|---|---|
| [ADR-0029](0029-three-layers.md) | Drie lagen | Aanvaard |
| [ADR-0031](0031-boundaries-of-ditto.md) | Grenzen van Ditto | Aanvaard |
| [ADR-0034](0034-transparency-dashboard.md) | Transparantiedashboard | Aanvaard |
| [ADR-0050](0050-ditto-recommends-automated-integration-with-a-task-tracker.md) | Ditto raadt een geautomatiseerde koppeling met een tasktracker aan | Aanvaard |

## Aan de slag

| # | Besluit | Status |
|---|---|---|
| [ADR-0051](0051-a-project-can-be-scaffolded-from-the-ditto-architecture.md) | Een project kan worden opgezet vanuit de Ditto-architectuur | Voorgesteld |
| [ADR-0052](0052-examples-show-what-the-process-produces.md) | Voorbeelden laten zien wat het proces oplevert | Voorgesteld |

## Vervangen

Bewaard in [superseded/](superseded/), alleen voor de herleidbaarheid. Deze besluiten sturen deze versie niet meer.

| # | Besluit | Vervangen door |
|---|---|---|
| [ADR-0016](superseded/0016-what-makes-sense-means-for-the-hardening-agent.md) | Wat 'klopt het' betekent voor de hardening agent | ADR-0037 |
