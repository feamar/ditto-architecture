[Nederlands](../../README.md) · **English**

# Ditto architecture

**[Open the architecture map →](https://feamar.github.io/ditto-architecture/map/?lang=en)** Click any block to zoom in; tabs switch between structure, runtime and deployment.

[![Ditto system context: the people and systems around Ditto](../map/context-en.png)](https://feamar.github.io/ditto-architecture/map/?lang=en)

Ditto is an AI-driven development lifecycle framework for replacing legacy systems at large public organisations such as UWV, and for building new ones. This repository holds its architecture: the handoff from which UWV builds its wiki and from which project teams' AI defines the process they follow.

> **Status: working draft.** Decisions marked Proposed or Placeholder are still open.

## In one paragraph

A legacy system can't be formally proven equal to its rebuild. Ditto replaces proof with accountability: every behaviour traces to someone with the authority to choose it. Intended behaviour lives in one single source of truth (SSOT) that domain experts can read. AI writes its behaviours as test scenarios in a DSL, which a deterministic implementation runs, and writes the design, plan and code; people check them; and the result is released with an easy way back. The rebuild is good enough when mandated domain experts can no longer tell the old and new systems apart, and every deliberate difference is on record.

## How to read this repository

The architecture follows the [arc42](https://arc42.org) outline; diagrams follow the [C4 model](https://c4model.com).

| Section | |
|---|---|
| [Map](https://feamar.github.io/ditto-architecture/map/?lang=en) ([source](../map/index.html)) | Clickable diagrams: structure (C4), runtime and deployment. Click a block to zoom in. |
| [1. Introduction and goals](arc42/01-introduction-and-goals.md) | What Ditto is for, quality goals, stakeholders |
| [2. Constraints](arc42/02-constraints.md) | What can't be changed |
| [3. Context and scope](arc42/03-context-and-scope.md) | Who and what is around Ditto; three layers; out of scope |
| [4. Solution strategy](arc42/04-solution-strategy.md) | The few big ideas |
| [5. Building block view](arc42/05-building-block-view.md) | Containers and components |
| [6. Runtime view](arc42/06-runtime-view/README.md) | Each lifecycle step as a contract |
| [7. Deployment view](arc42/07-deployment-view.md) | OTAP, CI/CD, target server, I/O layer |
| [8. Crosscutting concepts](arc42/08-crosscutting-concepts.md) | Ledger, authority, valid spec, Grounded, transparency |
| [9. Architecture decisions](adr/README.md) | Every decision, numbered (MADR) |
| [10. Quality requirements](arc42/10-quality-requirements.md) | How the quality goals are measured |
| [11. Risks and technical debt](arc42/11-risks-and-technical-debt.md) | Open decisions and risks |
| [12. Glossary](arc42/12-glossary.md) | One meaning per term |
| [Sources](sources.md) | Outside work Ditto borrows from |
| [AGENTS.md](../../AGENTS.md) | Instructions for AI agents reading this repository |

## Principles

- **Descriptive, not prescriptive.** Ditto describes what each step must achieve, not which tools or AI to use. Best-of-breed methods plug in, and the organisation that adopts Ditto chooses the AI use that fits the goal and timelines, within each step's contract (ADR-0030, ADR-0040).
- **People can always continue without AI.** Every document is readable by people, following a standard derived from RUP (ADR-0044, ADR-0045).
- **Accountability instead of proof** (ADR-0003). UWV cannot afford a public failure with AI, so accountability comes before speed.
- **The SSOT is the hub**; nothing changes behaviour except through it (ADR-0001).
- **Three checks on every SSOT change**: authority (ledger), validity (health checks), traceability (Grounded).
- **People decide** at every go/no-go gate (ADR-0041).
- **Transparency by default** (ADR-0034).
- **Dogfooding**: this repository follows the same rules as an SSOT (ADR-0032).
- **Dutch and English**: all documentation in both languages, with Dutch as the default (ADR-0048).

## Audiences

Internal and external reviewers first; new project team members, who should be able to contribute to a project that uses Ditto within a day; the AI that project teams use to define their process; and later the public.

## About this repository

Ditto describes the people in a project that uses it (the project team), not the people who develop Ditto itself (the Ditto maintainers). This repository's own governance is therefore described here, not in the architecture:

- The **architecture owner** decides on the ADRs and is named as their decision-maker.
- Issues and pull requests here are about Ditto's architecture. Anyone can open an issue to question or propose a change; changes come as pull requests that add or change an ADR.
- Decisions in a project that uses Ditto, such as what its Target System must do, do not go here. They go through that project's open wiki.
- While the architecture is a working draft, the architecture owner corrects ADRs in place; the git history shows every change. Once reviewed, accepted ADRs are superseded, never rewritten.
