[Nederlands](../../../nl/arc42/06-runtime-view/13-monitor-and-evaluate.md) · **English**

# Monitor and evaluate

Watch the Target System and the AI used around it in production, and judge the result against what it was for.

## Contract

**Comes in**

- The live system.
- The business goal and the quality goals.

**Goes out**

- Monitoring and reports on the dashboard.
- An evaluation per release, in the ledger.

**Must be true afterwards**

- The Target System is logged and monitored.
- The use of AI agents is logged and watched for misuse.
- Each release is evaluated against the business goal and the quality goals, not only against the legacy system.
- The evaluation feeds the change-or-phase-out gate.

## Who

Technical experts; the committee or, later, mandated technical experts; the people who own the business goal.

## AI use

AI MAY help monitor. People evaluate and decide. Within this, the organisation chooses which AI, if any, is used ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).

## Current methods (pluggable)

- Production logging and metrics.
- The transparency dashboard.

## Still open

- How misuse of agents is detected ([ADR-0043](../../adr/0043-monitoring-and-evaluation.md)).

## Decisions

[ADR-0034](../../adr/0034-transparency-dashboard.md), [ADR-0041](../../adr/0041-go-no-go-gates.md), [ADR-0043](../../adr/0043-monitoring-and-evaluation.md)
