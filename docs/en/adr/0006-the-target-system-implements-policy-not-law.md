---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0006-the-target-system-implements-policy-not-law.md) · **English**

# ADR-0006: The Target System implements policy, not law

## Context and Problem Statement

Law reaches a system only after it has been translated into policy. Putting the law at the top of the authority order would let agents interpret law directly.

## Considered Options

* Law at the top of the authority order
* The SSOT describes policy; law enters only through policy

## Decision Outcome

Chosen option: "The SSOT describes policy; law enters only through policy", because law has to be translated into policy before a system can implement it.

* The SSOT describes policy. Law enters only through policy.
* The committee translates law into policy; later, the organisation's impact assessors take over that role.
* In-depth checking of laws and norms is done by the organisation (at UWV, the AI department) and is out of Ditto's scope (ADR-0031).

### Consequences

* Domain experts judge whether the Target System implements policy well.

### Confirmation

SSOT rules reference the policy they implement.

## More Information

Related: [ADR-0004](0004-authority-order.md), [ADR-0007](0007-ditto-never-decides-on-unclear-law.md)
