---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md) · **English**

# ADR-0040: The organisation chooses the AI use within Ditto's contracts

## Context and Problem Statement

UWV cannot afford a public failure with AI. Which AI is acceptable depends on the goal, the timelines and what the organisation can stand behind, and that changes as technology and insight advance. Ditto is descriptive (ADR-0030), so it should not fix the AI either.

## Considered Options

* Ditto prescribes the AI models and tools
* The organisation chooses AI use within Ditto's contracts

## Decision Outcome

Chosen option: "The organisation chooses AI use within Ditto's contracts", because Ditto is descriptive, and the acceptable AI use depends on goal, timelines and risk.

* Ditto prescribes contracts per step, including where AI MUST NOT decide or produce: people decide (ADR-0004), the tests behind the DSL run deterministically (ADR-0036), and people take every go/no-go decision (ADR-0041).
* Within those contracts, the organisation chooses, through whoever it mandates for this (at UWV, the AI department), per project and given its goal and timelines: whether AI is used in a step at all, which models and tools, from which supplier, and where they run.
* Each choice MUST be recorded in the ledger with the sign-off of whoever the organisation mandated.
* Every step document states what AI may and may not do in that step, so the organisation can choose an AI use that conforms.

### Consequences

* Ditto can be adopted with whatever AI use the organisation approves, including very little AI where the risk calls for it.

### Confirmation

Each project's ledger holds its AI choices with the sign-off of whoever the organisation mandated; every step document has an AI-use section.

## More Information

Related: [ADR-0004](0004-authority-order.md), [ADR-0030](0030-ditto-is-descriptive-not-prescriptive.md), [ADR-0036](0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md), [ADR-0041](0041-go-no-go-gates.md)
