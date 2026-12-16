# 3. Context and scope

Open the [map](../map/index.html#context) for the clickable version (C4 level 1).

## Business context

| Partner | Role in a project that uses Ditto |
|---|---|
| Domain experts and policy people (committee) | Decide what the Target System must do, in the open wiki |
| Technical experts | Verify designs; run the Target System; by mandate, take over in the long run |
| Board member | Accepts or rejects legal risk |
| Reviewers | Review the architecture, the ledger and the dashboard |
| Project teams and their AI | Read this repository to define the process they follow |
| Legacy system (e.g. IMF) | Source of extracted behaviour; the default authority |
| Target System | What a project builds or rebuilds with Ditto, and releases |
| UWV layer | Provides Enterprise Repo, CI/CD, OTAP environments and hardware |
| UWV's AI department | Chooses the AI use within Ditto's contracts; checks laws and norms |

## Three layers

| Layer | Contains |
|---|---|
| Open-source core | The Ditto process and its Claude Code plugin (MIT licence) |
| UWV layer | Board sponsorship, Enterprise Repo, CI/CD, OTAP, hardware, production metrics, a dashboard across projects |
| Project | Intake, SSOT and ledger, build, release, the project dashboard |

## Out of scope

- In-depth checking of laws and norms (UWV's AI department; possible extension).
- Infrastructure lead times per project (UWV layer).
- Deferred: data integrity after a rollback; how UWV tells the public about Ditto.

## Not described: the people who develop Ditto

Ditto describes the people who work in a project that uses it: domain experts, technical experts, the board member, the project team and the others above. It does not describe the people who develop Ditto itself, the Ditto maintainers. How Ditto is maintained is not part of Ditto.

This repository has its own governance, which is not part of the architecture: the architecture owner decides on the ADRs (see the README).

See [ADR-0029](../adr/0029-three-layers.md) and [ADR-0031](../adr/0031-boundaries-of-ditto.md).
