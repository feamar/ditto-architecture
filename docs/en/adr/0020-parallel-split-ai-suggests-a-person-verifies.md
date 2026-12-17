---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0020-parallel-split-ai-suggests-a-person-verifies.md) · **English**

# ADR-0020: Parallel split: AI suggests, a person verifies

## Context and Problem Statement

Agents building in parallel usually go wrong where their parts meet.

## Considered Options

* Fix each domain's interfaces in the LLD and add integration tests
* AI suggests the split and a person verifies it

## Decision Outcome

Chosen option: "AI suggests the split and a person verifies it", because a human in the loop catches what instructions miss, and the plan agent gets instructions for common pitfalls (ADR-0021).

* The AI suggests which parts can be built in parallel. A person MUST verify the split.
* The person's sign-off MUST be recorded as a ledger entry.

### Consequences

* Reviewers can see who approved each parallel split.

### Confirmation

Every plan with parallel parts has a sign-off entry in the ledger.

## More Information

Related: [ADR-0019](0019-the-plan-enables-parallel-building.md), [ADR-0021](0021-plan-agent-instructions-on-parallel-pitfalls.md)
