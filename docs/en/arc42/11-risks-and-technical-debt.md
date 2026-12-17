[Nederlands](../../nl/arc42/11-risks-and-technical-debt.md) · **English**

# 11. Risks and technical debt

## Open decisions

| ADR | What is open |
|---|---|
| [0046](../adr/0046-the-ssot-s-document-set.md) | The SSOT's document set (proposed) |
| [0047](../adr/0047-experts-validate-every-delivered-item.md) | Experts validate every delivered item (proposed) |
| [0017](../adr/0017-hardening-depth-versus-iteration-time.md) | Hardening depth versus iteration time |
| [0018](../adr/0018-size-of-domains-and-functions.md) | Size of domains and functions |
| [0021](../adr/0021-plan-agent-instructions-on-parallel-pitfalls.md) | Instructions for the plan agent |
| [0026](../adr/0026-demo-releases-versus-production-releases.md) | Gates for demo and production releases |
| [0027](../adr/0027-canary-and-rollback-triggers.md) | Rollback thresholds |
| [0028](../adr/0028-data-integrity-after-a-rollback.md) | Data integrity after a rollback (deferred) |

## Risks (proposed, to review)

| Risk | Mitigation |
|---|---|
| Decisions take longer than building, leaving teams idle | Timebox, open wiki, decision speed on the dashboard |
| Without board support, environments and hardware take longer than the rebuild | Board sponsorship by the organisation |
| Defaulting keeps legacy errors alive | Defaulted is recorded apart from decided and shown on the dashboard |
| Parallel agents' parts don't fit together | A person verifies the split; the tests cover the seams |
| An agent misreads the SSOT when writing scenarios | An independent check of the scenarios against the SSOT; scenarios are readable by people |
| A wiki generated earlier contradicts this architecture | The wiki is regenerated from this repository |
| Canary and blue/green are the end state, while a project's own documentation decided on a one-time cutover for all offices at once | To be reconciled; see the upcoming decisions |
