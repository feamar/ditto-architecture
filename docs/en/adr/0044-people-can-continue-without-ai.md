---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0044-people-can-continue-without-ai.md) · **English**

# ADR-0044: People can continue without AI

## Context and Problem Statement

AI may become unavailable, unaffordable or unacceptable during a project, and UWV cannot afford to be stuck when it does. Ditto therefore needs a fallback: after any number of steps done with AI, people must be able to carry on without it.

## Considered Options

* Optimise documents for agents only
* Every artifact readable and usable by people without AI

## Decision Outcome

Chosen option: "Every artifact readable and usable by people without AI", because UWV must be able to continue a project by hand at any point.

* Every artifact Ditto produces MUST be readable and usable by people without AI: the SSOT, the ledger, the technical design, the plan, the tests and the code.
* No step MAY leave its result only in a form that just an AI can use. Search layers and indexes are conveniences; the readable documents are the source.
* Agent instructions MUST be written in plain language, so people can follow the same steps by hand.
* Code MUST follow the Enterprise Repo guidelines (ADR-0015), so people can maintain it.

### Consequences

* Ditto never locks UWV into AI. It also means AI can be used in as few steps as the organisation chooses (ADR-0040).

### Confirmation

Reviewers can see that every artifact is plain, readable text in the documentation standard, that agent instructions are in plain language, and that no result exists only in an index or a model.

## More Information

Related: [ADR-0001](0001-ssot-is-the-hub.md), [ADR-0015](0015-design-and-code-follow-the-enterprise-repo.md), [ADR-0040](0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md), [ADR-0045](0045-the-ssot-follows-a-documentation-standard-derived-from-rup.md)
