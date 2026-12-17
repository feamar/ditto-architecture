---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0050-ditto-recommends-automated-integration-with-a-task-tracker.md) · **English**

# ADR-0050: Ditto recommends automated integration with a task tracker

## Context and Problem Statement

Nearly every organisation wants to know which tasks have been identified in a project and how they are progressing, and it looks for that in a task tracker, such as Jira or the issues of a GitHub repository. Keeping a task tracker up to date by hand is work that falls behind. Ditto already knows from the SSOT, the ledger and the open wiki what has been identified and how far it is. Which task tracker to use is the organisation's choice: Ditto is descriptive (ADR-0030).

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* Ditto recommends connecting every project automatically to a task tracker. The organisation MAY choose any task tracker; Ditto MUST NOT prescribe one.
* Where a project is connected, AI agents MUST create and update its tasks, within the AI use the organisation chose (ADR-0040).
* Tasks MUST track functional progress, such as the user flows and background processes in the SSOT, and the interactions with domain experts and technical experts: open questions, decisions and validations (ADR-0012, ADR-0047). Each task MUST link to the SSOT item, ledger entry or open-wiki question it tracks.
* A task's progress MUST be derived from the SSOT, the ledger and the open wiki. The task tracker is a view of them: they stay the source (ADR-0001), and nothing changed only in the task tracker changes what the Target System does.
* Without AI, people MAY keep the task tracker up to date by hand from the same sources (ADR-0044).

### Consequences

* The organisation sees which tasks are identified and how they progress, in the task tracker it already uses, without the project team updating it by hand. Defects already go to the same system (ADR-0033).

### Confirmation

Every task in a connected task tracker links to the SSOT item, ledger entry or open-wiki question it tracks, and its state matches what that source says.

## More Information

Related: [ADR-0001](0001-ssot-is-the-hub.md), [ADR-0012](0012-decision-timebox-and-the-open-wiki.md), [ADR-0030](0030-ditto-is-descriptive-not-prescriptive.md), [ADR-0034](0034-transparency-dashboard.md), [ADR-0034](0034-transparency-dashboard.md), [ADR-0040](0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md), [ADR-0044](0044-people-can-continue-without-ai.md), [ADR-0047](0047-experts-validate-every-delivered-item.md)
