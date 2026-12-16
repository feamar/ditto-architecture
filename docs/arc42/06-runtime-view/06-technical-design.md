# Technical design

Describe how the Target System will be built, in pieces an LLM can hold.

## Contract

**Comes in**

- The SSOT.
- Secure-coding rules and coding guidelines from the Enterprise Repo.

**Goes out**

- A high-level design (HLD) and a low-level design (LLD).
- A split into domains and functions.

**Must be true afterwards**

- Developers verify every design.
- Every function fits in an LLM's context.

## Who

Agents write; developers verify.

## AI use

AI MAY write the HLD and LLD. Developers verify them. Within this, UWV’s AI department chooses which AI, if any, is used ([ADR-0040](../../adr/0040-uwv-s-ai-department-chooses-the-ai-use-within-ditto-s-contra.md)).

## Current methods (pluggable)

- HLD and LLD as in the Rational Unified Process.

## Still open

- How large a domain and a function may be ([ADR-0018](../../adr/0018-size-of-domains-and-functions.md)).

## Decisions

[ADR-0015](../../adr/0015-design-and-code-follow-the-enterprise-repo.md), [ADR-0018](../../adr/0018-size-of-domains-and-functions.md)
