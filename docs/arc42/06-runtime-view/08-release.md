# Release

Get an all-green code base into production with as little risk as possible, and an easy way back.

## Contract

**Comes in**

- Code that is all green on the A environment.

**Goes out**

- A live system, released in canary steps.

**Must be true afterwards**

- Only all-green snapshots reach production.
- Before the legacy system is phased out, mandated experts find no differences for a set period.
- Any threshold breach or power-user bug switches back to blue.

## Who

CI/CD; mandated domain experts; informed power users.

## Current methods (pluggable)

- Snapshot, release tag, artifacts.
- Target production server behind an external I/O layer.
- Parallel run on production data.
- Canary with blue/green.

## Still open

- Demo versus production release gates ([ADR-0026](../../adr/0026-demo-releases-versus-production-releases.md)).
- Rollback triggers and thresholds ([ADR-0027](../../adr/0027-canary-and-rollback-triggers.md)).
- Data integrity after rollback ([ADR-0028](../../adr/0028-data-integrity-after-a-rollback.md)).

## Decisions

[ADR-0022](../../adr/0022-only-all-green-snapshots-reach-production.md), [ADR-0023](../../adr/0023-release-flow.md), [ADR-0024](../../adr/0024-external-i-o-layer.md), [ADR-0025](../../adr/0025-parallel-run-gates-real-releases.md), [ADR-0026](../../adr/0026-demo-releases-versus-production-releases.md), [ADR-0027](../../adr/0027-canary-and-rollback-triggers.md), [ADR-0028](../../adr/0028-data-integrity-after-a-rollback.md)
