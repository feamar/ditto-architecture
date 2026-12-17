[Nederlands](../../../nl/arc42/06-runtime-view/11-expert-validation.md) · **English**

# Expert validation

Have users and experts validate every delivered item, and bring what they confirm or correct back into the SSOT.

## Contract

**Comes in**

- A delivered item.

**Goes out**

- A confirmation or correction, recorded in the ledger.
- An SSOT change, where something is corrected.

**Must be true afterwards**

- Every delivered item is validated by users and domain experts.
- Every confirmation or correction is recorded in the ledger and brought back into the SSOT.
- For now, the extracted legacy code leads; expert judgement gets more weight over time.

## Who

Users and domain experts; agents bring their confirmations back into the SSOT.

## AI use

AI MAY bring confirmations back into the SSOT. Users and experts validate. Within this, the organisation chooses which AI, if any, is used ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).

## Current methods (pluggable)

- Validation on the project's open wiki.

## Decisions

[ADR-0004](../../adr/0004-authority-order.md), [ADR-0047](../../adr/0047-experts-validate-every-delivered-item.md)
