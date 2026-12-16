# Ditto architecture

Ditto is an AI-driven development lifecycle framework for replacing legacy systems at large public organisations such as UWV, and for building new ones. This repository holds its architecture: the handoff from which UWV builds its wiki and from which project teams' AI defines the process they follow.

> **Status: working draft.** Decisions marked Proposed or Placeholder are still open.

## In one paragraph

A legacy system can't be formally proven equal to its rebuild. Ditto replaces proof with accountability: every behaviour traces to someone with the authority to choose it. Intended behaviour lives in one single source of truth (SSOT) that domain experts can read. Tests, design, plan and code are generated from it by AI, checked by people, and released with an easy way back. The rebuild is good enough when mandated domain experts can no longer tell the old and new systems apart, and every deliberate difference is on record.

## How to read this repository

| Where | What | For |
|---|---|---|
| [docs/map](docs/map/index.html) | A clickable map: start at the overview, click a block to zoom in | Everyone, first |
| [docs/steps](docs/steps/) | Each lifecycle step as a contract: what comes in, goes out, and must be true | Reviewers, new team members |
| [docs/adr](docs/adr/) | Every decision, numbered | Reviewers, agents |
| [docs/glossary.md](docs/glossary.md) | One meaning per term | Everyone |
| [docs/sources.md](docs/sources.md) | Outside work Ditto borrows from | Contributors |
| [AGENTS.md](AGENTS.md) | Instructions for AI agents reading this repository | Agents |

## Principles

- **Accountability instead of proof** (ADR-0003).
- **The SSOT is the hub**; nothing changes behaviour except through it (ADR-0001).
- **Three checks on every SSOT change**: authority (ledger), validity (valid-spec check), traceability (Grounded).
- **Descriptive, not prescriptive**: each step has a fixed contract; the methods are pluggable best-of-breed approaches (ADR-0030).
- **Transparency by default** (ADR-0034).
- **Dogfooding**: this repository follows the same rules as an SSOT (ADR-0032).

## Audiences

Internal and external reviewers first; new team members, who should be able to contribute within a day; the AI that project teams use to define their process; and later the public.

## Contributing

Open an issue to question or propose a decision. Changes to decisions come as pull requests that add or supersede an ADR; existing ADRs are superseded, never rewritten.
