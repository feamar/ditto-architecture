---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0051-a-project-can-be-scaffolded-from-the-ditto-architecture.md) · **English**

# ADR-0051: A project can be scaffolded from the Ditto architecture

## Context and Problem Statement

Every project that uses Ditto sets up the same things: the SSOT's document set, the ledger, the glossary, the open wiki with its dashboard, the checks on every pull request, and the instructions for agents. Doing that by hand is slow, and projects drift apart. A project that has access to this architecture should be able to scaffold itself and get running quickly. Planned for the next version.

## Considered Options

* A template repository
* A command in the Ditto plugin
* Instructions an agent follows

## Decision Outcome

Chosen option: "Instructions an agent follows", because .

* Ditto MUST offer a scaffold: a way for a project that has access to this architecture to set itself up in one go.
* The scaffold MUST set up what every project needs: the SSOT's document set (ADR-0046), an empty ledger (ADR-0010), a glossary, the open wiki with its dashboard (ADR-0012, ADR-0034), the checks on every pull request (ADR-0014, ADR-0037, ADR-0038, ADR-0049), and the instructions for agents.
* Everything the scaffold sets up MUST be readable and usable by people without AI (ADR-0044) and follow the documentation standard (ADR-0045).
* The scaffold MUST NOT make the choices that belong to the organisation: the AI use (ADR-0040), the task tracker (ADR-0050), and CI/CD and environments (ADR-0029). It MUST leave each as a marked open item for the organisation to fill in.
* When an accepted ADR changes what a project needs, the scaffold MUST change with it.

### Consequences

* New projects start the same way, and quickly. The scaffold depends on ADR-0046, which is still proposed: until it is accepted, the document set the scaffold creates is provisional.

### Confirmation

A project set up with the scaffold passes every check on its first pull request, and lists each choice of the organisation as an open item.

## More Information

Related: [ADR-0029](0029-three-layers.md), [ADR-0030](0030-ditto-is-descriptive-not-prescriptive.md), [ADR-0040](0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md), [ADR-0044](0044-people-can-continue-without-ai.md), [ADR-0046](0046-the-ssot-s-document-set.md), [ADR-0050](0050-ditto-recommends-automated-integration-with-a-task-tracker.md)
