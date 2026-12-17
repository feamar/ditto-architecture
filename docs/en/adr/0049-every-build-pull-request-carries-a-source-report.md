---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0049-every-build-pull-request-carries-a-source-report.md) · **English**

# ADR-0049: Every build pull request carries a source report

## Context and Problem Statement

A build pull request changes code for one or more behaviours. Whoever reviews it, and the users and domain experts who later validate the result (ADR-0047), need to see where each behaviour comes from and where its sources disagree. Every rule already names its source in the SSOT (ADR-0037), but spread over many documents. Raised in a review by a project team member, and confirmed by the architecture owner.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* Every pull request from a build agent MUST carry a source report.
* For each behaviour the pull request adds or changes, the source report MUST give the behaviour's number, every source it comes from (for example the legacy code, a manual or the functional documentation) and its ledger status.
* Where those sources contradict each other, the source report MUST say so and name the ledger entry that settled the difference (ADR-0035).
* The source report MUST be readable by people without AI (ADR-0044).
* The source report is the basis for the review of the pull request (ADR-0038) and for the validation of the delivered item by users and domain experts (ADR-0047).

### Consequences

* Reviewers and experts see, per pull request, what each change rests on, without searching the SSOT.

### Confirmation

CI checks that every pull request from a build agent has a source report covering every behaviour it adds or changes.

## More Information

Related: [ADR-0035](0035-difference-analysis.md), [ADR-0037](0037-ssot-health-is-checked-before-tests-are-generated.md), [ADR-0038](0038-checks-are-independent-and-proven.md), [ADR-0044](0044-people-can-continue-without-ai.md), [ADR-0047](0047-experts-validate-every-delivered-item.md)
