# 8. Crosscutting concepts

## The ledger
Every rule traces to an authoritative source. Each entry is decided, defaulted or AI-filled, and is superseded, never overwritten. Mandates and sign-offs are entries too. [ADR-0009](../adr/0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0010](../adr/0010-ledger-entries-are-superseded-never-overwritten.md)

## Authority
Committee first, mandated technical experts second, legacy code as default. Unclear law and legal risk are never decided by agents. [ADR-0004](../adr/0004-authority-order.md) to [ADR-0008](../adr/0008-legal-risk-escalates-to-a-board-member.md)

## SSOT health checks
Before every SSOT commit, and so before any test is generated. Bad spec leads to bad tests, so quality is checked on the spec, not on the code. [ADR-0037](../adr/0037-ssot-health-is-checked-before-tests-are-generated.md)

- Valid spec: no contradictions, no ambiguity, every term in the glossary, no unresolved foot guns ([ADR-0002](../adr/0002-every-ssot-commit-passes-a-valid-spec-check.md)).
- No forbidden words: no word the glossary says not to use, and no retired term.
- Complete rules: normal case, failure cases and edge cases, all in the DSL.
- Nothing undecided written as settled: every rule has a ledger status; open questions live in the wiki with a level.
- No hidden assumptions: each is recorded with how it would be proven wrong; risky ones get a proof of concept first.
- Foot guns anchored and dated.
- Every rule names its source: a place in the legacy code, or a greenfield decision, prototype or AI-fill.

## Independent, proven checks
Checks run as a script or in a fresh session, never on the word of the agent that made the change. A check counts once it has caught a real failure. Every checkpoint shows what changed and what it affects. [ADR-0038](../adr/0038-checks-are-independent-and-proven.md)

## Grounded and deterministic tests
Every rule is expressed in a DSL; tests are generated from it deterministically, so every test traces to its rule by construction. [ADR-0014](../adr/0014-grounded-no-rule-without-a-traced-test.md), [ADR-0036](../adr/0036-tests-are-generated-deterministically-from-the-ssot.md)

## Human in the loop
AI suggests; people verify designs and the parallel split. Their sign-off is recorded. [ADR-0020](../adr/0020-parallel-split-ai-suggests-a-person-verifies.md)

## Contracts, not methods
Each lifecycle step has a fixed contract; methods are pluggable. [ADR-0030](../adr/0030-ditto-is-descriptive-not-prescriptive.md)

## Transparency
Everything measurable is published on the dashboard. [ADR-0034](../adr/0034-transparency-dashboard.md)

## Dogfooding
This repository follows the same rules as an SSOT. [ADR-0032](../adr/0032-github-is-the-communication-layer.md)

## Fit with UWV's AI lifecycle

UWV's AI division judges AI use against UWV's AI lifecycle. This is how Ditto's parts line up with it. The mapping is a first proposal, to be checked with the AI division.

| AI lifecycle phase | What the phase asks | Where Ditto provides it | Gap |
|---|---|---|---|
| 0 Governance | AI policy, governance set up | ADRs, the open-source core, board sponsorship in the UWV layer | |
| 1 Initiate and change | Business goal, AI compliance analysis (AI-Toets), requirements, procurement assessment | Intake; the SSOT as requirements | AI-Toets per project or once for Ditto; procurement of AI models |
| *Go/no-go: start* | | | Which Ditto evidence the gate needs |
| 2 Design and develop | Architecture, data and model training, prompt engineering, compliance | SSOT, HLD and LLD, agent instructions in the open-source core | Use of production data by agents |
| 3 Verify and validate | Testing, compliance, human intervention | SSOT health checks, deterministic tests, Grounded, people verify designs and the parallel split | |
| *Go/no-go: to implementation* | | All green on A | |
| 4 Implement | Integration, compliance, user communication | I/O layer, connections one by one, power users told first | |
| *Go/no-go: to production* | | Parallel run signed off by mandated experts; canary | |
| 5 Monitor | Logging, reporting, misuse detection | Dashboard, production metrics, rollback to blue | Misuse detection |
| 6 Evaluate | Business goal check, quality checks | "Good enough", the dashboard | Checking the business goal after release |
| *Go/no-go: change or phase out* | | | |
| 7 Phase out | Decommission, inform users, archive data and model | | Phasing out the legacy system after replacement |
| Every phase: account for it | | The ledger | |

