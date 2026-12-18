---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0052-examples-show-what-the-process-produces.md) · **English**

# ADR-0052: Examples show what the process produces

## Context and Problem Statement

People understand a process faster when they see what it produces. The dashboard is the clearest case: a list of metrics says less than a dashboard filled with realistic numbers. The same holds for an SSOT document, a ledger entry, a scenario in a DSL, a source report, an open-wiki question or a task in the task tracker. Planned for the next version.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* This architecture MUST include examples of what parts of the process produce, starting with the dashboard (ADR-0034).
* Each example MUST name the step that produces it and the ADRs it follows.
* Examples MUST be made up and MUST say that they are examples. They MUST NOT contain real data of the organisation or about citizens.
* Examples MUST follow the same rules as the rest of this repository: terms as in the glossary, no contradiction with an ADR (ADR-0032), and in Dutch and English (ADR-0048).
* An example shows one way to meet a step's contract. It is not a required format (ADR-0030).

### Consequences

* Reviewers, new project team members and the organisation can see what Ditto produces before a project runs.

### Confirmation

Every example names its step and ADRs, carries an example label, and has a Dutch and an English version.

## More Information

Related: [ADR-0030](0030-ditto-is-descriptive-not-prescriptive.md), [ADR-0033](0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md), [ADR-0034](0034-transparency-dashboard.md), [ADR-0048](0048-documentation-in-dutch-and-english.md), [ADR-0049](0049-every-build-pull-request-carries-a-source-report.md), [ADR-0050](0050-ditto-recommends-automated-integration-with-a-task-tracker.md)
