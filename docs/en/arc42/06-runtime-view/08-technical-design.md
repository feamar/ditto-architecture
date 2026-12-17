[Nederlands](../../../nl/arc42/06-runtime-view/08-technical-design.md) · **English**

# Technical design

Per work package, describe how it will be built: an HLD, then an LLD per work unit, in pieces an LLM can hold.

## Contract

**Comes in**

- A work package and its scenarios.
- Secure-coding rules and coding guidelines from the Enterprise Repo.

**Goes out**

- An HLD for the work package.
- An LLD for each work unit.

**Must be true afterwards**

- Developers verify every design.
- Every work unit fits in an LLM's context.

## Who

Agents write; developers verify.

## AI use

AI MAY write the HLD and LLD. Developers verify them. Within this, the organisation chooses which AI, if any, is used ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).

## Current methods (pluggable)

- HLD and LLD as in the Rational Unified Process.

## Still open

- How large a work unit may be ([ADR-0018](../../adr/0018-size-of-domains-and-functions.md)).

## Decisions

[ADR-0015](../../adr/0015-design-and-code-follow-the-enterprise-repo.md), [ADR-0018](../../adr/0018-size-of-domains-and-functions.md), [ADR-0046](../../adr/0046-the-ssot-s-document-set.md)
