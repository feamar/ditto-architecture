# 11. Risks and technical debt

## Open decisions

| ADR | What is open |
|---|---|
| [0016](../adr/0016-what-makes-sense-means-for-the-hardening-agent.md) | What "makes sense" means beyond passing the generated tests |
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
| Without board support, environments and hardware take longer than the rebuild | Board sponsorship in the UWV layer |
| Defaulting keeps legacy errors alive | Defaulted is recorded apart from decided and shown on the dashboard |
| Parallel agents' parts don't fit together | A person verifies the split; generated tests cover the seams |
| A wiki generated earlier contradicts this architecture | The wiki is regenerated from this repository |
