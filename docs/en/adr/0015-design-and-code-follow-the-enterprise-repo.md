---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0015-design-and-code-follow-the-enterprise-repo.md) · **English**

# ADR-0015: Design and code follow the Enterprise Repo

## Context and Problem Statement

Reviewers will look for secure-coding standards.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* Technical design, plan and code MUST follow the secure-coding rules and coding guidelines in the Enterprise Repo, which the organisation provides.

### Consequences

* Security standards are set once for the organisation and applied to every project.

### Confirmation

Static analysis in CI checks code against the Enterprise Repo rules.

## More Information

Related: [ADR-0029](0029-three-layers.md)
