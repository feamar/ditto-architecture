[Nederlands](../../nl/arc42/08-crosscutting-concepts.md) · **English**

# 8. Crosscutting concepts

## The ledger
Every rule traces to an authoritative source. Each entry is decided, defaulted or AI-filled, and is superseded, never overwritten. Mandates and sign-offs are entries too. [ADR-0009](../adr/0009-decided-defaulted-and-ai-filled-are-recorded-apart.md), [ADR-0010](../adr/0010-ledger-entries-are-superseded-never-overwritten.md)

## Authority
Committee first, mandated technical experts second, legacy code as default. Unclear law and legal risk are never decided by agents. [ADR-0004](../adr/0004-authority-order.md) to [ADR-0008](../adr/0008-legal-risk-escalates-to-a-board-member.md)

## SSOT health checks
On every pull request that changes the SSOT: in CI, followed by a review by a fresh session, before merge. So no test is written from a spec that has not passed. Bad spec leads to bad tests, so quality is checked on the spec, not on the code. [ADR-0037](../adr/0037-ssot-health-is-checked-before-tests-are-generated.md)

- Valid spec: no contradictions, no ambiguity, every term in the glossary, no unresolved foot guns ([ADR-0002](../adr/0002-every-ssot-change-passes-a-valid-spec-check.md)).
- No forbidden words: no word the glossary says not to use, and no retired term.
- Complete rules: normal case, failure cases and edge cases, all in the DSL.
- Nothing undecided written as settled: every rule has a ledger status; open questions live in the wiki with a level.
- No hidden assumptions: each is recorded with how it would be proven wrong; risky ones are resolved at the functional design gate.
- Foot guns anchored and dated.
- Every rule names its source: a place in the legacy code, or a greenfield decision, prototype or AI-fill.

## Independent, proven checks
Checks run in CI on every pull request, followed by a fresh-session review, never on the word of the agent that made the change. A check counts once it has caught a real failure. Every checkpoint shows what changed and what it affects. [ADR-0038](../adr/0038-checks-are-independent-and-proven.md)

## Grounded, and tests in a DSL
An agent writes every behaviour as scenarios in a DSL, tagged with the behaviour's number; a deterministic implementation runs them, and a script or fresh session checks them against the SSOT. Grounded blocks the merge of a pull request while a behaviour it touches has no scenarios. [ADR-0014](../adr/0014-grounded-no-rule-without-a-traced-test.md), [ADR-0036](../adr/0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md)

## Source report
Every pull request from a build agent carries a source report: for each behaviour it adds or changes, the behaviour's number, its sources, its ledger status, and where the sources contradict each other, with the ledger entry that settled it. CI checks that the report is there; the fresh-session review and the experts who validate the delivered item read it. [ADR-0049](../adr/0049-every-build-pull-request-carries-a-source-report.md)

## Human in the loop
AI suggests; people verify designs and the parallel split. Their sign-off is recorded. [ADR-0020](../adr/0020-parallel-split-ai-suggests-a-person-verifies.md)

## Contracts, not methods, and not AI
Each lifecycle step has a fixed contract; methods are pluggable. Each step says what AI may and may not do in it, and within that the organisation chooses the AI use per project, given its goal and timelines. [ADR-0030](../adr/0030-ditto-is-descriptive-not-prescriptive.md), [ADR-0040](../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)

## Transparency
Everything measurable is published on the dashboard, which is part of the project's open wiki. [ADR-0034](../adr/0034-transparency-dashboard.md)

## Task tracking
Ditto recommends connecting every project automatically to a task tracker of the organisation's choice, such as Jira or the issues of a GitHub repository; Ditto does not prescribe one. AI agents create and update the tasks, which track functional progress: user flows, background processes, and the interactions with domain experts and technical experts. Each task's progress is derived from the SSOT, the ledger and the open wiki, which stay the source. [ADR-0050](../adr/0050-ditto-recommends-automated-integration-with-a-task-tracker.md)

## Dogfooding
This repository follows the same rules as an SSOT. [ADR-0032](../adr/0032-github-is-the-communication-layer.md)

## Gates, monitoring and phase-out
People take five go/no-go decisions: start; functional design complete, the most important one, with an independent review, every risky assumption resolved and decisions confirmed; to acceptance and implementation; to production; and change or phase out. Each is a ledger entry. In production, the Target System and the use of AI agents are monitored, and every release is evaluated against its business goal. A replaced legacy system is phased out only after a gate decision, with its users informed and its data, code and extracted behaviour archived. [ADR-0041](../adr/0041-go-no-go-gates.md), [ADR-0042](../adr/0042-phasing-out-the-legacy-system.md), [ADR-0043](../adr/0043-monitoring-and-evaluation.md)

## Human fallback
After any number of steps done with AI, people can carry on without it. Every artifact (SSOT, ledger, design, plan, tests, code) is readable and usable by people; search layers and indexes are only conveniences. Documentation follows a standard derived from RUP. [ADR-0044](../adr/0044-people-can-continue-without-ai.md), [ADR-0045](../adr/0045-the-ssot-follows-a-documentation-standard-derived-from-rup.md)

## Expert validation
Users and domain experts validate every delivered item. Their confirmations and corrections are recorded in the ledger and brought back into the SSOT. For now the extracted legacy code leads; expert judgement gets more weight over time. [ADR-0047](../adr/0047-experts-validate-every-delivered-item.md)

## Dutch and English
All documentation exists in Dutch and English, with a language switch at the top; Dutch is the default. [ADR-0048](../adr/0048-documentation-in-dutch-and-english.md)
