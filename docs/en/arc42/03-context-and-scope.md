[Nederlands](../../nl/arc42/03-context-and-scope.md) · **English**

# 3. Context and scope

Open the [map](../../map/index.html#context) for the clickable version (C4 level 1).

## Business context

| Partner | Role in a project that uses Ditto |
|---|---|
| Domain experts and policy people (committee) | Decide what the Target System must do, in the open wiki |
| Technical experts | Verify designs; run the Target System; by mandate, take over in the long run |
| Board member | Accepts or rejects legal risk |
| Legacy system (e.g. IMF) | Source of extracted behaviour; the default authority |
| Target System | What a project builds or rebuilds with Ditto, and releases |
| Organisation | The organisation that adopts Ditto, such as UWV. Provides board sponsorship, coding rules, CI/CD, OTAP environments and hardware; chooses the AI use within Ditto's contracts (at UWV, through its AI department); checks laws and norms |

## Three layers

| Layer | Contains |
|---|---|
| Open-source core | The Ditto process and its Claude Code plugin (MIT licence) |
| Organisation | What the organisation that adopts Ditto sets up once: board sponsorship, coding rules (at UWV, the Enterprise Repo), CI/CD, OTAP, hardware, production metrics, a dashboard across projects, and who chooses the AI use |
| Project | Intake, SSOT and ledger, build, release, the project dashboard |

## Out of scope

- In-depth checking of laws and norms (by the organisation, at UWV its AI department; possible extension).
- Infrastructure lead times per project (the organisation).
- Deferred: data integrity after a rollback; how UWV tells the public about Ditto.

## Not described: the people who develop Ditto

Ditto describes the people who work in a project that uses it: domain experts, technical experts, the board member, the project team and the others above. It does not describe the people who develop Ditto itself, the Ditto maintainers, nor the people who review this architecture. How Ditto is maintained is not part of Ditto.

This repository has its own governance, which is not part of the architecture: the architecture owner decides on the ADRs (see the README).

See [ADR-0029](../adr/0029-three-layers.md) and [ADR-0031](../adr/0031-boundaries-of-ditto.md).
