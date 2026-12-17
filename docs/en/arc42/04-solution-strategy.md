[Nederlands](../../nl/arc42/04-solution-strategy.md) · **English**

# 4. Solution strategy

| Idea | What it means | Decisions |
|---|---|---|
| Descriptive, not prescriptive | Each step is a contract; best-of-breed methods plug in, and the organisation chooses the AI use within the contracts. | [0030](../adr/0030-ditto-is-descriptive-not-prescriptive.md), [0040](../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md) |
| Accountability instead of proof | Every behaviour traces to an authority. Good enough = mandated experts can't tell old and new apart, and every deliberate difference is on record. | [0003](../adr/0003-accountability-instead-of-proof.md), [0004](../adr/0004-authority-order.md) |
| The SSOT is the hub | Intended behaviour lives in one readable place; everything is generated from it; defects are fixed there. | [0001](../adr/0001-ssot-is-the-hub.md), [0033](../adr/0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md) |
| Three checks on every SSOT change | Authority (ledger), validity (SSOT health checks, before any test is written), traceability (Grounded). | [0002](../adr/0002-every-ssot-change-passes-a-valid-spec-check.md), [0009](../adr/0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [0014](../adr/0014-grounded-no-rule-without-a-traced-test.md), [0037](../adr/0037-ssot-health-is-checked-before-tests-are-generated.md) |
| Tests in a DSL | Agents write the SSOT's behaviours as scenarios in a DSL; a deterministic implementation runs them; an independent check compares them with the SSOT. | [0036](../adr/0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md) |
| Decisions in hours | An open wiki, trained experts, silence defaults to the legacy code. | [0012](../adr/0012-decision-timebox-and-the-open-wiki.md) |
| Release with a way back | Only all-green snapshots, a parallel run with experts, canary with blue/green. | [0022](../adr/0022-only-all-green-snapshots-reach-production.md), [0025](../adr/0025-parallel-run-gates-real-releases.md) |
| Transparency by default | Everything measurable is on a dashboard. | [0034](../adr/0034-transparency-dashboard.md) |
| People decide at the gates | Five go/no-go decisions, each by named people, the functional design gate being the most important; then monitoring, evaluation, and phasing out the legacy system. | [0041](../adr/0041-go-no-go-gates.md), [0042](../adr/0042-phasing-out-the-legacy-system.md), [0043](../adr/0043-monitoring-and-evaluation.md) |
| Plan first, then per work package | A functional design gate, then the plan in work packages; per work package: scenarios, HLD, LLD per work unit, build. Checks on every pull request. | [0019](../adr/0019-the-plan-enables-parallel-building.md), [0041](../adr/0041-go-no-go-gates.md) |
| Experts validate every delivered item | A second feedback loop next to defects; expert judgement gets more weight over time. | [0047](../adr/0047-experts-validate-every-delivered-item.md) |
