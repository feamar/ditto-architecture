---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0029-three-layers.md) · **English**

# ADR-0029: Three layers

## Context and Problem Statement

Some things are set up once for the organisation, others for every project, and some should be open to everyone.

## Considered Options

* Two layers: project and organisation
* Three layers: open-source core, organisation, project

## Decision Outcome

Chosen option: "Three layers: open-source core, organisation, project", because an open-source core lets anyone review how Ditto works.

* Open-source core: the Ditto process and its Claude Code plugin (MIT licence).
* Organisation: what the organisation that adopts Ditto sets up once for all its projects: board sponsorship, coding rules (at UWV, the Enterprise Repo), CI/CD, OTAP environments, hardware, production metrics, a dashboard across projects.
* Project: intake, SSOT and ledger, build, release, and the project dashboard.

### Consequences

* Where exactly the line runs between the core and the organisation is open.

### Confirmation

Each component's documentation names the layer it belongs to.

## More Information

Related: [ADR-0015](0015-design-and-code-follow-the-enterprise-repo.md), [ADR-0034](0034-transparency-dashboard.md)
