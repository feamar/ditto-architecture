---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0032-github-is-the-communication-layer.md) · **English**

# ADR-0032: GitHub is the communication layer

## Context and Problem Statement

The handoff must be readable by reviewers, new project team members and the AI that project teams use to define their process.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* This repository is the handoff. People and agents read the same files.
* The handoff MUST meet the same standard as the SSOT: no contradictions, no ambiguity, every term in the glossary.
* Every decision has a stable ADR number; rules are written as instructions.

### Consequences

* Ditto applies its own rules to itself.

### Confirmation

This repository passes the valid-spec check; reviewers can file issues and pull requests.

## More Information

Related: [ADR-0002](0002-every-ssot-change-passes-a-valid-spec-check.md), [ADR-0030](0030-ditto-is-descriptive-not-prescriptive.md)
