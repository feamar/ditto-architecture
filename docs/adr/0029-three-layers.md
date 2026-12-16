---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
# ADR-0029: Three layers

## Context and Problem Statement

Some things are set up once for the organisation, others for every project, and some should be open to everyone.

## Considered Options

* Two layers: project and organisation
* Three layers: open-source core, UWV layer, project

## Decision Outcome

Chosen option: "Three layers: open-source core, UWV layer, project", because an open-source core lets anyone review how Ditto works.

* Open-source core: the Ditto process and its Claude Code plugin (MIT licence).
* UWV layer: board sponsorship, Enterprise Repo, CI/CD, OTAP environments, hardware, production metrics, a dashboard across projects.
* Project: intake, SSOT and ledger, build, release, and the project dashboard.

### Consequences

* Where exactly the line runs between core and UWV layer is open.

### Confirmation

Each component's documentation names the layer it belongs to.

## More Information

Related: [ADR-0015](0015-design-and-code-follow-the-enterprise-repo.md), [ADR-0034](0034-transparency-dashboard.md)
