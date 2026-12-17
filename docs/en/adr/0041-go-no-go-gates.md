---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0041-go-no-go-gates.md) · **English**

# ADR-0041: Go/no-go gates

## Context and Problem Statement

A replacement should only move forward when the people accountable for it say so, at a few well-known points.

## Considered Options

* Agents decide when a step is done
* Named, mandated people decide at five gates

## Decision Outcome

Chosen option: "Named, mandated people decide at five gates", because UWV cannot afford a public failure with AI, so people stay accountable for every step forward.

* A Ditto project has five go/no-go gates, each decided by named, mandated people and never by an agent:
  * Start: the business goal and requirements are clear, and the AI use for the project is chosen and signed off (ADR-0040).
  * Functional design complete, before the plan is made. This is the most important gate: the functional design has been reviewed independently; every risky assumption has a proof of concept, a decision that makes it not matter, or an accepted risk; and the decisions it rests on are confirmed in the ledger.
  * To acceptance and implementation: the SSOT passes its health checks and the code is all green on A.
  * To production: the parallel run is signed off by the mandated experts; users are informed of what changes.
  * Change or phase out: the evaluation (ADR-0043) shows whether to change the Target System further or to phase it out.
* Every gate decision MUST be a ledger entry, with who decided and on what evidence.

### Consequences

* Detailed criteria per gate are still to be written.

### Confirmation

Every gate has a ledger entry naming who decided and on what evidence.

## More Information

Related: [ADR-0003](0003-accountability-instead-of-proof.md), [ADR-0022](0022-only-all-green-snapshots-reach-production.md), [ADR-0025](0025-parallel-run-gates-real-releases.md), [ADR-0040](0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md), [ADR-0042](0042-phasing-out-the-legacy-system.md), [ADR-0043](0043-monitoring-and-evaluation.md)
