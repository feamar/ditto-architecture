[Nederlands](../../nl/arc42/05-building-block-view.md) · **English**

# 5. Building block view

Open the [map](../../map/index.html#containers) for the clickable C4 diagrams.

## Level 2: containers

| Container | Responsibility | Kind |
|---|---|---|
| Extraction harness | Extracts behaviour from legacy code | Tool (harness) |
| Open wiki | Where experts answer questions and form mandates; also holds the dashboard | Collaboration tool |
| SSOT | Flows, processes, rules, glossary and the ledger | Store |
| Scenario agent | Writes each behaviour as tagged scenarios in a DSL | Agent |
| Test implementation | Runs the DSL scenarios as tests, deterministically | Deterministic tool |
| Design and plan agents | Split the work into work packages; write the HLD and the LLD per work unit | Agents, verified by people |
| Build agents | Build independent work packages in parallel until every test is green | Agents |

The checks (health checks, scenario check, Grounded) are not containers: they run in CI on every pull request, followed by a fresh-session review. See the [runtime view](06-runtime-view/09-build.md).

Outside Ditto: Enterprise Repo, CI/CD, target server, and the task tracker, if the organisation connects one (ADR-0050).

## Level 3: SSOT

User flows, background processes, business rules, PRD-level drill-down with foot guns disambiguated, the glossary, and the ledger.

## Level 3: design and plan agents

The design agent writes HLD and LLD within the Enterprise Repo rules; developers verify them. The plan agent splits the work into work packages, before the technical design; a person verifies the split and the sign-off is a ledger entry.
