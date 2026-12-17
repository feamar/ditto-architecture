**Nederlands** · [English](../../en/arc42/04-solution-strategy.md)

# 4. Oplossingsstrategie

| Idee | Wat het betekent | Besluiten |
|---|---|---|
| Beschrijvend, niet voorschrijvend | Elke stap is een contract; beproefde methoden zijn inwisselbaar, en de organisatie kiest binnen de contracten de AI-inzet. | [0030](../adr/0030-ditto-is-descriptive-not-prescriptive.md), [0040](../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md) |
| Verantwoording in plaats van bewijs | Elk gedrag is herleidbaar tot een gezag. Goed genoeg = gemandateerde experts kunnen oud en nieuw niet meer onderscheiden, en elk bewust verschil is vastgelegd. | [0003](../adr/0003-accountability-instead-of-proof.md), [0004](../adr/0004-authority-order.md) |
| De SSOT is de spil | Het bedoelde gedrag staat op één leesbare plek; alles wordt eruit afgeleid; fouten worden daar opgelost. | [0001](../adr/0001-ssot-is-the-hub.md), [0033](../adr/0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md) |
| Drie checks op elke SSOT-wijziging | Gezag (ledger), geldigheid (SSOT-health checks, voordat er een test wordt geschreven), herleidbaarheid (Grounded). | [0002](../adr/0002-every-ssot-change-passes-a-valid-spec-check.md), [0009](../adr/0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [0014](../adr/0014-grounded-no-rule-without-a-traced-test.md), [0037](../adr/0037-ssot-health-is-checked-before-tests-are-generated.md) |
| Tests in een DSL | Agents schrijven het gedrag uit de SSOT als scenario's in een DSL; een deterministische implementatie draait ze; een onafhankelijke check vergelijkt ze met de SSOT. | [0036](../adr/0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md) |
| Besluiten binnen uren | Een open wiki, ingewerkte experts; bij stilte blijft de legacycode staan. | [0012](../adr/0012-decision-timebox-and-the-open-wiki.md) |
| Uitleveren met een weg terug | Alleen volledig groene snapshots, een parallelle run met experts, canary met blue/green. | [0022](../adr/0022-only-all-green-snapshots-reach-production.md), [0025](../adr/0025-parallel-run-gates-real-releases.md) |
| Standaard transparant | Alles wat meetbaar is, staat op een dashboard. | [0034](../adr/0034-transparency-dashboard.md) |
| Mensen beslissen bij de gates | Vijf go/no-go-besluiten, elk door benoemde mensen, met de gate voor het functioneel ontwerp als belangrijkste; daarna monitoren, evalueren en het legacysysteem uitfaseren. | [0041](../adr/0041-go-no-go-gates.md), [0042](../adr/0042-phasing-out-the-legacy-system.md), [0043](../adr/0043-monitoring-and-evaluation.md) |
| Eerst plannen, dan per werkpakket | Een gate voor het functioneel ontwerp, dan het plan in werkpakketten; per werkpakket: scenario's, HLD, LLD per werkeenheid, bouwen. Checks bij elke pull request. | [0019](../adr/0019-the-plan-enables-parallel-building.md), [0041](../adr/0041-go-no-go-gates.md) |
| Experts valideren elk opgeleverd item | Een tweede terugkoppelingslus naast fouten; het oordeel van experts weegt in de loop van de tijd zwaarder. | [0047](../adr/0047-experts-validate-every-delivered-item.md) |
