[Nederlands](../../nl/adr/README.md) · **English**

# Architecture decision records

Written in [MADR 4.0](https://adr.github.io/madr) format, with one Ditto addition: rules in the Decision Outcome use MUST, MUST NOT and MAY, so agents can follow them. Every decision has a stable number; agents cite decisions by number. Accepted decisions are binding; proposed ones are still open; superseded ones stay visible.

Decisions we know are coming but have not written yet are in [upcoming.md](upcoming.md).

## Principles

| # | Decision | Status |
|---|---|---|
| [ADR-0001](0001-ssot-is-the-hub.md) | SSOT is the hub | Accepted |
| [ADR-0003](0003-accountability-instead-of-proof.md) | Accountability instead of proof | Accepted |
| [ADR-0030](0030-ditto-is-descriptive-not-prescriptive.md) | Ditto is descriptive, not prescriptive | Accepted |
| [ADR-0040](0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md) | The organisation chooses the AI use within Ditto's contracts | Accepted |
| [ADR-0044](0044-people-can-continue-without-ai.md) | People can continue without AI | Accepted |
| [ADR-0048](0048-documentation-in-dutch-and-english.md) | Documentation in Dutch and English | Accepted |
| [ADR-0032](0032-github-is-the-communication-layer.md) | GitHub is the communication layer | Accepted |
| [ADR-0033](0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md) | A defect in the product is a defect in the SSOT | Accepted |

## Authority and the ledger

| # | Decision | Status |
|---|---|---|
| [ADR-0004](0004-authority-order.md) | Authority order | Accepted |
| [ADR-0005](0005-technical-experts-act-only-on-a-committee-mandate.md) | Technical experts act only on a committee mandate | Accepted |
| [ADR-0006](0006-the-target-system-implements-policy-not-law.md) | The Target System implements policy, not law | Accepted |
| [ADR-0007](0007-ditto-never-decides-on-unclear-law.md) | Ditto never decides on unclear law | Accepted |
| [ADR-0008](0008-legal-risk-escalates-to-a-board-member.md) | Legal risk escalates to a board member | Accepted |
| [ADR-0009](0009-decided-defaulted-and-ai-filled-are-recorded-apart.md) | Decided, defaulted and AI-filled are recorded apart | Accepted |
| [ADR-0010](0010-ledger-entries-are-superseded-never-overwritten.md) | Ledger entries are superseded, never overwritten | Accepted |
| [ADR-0047](0047-experts-validate-every-delivered-item.md) | Experts validate every delivered item | Proposed |

## Deciding

| # | Decision | Status |
|---|---|---|
| [ADR-0011](0011-greenfield-ai-fills-gaps-iterate.md) | Greenfield: AI fills gaps, iterate | Accepted |
| [ADR-0012](0012-decision-timebox-and-the-open-wiki.md) | Decision timebox and the open wiki | Accepted |
| [ADR-0013](0013-experts-are-trained-before-deciding-alone.md) | Experts are trained before deciding alone | Accepted |

## SSOT and checks

| # | Decision | Status |
|---|---|---|
| [ADR-0045](0045-the-ssot-follows-a-documentation-standard-derived-from-rup.md) | The SSOT follows a documentation standard derived from RUP | Accepted |
| [ADR-0046](0046-the-ssot-s-document-set.md) | The SSOT's document set | Proposed |
| [ADR-0002](0002-every-ssot-change-passes-a-valid-spec-check.md) | Every SSOT change passes a valid-spec check | Accepted |
| [ADR-0035](0035-difference-analysis.md) | Difference analysis | Accepted |
| [ADR-0037](0037-ssot-health-is-checked-before-tests-are-generated.md) | SSOT health is checked before tests are generated | Accepted |
| [ADR-0038](0038-checks-are-independent-and-proven.md) | Checks are independent and proven | Accepted |
| [ADR-0014](0014-grounded-no-rule-without-a-traced-test.md) | Grounded: no rule without a traced test | Accepted |

## Tests, design, plan and build

| # | Decision | Status |
|---|---|---|
| [ADR-0036](0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md) | Agents write tests in a DSL; a deterministic implementation runs them | Accepted |
| [ADR-0015](0015-design-and-code-follow-the-enterprise-repo.md) | Design and code follow the Enterprise Repo | Accepted |
| [ADR-0017](0017-hardening-depth-versus-iteration-time.md) | Hardening depth versus iteration time | Proposed |
| [ADR-0018](0018-size-of-domains-and-functions.md) | Size of domains and functions | Proposed |
| [ADR-0019](0019-the-plan-enables-parallel-building.md) | The plan enables parallel building | Accepted |
| [ADR-0020](0020-parallel-split-ai-suggests-a-person-verifies.md) | Parallel split: AI suggests, a person verifies | Accepted |
| [ADR-0021](0021-plan-agent-instructions-on-parallel-pitfalls.md) | Plan-agent instructions on parallel pitfalls | Proposed |
| [ADR-0039](0039-plan-structure-check.md) | Plan structure check | Accepted |
| [ADR-0049](0049-every-build-pull-request-carries-a-source-report.md) | Every build pull request carries a source report | Accepted |

## Release

| # | Decision | Status |
|---|---|---|
| [ADR-0022](0022-only-all-green-snapshots-reach-production.md) | Only all-green snapshots reach production | Accepted |
| [ADR-0023](0023-release-flow.md) | Release flow | Accepted |
| [ADR-0024](0024-external-i-o-layer.md) | External I/O layer | Accepted |
| [ADR-0025](0025-parallel-run-gates-real-releases.md) | Parallel run gates real releases | Accepted |
| [ADR-0026](0026-demo-releases-versus-production-releases.md) | Demo releases versus production releases | Proposed |
| [ADR-0027](0027-canary-and-rollback-triggers.md) | Canary and rollback triggers | Proposed |
| [ADR-0028](0028-data-integrity-after-a-rollback.md) | Data integrity after a rollback | Placeholder |

## Gates, monitoring and phase-out

| # | Decision | Status |
|---|---|---|
| [ADR-0041](0041-go-no-go-gates.md) | Go/no-go gates | Accepted |
| [ADR-0043](0043-monitoring-and-evaluation.md) | Monitoring and evaluation | Accepted |
| [ADR-0042](0042-phasing-out-the-legacy-system.md) | Phasing out the legacy system | Accepted |

## Organisation and scope

| # | Decision | Status |
|---|---|---|
| [ADR-0029](0029-three-layers.md) | Three layers | Accepted |
| [ADR-0031](0031-boundaries-of-ditto.md) | Boundaries of Ditto | Accepted |
| [ADR-0034](0034-transparency-dashboard.md) | Transparency dashboard | Accepted |
| [ADR-0050](0050-ditto-recommends-automated-integration-with-a-task-tracker.md) | Ditto recommends automated integration with a task tracker | Accepted |

## Getting started

| # | Decision | Status |
|---|---|---|
| [ADR-0051](0051-a-project-can-be-scaffolded-from-the-ditto-architecture.md) | A project can be scaffolded from the Ditto architecture | Proposed |
| [ADR-0052](0052-examples-show-what-the-process-produces.md) | Examples show what the process produces | Proposed |

## Superseded

Kept in [superseded/](superseded/) for traceability only. These decisions no longer drive this version.

| # | Decision | Superseded by |
|---|---|---|
| [ADR-0016](superseded/0016-what-makes-sense-means-for-the-hardening-agent.md) | What 'makes sense' means for the hardening agent | ADR-0037 |
